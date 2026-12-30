# Safety, limitations and rollback

## Status of this modification

This is an independent reverse-engineering investigation and experimental local modification. It is not supplied, approved or supported by Razer.

The modification is not a guaranteed fix for:

- GMS3 handle growth.
- Synapse 4 automatic profile switching.
- SignalR connection failures.
- Other Synapse or peripheral problems.

The investigation found a token-handle cleanup defect in the tested `Impersonator` implementation. It did not prove that this defect caused the observed profile-switching failure.

## Version specificity

The investigation was performed against:

- GMS3 `3.14.0.1109`
- `GameManagerServiceLib.dll` assembly version `3.14.0.0`

Original binary SHA-256:

`955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC`

Experimental patched binary SHA-256:

`11870D7A81E03E27CAADA3EB6C16FF022D05353191AB658D908AB1351706908E`

Both hash values are calculated from the investigator-supplied files; the patched value also matches the reported installed file. **Do not apply the modification if the original DLL hash does not match exactly. Do not deploy a candidate if its patched hash does not match exactly.** Matching hashes do not establish safety, compatibility or vendor authenticity. Do not infer compatibility from a similar filename or version string. Use only the corrected hashes in this revision.

## Operational risks

Modifying a vendor DLL can:

- Prevent the Windows service from starting.
- Cause runtime exceptions or unexpected behaviour.
- Break compatibility with other components.
- Be overwritten by a Synapse update, repair or reinstall.
- Complicate support or troubleshooting with the vendor.
- Alter impersonation and error handling in a security-sensitive Windows service. If impersonation cannot be reverted, do not continue normal operation; stop the affected process/service and investigate. See Microsoft's [RevertToSelf guidance](https://learn.microsoft.com/en-us/windows/win32/api/securitybaseapi/nf-securitybaseapi-reverttoself).

Keep a verified copy of the original DLL outside the installation directory. Do not proceed without a tested recovery route.

## Rollback

If the service fails to start or Synapse becomes unstable:

1. Verify the backup hash before touching the installation and identify the exact GMS3 service name; then stop that service.
2. Restore the backed-up original `GameManagerServiceLib.dll`.
3. Verify that the restored file has the original SHA-256.
4. Start the service.
5. Confirm that the service and Synapse are operational.

Example:

```powershell
$Installed = 'C:\Program Files (x86)\Razer\Razer Services\GMS3\GameManagerServiceLib.dll'
$Backup = Join-Path $env:USERPROFILE 'Desktop\GameManagerServiceLib.original.dll'
$ExpectedOriginal = '955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC'

$ServiceName = '<actual service Name from Get-Service>'
if ($ServiceName -like '<*') {
    throw 'Set the exact service Name first.'
}
if ((Get-FileHash -LiteralPath $Backup -Algorithm SHA256 -ErrorAction Stop).Hash -ne $ExpectedOriginal) {
    throw 'Backup hash mismatch. Do not replace the installed file.'
}
Stop-Service -Name $ServiceName -ErrorAction Stop
if ((Get-Service -Name $ServiceName).Status -ne 'Stopped') {
    throw 'Service is not stopped. Do not replace the installed file.'
}
Copy-Item -LiteralPath $Backup -Destination $Installed -Force -ErrorAction Stop

$Restored = (Get-FileHash -LiteralPath $Installed -Algorithm SHA256).Hash.ToUpperInvariant()

if ($Restored -ne $ExpectedOriginal) {
    throw 'Restored DLL hash does not match the recorded original. Do not continue without investigating.'
}

Start-Service -Name $ServiceName -ErrorAction Stop
Get-Service -Name $ServiceName
```

Find the actual service Name using `Get-Service | Where-Object DisplayName -Like '*Game Manager Service*'`. Use elevated PowerShell for service/file operations, and ensure the installation has not been updated to a different build. Do not restore an older DLL into a newer installation; use the vendor repair mechanism if uncertain. If the expected original hash cannot be verified or the file is in use, stop and investigate.

## Updates

A Synapse update may replace the modified DLL. After any update or repair, re-check the installed file version and hash. Do not automatically reapply the modification to a new binary.

## Reporting results

When reporting an outcome, include:

- Exact Synapse / GMS3 / assembly versions.
- Original DLL SHA-256.
- Whether the experimental patch was applied.
- Modified DLL SHA-256, if applicable.
- Windows version/build.
- Duration and workload of the observation.
- Handle-count trend, not just one measurement.
- Whether profile switching worked before and after.

Do not claim causation from a before/after observation without controlled repeated testing.
