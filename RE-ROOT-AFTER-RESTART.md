# After a restart — how to get root again (quick card)

Temporary root is **lost every time the phone restarts**. Getting it back means
starting Shizuku again and doing **one** fresh Sesame timer run on the new boot.
This worked on `17.0.0.100` (2026-12-23) and again on `17.0.0.101` after the
2026-12-25 OTA, both on the first attempt.

Detailed runbook: [`docs/04-re-rooting.md`](docs/04-re-rooting.md)  
Troubleshooting: [`docs/08-troubleshooting.md`](docs/08-troubleshooting.md)

## What comes back by itself, and what doesn't

| After restart | State |
|---|---|
| Root / KernelSU module / ReSukiSU active state | **Gone** until you re-root |
| Parked `timer` helper | Gone with the reboot (expected) |
| Shizuku server | **Stopped** — must be started again |
| Sesame app, imported profile, "Run via Shizuku" setting | Usually persists (check it) |
| Shizuku, Sesame, ReSukiSU apps | Still installed |
| USB debugging, "Disable system optimization", stay-awake setting | Persist |
| Boot ID | Changes on every reboot |

> **One attempt per boot.** Never tap Run a second time on the same boot after a
> failure. If it fails or says **Reboot first**, reboot and retry on the new boot.

## 0. Before you start

- [ ] Phone booted normally, USB cable connected, screen **unlocked and awake**.
- [ ] USB debugging still enabled; PC has `adb`.
- [ ] Do a quick kernel check. **If an OTA changed the kernel release, stop** —
      the current profile is only valid for
      `6.18.21-android17-5-o-g4db87b1471c8-4k`. That release covers both tested
      builds, `17.0.0.100` and `17.0.0.101`; after the 2026-12-25 OTA to
      `CPH2695_17.0.0.101(EX01)`, the profile regenerated from the Dec 4 kernel
      was byte-identical and succeeded on the first timer attempt (see
      [`docs/06-profile-generation.md`](docs/06-profile-generation.md),
      [`docs/05-verification-evidence.md`](docs/05-verification-evidence.md)).
      If a future OTA changes `uname -r`, stop; even if it stays the same,
      re-check the profile against the new build before running.

```powershell
adb devices
adb -s <serial> shell "cat /proc/sys/kernel/random/boot_id; uname -r; getprop ro.build.display.id"
```

Replace `<serial>` with the serial shown by `adb devices`. Expected kernel:
`6.18.21-android17-5-o-g4db87b1471c8-4k`; the current tested build is
`CPH2695_17.0.0.101(EX01)` (the earlier `17.0.0.100(EX01)` also worked with the
same profile before the 2026-12-25 OTA). On this fresh boot `su` will fail / be
missing and ReSukiSU will not be active yet — that is normal.

## 1. Start Shizuku again

Shizuku v13.6.0 is started with **`libshizuku.so`**, not the old `start.sh`.

**Easiest:** open the **Shizuku** app → **"Start by connecting to a computer"**
→ **"View command"** → run exactly the command shown on the PC.

Or derive it automatically from the installed app path:

```powershell
adb -s <serial> shell pm path moe.shizuku.privileged.api
# Example output:
# package:/data/app/~~3LdSONQqgXv7CcARFHzWvA==/moe.shizuku.privileged.api-1Hwf3jX-aowV0HukiUZ3tg==/base.apk
# Replace leading "package:" and trailing "/base.apk" with "/lib/arm64/libshizuku.so"
```

For the 2026-12-23 install (path may change if Shizuku is reinstalled/updated):

```powershell
adb -s <serial> shell /data/app/~~3LdSONQqgXv7CcARFHzWvA==/moe.shizuku.privileged.api-1Hwf3jX-aowV0HukiUZ3tg==/lib/arm64/libshizuku.so
```

Verify:

```powershell
adb -s <serial> shell "ps -A | grep shizuku_server"
```

- `shizuku_server` should be running as `shell`.
- Open Shizuku → should show **Running** with **no limited-ADB warning**.
- If it says ADB is limited: turn ON **Developer options → Disable system
  optimization**, then restart Shizuku.

## 2. Open Sesame and check readiness

```powershell
adb -s <serial> shell am start -n com.sesame.app/.ui.MainActivity
```

On the phone:

1. Home should show **Supported / Profile ready / External · timer (via
   Shizuku)**.
2. Open **Advanced options → Run settings** — confirm **Run via Shizuku —
   Shizuku ready**.
3. If it says **Grant Shizuku access** / not ready: toggle **Run via Shizuku**
   off/on and answer the prompt **"Allow Sesame to access Shizuku?"** with
   **Allow all the time**. Return home.
4. If it says **Profile required** (unlikely — only after clearing app data or
   reinstall): tap **Load configuration** and select
   `/sdcard/Download/cph2695-17.0.0.101-timer-5248-sb16.conf`. If missing, push
   it from the PC:
   ```powershell
   adb -s <serial> push .\sesame\cph2695-17.0.0.101-timer-5248-sb16.conf /sdcard/Download/
   ```

## 3. Run once on the fresh boot

1. Screen awake and unlocked, phone on USB power.
2. Tap **Run** **once**.
3. Keep Sesame in the foreground and don't touch the phone until it finishes
   (~12.5 s on `17.0.0.100`; ~15.6 s on `17.0.0.101`).
4. Wait for:
   - bottom bar **Root active**;
   - log lines `timer verdict=0`, `result: timer route completed`,
     `exit code=0`.

**Do not tap Run again after success.**

## 4. Verify root from the PC

```powershell
adb -s <serial> shell "cat /proc/sys/kernel/random/boot_id"
adb -s <serial> shell "su -c 'id; getenforce; cat /proc/self/attr/current'"
adb -s <serial> shell su -v
```

Expected:

```text
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
Enforcing
u:r:ksu:s0
4.2.0-rc3:KernelSU
```

Also:

- Boot ID should be the **same** as step 0 (no reboot happened during the run).
- ReSukiSU manager (`com.resukisu.resukisu/.ui.MainActivity`) should show
  **Working · LKM · Jailbreak mode** with SELinux Enforcing.
- Bootloader stays locked (`ro.boot.flash.locked=1`, verified boot `green`).

## 5. After success

- Leave the parked `timer` helper alone until the next reboot.
- Do not start another timer attempt or unload the module manually.
- Root and modules disappear at the next restart — come back to this page then.

## If it does not work

| What happened | What to do |
|---|---|
| Sesame says **Reboot first** / attempt already used | Reboot; try again on the new boot. |
| Run fails, hangs, phone powers off, or reboots during the run | **Reboot before any retry.** On the new boot, check the Sesame log first (`/data/user/0/com.sesame.app/files/runs/<timestamp>/log` or log screen). |
| **Shizuku not ready** / **Grant Shizuku access** | Start Shizuku first and confirm `shizuku_server` is running; then toggle Run via Shizuku and allow "all the time". |
| Shizuku says ADB limited | Enable **Disable system optimization**, restart Shizuku. |
| **Profile required** / **Unsupported** | Re-import the `.conf`; confirm `uname -r` exactly matches its `release` line. |
| `su` missing even though Sesame says **Root active** | Check the log for `[+] KernelSU module loaded` and `handoff=ok`; open ReSukiSU and check status; capture the log. |

More help: [`docs/08-troubleshooting.md`](docs/08-troubleshooting.md).
