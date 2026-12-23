# Shizuku on ColorOS 17 (Android 17)

Sesame does not need a PC at trigger time, but it does need a privileged shell
context to launch the timer helper. **Shizuku** provides that: it runs a server
as the `shell` user (UID 2000) and exposes a `UserService` API to authorized
apps. Sesame uses that service to run `/data/local/tmp/ghostlock-app/timer`.

## Versions used

| Component | Version |
|---|---|
| Shizuku | `13.6.0.r1086.2650830c` (`moe.shizuku.privileged.api`) |
| Sesame | `r13-rc3`, versionName 1.2, versionCode 1158 |

Shizuku 13.6.0's `UserService` worked on this device. The older 13.5.4 APK is
only a fallback if a future start reports "Shizuku UserService did not connect"
(see [`08-troubleshooting.md`](08-troubleshooting.md)).

## ColorOS 17 change: "Disable system optimization"

On ColorOS 17, the setting formerly called **Disable permission monitoring** is
renamed **Disable system optimization**.

- Path: **Settings → Developer options → Disable system optimization**.
- It must be **ON** for Shizuku to get unrestricted ADB permissions.
- If it is OFF, Shizuku reports that the permission of ADB is limited (the app
  shows a limited-ADB warning), and Sesame's Shizuku bridge may not be able to
  run the exploit reliably.
- After enabling it, **restart Shizuku** (stop and start it, or reboot when
  convenient).

Related upstream discussion: Shizuku issue #2873,
<https://github.com/RikkaApps/Shizuku/issues/2873#issuecomment-7967180422>.

## Starting Shizuku v13.6.0

### Option A — USB ADB (what was used)

With USB debugging enabled and the phone connected:

```powershell
adb devices
adb -s <serial> shell /data/app/~~<install-hash>==/moe.shizuku.privileged.api-<hash>==/lib/arm64/libshizuku.so
```

> **Do not use the legacy `start.sh` command** from older guides. Shizuku
> v13.6.0 launches through `libshizuku.so`.

The exact `/data/app/...` path changes after a reinstall. Get the current
command from **Shizuku app → "Start by connecting to a computer" → "View
command"**, or derive it from `pm path`:

```powershell
adb -s <serial> shell pm path moe.shizuku.privileged.api
# package:/data/app/~~.../moe.shizuku.privileged.api-.../base.apk
# replace /base.apk with /lib/arm64/libshizuku.so
```

For reference, the path used on this device on 2026-12-23 was:

```text
/data/app/~~3LdSONQqgXv7CcARFHzWvA==/moe.shizuku.privileged.api-1Hwf3jX-aowV0HukiUZ3tg==/lib/arm64/libshizuku.so
```

That path is install-specific; re-check it if Shizuku was reinstalled or updated.

Verify the server is running:

```powershell
adb -s <serial> shell "ps -A | grep shizuku_server"
```

Expected: a `shizuku_server` process running as `shell` (UID 2000). In the
Shizuku app, the home screen should show **Running** with no limited-ADB
warning.

### Option B — Wireless debugging

Shizuku's **Start via Wireless debugging** option works too when USB is not
available: enable Wireless debugging in Developer options, pair in Shizuku, then
start. This was not required for the successful run; the USB ADB start was used.

## Authorizing Sesame in Shizuku

1. Open **Sesame**.
2. Go to **Advanced options → Run settings**.
3. Turn **Run via Shizuku** ON.
4. Shizuku shows **"Allow Sesame to access Shizuku?"** — choose **Allow all the
   time**.
5. The setting should now read **Run via Shizuku — Shizuku ready**.

If the prompt does not reappear later, check Shizuku → **Authorized apps** (or
toggle **Run via Shizuku** off/on) and re-grant.

## What Sesame logs at startup

From the successful run log:

```text
[A+101ms] <s> checking Shizuku status
[A+102ms] <s> status=READY
[A+103ms] <s> uid=2000
[A+103ms] <s> version=13
[A+103ms] <s> selinux=u:r:shell:s0
[A+104ms] <s> pkg=13.6.0.r1086.2650830c
[A+105ms] <b> binding UserService
[A+1608ms] <b> Shizuku UserService connected
[A+1735ms] <s> Shizuku ready: uid=2000 Seccomp=0
```

That confirmed the bridge was healthy before the timer helper started.

## Why not just run from `adb shell`?

`adb shell` also runs as UID 2000, but it requires a PC connection at the moment
of the run, whereas Shizuku lets Sesame start the helper entirely on-device with
the same shell-level ability. It also lets Sesame run the exploit while staying
in the foreground, which is how the successful run was performed.
