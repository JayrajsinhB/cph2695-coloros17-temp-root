# Verification evidence

This page summarizes evidence captured on **2026-12-23** on the same boot as
the successful run. Raw files are in [`evidence/`](../evidence/).

## 1. Device and build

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
