# ColorOS 17 (Android 17) temporary root — APPLIED, ROOT ACTIVE

Updated: 2026-12-23 20:35 IST. Update installed and temporary root obtained on the first Sesame timer attempt.
Keep this file as the record + the re-root procedure for after the next reboot.
Full documentation, raw run evidence and checksums: [`README.md`](README.md) and [`docs/`](docs/).
One-page quick card for after a restart: [`RE-ROOT-AFTER-RESTART.md`](RE-ROOT-AFTER-RESTART.md).

## Current status (verified 2026-12-23)

- Device: OPPO A5 Pro 5G `CPH2695IN` / `OP5EBBL1`, serial `<serial>` (see `adb devices`)
- OS: `CPH2695_17.0.0.100(EX01)` (ColorOS 17 / Android 17)
- Kernel: `6.18.21-android17-5-o-g4db87b1471c8-4k`
- Fingerprint: `OPPO/CPH2695IN/OP5EBBL1:17/CP2A.260605.016/V.R4T2.16b1425_1004428_ffefaa:user/release-keys`
- Boot ID: `754ede6e-8229-485a-8046-a42f19f6acd4` (did not change during the run)
- **Temporary root: ACTIVE** (`su` → `uid=0(root)`, context `u:r:ksu:s0`, `su -v` → `4.2.0-rc3:KernelSU`, SELinux **Enforcing**)
- ReSukiSU manager: `com.resukisu.resukisu` v4.2.0-rc3 — shows **Working · LKM · Jailbreak mode**, driver `v4.2.0-rc3-239e1e88@ReSukiSU (35171/4)`, SuperUser 10, Modules 7
- Bootloader: still locked (`ro.boot.flash.locked=1`, verified boot `green`); no wipe/reset
- Battery: 44%, charging over USB
- One timer attempt is used on this boot; a `timer ... fake` helper (PID ~8912) stays parked until reboot (expected). **Do not run the exploit again on this boot.**
- Timer run record: first attempt, `timer verdict=0`, `result: timer route completed`, `exit code=0`; log shows `sgpatch ... rc=0` (OPPO secure guard patched), `[+] KernelSU module loaded`, `handoff-attempt idx=1 kind=ksu package=com.resukisu.resukisu rc=0 ready=1`, `handoff=ok`, `[+] stage tail: enforce=1`

### Shizuku / Sesame state

- Shizuku `13.6.0.r1086.2650830c` installed and running (`shizuku_server` as shell UID 2000)
- ColorOS 17: **Developer options → Disable system optimization** is **ON**. This is the ColorOS 17 rename of "Disable permission monitoring"; without it Shizuku reports "the permission of adb is limited".
- Shizuku start command for v13.6.0 uses `libshizuku.so` — **do NOT use the old `start.sh`** path from earlier notes:
  ```powershell
  adb -s <serial> shell /data/app/~~3LdSONQqgXv7CcARFHzWvA==/moe.shizuku.privileged.api-1Hwf3jX-aowV0HukiUZ3tg==/lib/arm64/libshizuku.so
  ```
  The exact path can change after reinstall; Shizuku → "Start by connecting to a computer" → "View command" shows the current one.
- Sesame `Sesame-r13-rc3-arm64-debug.apk` (`com.sesame.app`, v1.2 / 1158) installed.
- Profile pushed and verified: `/sdcard/Download/cph2695-17.0.0.101-timer-5248-sb16.conf` (SHA-256 `11212a60…d9e878f`), imported in Sesame.
- Sesame shows **Supported / Profile ready / External · timer (via Shizuku)**; "Run via Shizuku" enabled; Shizuku permission granted ("Allow all the time"); Last run: **Completed**.
- Shizuku 13.6.0's UserService worked here. Fallback only if a future run logs "Shizuku UserService did not connect": downgrade to Shizuku 13.5.4 (`https://github.com/RikkaApps/Shizuku/releases/download/v13.5.4/shizuku-v13.5.4.r1049.0e53409-release.apk`), restart Shizuku, re-allow it in Sesame.

## Re-root after the next reboot (temporary root is lost on every reboot)

1. Phone boots stock; USB debugging stays enabled. Keep the screen awake and unlocked (staying awake while charging is already set to AC/USB/wireless).
2. Start Shizuku again — from Shizuku's "Start by connecting to a computer" command (see `libshizuku.so` command above) or "Start via Wireless debugging". Confirm Shizuku shows **Running** with no limited-ADB warning.
3. Open Sesame. The imported profile and "Run via Shizuku" setting persist; confirm **Supported / Profile ready / External · timer (via Shizuku)**.
   - If Sesame says **Grant Shizuku access** / Shizuku not ready: open Sesame → Advanced options → Run settings → toggle **Run via Shizuku**, approve Shizuku's prompt.
4. Fresh boot → **one run only**. Keep Sesame in the foreground while the run log is open; do not touch the phone until it finishes.
5. Wait for the log to show `result: timer route completed` / `timer verdict=0` and the bottom bar "Root active".
6. Verify from the PC:
   ```powershell
   adb shell "su -c 'id; getenforce'"
   adb shell su -v
   ```
   Expected: `uid=0(root) ... context=u:r:ksu:s0`, `Enforcing`, `4.2.0-rc3:KernelSU`; ReSukiSU manager shows **Working · LKM · Jailbreak mode**.
7. If the run fails, says **Reboot first**, or the phone powers off: reboot first before any retry, export the report from Sesame, and stop — one timer attempt per boot.

## Why this route

- Old DirtyFrag/BuildBytes route and GhostLock (CVE-2026-43499): patched on Android 17 / 6.18.21 — NO-GO.
- Sesame + InfinityCore Timer (CVE-2026-98260) with the CPH2695 profile: worked on the first attempt on 2026-12-23 (issue #21, `https://github.com/Haoyu-UT/sesame-root/issues/21`).

## Residual risks / caveats

1. **Temporary root only** — lost on every reboot; bootloader stays locked; no permanent root. Re-run the procedure above after each reboot.
2. The run parks a helper holding the fake cred page until reboot (expected). Do not try to kill/unload it or start a second timer attempt on this boot.
3. Keep the profile matched to the running kernel release `6.18.21-android17-5-o-g4db87b1471c8-4k`; do not use profiles/APKs from other sources.
4. Android 17 build `CPH2695_17.0.0.100(EX01)` differs from the earlier `C30P01`/`H.69` plan, but the kernel release and profile matched and the run succeeded.

## Files in this folder (verify with `SHA256SUMS.txt`)

| File | Purpose |
|---|---|
| `sesame/Sesame-r13-rc3-arm64-debug.apk` | **Used build.** rc3 asset last updated 2026-12-19 13:27 UTC; worked on CPH2695. SHA-256 matches GitHub release digest. |
| `sesame/Sesame-r13-rc4-arm64-debug.apk` | Newer release (2026-12-20); kept as fallback only. |
| `sesame/cph2695-17.0.0.101-timer-5248-sb16.conf` | CPH2695 Timer profile (CVE-2026-98260) from issue #21; body matches `6.18.21-android17-5-o-g4db87b1471c8-4k`. |
| `sesame/cph2695-17.0.0.101-timer-5248-sb16.conf.zip` | Original attachment ZIP from issue #21. |
| `shizuku/shizuku-v13.6.0.r1086.2650830c-release.apk` | Official RikkaApps Shizuku v13.6.0 (installed). |
| `resukisu/ReSukiSU_v4.2.0-rc3_35171-arm64-v8a-release.apk` | Exact installed ReSukiSU manager APK (offline backup; last copy of v4.2.0-rc3 no longer on upstream releases page). |

## What was changed on the phone (2026-12-23)

- OTA update to ColorOS 17 (done by the user).
- Developer options → **Disable system optimization** turned ON (done by the user; needed for unrestricted Shizuku ADB).
- Shizuku 13.6.0 installed and started over USB ADB.
- Sesame rc3 installed; profile pushed to `/sdcard/Download/` and imported; "Run via Shizuku" enabled; Shizuku access allowed for Sesame.
- One timer run executed → temporary root active via ReSukiSU LKM.
- Alternative apps Temporary Root (`build.bytes.temproot`) and Chillet's Laboratory (`com.kpgc.timerroot`) were later uninstalled; only ReSukiSU, Sesame and Shizuku remain.
- Nothing else altered; no bootloader change, no factory reset, no data wiped.

## Evidence and deeper docs

- Raw Sesame run log: `evidence/sesame-run-20261223-203415.log` (run `20261223-203415`, `timer verdict=0`)
- Captured state: `evidence/current-state-2026-12-23.txt`
- Step-by-step run: `docs/03-temp-root-run.md`
- Re-root runbook: `docs/04-re-rooting.md`
- Profile notes: `docs/06-profile-generation.md`
- App / manager comparison: `docs/07-apps-and-root-managers.md`
- Troubleshooting: `docs/08-troubleshooting.md`
