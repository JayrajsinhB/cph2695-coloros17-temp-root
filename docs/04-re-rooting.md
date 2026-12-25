# Re-rooting after a reboot

Temporary root is **memory-only**: the late-loaded KernelSU module, the root
manager's active state, and the parked `timer` helper all disappear on reboot.
The boot image and bootloader are untouched. To get root again, repeat the same
on-device timer run on the fresh boot.

> **One timer attempt per boot.** Running on a fresh boot worked on the first
> attempt on 2026-12-23 (`17.0.0.100`) and again on 2026-12-25 after the
> `17.0.0.101` OTA. Never run the timer a second time on the same boot.

## Checklist before starting

- [ ] Phone booted normally into ColorOS 17; USB debugging still enabled.
- [ ] USB cable connected, battery comfortably charged (the successful run was at
      44% on USB power).
- [ ] Screen unlocked and kept awake; **stay_on_while_plugged_in=15** is still
      set (`adb shell settings get global stay_on_while_plugged_in`).
- [ ] Developer options → **Disable system optimization** is still **ON**
      (needed for Shizuku's ADB permissions on ColorOS 17).
- [ ] `moe.shizuku.privileged.api` (Shizuku 13.6.0), `com.sesame.app` (Sesame
      r13-rc3), and `com.resukisu.resukisu` (ReSukiSU v4.2.0-rc3) are still
      installed. Do not switch root managers or update these apps unless you
      intend to re-validate the setup.
- [ ] Sesame still has the imported profile
      (`cph2695-17.0.0.101-timer-5248-sb16.conf`). Its settings persist across
      reboots.
- [ ] The running kernel release is still
      `6.18.21-android17-5-o-g4db87b1471c8-4k`. If an OTA changed the kernel
      release, stop — the old profile is no longer valid and a new one is needed
      (see [`06-profile-generation.md`](06-profile-generation.md)).

## 1. Confirm the fresh boot (root should be gone)

```powershell
adb devices
adb -s <serial> shell "cat /proc/sys/kernel/random/boot_id; uname -r; getprop ro.build.display.id"
adb -s <serial> shell "su -c id"
```

Expected on a fresh boot:

- A **different** boot ID from the captured runs on 2026-12-23
  (`754ede6e-8229-485a-8046-a42f19f6acd4`) and 2026-12-25
  (`058a428f-3eb3-48da-8e5c-973b37b51637`).
- `uname -r` still returns
  `6.18.21-android17-5-o-g4db87b1471c8-4k`.
- `su` fails / is not found — expected; root is gone until the timer runs.
- ReSukiSU may show "not working" or "not installed" until the re-root; that is
  normal after a reboot.

## 2. Start Shizuku over USB

Shizuku does not survive a reboot. Start v13.6.0 again using its
`libshizuku.so` launcher — **not** the old `start.sh`:

```powershell
adb -s <serial> shell pm path moe.shizuku.privileged.api
```

Take the printed path (for example
`package:/data/app/~~.../moe.shizuku.privileged.api-.../base.apk`), replace the
leading `package:` and trailing `/base.apk` with `/lib/arm64/libshizuku.so`, and
run it. Or simply read the exact current command from **Shizuku app → "Start by
connecting to a computer" → "View command"**.

For the 2026-12-23 install (still the same path on 2026-12-25) the command was:

```powershell
adb -s <serial> shell /data/app/~~3LdSONQqgXv7CcARFHzWvA==/moe.shizuku.privileged.api-1Hwf3jX-aowV0HukiUZ3tg==/lib/arm64/libshizuku.so
```

The path can change if Shizuku is reinstalled/updated; always prefer the
"View command" output.

Verify Shizuku:

```powershell
adb -s <serial> shell "ps -A | grep shizuku_server"
```

- `shizuku_server` should be running as `shell` (UID 2000).
- Open Shizuku → should show **Running** with **no limited-ADB warning**.
- If it says ADB is limited, re-check **Disable system optimization** is ON,
  then restart Shizuku.

## 3. Open Sesame and confirm readiness

1. Launch Sesame:
   ```powershell
   adb -s <serial> shell am start -n com.sesame.app/.ui.MainActivity
   ```
2. Home should show **Supported / Profile ready / External · timer (via
   Shizuku)** and a **Run** button.
3. Open **Advanced options → Run settings** and confirm **Run via Shizuku —
   Shizuku ready**.
4. If it asks for Shizuku access: toggle **Run via Shizuku** or tap the grant
   prompt, choose **Allow all the time**, and confirm it shows **Shizuku ready**.
5. Return to the home screen. If the home screen asks to import a profile, use
   **Load configuration** and select `/sdcard/Download/cph2695-17.0.0.101-timer-5248-sb16.conf`
   (re-push it from `sesame/` if it is missing).

## 4. Run once on this fresh boot

1. Make sure the screen is awake and unlocked and the phone is on USB power.
2. Tap **Run** once.
3. Keep Sesame in the foreground and do not touch the phone until it finishes
   (the successful runs took ~12.5 s on `17.0.0.100` and ~15.6 s on `17.0.0.101`).
4. Wait for:
   - bottom bar **Root active**;
   - log lines `timer verdict=0`, `result: timer route completed`, `exit
     code=0`.

Do **not** tap Run again after success. Do **not** tap Run again on the same
boot after any failure. If the run fails, says **Reboot first**, or the phone
powers off, reboot first and only then consider retrying (see Troubleshooting).

## 5. Verify root

```powershell
adb -s <serial> shell "cat /proc/sys/kernel/random/boot_id"
adb -s <serial> shell "su -c 'id; getenforce; cat /proc/self/attr/current'"
adb -s <serial> shell su -v
adb -s <serial> shell "getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate"
```

Expected after success:

```text
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
Enforcing
u:r:ksu:s0
4.2.0-rc3:KernelSU
ro.boot.flash.locked=1
ro.boot.verifiedbootstate=green
```

Boot ID should be the same before and after the run (no reboot). Open ReSukiSU
(`com.resukisu.resukisu/.ui.MainActivity`) — it should show **Working · LKM ·
Jailbreak mode** with SELinux Enforcing.

## 6. After success

- Leave the parked `timer` helper process alone until the next reboot.
- Don't start another timer attempt or unload the module manually.
- Root, modules and manager state disappear at the next reboot; come back to
  this page then.

## If the run does not succeed

| Symptom | What to do |
|---|---|
| Sesame says **Reboot first** / timer attempt already used | This boot's attempt is consumed. Reboot and run again on the next boot. |
| Run fails / hangs / phone powers off | Reboot before any retry. Export the run report from Sesame's log screen (if available) and keep the log. Do not immediately try a second run. |
| `Shizuku not ready` / **Grant Shizuku access** | Start Shizuku first; confirm `shizuku_server` is running; toggle Run via Shizuku and allow "all the time". |
| Shizuku says ADB is limited | Enable **Disable system optimization**, restart Shizuku. |
| **Profile required** / **Unsupported** | Re-import the `.conf`; check `uname -r` matches the profile's `release` exactly. If the kernel changed, obtain/generate a new profile. |
| `su` still missing after **Root active** | Check Sesame log for `handoff=ok` and `[+] KernelSU module loaded`; open ReSukiSU and check status. Capture the log. |

More detail in [`08-troubleshooting.md`](08-troubleshooting.md).
