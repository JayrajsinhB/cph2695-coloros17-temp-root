# ColorOS 17 Temporary Root — OPPO A5 Pro 5G (CPH2695)

Working notes, verified commands and evidence for temporary root on the
**OPPO A5 Pro 5G (`CPH2695` / product `OP5EBBL1`)** running **ColorOS 17
(Android 17)**.

> **Status (rechecked 2026-12-25): temporary root ACTIVE on `CPH2695_17.0.0.100(EX01)`.**
> Obtained on the first attempt with **Sesame r13-rc3** using the
> **InfinityCore Timer** route over **Shizuku**, handing off to **ReSukiSU
> v4.2.0-rc3** (KernelSU LKM, "Jailbreak mode"). Root is memory-only and is
> lost on every reboot; the bootloader stays locked. One timer attempt is
> allowed per boot. The offered `CPH2695_17.0.0.101(EX01)` OTA has **not** been
> installed.

> **Pending `17.0.0.101` OTA (checked 2026-12-25):** the tracked profile was
> regenerated from that full OTA's Dec 4 `17.0.0.101` kernel with Sesame
> r13-rc5 and is **byte-for-byte identical** (same SHA-256) and validates as
> timer-only, even though the raw kernel image changed. See
> [`docs/06-profile-generation.md`](docs/06-profile-generation.md) and
> [`evidence/ota-101-profile-check-2026-12-25.txt`](evidence/ota-101-profile-check-2026-12-25.txt).
> The OTA was not installed and no run was made on it.

This repository is an unofficial record of one device + one build family.
Kernel profile offsets are **kernel-build-specific** — do not reuse them on
another build or kernel.

> **Restarted the phone and want root again?** Follow the one-page quick card:
> [`RE-ROOT-AFTER-RESTART.md`](RE-ROOT-AFTER-RESTART.md). Root is gone after a
> reboot; Shizuku must be started again, then do **one** Sesame Run on the new
> boot.

---

## Device as tested

| Field | Value |
|---|---|
| Device | OPPO A5 Pro 5G (`CPH2695IN`, product `OP5EBBL1`, MediaTek MT6835) |
| OS | ColorOS 17 / Android 17, build `CPH2695_17.0.0.100(EX01)`, SDK 37 |
| Kernel | `6.18.21-android17-5-o-g4db87b1471c8-4k` |
| Fingerprint | `OPPO/CPH2695IN/OP5EBBL1:17/CP2A.260605.016/V.R4T2.16b1425_1004428_ffefaa:user/release-keys` |
| Root manager | ReSukiSU `v4.2.0-rc3` (`com.resukisu.resukisu`), driver `v4.2.0-rc3-239e1e88@ReSukiSU (35171/4)`, LKM |
| Shizuku | `13.6.0.r1086.2650830c` (`moe.shizuku.privileged.api`), running as shell UID 2000 |
| Exploit app | Sesame `r13-rc3` (`com.sesame.app`, versionName 1.2, versionCode 1158) |
| SELinux | Enforcing (`u:r:ksu:s0` for `su`) |
| Bootloader | Locked (`ro.boot.flash.locked=1`, verified boot `green`) |
| Timer run result | `timer verdict=0`, `result: timer route completed`, `exit code=0` |

---

## Quick re-root after a reboot

**One-page quick card:** [`RE-ROOT-AFTER-RESTART.md`](RE-ROOT-AFTER-RESTART.md)  
Detailed steps and commands: [`docs/04-re-rooting.md`](docs/04-re-rooting.md)

1. Keep the phone awake and unlocked; connect USB; USB debugging stays on.
2. Start Shizuku again (Developer options → **Disable system optimization**
   stays ON from before) using the v13.6.0 command shown in the Shizuku app
   ("Start by connecting to a computer" → "View command"). Do **not** use the
   legacy `start.sh`.
3. Open **Sesame** → confirm **Supported / Profile ready / External · timer
   (via Shizuku)** → tap **Run** (fresh boot, one run only).
4. Wait for `result: timer route completed` / **Root active**.
5. Verify from the PC:
   ```powershell
   adb shell "su -c 'id; getenforce'"
   adb shell su -v
   ```
   Expected: `uid=0(root) ... context=u:r:ksu:s0`, `Enforcing`, `4.2.0-rc3:KernelSU`.

If a run fails, says **Reboot first**, or the phone powers off: **reboot before
any retry**. Never start a second timer attempt on the same boot.

---

## Documentation index

| Document | Contents |
|---|---|
| [`RE-ROOT-AFTER-RESTART.md`](RE-ROOT-AFTER-RESTART.md) | **One-page quick card** for getting root again after any restart |
| [`docs/01-timeline.md`](docs/01-timeline.md) | Chronological timeline: update, Shizuku fix, root run, follow-up and cleanup |
| [`docs/02-shizuku-coloros17.md`](docs/02-shizuku-coloros17.md) | ColorOS 17 Shizuku fix ("Disable system optimization"), v13.6.0 start command, Sesame permission |
| [`docs/03-temp-root-run.md`](docs/03-temp-root-run.md) | Full step-by-step root procedure that was actually performed, with commands and UI steps |
| [`docs/04-re-rooting.md`](docs/04-re-rooting.md) | Runbook for re-rooting after a reboot |
| [`docs/05-verification-evidence.md`](docs/05-verification-evidence.md) | Captured outputs, Sesame log excerpt, ReSukiSU state, current-state check |
| [`docs/06-profile-generation.md`](docs/06-profile-generation.md) | About the imported profile and how to regenerate one (OTA link / local image) |
| [`docs/07-apps-and-root-managers.md`](docs/07-apps-and-root-managers.md) | Sesame vs alternative apps, root-manager landscape, what to keep/remove |
| [`docs/08-troubleshooting.md`](docs/08-troubleshooting.md) | Failure modes and fixes |
| [`evidence/`](evidence/README.md) | Raw run log, run metadata and captured current-state output |
| [`READY-CHECKLIST.md`](READY-CHECKLIST.md) | Original preparation record + quick reference (updated after the run) |

---

## Repository layout

```
coloros17-root-prep/
├── README.md                 ← you are here
├── RE-ROOT-AFTER-RESTART.md  ← one-page re-root quick card
├── READY-CHECKLIST.md        ← initial prep record + quick reference
├── SHA256SUMS.txt            ← checksums for every artifact
├── docs/                     ← full documentation (01 … 08)
├── evidence/                 ← retained Sesame run log, metadata, state capture
├── sesame/                   ← Sesame APKs (rc3 used, rc4 fallback) + imported profile
├── shizuku/                  ← Shizuku 13.6.0 APK
└── resukisu/                 ← ReSukiSU v4.2.0-rc3 APK backup (exact installed build)
```

APK files are kept in the local folder but excluded from git by `.gitignore`
(download links and SHA-256 checksums are recorded below and in
[`SHA256SUMS.txt`](SHA256SUMS.txt)). The profile `.conf` is small and tracked.

---

## Artifacts and checksums

| Path | What it is | Size | SHA-256 |
|---|---|---|---|
| `sesame/Sesame-r13-rc3-arm64-debug.apk` | **Used build.** Sesame r13-rc3 (arm64 debug) | 24,604,399 B | `7abcb04ee03d19f63c214b9ffe7025dcd3fbce4f95b0e46c46f2e85deaf58d1a` |
| `sesame/Sesame-r13-rc4-arm64-debug.apk` | Newer fallback (not used) | 24,755,697 B | `b0149b5acab9d121ec48c935c6cd3f7030887c2a80613b111d60d7d9339578d1` |
| `sesame/cph2695-17.0.0.101-timer-5248-sb16.conf` | Imported CPH2695 timer profile; used on `17.0.0.100`, and regenerated byte-identically from the Dec 4 `17.0.0.101` full OTA (2026-12-25) | 2,629 B | `11212a60b1f3b96ea4c93b35ad63970a50570793ec42b70da6382ea90d9e878f` |
| `sesame/cph2695-17.0.0.101-timer-5248-sb16.conf.zip` | Original ZIP attachment from issue #21 | 1,206 B | `63b614e92630453536cdd6c544d0a63dd63d58ddeeba7d505a2b3d3f03f9c4f9` |
| `shizuku/shizuku-v13.6.0.r1086.2650830c-release.apk` | Official Shizuku v13.6.0 | 2,571,773 B | `6e273ab0e991c4e79bc8b1bbb9b9dd739ccac1a8712a541a214078886b7b790f` |
| `resukisu/ReSukiSU_v4.2.0-rc3_35171-arm64-v8a-release.apk` | Exact installed ReSukiSU manager APK (offline backup) | 9,379,362 B | `25657bc449439687608fffa04b4b586de90fc405e3dc6217bd997fc71ba0a0a1` |

Verify on Windows:

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath <path>
```

### Upstream sources

- Sesame: <https://github.com/Haoyu-UT/sesame-root> (Apache-2.0)
  - r13-rc3: <https://github.com/Haoyu-UT/sesame-root/releases/tag/diting-5.10-r13-rc3>
  - r13-rc4: <https://github.com/Haoyu-UT/sesame-root/releases/tag/diting-5.10-r13-rc4>
  - CPH2695 timer-root report: <https://github.com/Haoyu-UT/sesame-root/issues/21>
- Shizuku v13.6.0: <https://github.com/RikkaApps/Shizuku/releases/tag/v13.6.0>
  - Fallback v13.5.4: <https://github.com/RikkaApps/Shizuku/releases/tag/v13.5.4>
- ReSukiSU is continued as BakaSU: <https://github.com/Baka-SU/BakaSU> (GPL-3.0)
  - The installed `v4.2.0-rc3` is no longer on the current releases page; a verified copy is kept in `resukisu/`.

---

## What was done to the phone (2026-12-23)

- ColorOS 17 update installed by the user (rebooted; previous Android 16 root lost as expected).
- Developer options → **Disable system optimization** enabled by the user (ColorOS 17 rename of "Disable permission monitoring"; required so Shizuku ADB is not restricted).
- Shizuku 13.6.0 started over USB ADB (`libshizuku.so`).
- Sesame r13-rc3 installed; `cph2695-17.0.0.101-timer-5248-sb16.conf` pushed to `/sdcard/Download/` and imported; "Run via Shizuku" enabled and Shizuku access granted ("Allow all the time").
- One timer run executed with Sesame in the foreground → temporary root active via ReSukiSU LKM.
- Later, the alternative apps **Temporary Root** (`build.bytes.temproot`) and **Chillet's Laboratory** (`com.kpgc.timerroot`) were uninstalled; only ReSukiSU, Sesame and Shizuku remain installed.
- No bootloader unlock, no factory reset, no data wipe.

---

## Safety notes

- **Temporary root only.** Root and any late-loaded kernel module disappear on reboot; boot image is untouched.
- **One timer attempt per boot.** After a successful run a parked `timer` helper holds the fake cred page until reboot — this is expected. Do not start another timer attempt, do not kill the helper, and do not manually unload the module.
- **Don't switch root managers** while ReSukiSU + Sesame is working; the handoff was verified against `com.resukisu.resukisu` v4.2.0-rc3.
- **Match the profile to the exact kernel build.** If an OTA changes `uname -r`,
  the current profile is rejected or unusable; obtain/generate a new profile.
  Even if `uname -r` stays the same, do not assume a rebuilt kernel is identical
  — check the tracked profile against the new OTA's images as done above for
  `17.0.0.101`.
- Avoid random APKs/profiles from Telegram. Chillet's Laboratory and Temporary Root were removed; they are not needed for this route.
- Raw evidence is in [`evidence/`](evidence/README.md); never publish your device serial, account identifiers, or unrelated personal files when sharing this folder.

## Repository

This folder is a local git repository (`main` branch) published as a public
GitHub repository:
<https://github.com/JayrajsinhB/cph2695-coloros17-temp-root>.
Everyone with the link can read the documentation and evidence. APKs are
intentionally git-ignored; the local folder is the complete backup.

## Privacy note

The device serial number and any account identifiers have been replaced with
`<serial>` / omitted in these notes so the folder can be shared safely.
