# GMS3 token-handle cleanup investigation

## Summary

The tested `GameManagerServiceLib.dll` contained an `Impersonator` implementation that obtained Windows token handles but did not reliably release them.

The relevant API sequence was:

1. `WTSQueryUserToken` obtains a token handle for a Terminal Services session.
2. `DuplicateToken` creates a second token handle for impersonation.
3. `SetThreadToken` applies the impersonation token to the current thread.
4. `RevertToSelf` reverts the thread's impersonation context.

`RevertToSelf` does not close either token handle. Handles returned by the token APIs must be released with `CloseHandle` when their ownership period ends.

The original implementation's `Dispose()` called `RevertToSelf()` but did not close the original or duplicated token handles. The failure paths also needed to release any handle already acquired.

## Tested binary identity

| Item | Value |
|---|---|
| GMS3 file version | `3.14.0.1109` |
| Assembly version | `3.14.0.0` |
| Assembly | `GameManagerServiceLib.dll` |
| Original SHA-256 | `955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC` |
| Experimental patched SHA-256 (matches installed-file report) | `11870D7A81E03E27CAADA3EB6C16FF022D05353191AB658D908AB1351706908E` |

Both hashes were recomputed directly from the two investigator-supplied DLLs on 30 December 2026. The supplied original file was 708,808 bytes and the patched file was 691,200 bytes. The patched fingerprint matched a fresh PowerShell SHA-256 result from the investigator's installed file. The correction resolves two transcription errors in earlier drafts. The original is identified as the original backup supplied by the investigator; a hash does not prove vendor provenance. See [the hash gate](PATCH-APPLICATION.md#4-modified-binary-verification). Do not assume another GMS3 release contains the same code.

## Original decompiled class

Class: `Razer.GameManagerServiceLib.Impersonator` in `GameManagerServiceLib.dll` (assembly version 3.14.0.0). The original and patched listings were supplied by the investigator from dnSpyEx. Formatting is normalised; the recorded behaviour is preserved. These are decompiled listings, not the vendor's original source project or a reproducible build.

```csharp
using System;
using System.Runtime.InteropServices;
using Razer.GameManagerServiceLib;

public sealed class Impersonator : IDisposable
{
    private int m_sessionId = -1;

    public nint CurrentUserToken
    {
        get
        {
            uint num = (uint)m_sessionId;
            if (m_sessionId == -1)
            {
                num = Win32.WTSGetActiveConsoleSessionId();
                if (num == uint.MaxValue)
                {
                    throw new InvalidOperationException(
                        "No session attached to the physical console.");
                }
            }
            if (!Win32.WTSQueryUserToken(num, out var Token))
            {
                throw new InvalidOperationException(
                    "Failed to query user token: " + Marshal.GetLastWin32Error());
            }
            if (!Win32.DuplicateToken(Token, 2, out var DuplicateTokenHandle))
            {
                Marshal.GetLastWin32Error();
                return Token;
            }
            return DuplicateTokenHandle;
        }
    }

    public Impersonator(int sessionId)
    {
        m_sessionId = sessionId;
        if (!Win32.SetThreadToken(IntPtr.Zero, CurrentUserToken))
        {
            Marshal.GetLastWin32Error();
        }
    }

    public void Dispose()
    {
        Win32.RevertToSelf();
    }
}
```

## Defect identified

On successful token acquisition and duplication, the original getter obtains two handles but neither is released by this class. The original token goes out of scope, and the duplicate is passed to `SetThreadToken`. On duplication failure, the original token is returned as a fallback, after discarding the error code. The constructor discards a failed `SetThreadToken` result, and disposal only calls `RevertToSelf`, ignoring its result. Neither reversion nor a local variable going out of scope performs the required handle close. Assuming no external caller separately closes the returned duplicate, each successful construction can retain two open handles.

The missing cleanup of the original acquired token is evident in the code. Microsoft documents that both APIs return handles that callers must close when finished; see the references below. This is a concrete resource-management defect, not proof that every outstanding process handle was a token leak.

## Exact original-versus-patched behaviour

The full patched listing is in [PATCH-APPLICATION.md](PATCH-APPLICATION.md).

| Area | Original | Experimental patch |
|---|---|---|
| Original token | Local `Token`; no class cleanup | Stored in `m_originalToken` |
| Duplicated token | Local `DuplicateTokenHandle`; no class cleanup | Stored in `m_duplicateToken` |
| Repeated `CurrentUserToken` read | Acquires tokens again | Returns cached owned duplicate; throws if disposed |
| `DuplicateToken` failure | Discards error; returns original token | Captures error, attempts original handle close, resets field, throws |
| `SetThreadToken` failure | Discards error; construction continues | Throws; catch attempts to close acquired handles |
| Successful setup | Does not record success | Sets `m_impersonating` |
| Normal disposal | Calls `RevertToSelf` only | Reverts, closes duplicate then original, clears fields, marks disposed |
| Repeated disposal | Reverts again | Returns immediately after successful disposal |
| `RevertToSelf` failure | Ignores result | Throws; handles remain pending |
| Close failures | No close attempted by class | Normal helper throws; duplication-failure branch ignores close result |

The patch retains **both handles until disposal** after successful duplication. It does not close the original immediately after success. The fallback removal, new exceptions and cached getter are behavioural changes beyond adding cleanup.

### Remaining edge cases

- A failed close in the duplication-failure branch is ignored and the original field is cleared, potentially losing the ability to retry cleanup.
- If the duplicate close fails in `CloseTokenHandles()`, the original close is not attempted in that invocation.
- If constructor cleanup throws, it may hide the initial failure.
- Reversion failure leaves impersonation potentially active. Microsoft recommends terminating the process rather than continuing under the wrong security context. The patch throws but handling by the surrounding service has not been audited.
- Impersonation is thread-scoped. Construction and disposal must occur on the same appropriate thread, with the original caller/impersonation contract preserved. Nested scopes, async thread changes and other callers of `CurrentUserToken` require review. The patched getter exposes a cached handle owned by this instance; a caller closing it independently or keeping it after disposal may break the ownership contract.
- The exact interop declarations, all call sites and exception paths have not been independently audited here. No blanket guarantee of leak-free or secure behaviour is made.

### Source versus binary

The patched listing came from the investigator's experimental DLL, not a reconstructed example. Both supplied binaries were independently hashed for this publication. A limited, read-only string inspection also found the names of the added token fields and `CloseTokenHandles` in the patched file; those exact names were not found in the supplied original. This is consistent with the supplied listings, but is not a full independently decompiled IL comparison. Neither DLL was executed or rebuilt here. Decompiled C# can recompile to different bytes because of compiler and assembly metadata differences. A newly built DLL must not be called the exact tested binary unless its SHA-256 matches.

## WPA handle-tracing interpretation

Windows Performance Recorder (WPR) and Windows Performance Analyzer (WPA) were used to inspect handle allocation activity.

Corrected trace figures:

| WPA result | Count |
|---|---:|
| Total handles created | 214,114 |
| AIFI — allocated and freed within trace | 213,170 |
| AIFO — allocated and still outstanding at trace end | 944 |
| AIFI Token allocations | 84,093 |

An AIFO allocation is not automatically a leak. It means the handle remained outstanding at the end of the recorded trace. It may still be legitimately open. Allocation stack, object type, lifetime and repeated observations are needed to establish a leak.

The earlier interpretation of approximately 81,000 outstanding token handles was incorrect. The 84,093 token figure was AIFI, not AIFO.

The trace showed substantial token-handle allocation activity. It did not establish that all such allocations were leaked.

## Observed behaviour after deployment

The modified assembly was installed locally, the service restarted successfully, and the loaded module was verified. The service's handle count was observed around 613–623 after activity, with memory use around 170–172 MB in the short observation window.

These observations are encouraging but are not a controlled long-term benchmark. They do not prove that the patch eliminates every leak or that the service will remain stable across reboots, extended use or future software updates.

## Relationship to profile switching

The profile-switching issue and token-handle defect were found in the same service ecosystem. A direct causal relationship was not established.

During the failed period, the Synapse `gms-proxy` log recorded:

`Cannot send data if the connection is not in the 'Connected' State.`

Later, GMS3 logged a successful connection from the AppEngine NetworkService process, passed executable-signature validation, associated the client, retrieved the game list successfully and logged a Star Citizen game-start event. Automatic profile switching then worked.

This is consistent with a stale or disconnected SignalR client connection having contributed to the profile-switching failure. It does not prove that the token cleanup patch caused the reconnection or fixed profile switching.

Treat these as two separate findings unless further controlled testing demonstrates a causal link.

## Microsoft Win32 API references

- [WTSQueryUserToken](https://learn.microsoft.com/en-us/windows/win32/api/wtsapi32/nf-wtsapi32-wtsqueryusertoken) — caller responsibility to close the returned token.
- [DuplicateToken](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-duplicatetoken) — ownership of the duplicate.
- [CloseHandle](https://learn.microsoft.com/en-us/windows/win32/api/handleapi/nf-handleapi-closehandle) — closing access-token handles.
- [SetThreadToken](https://learn.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setthreadtoken) — assigning impersonation to the calling thread and checking success.
- [RevertToSelf](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-reverttoself) — reverting impersonation and the danger of failed reversion.
