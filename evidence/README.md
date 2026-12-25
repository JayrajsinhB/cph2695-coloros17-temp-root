# Evidence files

Captured on 2026-12-23 from the OPPO A5 Pro 5G (`CPH2695`) while temporary root
was active on `CPH2695_17.0.0.100(EX01)`, plus the 2026-12-25 offline OTA check
and the post-OTA temporary-root run on `CPH2695_17.0.0.101(EX01)`. Device serial
numbers, signed download URLs and other account/device identifiers are not
included.

| File | Description |
|---|---|
| `sesame-run-20261223-203415.log` | Full Sesame run log retained on device at `/data/user/0/com.sesame.app/files/runs/20261223-203415/log` (15,713 bytes). Verbatim copy pulled via ADB with root. SHA-256 `cb2282858305de57a8604a6a0c653d34ad17a456870faecc82b433b3cc0cba51`. |
| `sesame-run-20261223-203415.meta` | Sesame run metadata from the same run directory (state=completed, sgpatch result). Verbatim copy. SHA-256 `25f955c906f18d6e341fa58188ce09743cc30300d17f5426cc2e399ada931035`. |
| `current-state-2026-12-23.txt` | Commands and outputs captured at ~20:56 IST on the same boot as the first run (build, kernel, boot ID, root status, packages, helpers, battery, versions). |
| `ota-101-profile-check-2026-12-25.txt` | Sanitized text record of the offline check against the `CPH2695_17.0.0.101(EX01)` full OTA before it was installed: OTA/image metadata, Dec 4 kernel banner, installed-vs-target kernel comparison, rc5 profile regeneration, byte-identical result and validator output. 5,692 bytes. SHA-256 `53a58e43517e74d1762fc043c194f079fd8511fbf6cb98b0a4d93152e648d5fd`. The OTA was installed later that day and the profile then succeeded at runtime (see the `20261225-202246` run below). |
| `sesame-run-20261225-202246.log` | Full Sesame run log after installing `17.0.0.101(EX01)` and rebooting; retained at `/data/user/0/com.sesame.app/files/runs/20261225-202246/log` (16,228 bytes). Verbatim copy pulled via ADB with root. SHA-256 `ee2ab1b2338db4aaaa16621429543546a572e4ba09f280b4e8bff0f02cb4ca2d`. |
| `sesame-run-20261225-202246.meta` | Sesame run metadata from the post-OTA run (state=completed, sgpatch result). Verbatim copy. SHA-256 `7eb67ef5ebd21630cb2eb387e21915647a886b6b8cbc80fe1815f08fd0236e5b`. |
| `current-state-2026-12-25.txt` | Commands and outputs captured at 20:32 IST on the same boot as the post-OTA run: build `17.0.0.101(EX01)`, OTA version, Dec 4 kernel banner, boot ID, root status, packages, profile hash, battery, settings and app versions. SHA-256 `fc247e6b64207f5a6a7adf1b9fe8a64f3433329b597008fd8339c30457a9ce1b`. |

## Run directory contents on device

The retained run directories contained:

```text
20261223-203415 (on 17.0.0.100):
log                 15,713 bytes
meta                   410 bytes
profile.conf         2,274 bytes
profile.meta           193 bytes
timer-profile.json   2,789 bytes

20261225-202246 (on 17.0.0.101):
log                 16,228 bytes
meta                   410 bytes
profile.conf         2,274 bytes
profile.meta           193 bytes
timer-profile.json   2,789 bytes
```

Only `log` and `meta` were copied here; `profile.conf` is a normalized copy of
the imported profile (the original is tracked in `../sesame/`), and
`timer-profile.json` is derived runtime data.

## Verify integrity

Run size and SHA-256 on the logs/meta in this folder can be compared with the
on-device files (via root):

```powershell
adb -s <serial> shell "su -c 'sha256sum /data/user/0/com.sesame.app/files/runs/20261223-203415/log /data/user/0/com.sesame.app/files/runs/20261223-203415/meta'"
adb -s <serial> shell "su -c 'sha256sum /data/user/0/com.sesame.app/files/runs/20261225-202246/log /data/user/0/com.sesame.app/files/runs/20261225-202246/meta'"
Get-FileHash -Algorithm SHA256 .\sesame-run-20261223-203415.log, .\sesame-run-20261223-203415.meta, .\sesame-run-20261225-202246.log, .\sesame-run-20261225-202246.meta
```

## Notes

- The run logs contain no device serial number, account names, Wi-Fi SSIDs, or
  network addresses; they record the boot ID, process IDs, kernel addresses, and
  exploit progress lines only.
- `current-state-2026-12-23.txt` and `current-state-2026-12-25.txt` contain the
  boot ID (a random per-boot UUID), kernel and build strings, profile hash and
  app versions. These are safe to share, though the boot ID is
  device-session-specific.
- `ota-101-profile-check-2026-12-25.txt` is a hand-written summary from tool
  outputs, not a raw device dump. It intentionally omits the device serial and
  the short-lived signed OTA URL.
