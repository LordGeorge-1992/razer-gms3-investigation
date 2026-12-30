# Razer Synapse 4 / Game Manager Service 3 (GMS3) investigation

This repository documents a reverse-engineering investigation into two related but not proven-to-be-causally-related issues:

1. Synapse 4 automatic game-profile switching failed during a period when its local GMS3 client reported disconnected-state errors.
2. The tested GMS3 build contained a token-handle cleanup defect in the `Impersonator` implementation in `GameManagerServiceLib.dll`.

The investigation identified a concrete resource-management defect and produced an experimental local binary modification. It did **not** establish that this defect was the cause of the profile-switching failure, nor that the modification is a universal fix.

## Start here

- [Patch investigation and findings](PATCH-INVESTIGATION.md)
- [Reviewing the experimental patch and hash verification](PATCH-APPLICATION.md)
- [Diagnostics and reproduction guide](DIAGNOSTICS.md)
- [Safety, rollback and limitations](SAFETY-AND-ROLLBACK.md)

## Tested components

| Component | Tested version |
|---|---|
| Razer Synapse 4 AppEngine | 4.0.896 |
| Razer Game Manager Service 3 | 3.14.0.1109 |
| `GameManagerServiceLib.dll` assembly | 3.14.0.0 |
| Windows | Windows 11 (AtlasOS-modified installation) |

These are the versions used during this investigation, not a compatibility statement for other releases.

## Important warning

**This is an independent, experimental investigation. It is not an official Razer fix, is unsupported by Razer, and is not guaranteed to resolve handle growth, profile switching or any other Synapse problem.**

The experimental modification is version-specific. Verify the original DLL's SHA-256 before making any change. If it does not match the hash documented here, stop. A matching product or assembly version is not enough.

The repository documents the findings and supplies both decompiled class listings. It does not distribute a modified Razer binary.

### Verified binary fingerprints

Both SHA-256 values were recomputed directly from the investigator's supplied original and experimental DLL files on 30 December 2026. The patched file's hash also matches the investigator's PowerShell output for the installed DLL.

| File | SHA-256 |
|---|---|
| Original (supplied backup) | `955D4BBD372FAB1E582DA5CE955A3A94BAEB0B6D1C17BE976FE391CFC19513CC` |
| Experimental patched DLL | `11870D7A81E03E27CAADA3EB6C16FF022D05353191AB658D908AB1351706908E` |

Earlier draft hashes included transcription errors; use these corrected values only. Hash verification establishes file identity, not authenticity, compatibility, safety, or successful reproduction. Review the implementation and all [precautions](SAFETY-AND-ROLLBACK.md) before considering any local modification. No general deployment recommendation is made.

## Findings at a glance

- In the observed installation, GMS3 exposed a local Kestrel endpoint at `127.0.0.1:58834`.
- The Synapse AppEngine NetworkService process connected to GMS3 using SignalR.
- GMS3 validated the connecting process and associated the client.
- GMS3 broadcasts game start/stop events to connected SignalR clients.
- A Synapse proxy log recorded attempts to send data while its connection was not in the `Connected` state.
- A later successful connection was followed by successful game-list retrieval and a Star Citizen game-start event; automatic profile switching then worked.
- Decompilation of `Impersonator` showed token handles obtained through `WTSQueryUserToken` and `DuplicateToken` without corresponding `CloseHandle` cleanup in the original implementation.
- WPA results were corrected: AIFI allocations had been freed within the trace; AIFO allocations remained outstanding at trace end. AIFO alone does not prove a leak.

## Event path and evidence

```text
Windows game process
  -> GameProcessManager
  -> GameManagerServiceBroadcaster
  -> SignalR Clients.All (game-start/stop callbacks)
  -> AppEngine NetworkService / Synapse client
  -> linked profile activation (observed end result)
```

The broadcaster subscribes to game start/stop events and calls `OnGameStartedEvent`, `OnGameStartedWithPidEvent`, `OnGameStoppedEvent` and `OnGameStoppedWithPidEvent` on all connected clients. The PID-aware game-start log is emitted before the awaited broadcast; its appearance is not a delivery acknowledgement.

The successful profile switch after reconnection is an observed end-to-end outcome. The particular client callback and the internal profile-selection logic were not directly traced in this investigation. See [DIAGNOSTICS.md](DIAGNOSTICS.md) for the timeline and diagnostic steps.

## Contributions

Corrections, additional version reports and independently reproduced results are welcome. Please avoid posting personal identifiers, device serial numbers, Windows SIDs, private paths, access tokens or unredacted logs. See [DIAGNOSTICS.md](DIAGNOSTICS.md) for a redaction checklist.
