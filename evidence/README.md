# Evidence files

Captured on 2026-12-23 from the OPPO A5 Pro 5G (`CPH2695`) while temporary root
was active. Device serial numbers and other account/device identifiers are not
included.

| File | Description |
|---|---|
| `sesame-run-20261223-203415.log` | Full Sesame run log retained on device at `/data/user/0/com.sesame.app/files/runs/20261223-203415/log` (15,713 bytes). Verbatim copy pulled via ADB with root. SHA-256 `cb2282858305de57a8604a6a0c653d34ad17a456870faecc82b433b3cc0cba51`. |
| `sesame-run-20261223-203415.meta` | Sesame run metadata from the same run directory (state=completed, sgpatch result). Verbatim copy. SHA-256 `25f955c906f18d6e341fa58188ce09743cc30300d17f5426cc2e399ada931035`. |
| `current-state-2026-12-23.txt` | Commands and outputs captured at ~20:56 IST on the same boot (build, kernel, boot ID, root status, packages, helpers, battery, versions). |

## Run directory contents on device

The full run directory `20261223-203415` contained:

```text
log                 15,713 bytes
meta                   410 bytes
profile.conf         2,274 bytes
profile.meta           193 bytes
timer-profile.json   2,789 bytes
```

Only `log` and `meta` were copied here; `profile.conf` is a normalized copy of
the imported profile (the original is tracked in `../sesame/`), and
`timer-profile.json` is derived runtime data.

## Verify integrity

Run size and SHA-256 on the log/meta in this folder can be compared with the
on-device file (via root):

```powershell
adb -s <serial> shell "su -c 'sha256sum /data/user/0/com.sesame.app/files/runs/20261223-203415/log /data/user/0/com.sesame.app/files/runs/20261223-203415/meta'"
Get-FileHash -Algorithm SHA256 .\sesame-run-20261223-203415.log, .\sesame-run-20261223-203415.meta
```

## Notes

- The log contains no device serial number, account names, Wi-Fi SSIDs, or
  network addresses; it records the boot ID, process IDs, kernel addresses, and
  exploit progress lines only.
- `current-state-2026-12-23.txt` contains the boot ID (a random per-boot UUID),
  kernel and build strings, and app versions. These are safe to share, though
  the boot ID is device-session-specific.
