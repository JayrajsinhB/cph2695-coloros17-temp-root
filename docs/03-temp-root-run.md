# The successful temporary-root run — step by step

This is the exact procedure that produced temporary root on 2026-12-23, and
was repeated successfully after the 2026-12-25 OTA to
`CPH2695_17.0.0.101(EX01)`. Both runs succeeded on the **first timer attempt**
of their boot, with no reboot and no error. Commands below use `<serial>` for
the device serial (`adb devices` shows it); the device is an OPPO A5 Pro 5G
`CPH2695` / `CPH2695IN`.

> **Repeated on 2026-12-25 (build `17.0.0.101`):** the update rebooted the
> phone; installed apps, the imported profile and "Run via Shizuku" persisted.
> On the fresh boot, Shizuku was started again and **one** Sesame Run was made.
> It succeeded on the first attempt (`timer verdict=0`, `exit code=0`, ~15.6 s)
> with build `CPH2695_17.0.0.101(EX01)`, Dec 4 kernel, security patch
> `2026-12-01`. Details and evidence:
> [`05-verification-evidence.md`](05-verification-evidence.md) section 7 and
> [`evidence/current-state-2026-12-25.txt`](../evidence/current-state-2026-12-25.txt).

> **Safety rule:** the timer route allows **one attempt per boot**. If a run
> fails, reboots the phone, or the phone powers off, stop and reboot before any
> retry. Do not tap Run twice on the same boot.

## 0. Preconditions

- Phone booted into stock ColorOS 17, USB debugging enabled, screen unlocked
  and kept awake.
- **Disable system optimization** already ON (see
  [`02-shizuku-coloros17.md`](02-shizuku-coloros17.md)).
- Shizuku 13.6.0 installed and running as shell UID 2000.
- ReSukiSU manager `v4.2.0-rc3` already installed (`com.resukisu.resukisu`).
- The matching timer profile file and Sesame rc3 APK available locally (or
  from upstream). **The profile must match the running kernel release.**

## 1. Verify the phone state (read-only ADB)

```powershell
adb -s <serial> shell "getprop ro.build.display.id; getprop ro.build.version.release; getprop ro.build.version.sdk; uname -r"
```

Observed before the run:

```text
CPH2695_17.0.0.100(EX01)
17
37
6.18.21-android17-5-o-g4db87b1471c8-4k
```

Other checks:

```powershell
adb -s <serial> shell "dumpsys battery | grep -E 'level|status|powered'; settings get global stay_on_while_plugged_in; dumpsys package com.resukisu.resukisu | grep -m1 versionName="
```

Observed: battery **44%**, USB powered, `stay_on_while_plugged_in=15` (already
set for AC/USB/wireless), ReSukiSU `versionName=v4.2.0-rc3`. Shizuku was
running as `shizuku_server` (shell UID 2000).

## 2. Verify the local artifacts

From the `coloros17-root-prep` folder on the PC:

```powershell
Get-Content .\SHA256SUMS.txt
Get-FileHash -Algorithm SHA256 .\sesame\Sesame-r13-rc3-arm64-debug.apk
Get-FileHash -Algorithm SHA256 .\sesame\cph2695-17.0.0.101-timer-5248-sb16.conf
Get-FileHash -Algorithm SHA256 .\shizuku\shizuku-v13.6.0.r1086.2650830c-release.apk
```

Hashes matched `SHA256SUMS.txt` (full table in [`README.md`](../README.md)).
The profile body declares:

```text
release = "6.18.21-android17-5-o-g4db87b1471c8-4k"
```

which matched `uname -r` exactly.

## 3. Push the profile and install Sesame

```powershell
adb -s <serial> push .\sesame\cph2695-17.0.0.101-timer-5248-sb16.conf /sdcard/Download/
adb -s <serial> shell sha256sum /sdcard/Download/cph2695-17.0.0.101-timer-5248-sb16.conf
adb -s <serial> install .\sesame\Sesame-r13-rc3-arm64-debug.apk
```

Observed on-device SHA-256:

```text
11212a60b1f3b96ea4c93b35ad63970a50570793ec42b70da6382ea90d9e878f
```

Installed package: `com.sesame.app`, versionName `1.2`, versionCode `1158`.

## 4. Import the profile in Sesame

The UI was driven over ADB (screen taps by text, using `uiautomator dump` on the
PC); the same steps apply by hand on the phone.

1. Launch Sesame:
   ```powershell
   adb -s <serial> shell am start -n com.sesame.app/.ui.MainActivity
   ```
2. Home first showed **Profile required**.
3. Tap **Load configuration** → the Android system file picker opens.
4. Navigate to **Downloads**, search for `cph2695`, and select
   `cph2695-17.0.0.101-timer-5248-sb16.conf`.
5. Back in Sesame the home screen now showed:
   - **Supported**
   - **Profile ready**
   - **External · timer (via Shizuku)**
   - The bottom button changed from **Generate** to **Run**.

The imported copy on device was later verified at
`/data/user/0/com.sesame.app/files/profiles/imported_profile.conf` with the same
SHA-256 `11212a60…d9e878f`.

## 5. Enable Sesame → Shizuku

1. Open **Advanced options → Run settings**.
2. Turn **Run via Shizuku** ON (it was OFF initially).
3. Shizuku prompt: **"Allow Sesame to access Shizuku?"** → tap **Allow all the
   time**.
4. Confirm the setting shows **Run via Shizuku — Shizuku ready**, then go back
   to the home screen.

## 6. Run the exploit

1. Confirm the screen is awake and unlocked and the phone is on USB power.
2. On the Sesame home screen (showing **Supported / Profile ready / External ·
   timer (via Shizuku)**), tap **Run**.
3. Keep Sesame in the foreground and do **not** touch the phone while the run
   log fills in. The successful run took about **12.5 seconds** on `17.0.0.100`
   (and about **15.6 seconds** on `17.0.0.101`).
4. Wait for the bottom bar **Root active** and the final log lines
   `timer verdict=0` / `result: timer route completed` / `exit code=0`.

What happened on device during those ~12.5 s (from the retained log):

- Sesame checked Shizuku: `status=READY`, `uid=2000`, `selinux=u:r:shell:s0`,
  `pkg=13.6.0.r1086.2650830c`; `Shizuku UserService connected`.
- It selected the ReSukiSU handoff target
  (`com.resukisu.resukisu`, `libksud.so`, `kmi=android17-6.18`) and started:
  ```text
  /data/local/tmp/ghostlock-app/timer --profile /data/local/tmp/ghostlock-app/timer-profile.json --handoff-targets /data/local/tmp/ghostlock-app/timer-targets.txt --vr-tag-clear auto fake
  ```
- Timer planting rounds hit freed slab objects (`[tax] HIT frag ...`), wrote the
  fake cred and SELinux pointer, verified `uid=0 euid=0` in the child, and ran
  the worker in `u:r:kernel:s0`.
- `sgpatch` loaded `sgpatch-android17-6.18.ko` and patched 5 OPPO secure-guard
  handlers (`rc=0`).
- `[+] KernelSU module loaded`; ReSukiSU handoff succeeded:
  ```text
  handoff-attempt idx=1 kind=ksu package=com.resukisu.resukisu rc=0 ready=1
  handoff-target=ksu idx=1 package=com.resukisu.resukisu
  HANDOFF-SUMMARY handoff=ok target=ksu idx=1
  ```
- SELinux was restored: `[+] stage tail: enforce=1`.
- The helper parked intentionally: `done; fake cred page held by this process
  until reboot (expected)`; final `timer verdict=0 (success)`.

## 7. Verify root

From the PC (same boot; compare boot ID before/after if desired):

```powershell
adb -s <serial> shell "cat /proc/sys/kernel/random/boot_id"
adb -s <serial> shell "su -c 'id; getenforce; cat /proc/self/attr/current'"
adb -s <serial> shell su -v
adb -s <serial> shell "getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate"
```

Observed:

```text
boot_id: 754ede6e-8229-485a-8046-a42f19f6acd4   (unchanged — no reboot)
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
Enforcing
u:r:ksu:s0
4.2.0-rc3:KernelSU
ro.boot.flash.locked=1
ro.boot.verifiedbootstate=green
```

Also opened ReSukiSU (`com.resukisu.resukisu/.ui.MainActivity`):

- **Working · LKM · Jailbreak mode**
- Driver: `v4.2.0-rc3-239e1e88@ReSukiSU (35171/4)`
- SuperUser 10, Modules 7
- SELinux Enforcing

## 8. After the run

- **Do not tap Run again on this boot.** Sesame records
  `timer_attempt_boot_id=754ede6e-8229-485a-8046-a42f19f6acd4`; one attempt is
  consumed. (The 2026-12-25 `17.0.0.101` run consumed the single attempt for
  boot ID `058a428f-3eb3-48da-8e5c-973b37b51637`.)
- Leave the parked `timer` helper (PID 8912 during this run) alone until reboot.
- Use root normally (for example, grant apps in ReSukiSU, use `su` in a shell,
  or temporarily mount/install modules if you choose). Root and the late-loaded
  module disappear on reboot.
- For the next boot, follow [`04-re-rooting.md`](04-re-rooting.md).

## Evidence

- Full run log and metadata:
  [`evidence/sesame-run-20261223-203415.log`](../evidence/sesame-run-20261223-203415.log),
  [`evidence/sesame-run-20261223-203415.meta`](../evidence/sesame-run-20261223-203415.meta)
- Captured post-run state:
  [`evidence/current-state-2026-12-23.txt`](../evidence/current-state-2026-12-23.txt)
  and, for the post-OTA `17.0.0.101` run,
  [`evidence/sesame-run-20261225-202246.log`](../evidence/sesame-run-20261225-202246.log)
  with
  [`evidence/current-state-2026-12-25.txt`](../evidence/current-state-2026-12-25.txt)
- Curated excerpts: [`05-verification-evidence.md`](05-verification-evidence.md)
  (sections 1–6 for `17.0.0.100`; section 7 for `17.0.0.101`)
