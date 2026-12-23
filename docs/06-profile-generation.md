# The imported profile and generating one yourself

## What was imported

File: `sesame/cph2695-17.0.0.101-timer-5248-sb16.conf` (2,629 bytes)  
SHA-256: `11212a60b1f3b96ea4c93b35ad63970a50570793ec42b70da6382ea90d9e878f`  
Source: attachment on Sesame issue #21,
<https://github.com/Haoyu-UT/sesame-root/issues/21>

It is a measured **GhostLock/timer kernel profile** in HOCON format:

| Field | Value |
|---|---|
| `schema_version` | `4` |
| `release` | `6.18.21-android17-5-o-g4db87b1471c8-4k` |
| `ghostlock` | `null` (timer-only profile) |
| `dirtyfrag` | `"unknown"` |
| `kernel.image_base` | `0xffffffc080000000` |
| `timer.trigger` | `"killable"` |
| `timer.match_bits` | `21` |
| `timer.sites.timer.offset` | `0x211170` |
| `timer.sites.task_alloc.low_bits` | `0xf4c10` |
| `timer.object_size` | `384` |
| `timer.task_alloc_size` | `5248` |
| `timer.node_offset` | `224` |
| `timer.cred.request_size` / `alloc_size` | `184` / `192` |
| `cred.copy_size` | `136` |
| `cred.uid` / `cred.security` / `cred.security_sid` | `8` / `128` / `4` |
| `cred.usage.size` | `8`; value `1` |
| `cred.security_blob` | `16` |

It also carries symbol offsets (`init_task`, `init_cred`, `selinux_state`,
`root_task_group`, `boot_id`, etc.) and `task`, `cred`, `waiter`, `rt_mutex`
struct layouts derived from BTF. These offsets are **specific to this exact
kernel release**.

### Filename vs installed build

The filename says `17.0.0.101`, while the phone was on
`CPH2695_17.0.0.100(EX01)`. The filename reflects the build the reporter had;
what mattered was the profile body's `release`, which matched `uname -r`
(`6.18.21-android17-5-o-g4db87b1471c8-4k`) on this phone. The run confirmed the
layout was compatible: first-attempt success with `timer verdict=0`.

Do not treat a profile as valid just because the marketing build number looks
close. Check the `release` line against `uname -r`.

## How Sesame uses it

After import, Sesame keeps the profile at
`/data/user/0/com.sesame.app/files/profiles/imported_profile.conf` (SHA-256
matched the pushed file) and materializes a run with:

- `profile.conf` — normalized profile
- `timer-profile.json` — runtime timer document (2,789 bytes for this run; log
  hash `a2959279935adc170832b3fb8f6759167d9942e2ee706e0b20a0ab27eabd6dcc`;
  `mode=fake`)
- `meta`, `profile.meta` (`selected_route=timer`, release matches), and `log`

Sesame also checks the handoff target; here it found
`handoff=ksu state=feasible reason=available (1 candidate)` and selected
`com.resukisu.resukisu`.

## Could the profile have been generated instead?

**Yes — Sesame supports generating a profile on the phone.** It was not needed
because a verified matching profile was already available, but it is the
fallback if this phone gets a new kernel or if the old profile is lost.

In Sesame's profile generation UI, the two sources are:

### Parse OTA link

- Give Sesame a direct URL to the **full OTA zip** matching the installed build.
- Sesame downloads it, extracts the kernel/boot components, and derives the
  profile from them.
- Requires internet on the phone and the exact OTA for the running build.

### Parse local image

- Supply firmware images already on the phone: `payload.bin` or `boot.img`.
- On MediaTek (this device is MT6835), Sesame recommends also attaching
  `vendor_boot.img`; depending on what the image contains it may ask for
  `dtbo.img` (or other images) to derive physical memory layout.
- If the physical-address prompt is skipped / not needed, the result can be a
  **timer-only** profile — which is all this route uses (the successful `.conf`
  has `ghostlock = null`).
- Requires having the correct firmware files for the *currently installed*
  build; local files for other builds/kernels are not interchangeable.

### Why it was not generated here

1. **A verified profile already existed.** The issue #21 `.conf` matched the
   running kernel release exactly and was already reported working on the same
   CPH2695 model/kernel family.
2. **No firmware images were available locally.** The `coloros17-root-prep`
   folder held the `.conf` and APKs, not `boot.img`, `vendor_boot.img`,
   `dtbo.img`, or the full OTA zip for `CPH2695_17.0.0.100(EX01)`.
3. **Generation has to match the installed kernel.** It could not have been
   done while the phone was still on Android 16 or from an unrelated build; the
   profile must be produced from (or checked against) the exact running
   `6.18.21-android17-5-o-g4db87b1471c8-4k` kernel.
4. **Mismatch risk.** A wrong image or layout produces a bad profile; a bad
   timer profile can crash the kernel or power off the phone during the run.
   Importing the known-good profile avoided that extra risk.

### If you ever generate a new profile

1. Use the full OTA link or images for the exact build/kernel on the phone.
2. Prefer `vendor_boot.img` on MediaTek if prompted; only skip physical layout
   details if you specifically want a timer-only profile.
3. Before running, inspect the generated `.conf`: confirm
   `release = "<output of uname -r>"` and (for timer) `ghostlock = null`.
4. Import it in Sesame, confirm **Supported / Profile ready / External · timer
   (via Shizuku)**, then run once on a fresh boot.
5. If anything mismatches, stop — do not run a profile built for another kernel.

## If a system update changes the kernel

Any OTA that changes `uname -r` invalidates this profile. After such an update:

- Do not reuse `cph2695-17.0.0.101-timer-5248-sb16.conf` unless its `release`
  still matches.
- Either find a profile measured for the new release or generate one via OTA
  link/local images as above, and treat the first run as unverified until it
  completes cleanly.
