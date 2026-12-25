# Verification evidence

This page summarizes two successful first-attempt temporary-root sessions on
the same CPH2695: **2026-12-23** on `CPH2695_17.0.0.100(EX01)` and
**2026-12-25** on `CPH2695_17.0.0.101(EX01)` after installing the OTA. Raw
files are in [`evidence/`](../evidence/).

| Date | Build | Kernel banner | Result | Run record | State capture |
|---|---|---|---|---|---|
| 2026-12-23 | `CPH2695_17.0.0.100(EX01)` | Oct 29 2026 | first attempt, `timer verdict=0`, root verified | `20261223-203415` | [`current-state-2026-12-23.txt`](../evidence/current-state-2026-12-23.txt) |
| 2026-12-25 | `CPH2695_17.0.0.101(EX01)` | Dec 4 2026 | first attempt after OTA, `timer verdict=0`, root verified | `20261225-202246` | [`current-state-2026-12-25.txt`](../evidence/current-state-2026-12-25.txt) |

Sections 1–6 below cover the 2026-12-23 session. The 2026-12-25 post-OTA
session is in section 7 below.

## 1. Device and build (2026-12-23, `17.0.0.100`)

| Item | Verified value |
|---|---|
| Model / product | OPPO A5 Pro 5G `CPH2695IN` / `OP5EBBL1` |
| OS build | `CPH2695_17.0.0.100(EX01)` (ColorOS 17, Android 17, SDK 37) |
| Kernel | `6.18.21-android17-5-o-g4db87b1471c8-4k` |
| Fingerprint | `OPPO/CPH2695IN/OP5EBBL1:17/CP2A.260605.016/V.R4T2.16b1425_1004428_ffefaa:user/release-keys` |
| Boot ID (run and later check) | `754ede6e-8229-485a-8046-a42f19f6acd4` (unchanged) |
| Bootloader | locked — `ro.boot.flash.locked=1`, verified boot `green` |
| Battery | 44% at run time, 45% at final check; USB powered |
| Screen | `stay_on_while_plugged_in=15`, unlocked |

## 2. Run record

- Device run directory: `/data/user/0/com.sesame.app/files/runs/20261223-203415/`
- Local copies:
  - [`evidence/sesame-run-20261223-203415.log`](../evidence/sesame-run-20261223-203415.log)
    (15,713 bytes, full log)
  - [`evidence/sesame-run-20261223-203415.meta`](../evidence/sesame-run-20261223-203415.meta)
- Run `meta` (exact):
  ```text
  entry=timer
  state=completed
  sgpatch=present=oplus_secure_guard_new armed=1 kmi=android17-6.18 asset=/data/local/tmp/ghostlock-app/sgpatch/sgpatch-android17-6.18.ko rc=0 readback=sgpatch: oplus_root_check_succ_upload at ffffffef0ed17720 patched (readback=d503245f d2800000 d65f03c0);sgpatch: report_security_event at ffffffef0ed15c60 patched (readback=d503245f d2800000 d65f03c0);sgpatch: 5 handler(s) patched;
  ```

## 3. Selected log excerpts (verbatim)

Header / Shizuku:

```text
[A+1ms] <k> Sesame 1.2+1158 build 2026-12-19 22:24:40
[A+98ms] <s> timer document 2789B sha256=a2959279935adc170832b3fb8f6759167d9942e2ee706e0b20a0ab27eabd6dcc mode=fake
[A+100ms] <k> handoff=ksu state=feasible reason=available (1 candidate)
[A+102ms] <s> status=READY
[A+103ms] <s> uid=2000
[A+103ms] <s> selinux=u:r:shell:s0
[A+104ms] <s> pkg=13.6.0.r1086.2650830c
[A+1608ms] <b> Shizuku UserService connected
[A+1735ms] <s> Shizuku ready: uid=2000 Seccomp=0
```

Handoff target and helper start:

```text
[A+1770ms] <s> ksud selected: com.resukisu.resukisu /data/app/~~rQgEYqENQD7YGaCmfpC32A==/com.resukisu.resukisu-eO92cgMJnu1MdJSSCuCroQ==/lib/arm64/libksud.so kmi=android17-6.18
[A+1772ms] <b> starting timer: /data/local/tmp/ghostlock-app/timer --profile /data/local/tmp/ghostlock-app/timer-profile.json --handoff-targets /data/local/tmp/ghostlock-app/timer-targets.txt --vr-tag-clear auto fake
```

Exploit progress and root check:

```text
[A+4054ms] [tax] HIT frag: pfn=0xcf8a6 pid=8945 gfp=0x5428c0
...
[A+6401ms] [tax] HIT frag: pfn=0x9cab0 pid=8979 gfp=0x5428c0
[A+6407ms] [child] verify round=0 uid=0 euid=0
[A+6408ms] [fake] child uid=0 euid=0; forking worker
[A+6410ms] [+] cred writes done, child released
[A+6598ms] [stage] worker uid=0 euid=0 ctx=u:r:kernel:s0
```

SELinux / OPPO guard patch / KernelSU handoff:

```text
[A+7305ms] [stage] selinux repair attempt=1 rc=0 enforce=0 checkreqprot=0
[A+8819ms] [*] sgpatch: present=oplus_secure_guard_new armed=1 kmi=android17-6.18 asset=/data/local/tmp/ghostlock-app/sgpatch/sgpatch-android17-6.18.ko rc=0 readback=sgpatch: oplus_root_check_succ_upload at ffffffef0ed17720 patched (readback=d503245f d2800000 d65f03c0);sgpatch: report_security_event at ffffffef0ed15c60 patched (readback=d503245f d2800000 d65f03c0);sgpatch: 5 handler(s) patched;
[A+12250ms] [+] KernelSU module loaded
[A+12347ms] handoff-attempt idx=1 kind=ksu package=com.resukisu.resukisu rc=0 ready=1
[A+12349ms] handoff-target=ksu idx=1 package=com.resukisu.resukisu
[A+12351ms] HANDOFF-SUMMARY handoff=ok target=ksu idx=1
[A+12462ms] [+] stage tail: enforce=1
[A+12463ms] [+] done; fake cred page held by this process until reboot (expected)
[A+12546ms] <b> timer verdict=0 (success; the parked helper holds the fake cred page until reboot (expected))
```

Notes:

- During the run, SELinux enforcement was briefly cleared to load the module
  (`enforce=0`), then repaired; final state is `enforce=1` and `getenforce`
  returns `Enforcing`.
- `[tax] HIT frag` appears three times in the log (three planting rounds hitting
  the target slabs); the excerpt shows the first and last for brevity. See the
  full log for all rounds.
- `sgpatch` patched 5 handlers in OPPO's secure-guard code before handoff.

## 4. Post-run verification (PC and manager)

From the PC, same boot ID (no reboot):

```text
$ adb shell "su -c 'id; getenforce; cat /proc/self/attr/current'"
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
Enforcing
u:r:ksu:s0

$ adb shell su -v
4.2.0-rc3:KernelSU

$ adb shell 'getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate'
1
green
```

From the ReSukiSU manager UI (`com.resukisu.resukisu/.ui.MainActivity`) after
the run:

```text
Working · LKM · Jailbreak mode
Driver: v4.2.0-rc3-239e1e88@ReSukiSU (35171/4)
SuperUser: 10, Modules: 7
SELinux: Enforcing
```

Sesame log screen:

```text
Root active
result: timer route completed
exit code=0
```

The parked helper was confirmed alive as `timer` (PID 8912, shell) at the final
check; `shizuku_server` (PID 19425) was also still running.

## 5. Final state capture (2026-12-23 20:56 IST)

Full commands and output: [`evidence/current-state-2026-12-23.txt`](../evidence/current-state-2026-12-23.txt).

Key points at capture:

- Boot ID still `754ede6e-8229-485a-8046-a42f19f6acd4`.
- Root still active: `uid=0(root) context=u:r:ksu:s0`, SELinux `Enforcing`,
  `su -v` → `4.2.0-rc3:KernelSU`.
- Bootloader still locked (`1` / `green`).
- Installed root-stack packages: `com.resukisu.resukisu`, `com.sesame.app`,
  `moe.shizuku.privileged.api`. Alternative apps
  (`build.bytes.temproot`, `com.kpgc.timerroot`) no longer installed.
- Battery 45%, USB powered; `stay_on_while_plugged_in=15`; ADB enabled.
- ReSukiSU APK backup in `resukisu/` matches the installed `base.apk` SHA-256
  `25657bc449439687608fffa04b4b586de90fc405e3dc6217bd997fc71ba0a0a1`.

## 6. Artifact checksum verification

All files listed in [`SHA256SUMS.txt`](../SHA256SUMS.txt) matched on 2026-12-23,
including the run artifacts, evidence log, and APKs. Selected hashes:

```text
11212a60b1f3b96ea4c93b35ad63970a50570793ec42b70da6382ea90d9e878f  sesame/cph2695-17.0.0.101-timer-5248-sb16.conf
7abcb04ee03d19f63c214b9ffe7025dcd3fbce4f95b0e46c46f2e85deaf58d1a  sesame/Sesame-r13-rc3-arm64-debug.apk
25657bc449439687608fffa04b4b586de90fc405e3dc6217bd997fc71ba0a0a1  resukisu/ReSukiSU_v4.2.0-rc3_35171-arm64-v8a-release.apk
cb2282858305de57a8604a6a0c653d34ad17a456870faecc82b433b3cc0cba51  evidence/sesame-run-20261223-203415.log
25f955c906f18d6e341fa58188ce09743cc30300d17f5426cc2e399ada931035  evidence/sesame-run-20261223-203415.meta
```

On-device checks additionally confirmed:

- The imported profile at
  `/data/user/0/com.sesame.app/files/profiles/imported_profile.conf` has SHA-256
  `11212a60b1f3b96ea4c93b35ad63970a50570793ec42b70da6382ea90d9e878f` (same as
  the pushed `.conf`).
- The installed ReSukiSU `base.apk` has SHA-256
  `25657bc449439687608fffa04b4b586de90fc405e3dc6217bd997fc71ba0a0a1` (same as
  the local backup).
- Upstream GitHub release digests for Sesame rc3 and rc4 matched the local APKs
  (see [`README.md`](../README.md#upstream-sources)).

## 7. Post-OTA verification — 2026-12-25 on `17.0.0.101`

The phone later installed the `CPH2695_17.0.0.101(EX01)` OTA and rebooted.
Before installing, the tracked profile had been regenerated byte-identically
from the OTA's Dec 4 kernel
([`evidence/ota-101-profile-check-2026-12-25.txt`](../evidence/ota-101-profile-check-2026-12-25.txt)).
After the reboot, the same apps and imported profile were used for **one**
timer run on the fresh boot.

### 7.1 Device and build after the OTA

| Item | Verified value |
|---|---|
| OS build | `CPH2695_17.0.0.101(EX01)` (ColorOS 17, Android 17, SDK 37) |
| OTA version | `CPH2695_11.H.70_3700_202612071910` |
| Security patch | `2026-12-01` |
| Kernel release | `6.18.21-android17-5-o-g4db87b1471c8-4k` |
| Kernel banner | `#1 SMP PREEMPT Fri Dec  4 10:51:26 UTC 2026` |
| Fingerprint | `OPPO/CPH2695IN/OP5EBBL1:17/CP2A.260605.016/V.R4T2.48bb2b4-2156a8b-215691c:user/release-keys` |
| Boot ID (run and later check) | `058a428f-3eb3-48da-8e5c-973b37b51637` (unchanged — no reboot during run) |
| Bootloader | locked — `ro.boot.flash.locked=1`, verified boot `green` |
| Battery / settings at capture | 41%, USB powered (`status: 2`); `stay_on_while_plugged_in=15`; `adb_enabled=1` |
| Imported profile | `/data/user/0/com.sesame.app/files/profiles/imported_profile.conf`, SHA-256 `11212a60b1f3b96ea4c93b35ad63970a50570793ec42b70da6382ea90d9e878f` (tracked `.conf`) |

### 7.2 Run record

- Device run directory:
  `/data/user/0/com.sesame.app/files/runs/20261225-202246/` (directory
  timestamp `2026-12-25 20:22:46 IST`)
- Local copies:
  - [`evidence/sesame-run-20261225-202246.log`](../evidence/sesame-run-20261225-202246.log)
    (16,228 bytes, full log; SHA-256
    `ee2ab1b2338db4aaaa16621429543546a572e4ba09f280b4e8bff0f02cb4ca2d`)
  - [`evidence/sesame-run-20261225-202246.meta`](../evidence/sesame-run-20261225-202246.meta)
    (410 bytes; SHA-256
    `7eb67ef5ebd21630cb2eb387e21915647a886b6b8cbc80fe1815f08fd0236e5b`)
- Run `meta`: `entry=timer`, `state=completed`,
  `sgpatch=... armed=1 kmi=android17-6.18 ... rc=0 ... 5 handler(s) patched;`
- Fresh-boot flow before the run: Shizuku restarted over USB ADB; Sesame showed
  **Supported / Profile ready / External · timer (via Shizuku)**; Advanced
  options → Run settings showed **Run via Shizuku** checked and **Shizuku
  ready**. One **Run** was tapped on this fresh boot.

### 7.3 Selected log excerpts (verbatim)

Header and Shizuku:

```text
[boot] id=058a428f-3eb3-48da-8e5c-973b37b51637 start=1798210366074
[A+1ms] <k> Sesame 1.2+1158 build 2026-12-19 22:24:40
[A+200ms] <k> handoff=magisk state=infeasible reason=not installed
[A+201ms] <s> status=READY
[A+208ms] <s> uid=2000
[A+242ms] <s> selinux=u:r:shell:s0
[A+242ms] <s> pkg=13.6.0.r1086.2650830c
[A+1422ms] <b> Shizuku UserService connected
[A+1540ms] <s> Shizuku ready: uid=2000 Seccomp=0
```

Handoff target and helper start:

```text
[A+1588ms] <s> ksud selected: com.resukisu.resukisu /data/app/~~rQgEYqENQD7YGaCmfpC32A==/com.resukisu.resukisu-eO92cgMJnu1MdJSSCuCroQ==/lib/arm64/libksud.so kmi=android17-6.18
[A+1596ms] <b> starting timer: /data/local/tmp/ghostlock-app/timer --profile /data/local/tmp/ghostlock-app/timer-profile.json --handoff-targets /data/local/tmp/ghostlock-app/timer-targets.txt --vr-tag-clear auto fake
```

Exploit progress and root verification:

```text
[A+5655ms] [tax] HIT frag: pfn=0x20c452 pid=16436 gfp=0x5428c0
[A+7507ms] [tax] HIT frag: pfn=0x1ed9ae pid=16549 gfp=0x4428c0
[A+9239ms] [tax] HIT frag: pfn=0x85cd2 pid=16690 gfp=0x5428c0
[A+9256ms] [child] verify round=0 uid=0 euid=0
[A+9259ms] [+] child verify round=0 uid=0 euid=0
[A+9262ms] [fake] child uid=0 euid=0; forking worker
[A+9349ms] [stage] worker uid=0 euid=0 ctx=u:r:kernel:s0
```

SELinux / OPPO guard patch / KernelSU handoff:

```text
[A+10255ms] [stage] selinux repair attempt=1 rc=0 enforce=0 checkreqprot=0
[A+11665ms] [*] sgpatch: present=oplus_secure_guard_new armed=1 kmi=android17-6.18 asset=/data/local/tmp/ghostlock-app/sgpatch/sgpatch-android17-6.18.ko rc=0 readback=sgpatch: oplus_root_check_succ_upload at ffffffeb27fe9720 patched (readback=d503245f d2800000 d65f03c0);sgpatch: report_security_event at ffffffeb27fe7c60 patched (readback=d503245f d2800000 d65f03c0);sgpatch: 5 handler(s) patched;
[A+15286ms] [+] KernelSU module loaded
[A+15488ms] handoff-attempt idx=1 kind=ksu package=com.resukisu.resukisu rc=0 ready=1
[A+15495ms] handoff-target=ksu idx=1 package=com.resukisu.resukisu
[A+15497ms] HANDOFF-SUMMARY handoff=ok target=ksu idx=1
[A+15591ms] [+] stage tail: enforce=1
[A+15595ms] [+] done; fake cred page held by this process until reboot (expected)
[A+15608ms] <b> timer verdict=0 (success; the parked helper holds the fake cred page until reboot (expected))
```

Notes:

- Three planting rounds hit freed slab objects (`pfn=0x20c452`, `0x1ed9ae`,
  `0x85cd2`); the excerpt above shows one line from each. The `sgpatch` kernel
  addresses (`ffffffeb27fe9720` / `ffffffeb27fe7c60`) differ from the Oct 29
  kernel, consistent with the changed Dec 4 kernel binary.
- SELinux enforcement was briefly cleared to load the module and then repaired;
  the final state is `enforce=1` and `getenforce` returns `Enforcing`.
- The run took ~15.6 s from log start to `timer verdict=0`.

### 7.4 Post-run verification and state capture

From the PC, on the same boot ID (no reboot):

```text
$ adb shell "su -c 'id; getenforce; cat /proc/self/attr/current'"
uid=0(root) gid=0(root) groups=0(root) context=u:r:ksu:s0
Enforcing
u:r:ksu:s0

$ adb shell su -v
4.2.0-rc3:KernelSU

$ adb shell 'getprop ro.boot.flash.locked; getprop ro.boot.verifiedbootstate'
1
green
```

ReSukiSU manager UI after the run:

```text
Working · LKM · Jailbreak mode
Driver: v4.2.0-rc3-239e1e88@ReSukiSU (35171/4)
SuperUser: 10, Modules: 7
SELinux: Enforcing
```

Sesame log screen:

```text
Root active
result: timer route completed
exit code=0
```

Full commands and outputs from 2026-12-25 20:32:38 IST:
[`evidence/current-state-2026-12-25.txt`](../evidence/current-state-2026-12-25.txt).
The three new evidence files are listed in
[`SHA256SUMS.txt`](../SHA256SUMS.txt): the run log/meta and the state capture.
