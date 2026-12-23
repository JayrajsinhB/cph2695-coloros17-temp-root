# Troubleshooting and failure handling

## Golden rules

1. **One timer attempt per boot.** After an attempt starts, Sesame records
   `timer_attempt_boot_id` for that boot. Do not start another attempt on the
   same boot.
2. **If a run fails, hangs, reboots, or powers off the phone: reboot first**
   before any retry. On a fresh boot the attempt counter resets.
3. After a successful run, the parked `timer` helper holding the fake cred page
   is **expected** until reboot. Do not kill it, do not start another run, and
   do not try to unload the module manually.
4. Before running, always verify `uname -r` equals the `release` in the imported
   profile.
5. Save the Sesame run log if something goes wrong — it is kept on device under
   `/data/user/0/com.sesame.app/files/runs/` (also accessible via Sesame's log
   screen / export).

## Quick table

| Symptom | Likely cause | What to do |
|---|---|---|
| Shizuku says ADB permission is limited | **Disable system optimization** is OFF on ColorOS 17 | Enable it in Developer options, then restart Shizuku. |
| Starting Shizuku with `start.sh` fails / "not found" | v13.6.0 uses `libshizuku.so`, not the old script | Use the current command from Shizuku → "Start by connecting to a computer" → "View command". |
| `shizuku_server` not listed / Shizuku shows stopped | Shizuku does not survive reboot | Start it again via USB command or Wireless debugging. |
| Sesame shows **Grant Shizuku access** / Shizuku not ready | Sesame not authorized in Shizuku, or Shizuku wasn't running when toggled | Start Shizuku; open Sesame → Advanced options → Run settings → toggle **Run via Shizuku**; approve "Allow all the time". |
| Log says `Shizuku UserService did not connect` | Known caveat with Shizuku 13.6.0 in some environments (did not occur here) | Fallback: install Shizuku 13.5.4, restart it, re-authorize Sesame. See below. |
| Sesame says **Profile required** or **Unsupported** | Profile missing, not imported, or kernel release mismatch | Re-import `cph2695-17.0.0.101-timer-5248-sb16.conf`; compare `uname -r` to its `release` line. Do not run a mismatched profile. |
| Sesame says **Reboot first** / attempt already used | One timer attempt already consumed on this boot | Reboot, then follow [`04-re-rooting.md`](04-re-rooting.md) on the new boot. |
| Run fails or hangs | Exploit did not complete cleanly | Do not retry on this boot. Reboot, export/copy the run log, then investigate before retrying on a fresh boot. |
| Phone powers off or reboots during run | Possible kernel crash or panic during exploit | Let it boot; do not retry immediately on the same boot session. On the fresh boot, review the log before one new attempt. |
| Sesame reports **Root active** but `su` missing on PC | Manager handoff or shell check issue | Open ReSukiSU and check status; check log for `KernelSU module loaded` and `handoff=ok`; verify with `su -v`. If handoff failed (`rc!=0`), capture log and reboot before retrying. |
| Root disappears after reboot | Expected — temporary root is memory-only | Re-run the procedure after the reboot. This is not a failure. |
| ReSukiSU shows "not working" after reboot | Expected until re-root | Re-root; manager should return to **Working · LKM**. Do not change manager. |
| Profile rejected after system update | OTA changed kernel release | Stop. Obtain/generate a profile for the new `uname -r` (see [`06-profile-generation.md`](06-profile-generation.md)). |
| `sgpatch` errors / OPPO guard not patched | Kernel mismatch or unsupported security patch level | Do not retry on the same boot; restore/re-root only after checking the profile matches the exact kernel release. |
| Old GhostLock/DirtyFrag route fails | Patched on Android 17 / 6.18.21 | Not usable here; use the Sesame InfinityCore timer route. |

## Details

### Shizuku limited-ADB warning

On ColorOS 17 the old "Disable permission monitoring" setting is renamed
**Disable system optimization**. Turn it ON in Developer options
(`Settings → Developer options → Disable system optimization`), then stop and
restart Shizuku. Confirm Shizuku home shows **Running** without a limited-ADB
warning and `ps -A | grep shizuku_server` shows it as `shell`.

### Shizuku start command

The v13.6.0 launcher is `libshizuku.so` inside Shizuku's install directory:

```powershell
adb -s <serial> shell /data/app/~~<hash>==/moe.shizuku.privileged.api-<hash>==/lib/arm64/libshizuku.so
```

Do not use the old `start.sh`. Paths change on reinstall; get the current one
from the Shizuku app ("View command") or `adb shell pm path
moe.shizuku.privileged.api` and replace `base.apk` with
`lib/arm64/libshizuku.so`.

### Shizuku 13.6.0 UserService caveat

The project notes mention a caveat where 13.6.0's UserService may fail to
connect in some setups. **It worked here** (log: `Shizuku UserService
connected`). If you hit that error, fallback:

- Download Shizuku v13.5.4:
  <https://github.com/RikkaApps/Shizuku/releases/download/v13.5.4/shizuku-v13.5.4.r1049.0e53409-release.apk>
- Install over 13.6.0 (or uninstall 13.6.0 first if signature blocks it; data
  may reset if uninstalled).
- Fallback steps: install 13.5.4, start it using the command shown in that
  version's **"View command"**, then re-allow it in Sesame's **Run via Shizuku**
  toggle and confirm Shizuku shows Running before the next attempt.

### Failed attempt handling

- The run log is in `/data/user/0/com.sesame.app/files/runs/<timestamp>/log`,
  readable with root (if root was obtained partially) or exportable from
  Sesame's log screen. Copy it before rebooting if possible.
- After reboot, verify `boot_id` changed and the kernel release is unchanged.
- Only then start Shizuku and do one fresh attempt.
- Repeated failures with the same log signature (e.g., `sgpatch` failure,
  handoff failure, slab miss) mean stop and diagnose — do not burn attempts.

### Verifying root vs. verifying "Root active"

"Root active" in Sesame is the app's status banner. Confirm independently:

```powershell
adb -s <serial> shell "su -c 'id; getenforce; cat /proc/self/attr/current'"
adb -s <serial> shell su -v
```

Expected: `uid=0(root) ... context=u:r:ksu:s0`, `Enforcing`, and
`4.2.0-rc3:KernelSU`. Also check ReSukiSU shows **Working · LKM**.

### What "normal" looks like on the root session

- `timer` helper process parked (e.g., PID 8912) until reboot — expected.
- `shizuku_server` running as `shell`.
- `ro.boot.flash.locked=1`, `ro.boot.verifiedbootstate=green`.
- Boot ID unchanged across the run.

## Emergency notes

- Do not kill the parked `timer` helper on a working root; it holds the fake
  cred page for the session.
- Do not edit `/data/local/tmp/ghostlock-app/` files while root is active unless
  you know what you are replacing; future runs rely on Sesame setting them up
  again, but the current session's helper is already running from them.
- The bootloader remains locked; there is no fastboot/recovery step in this
  procedure. Do not attempt bootloader unlock or flashing.
