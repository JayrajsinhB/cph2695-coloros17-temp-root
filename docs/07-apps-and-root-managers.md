# Apps, alternatives and root managers

## The working stack (installed, verified)

| App | Package | Version | Role |
|---|---|---|---|
| **Sesame** | `com.sesame.app` | `r13-rc3` (versionName 1.2, code 1158) | Runs the timer exploit and hands root to the manager. **Used for the successful run.** |
| **Shizuku** | `moe.shizuku.privileged.api` | `13.6.0.r1086.2650830c` | Provides the shell-UID 2000 `UserService` that Sesame uses to launch the timer helper. |
| **ReSukiSU** | `com.resukisu.resukisu` | `v4.2.0-rc3` (code 35171) | KernelSU-family root manager; received the KernelSU handoff and is active now. |

Keep these three. The imported profile and Sesame's "Run via Shizuku" setting
persist across reboots. The ReSukiSU APK (exact installed build) is archived in
[`resukisu/`](../resukisu/README.md).

## What is Sesame r13-rc3?

Sesame is the temporary-root app that supports multiple routes:

- **GhostLock** (CVE-2026-43499) — patched on this Android 17 / 6.18.21 kernel;
  not usable here.
- **InfinityCore Timer** (CVE-2026-98260) — the route used on this phone.

Sesame imports a kernel profile (`.conf`), can also generate one from an OTA
link or local images, delivers the exploit through Shizuku, and late-loads a
KernelSU-family manager into the running kernel. Nothing is written to the boot
image, so the bootloader stays locked and root disappears on reboot.

`r13-rc3` means **release 13, release candidate 3** — a pre-release debug build
from the maintainer's GitHub releases (`Haoyu-UT/sesame-root`). It was chosen
because the CPH2695 report in issue #21 used this exact build on the same kernel.
The newer **r13-rc4** (2026-12-20) was kept as a local fallback and was **not**
used. rc3's APK digest matches the upstream GitHub release digest.

Upstream: <https://github.com/Haoyu-UT/sesame-root> (Apache-2.0).

## The alternative apps that were removed

Two other temporary-root apps were present on the phone from earlier
experiments. Both were inspected and then removed; neither is needed with
Sesame.

### Temporary Root (`build.bytes.temproot`)

- Package: `build.bytes.temproot`, versionName `2.6`, versionCode `15`
  (`Temporary Root`, "Enhanced build · @BuildBytes", based on
  `ShivamXD6/Temporary-Root`).
- **GhostLock-only** route. Native libraries inside the APK:
  `libbootstrap.so`, `libghostlock.so`, `libtemproot.so`; no timer/InfinityCore
  code. Its strings reference `YuKongA/ghostlock-app` kernel profiles,
  `v4bel/dirtyfrag`, and several KernelSU-family managers.
- GhostLock (CVE-2026-43499) is patched on this kernel, and there is no profile
  for `6.18.21-android17-5-o-g4db87b1471c8-4k` in the GhostLock profile list.
- Its "Ready · ReSukiSU" state only detected the root that Sesame had already
  loaded; it did not root the phone.

### Chillet's Laboratory (`com.kpgc.timerroot`)

- Package: `com.kpgc.timerroot`, versionName `0.60`, versionCode `60`
  (label "Chillet's Laboratory", from `/sdcard/Download/ChilletsLab.apk`).
- Another timer-route app with Shizuku support and 178 bundled profiles under
  `assets/conf/`. **None matched** this phone's kernel release
  (`6.18.21-android17-5-o-g4db87b1471c8-4k`); the bundled `6.18.21` profiles were
  for other devices/builds.
- It registers `AutoRootService`, `BootReceiver` (BOOT_COMPLETED /
  LOCKED_BOOT_COMPLETED), and `RestartJobService`, with foreground-service,
  notification, overlay and wake-lock permissions. Auto-retry/boot behavior is
  extra risk on a one-attempt-per-boot exploit and was not validated for this
  build.
- `updates.xml` showed it up-to-date at 0.60, but it was not used for rooting.

**Status:** both packages were uninstalled after the successful run. A later
package check listed only `com.resukisu.resukisu`, `com.sesame.app`, and
`moe.shizuku.privileged.api` for the root stack. The APK files may still sit in
`/sdcard/Download/`; they are harmless there unless installed/run. Deleting them
is optional.

## Root managers in the screenshot

Those entries are KernelSU-family managers that a temporary-root app can hand
root to — not alternative exploits. They use the same KernelSU-compatible LKM
handoff.

| Manager | What it is | Here? |
|---|---|---|
| **ReSukiSU** | Installed manager (`com.resukisu.resukisu` v4.2.0-rc3); project continued as BakaSU. | **Keep — used and verified.** |
| **BakaSU** | Successor/rename of ReSukiSU (`Baka-SU/BakaSU`). | Not installed; no reason to switch now. |
| **Official KernelSU** | Original KernelSU (`tiann/KernelSU`). | Not installed. |
| **KernelSU-Next** | KernelSU fork with extended kernel support / SUSFS integration. | Not installed. |
| **OriginSU** | KernelSU fork ("modern manager"). | Not installed. |
| **SukiSU-Ultra** | KernelSU fork with KPM + SUSFS management. | Not installed. |

**Do not switch managers now.** The successful handoff was verified against
`com.resukisu.resukisu` v4.2.0-rc3 (`handoff=ok target=ksu idx=1`). Changing the
manager means re-rooting on a fresh boot and may require a different handoff
target or LKM; it is not validated for this setup. ReSukiSU's v4.2.0-rc3 release
is no longer listed on the current BakaSU releases page, so a verified local
backup is kept in `resukisu/`.

## Recommendation

- **Keep:** Sesame r13-rc3, Shizuku 13.6.0, ReSukiSU v4.2.0-rc3, and the
  imported `cph2695-17.0.0.101-timer-5248-sb16.conf`.
- **Removed / don't reinstall:** Temporary Root (`build.bytes.temproot`) and
  Chillet's Laboratory (`com.kpgc.timerroot`).
- **Avoid:** random temporary-root APKs or profiles from Telegram channels.
  Match every profile to `uname -r` and verify checksums.
