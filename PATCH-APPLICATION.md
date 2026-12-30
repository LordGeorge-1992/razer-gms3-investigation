# Experimental patch: verification and application

> **Warning:** This is an experimental, unsupported, version-specific modification. It is not an official Razer patch and is not guaranteed to fix handle growth, automatic profile switching or other Synapse/GMS3 problems. Modifying vendor binaries can break the service or be overwritten by repair/update operations. Proceed only if you understand how to restore the original file. **Both binary SHA-256 values have now been independently recomputed from supplied files. This does not mean the patch is independently validated, safe, or guaranteed to work.**

## 1. Exact original-binary verification

The patch was investigated against:

- GMS3 file version: `3.14.0.1109`
- `GameManagerServiceLib.dll` assembly version: `3.14.0.0`
- Original SHA-256:

`955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC`

**If the installed original DLL does not have exactly this SHA-256, stop. Do not apply this modification.** A matching version string alone is not sufficient.

The original hash above was computed directly from the investigator-supplied original file. Hashing is read-only. Use PowerShell and adjust the path only if your installation is located elsewhere:

```powershell
$Dll = 'C:\Program Files (x86)\Razer\Razer Services\GMS3\GameManagerServiceLib.dll'

if (-not (Test-Path -LiteralPath $Dll)) {
    throw "DLL not found: $Dll"
}

$Actual = (Get-FileHash -LiteralPath $Dll -Algorithm SHA256).Hash.ToUpperInvariant()
$Expected = '955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC'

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
$Expected = '955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC'

if (Test-Path -LiteralPath $Backup) {
    throw 'Backup already exists; verify it or choose a new path. Do not overwrite it.'
}
if ((Get-FileHash -LiteralPath $Dll -Algorithm SHA256 -ErrorAction Stop).Hash -ne $Expected) {
    throw 'Installed original DLL hash mismatch. Do not create a misleading backup.'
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

This is the actual patched class as supplied from the decompilation, not a newly reconstructed reference implementation. It was reported as decompiled from the experimental modified DLL. The investigator-supplied patched binary has been independently hashed and matches the installed-file checksum reported by the investigator. The pasted source was not independently redecompiled or rebuilt here.

There are still edge cases worth understanding:

- If closing the original handle fails in the duplication-failure branch, the return value is ignored and the field is reset, so a handle could remain open.
- If closing the duplicated handle fails, `CloseTokenHandles()` throws before attempting to close the original handle. The original handle may therefore remain open on that exceptional path.
- If cleanup in the constructor's catch block throws, that cleanup exception can mask the exception that originally caused construction to fail.
- If `RevertToSelf()` fails, `Dispose()` throws and does not close the token handles. This leaves cleanup pending and may leave the thread impersonating. Microsoft's [RevertToSelf documentation](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-reverttoself) recommends shutting down the process when reversion fails; throwing alone does not establish that the service fails safely.
- A failed `CloseHandle` is reported, but the class cannot guarantee that Windows has released the handle.
- Construction and disposal must occur in the appropriate thread context, and nested impersonation needs review. The getter now caches an instance-owned handle, which may alter how other callers can use or close it. Do not transplant this into another program or deploy it without reviewing its call sites and native interop declarations.

The patch is therefore a targeted correction to the identified missing cleanup paths, not a claim that every possible exceptional path is leak-proof.

## 4. Modified-binary verification

The experiment's patched DLL has the following verified SHA-256:

`11870D7A81E03E27CAADA3EB6C16FF022D05353191AB658D908AB1351706908E`

This was independently calculated from the supplied patched binary and matches the investigator's fresh PowerShell output for the installed DLL. The earlier 63-character transcription has been corrected.

If recreating the experimental edit, save the candidate DLL outside the installation directory first and check it:

```powershell
$Patched = 'C:\Path\To\GameManagerServiceLib-patched.dll'
$ExpectedPatched = '11870D7A81E03E27CAADA3EB6C16FF022D05353191AB658D908AB1351706908E'
if ($ExpectedPatched -notmatch '^[0-9A-Fa-f]{64}$') {
    throw 'Invalid expected SHA-256. Stop.'
}
$ActualPatched = (Get-FileHash -LiteralPath $Patched -Algorithm SHA256 -ErrorAction Stop).Hash
if ($ActualPatched -ne $ExpectedPatched) {
    throw 'Modified DLL hash mismatch. Do not deploy.'
}
'Candidate matches the recorded binary hash; this does not guarantee safety.'
```

A matching hash verifies byte identity with the supplied experimental file, not vendor authenticity or safety. Even a source-equivalent dnSpyEx recompile can produce a different hash because of assembly metadata, compiler output and other factors. A different binary requires its own review and testing; it is not the tested patch. This repository distributes no DLL, and a byte-identical build from the decompiled listing has not been demonstrated.

## 5. Reproduction and deployment status

For source inspection, open a verified copy of the original assembly in dnSpyEx or ILSpy and navigate to `Razer.GameManagerServiceLib.Impersonator`. Compare it with the two documented listings, inspect the existing `Win32` interop signatures and references to `CurrentUserToken`, and check same-thread disposal and error handling. Keep the original assembly unchanged. The displayed listing is formatted decompiled C# (including `nint`); compatibility with the editor and exact binary reproduction have not been established.

The listing must remain in the original `Razer.GameManagerServiceLib` namespace and retain the existing interop declarations. It is not a standalone class project. For local source investigation, edit a working copy only, not the installed assembly, and compare the resulting bytes to the verified hash above. If either original or patched hash does not match, stop; do not deploy under this procedure.

If a technically experienced reader independently validates the implementation and elects to test the exact binary, first make a recoverable verified original backup, use a controlled test environment, confirm that the correct service is stopped before file replacement, verify the installed file, and monitor the service across repeated game launches and restarts. A matching original and modified hash is necessary, not sufficient. Never disable signature validation or other security controls to make an experimental binary load. Prefer an official vendor fix if available.

See [SAFETY-AND-ROLLBACK.md](SAFETY-AND-ROLLBACK.md) for rollback of an already modified installation, and [DIAGNOSTICS.md](DIAGNOSTICS.md) for non-invasive diagnostics.
