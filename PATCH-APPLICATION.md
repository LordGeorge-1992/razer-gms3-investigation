# Experimental patch: verification and application

> **Warning:** This is an experimental, unsupported, version-specific modification. It is not an official Razer patch and is not guaranteed to fix handle growth, automatic profile switching or other Synapse/GMS3 problems. Modifying vendor binaries can break the service or be overwritten by repair/update operations. Proceed only if you understand how to restore the original file. **Current status: source review only; deployment is blocked because the recorded patched hash is incomplete (63 characters).**

## 1. Exact original-binary verification

The patch was investigated against:

- GMS3 file version: `3.14.0.1109`
- `GameManagerServiceLib.dll` assembly version: `3.14.0.0`
- Original SHA-256:

`955D4BBD372FAB1E582DA3CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC`

**If the installed original DLL does not have exactly this SHA-256, stop. Do not apply this modification.** A matching version string alone is not sufficient.

Hashing is read-only. Use PowerShell and adjust the path only if your installation is located elsewhere:

```powershell
$Dll = 'C:\Program Files (x86)\Razer\Razer Services\GMS3\GameManagerServiceLib.dll'

if (-not (Test-Path -LiteralPath $Dll)) {
    throw "DLL not found: $Dll"
}

$Actual = (Get-FileHash -LiteralPath $Dll -Algorithm SHA256).Hash.ToUpperInvariant()
$Expected = '955D4BBD372FAB1E582DA3CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC'

"Actual:   $Actual"
"Expected: $Expected"

if ($Actual -ne $Expected) {
    throw 'HASH MISMATCH. Do not modify this DLL.'
}

'Original DLL hash matches the investigated binary.'
```

## 2. Back up the original

Do not proceed until the original DLL is backed up somewhere outside the GMS3 installation directory.

```powershell
$Dll = 'C:\Program Files (x86)\Razer\Razer Services\GMS3\GameManagerServiceLib.dll'
$Backup = Join-Path $env:USERPROFILE 'Desktop\GameManagerServiceLib.original.dll'
$Expected = '955D4BBD372FAB1E582DA3CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC'

if (Test-Path -LiteralPath $Backup) {
    throw 'Backup already exists; verify it or choose a new path. Do not overwrite it.'
}
Copy-Item -LiteralPath $Dll -Destination $Backup -ErrorAction Stop
if ((Get-FileHash -LiteralPath $Backup -Algorithm SHA256).Hash -ne $Expected) {
    throw 'Backup hash mismatch. Stop.'
}
Get-FileHash -LiteralPath $Backup -Algorithm SHA256
```

Confirm that the backup hash is the expected original hash before continuing.

## 3. Understand the intended source correction

The original listing and detailed comparison are in [PATCH-INVESTIGATION.md](PATCH-INVESTIGATION.md#original-decompiled-class). Review the following ownership and lifetime requirements:

- The handle returned by `WTSQueryUserToken` is owned by the caller and must be closed.
- The handle returned by `DuplicateToken` is separately owned and must also be closed.
- If duplication fails, the original token still must be closed.
- If `SetThreadToken` fails, all handles acquired during setup must be cleaned up.
- If impersonation succeeds, call `RevertToSelf` before closing the token used for impersonation.
- Disposal should be safe to call more than once.
- Reversion and handle closure are distinct operations; the observed patch deliberately reverts first.

### Decompiled patched `Impersonator` class

The following is the patched class source supplied from dnSpyEx for the experimental assembly. Formatting has been normalised for Markdown readability; identifiers and logic are retained from the supplied decompilation. This is evidence of the experimental edit, not a standalone program or a guaranteed reproducible build.

```csharp
using System;
using System.Runtime.InteropServices;
using Razer.GameManagerServiceLib;

public sealed class Impersonator : IDisposable
{
    private int m_sessionId = -1;
    private nint m_originalToken = IntPtr.Zero;
    private nint m_duplicateToken = IntPtr.Zero;
    private bool m_impersonating;
    private bool m_disposed;

    public nint CurrentUserToken
    {
        get
        {
            if (m_disposed)
                throw new ObjectDisposedException("Impersonator");

            if (m_duplicateToken != IntPtr.Zero)
                return m_duplicateToken;

            uint num = (uint)m_sessionId;

            if (m_sessionId == -1)
            {
                num = Win32.WTSGetActiveConsoleSessionId();

                if (num == uint.MaxValue)
                    throw new InvalidOperationException(
                        "No session attached to the physical console.");
            }

            if (!Win32.WTSQueryUserToken(num, out m_originalToken))
                throw new InvalidOperationException(
                    "Failed to query user token: " + Marshal.GetLastWin32Error());

            if (!Win32.DuplicateToken(m_originalToken, 2, out m_duplicateToken))
            {
                int lastWin32Error = Marshal.GetLastWin32Error();
                Win32.CloseHandle(m_originalToken);
                m_originalToken = IntPtr.Zero;

                throw new InvalidOperationException(
                    "Failed to duplicate user token: " + lastWin32Error);
            }

            return m_duplicateToken;
        }
    }

    public Impersonator(int sessionId)
    {
        m_sessionId = sessionId;

        try
        {
            if (!Win32.SetThreadToken(IntPtr.Zero, CurrentUserToken))
                throw new InvalidOperationException(
                    "Failed to set thread token: " + Marshal.GetLastWin32Error());

            m_impersonating = true;
        }
        catch
        {
            CloseTokenHandles();
            m_disposed = true;
            throw;
        }
    }

    public void Dispose()
    {
        if (m_disposed)
            return;

        if (m_impersonating)
        {
            if (!Win32.RevertToSelf())
                throw new InvalidOperationException(
                    "Failed to revert thread impersonation: " +
                    Marshal.GetLastWin32Error());

            m_impersonating = false;
        }

        CloseTokenHandles();
        m_disposed = true;
    }

    private void CloseTokenHandles()
    {
        if (m_duplicateToken != IntPtr.Zero)
        {
            if (!Win32.CloseHandle(m_duplicateToken))
                throw new InvalidOperationException(
                    "Failed to close duplicated token handle: " +
                    Marshal.GetLastWin32Error());

            m_duplicateToken = IntPtr.Zero;
        }

        if (m_originalToken != IntPtr.Zero)
        {
            if (!Win32.CloseHandle(m_originalToken))
                throw new InvalidOperationException(
                    "Failed to close original token handle: " +
                    Marshal.GetLastWin32Error());

            m_originalToken = IntPtr.Zero;
        }
    }
}
```

### What changed in this version

The patched class adds explicit ownership tracking and cleanup for both token handles:

- `m_originalToken` stores the handle returned by `WTSQueryUserToken`.
- `m_duplicateToken` stores the handle returned by `DuplicateToken`.
- If `DuplicateToken` fails, the original token handle close is attempted before the exception is raised; unlike the original, the patch does not fall back to that token.
- If `SetThreadToken` fails during construction, the catch block attempts to close any token handles already acquired.
- Both handles remain stored after successful duplication; `Dispose()` calls `RevertToSelf()` before closing them.
- `CloseTokenHandles()` closes both handles and resets each field to `IntPtr.Zero`.
- The `m_disposed` flag prevents repeated disposal after successful cleanup.
- Failures of `SetThreadToken` and `RevertToSelf` are surfaced, unlike the original. The normal close helper also throws on failure, but the duplication-failure close does not check its result.

### Review notes and limitations

This is the actual patched class as supplied from the decompilation, not a newly reconstructed reference implementation. It was reported as decompiled from the experimental modified DLL. Its binary identity cannot be independently verified here, and the recorded patched hash is incomplete.

There are still edge cases worth understanding:

- If closing the original handle fails in the duplication-failure branch, the return value is ignored and the field is reset, so a handle could remain open.
- If closing the duplicated handle fails, `CloseTokenHandles()` throws before attempting to close the original handle. The original handle may therefore remain open on that exceptional path.
- If cleanup in the constructor's catch block throws, that cleanup exception can mask the exception that originally caused construction to fail.
- If `RevertToSelf()` fails, `Dispose()` throws and does not close the token handles. This leaves cleanup pending and may leave the thread impersonating. Microsoft's [RevertToSelf documentation](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-reverttoself) recommends shutting down the process when reversion fails; throwing alone does not establish that the service fails safely.
- A failed `CloseHandle` is reported, but the class cannot guarantee that Windows has released the handle.
- Construction and disposal must occur in the appropriate thread context, and nested impersonation needs review. The getter now caches an instance-owned handle, which may alter how other callers can use or close it. Do not transplant this into another program or deploy it without reviewing its call sites and native interop declarations.

The patch is therefore a targeted correction to the identified missing cleanup paths, not a claim that every possible exceptional path is leak-proof.

## 4. Modified-binary verification — blocked pending hash recovery

The previously transcribed patched value was:

`11870D7A81E03E27CAADA3EB6C16FF022D05353191AB658D908AB1351706908`

**This is only 63 hexadecimal characters, not a valid SHA-256. Do not deploy a patch based on it.** The investigator must recover the complete hash directly from the known patched DLL, for example:

```powershell
$Patched = 'C:\Path\To\GameManagerServiceLib-patched.dll'
Get-FileHash -LiteralPath $Patched -Algorithm SHA256 | Format-List
```

Record the complete output and confirm the file is the actual previously tested binary, not the original or a later rebuild. Do not infer the missing character, generate a candidate from the source listing, or treat the hash as evidence of authenticity by itself.

Once this repository contains the complete independently verified expected hash, a candidate may be checked using the following fail-closed verification. Until then it deliberately stops.

```powershell
$Patched = 'C:\Path\To\GameManagerServiceLib-patched.dll'
$ExpectedPatched = '<UNVERIFIED: replace only with recovered 64-character SHA-256>'
if ($ExpectedPatched -notmatch '^[0-9A-Fa-f]{64}$') {
    throw 'No valid verified patched SHA-256 is published. Stop.'
}
$ActualPatched = (Get-FileHash -LiteralPath $Patched -Algorithm SHA256).Hash
if ($ActualPatched -ne $ExpectedPatched) {
    throw 'Modified DLL hash mismatch. Do not deploy.'
}
'Candidate matches the recorded binary hash; this does not guarantee safety.'
```

Even an equivalent dnSpyEx recompile can have a different hash. A different binary requires its own review and testing; it is not the tested patch. This repository distributes no DLL.

## 5. Reproduction and deployment status

For source inspection, open a verified copy of the original assembly in dnSpyEx or ILSpy and navigate to `Razer.GameManagerServiceLib.Impersonator`. Compare it with the two documented listings, inspect the existing `Win32` interop signatures and references to `CurrentUserToken`, and check same-thread disposal and error handling. Keep the original assembly unchanged. The displayed listing is formatted decompiled C# (including `nint`); compatibility with the editor and exact binary reproduction have not been established.

**Do not install or deploy a modified DLL at present.** Restore the complete known-patched hash and independently validate the implementation and deployment procedure first. A matching original hash is necessary, not sufficient. For any future validated deployment, a recoverable verified original backup, a controlled test environment, confirmation that the correct service is stopped before file replacement, verification of the installed file, and monitoring across repeated game launches and restarts are essential. Never disable signature validation or other security controls to make an experimental binary load.

See [SAFETY-AND-ROLLBACK.md](SAFETY-AND-ROLLBACK.md) for rollback of an already modified installation, and [DIAGNOSTICS.md](DIAGNOSTICS.md) for non-invasive diagnostics.
