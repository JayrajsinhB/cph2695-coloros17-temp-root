# Timeline — from ColorOS 17 update to verified temporary root

All times are local (IST, UTC+05:30) on **2026-12-23** unless noted. Only events
that were actually observed or recorded are listed; approximate times are marked
"around".

## Before the rooting session

- Earlier prep was written around an Android 16 / ColorOS 16 plan and the old
  DirtyFrag / GhostLock route. That route is patched on the Android 17 / 6.18.21
  kernel and was not attempted as the final route.
- The phone received the ColorOS 17 update, build **`CPH2695_17.0.0.100(EX01)`**
  (Android 17, SDK 37, kernel `6.18.21-android17-5-o-g4db87b1471c8-4k`). The
  previous temporary root was lost on the update reboot, as expected.
- Shizuku 13.6.0 was installed/started over USB ADB. ColorOS 17 initially made
  Shizuku report that ADB permission was limited. Enabling **Developer options →
  Disable system optimization** (ColorOS 17's rename of "Disable permission
  monitoring") and restarting Shizuku fixed the warning. Details:
  [`02-shizuku-coloros17.md`](02-shizuku-coloros17.md).
- The matching CPH2695 timer profile
  (`cph2695-17.0.0.101-timer-5248-sb16.conf`) was obtained from Sesame issue #21
  and verified against the running kernel release.

## Rooting session

| Time | Event |
|---|---|
| earlier evening | Device checks: ColorOS 17 build, kernel release, battery/USB charging, ReSukiSU v4.2.0-rc3 already installed, `stay_on_while_plugged_in=15`. Local artifact hashes verified against `SHA256SUMS.txt`. Sesame flow checked in its source/docs before touching the phone. |
| earlier evening | `cph2695-17.0.0.101-timer-5248-sb16.conf` pushed to `/sdcard/Download/`; on-device SHA-256 matched `11212a60…d9e878f`. |
| **20:28:38** | Sesame r13-rc3 (`com.sesame.app`, versionName 1.2, versionCode 1158) installed. |
| **~20:29** | Sesame launched for the first time; profile imported through the system file picker (Downloads → search `cph2695` → select the `.conf`). |
| **~20:31–20:34** | Sesame showed **Supported / Profile ready / External · timer (via Shizuku)**. In Advanced options → Run settings, **Run via Shizuku** was enabled; the Shizuku prompt **"Allow Sesame to access Shizuku?"** was answered **Allow all the time**; the setting then showed **Shizuku ready**. |
| **20:34:15** | Tapped **Run** from the Sesame home screen. Screenshot unlocked, screen kept on, Sesame left in the foreground. Run directory on device: `20261223-203415`. |
| **~20:34:28** | Run finished after ~12.5 s. Log: `timer verdict=0`, `result: timer route completed`, `exit code=0`. Sesame showed **Root active**. |
| **~20:35** | Verification from PC (same boot ID, no reboot): `su` returned `uid=0(root) … context=u:r:ksu:s0`, SELinux `Enforcing`, `su -v` → `4.2.0-rc3:KernelSU`. ReSukiSU manager showed **Working · LKM · Jailbreak mode**. Bootloader still locked. `READY-CHECKLIST.md` updated with results and re-root steps. |

### What the run log showed (short version)

From the retained run log (`evidence/sesame-run-20261223-203415.log`):

- Shizuku was `READY` as shell UID `2000` (`selinux=u:r:shell:s0`), package
  `13.6.0.r1086.2650830c`; the UserService connected.
- The timer helper started in `fake` mode and targeted `com.resukisu.resukisu`
  (`libksud.so`, `kmi=android17-6.18`).
- Three timer planting rounds hit the intended freed slab objects and wrote the
  fake cred / SELinux pointer.
- `[child] verify round=0 uid=0 euid=0`; the worker ran as
  `u:r:kernel:s0`; SELinux enforcement was temporarily `0` for loading and then
  repaired (`enforce=0`, then stage tail `enforce=1`).
- `sgpatch` patched **5 OPPO secure-guard handlers** and returned `rc=0`.
- `[+] KernelSU module loaded`; handoff:
  `handoff-attempt idx=1 kind=ksu package=com.resukisu.resukisu rc=0 ready=1`
  and `HANDOFF-SUMMARY handoff=ok target=ksu idx=1`.
- Helper parked deliberately: "fake cred page held by this process until reboot
  (expected)"; `timer verdict=0 (success)`.

Full log: [`evidence/sesame-run-20261223-203415.log`](../evidence/sesame-run-20261223-203415.log).

## Follow-up and cleanup

- **After the run (~20:38–20:54):** compared the other temporary-root apps that
  were on the phone:
  - **Temporary Root** (`build.bytes.temproot` v2.6 / 15, "Enhanced build ·
    @BuildBytes", based on `ShivamXD6/Temporary-Root`) — GhostLock-only; no
    timer route and no profile for this kernel. Its "Ready · ReSukiSU" reflected
    the already-active root, not a capability it provided.
  - **Chillet's Laboratory** (`com.kpgc.timerroot` v0.60 / 60) — another timer
    app with 178 bundled profiles; none matched this phone's kernel release, and
    it adds `AutoRootService` / boot receivers that are unnecessary risk here.
- Both alternative apps were **uninstalled**. A later package check confirmed
  only `com.resukisu.resukisu`, `com.sesame.app`, and
  `moe.shizuku.privileged.api` remain of the root stack.
- **~20:54–20:56:** final state check on the same boot: root still active, boot ID
  unchanged, `timer` helper PID 8912 still parked, battery 45% and USB-powered.
  Output in [`evidence/current-state-2026-12-23.txt`](../evidence/current-state-2026-12-23.txt).
- **Documentation (2026-12-23, published 2026-12-24):** the installed ReSukiSU
  APK was pulled from the phone and archived at
  `resukisu/ReSukiSU_v4.2.0-rc3_35171-arm64-v8a-release.apk` (SHA-256 verified
  against the installed `base.apk`); the run log was copied to `evidence/`; this
  documentation set was written, committed to a local git repository, and
  pushed to a public GitHub repository
  (`JayrajsinhB/cph2695-coloros17-temp-root`).

No reboot, factory reset, data wipe, bootloader change, or other system
modification was performed during the rooting session.
