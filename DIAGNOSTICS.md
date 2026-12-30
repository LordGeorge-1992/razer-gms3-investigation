# Diagnostics and reproduction guide

This guide records the checks used to investigate Synapse 4 profile switching and GMS3 behaviour. Commands are examples; adapt paths and service names to the local installation.

## 1. Identify the installed components

```powershell
$GmsPath = 'C:\Program Files (x86)\Razer\Razer Services\GMS3\GameManagerService3.exe'
$LibPath = 'C:\Program Files (x86)\Razer\Razer Services\GMS3\GameManagerServiceLib.dll'

Get-Item $GmsPath, $LibPath |
    Select-Object FullName,
        @{Name='FileVersion';Expression={$_.VersionInfo.FileVersion}},
        @{Name='ProductVersion';Expression={$_.VersionInfo.ProductVersion}}

Get-FileHash $LibPath -Algorithm SHA256
```

## 2. Locate the GMS3 service and process

```powershell
Get-CimInstance Win32_Service |
    Where-Object { $_.DisplayName -like '*Game Manager Service*' } |
    Select-Object Name, DisplayName, State, StartMode, ProcessId, PathName
```

For a running service process:

```powershell
$svc = Get-CimInstance Win32_Service |
    Where-Object { $_.DisplayName -like '*Game Manager Service*' -and $_.State -eq 'Running' }

Get-Process -Id $svc.ProcessId |
    Select-Object Id, ProcessName, StartTime, Handles, WorkingSet64, Path
```

Record handle counts at consistent intervals. A single reading is not enough to diagnose a leak.

## 3. Check the local Kestrel listener

The investigated GMS3 process listened on loopback port `58834`.

```powershell
Get-NetTCPConnection -State Listen -LocalPort 58834 |
    Select-Object LocalAddress, LocalPort, OwningProcess
```

Identify the owning process:

```powershell
$listener = Get-NetTCPConnection -State Listen -LocalPort 58834 |
    Select-Object -First 1

Get-Process -Id $listener.OwningProcess |
    Select-Object Id, ProcessName, Path
```

A request to `/` returning HTTP 404 with a Kestrel server response only establishes that the HTTP server responded. It does not validate the SignalR hub or prove that Synapse has successfully connected.

## 4. Inspect logs

GMS3 logs were found under:

`C:\ProgramData\Razer\GameManager3\Logs\`

Synapse AppEngine logs were found under:

`%LOCALAPPDATA%\Razer\RazerAppEngine\User Data\Logs\`

Relevant observed log names included:

- `gms3_YYYYMMDD.log`
- `profiles5.log`
- `gms-proxy4.log`
- `background-manager4.log`
- `dashboard3.log`

Search GMS3 logs for connection and game events:

```powershell
$Log = 'C:\ProgramData\Razer\GameManager3\Logs\gms3_YYYYMMDD.log'

Select-String -Path $Log -Pattern `
    'verified and connected',
    'ConfigSetUniqueUserId',
    'Custom app is connected',
    'GetUserGameList',
    'Game Started',
    'Client disconnected',
    'Error trying to impersonate user',
    'Failed to query user token'
```

Replace `YYYYMMDD` with the relevant log date. Also look for `Exception notifying Game Started With Pid` (the PID-aware broadcaster's exception message), `Error sending GameStartedEvent to clients`, `Digital signature verification failed` and `Connection rejected`.

Search the proxy log for disconnected-connection symptoms:

```powershell
$ProxyLog = Join-Path $env:LOCALAPPDATA 'Razer\RazerAppEngine\User Data\Logs\gms-proxy4.log'

Select-String -Path $ProxyLog -Pattern `
    "Cannot send data if the connection is not in the 'Connected' State",
    'GS_FAILED',
    'addGame'
```

A proxy send failure indicates that the client attempted to send while the connection was not connected. It does not, by itself, establish why the connection was lost or prove that a particular game-start event was missed.

## 5. Understand the successful connection sequence

In the successful test, GMS3 logged the following sequence:

1. A verified connection from the AppEngine NetworkService process.
2. Client configuration / association.
3. Successful retrieval of the user game list.
4. A valid user SID.
5. The Star Citizen game entry.
6. A subsequent `Game Started: Star Citizen` event.

### Redacted observed timeline

| Time (UTC, 30 December 2026) | Observation |
|---|---|
| 03:00:41 | GMS3 logged a client disconnect |
| 03:13:24 | GMS3 logged Star Citizen starting |
| Around 03:18 | Earlier proxy log reported the client was not Connected |
| 03:31:02 | GMS3 logged another Star Citizen start |
| 12:35:01 | GMS3 logged a verified connection; the connecting PID was identified as `RazerAppEngine.exe --type=utility --utility-sub-type=network.mojom.NetworkService` |
| 12:35:01–02 | App configuration (`Custom`), game list success and valid SID were logged; Star Citizen was present in the user game list |
| 12:55:51 | GMS3 logged Star Citizen starting; the investigator observed successful automatic profile switching |

The timestamps are log observations, not a controlled test. The earlier send failure does not prove all event notifications were lost. The later game-start log precedes the actual broadcast call in the decompiled handler, and does not identify the receiving client.

### Identify the connected process

Use the PID from the successful connection log promptly, since Windows can reuse PIDs:

```powershell
$ClientPid = 4536 # example from the investigated connection; replace with current PID
Get-CimInstance Win32_Process -Filter "ProcessId = $ClientPid" |
    Select-Object ProcessId, ParentProcessId, Name, ExecutablePath, CommandLine
```

The network utility process may own the TCP connection rather than the main AppEngine process. A successful root HTTP response alone does not prove the SignalR connection is active.

For a controlled game-link test, leave Synapse running, close the game fully, launch it normally and note the profile before/after without selecting a profile manually. Correlate GMS3 and AppEngine log timestamps.

This provides a useful diagnostic sequence. If the first connection/verification stage is absent, investigate the client connection before assuming that process scanning is broken.

Do not publish user-specific connection IDs, SIDs, account identifiers or local machine details from logs.

## 6. Handle-count monitoring

Example sampler:

```powershell
$ServiceName = '<actual service Name returned by Get-Service>'

1..30 | ForEach-Object {
    $svc = Get-CimInstance Win32_Service -Filter "Name='$ServiceName'"

    if ($svc -and $svc.ProcessId -ne 0) {
        $p = Get-Process -Id $svc.ProcessId -ErrorAction SilentlyContinue

        if ($p) {
            [pscustomobject]@{
                Time        = Get-Date
                PID         = $p.Id
                Handles     = $p.Handles
                WorkingSetMB = [math]::Round($p.WorkingSet64 / 1MB, 1)
            }
        }
    }

    Start-Sleep -Seconds 60
}
```

Confirm the actual service `Name` before using the filter; the service display name is not always the service name.

Use the same workload and observation duration when comparing before/after results. Note service restarts, game launches, Synapse restarts and idle periods.

## 7. WPA interpretation

In the investigated trace:

- AIFI: allocated and freed within the trace.
- AIFO: allocated and still outstanding at the end of the trace.

Do not equate AIFO automatically with a leak. Inspect allocation stacks, object type, lifetime and repeated traces. In the corrected analysis, 84,093 Token allocations were AIFI, not AIFO.

## 8. Privacy checklist before sharing logs

Remove or redact:

- Windows user names and profile paths.
- Windows SIDs and account identifiers.
- Device serial numbers and hardware identifiers.
- Private IPs if you do not want to disclose your network layout.
- Connection IDs and session identifiers.
- Authentication tokens, cookies or API keys.
- Game account names or other personal identifiers.

Keep timestamps, process names, error messages, component versions and relevant stack traces where possible; these are often essential to diagnosing the issue.
