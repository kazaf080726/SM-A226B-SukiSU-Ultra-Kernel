# SM-A226B Repository master guide

> [中文](REPO-MASTER.md) | **English**

> For whoever takes over maintenance: one page to understand what the repository is, what it consists of, how to build it, how it works at runtime, and what must not be touched.
> [ARCHITECTURE-V12.md](ARCHITECTURE-V12.md) is the function-level audit from the V12/V13 era
> (historical material) with a **V29 architecture changes** section appended; the complete V29
> changes are in [RELEASE-v29.md](RELEASE-v29.en.md).
> Current baseline: **V29** (2026-11-29), kernel 4.14.186 / a22x / SM-A226B,
> SukiSU-Nova `builtin@57f6030` / KSU_VERSION **35114**.

---

## 1. Identity

| Item | Value |
|---|---|
| Repository | `kazaf080726/SM-A226B-SukiSU-Ultra-Kernel` |
| Current baseline | **V29** (2026-11-29), kernel integration branch `builtin@57f6030` |
| Manager / ksud | SukiSU-Nova v3.0.0-r1 (versionCode **35114**, `com.sukisu.nova`) / ksud **35114** (`ksud 3.0.0 (uapi: 6)`) |
| Kernel version string | `v3.0.0-r1-35114@a22x` (produced with `KSU_VERSION_OVERRIDE=35114`) |
| Upstream repository | Forgejo: `https://git.zako.shirkneko.top:20004/shirkneko/SukiSU` (GitHub `SukiSU-Nova/SukiSU-Nova` is a mirror/historical) |
| Branch | `main`; `shield-archive-20261115` is abandoned history (grade C, do not use) |

From V8 onward there is one commit per release; V1–V6 can only be traced through
`docs/CHANGELOG.md` and cannot be diffed. The manager has been named SukiSU-Nova since V14;
since V29 the kernel integration has moved entirely to the upstream new builtin branch.

---

## 2. Provenance

| Component | Upstream | Local changes |
|---|---|---|
| Kernel body | Samsung `SM-A226B_13_Opensource` 4.14.186 | host-file changes + 4.14 ABI adaptations (see the V29 section of ARCHITECTURE-V12.md) |
| KernelSU | SukiSU-Nova `builtin` @ `57f6030` (originally SukiSU-Ultra) | 4.14 ABI adaptations + this repository's mount/version customisations (diff details in the V29 section of ARCHITECTURE-V12.md) |
| NoMount | `maxsteeel/nomount` (v2.3.1) | `kernel/src` byte-for-byte identical |
| SUSFS | NonGKI 4.14 port patches (`patches/`), v2.4.0 | 10 configs + 4.14.186 adaptations + Inline Hook |
| SELinux hiding | upstream builtin engine (`KernelSU/kernel/feature/selinux_hide*.c`) | 4.14 + SUSFS adaptation; the V28 in-house clean-policydb engine is kept dormant (rollback path) |
| PathMask / anti-detection / CI | original to this project | — |

Re-verify upstream identity:

```bash
git clone --depth 1 --branch builtin \
    https://git.zako.shirkneko.top:20004/shirkneko/SukiSU /tmp/k
diff -rq /tmp/k/kernel KernelSU/kernel    # differences should only be this repo's 4.14 adaptations/customisations

git clone --depth 50 https://github.com/maxsteeel/nomount /tmp/n
diff -rq /tmp/n/kernel/src NoMount/kernel/src          # expect 0 lines
```

---

## 3. Directory map

```
arch/arm64/configs/a22x_defconfig   sole config entry (KSU/SUSFS/NOMOUNT/KALLSYMS_ALL; KPM off)
KernelSU/                           built-in SukiSU-Nova (drivers/kernelsu -> ../KernelSU/kernel)
  kernel/core/                      unity build (core/init.c / init.o)
  kernel/hook/{arm,arm64,lsm}/      new hook layout
  kernel/runtime/ksud_integration   the ksud integration runtime
  kernel/extension/                 extension center (cpu_spoof/umount_paths/susfs/version_spoof…; KPM off)
  kernel/feature/                   new features (selinux_hide/mount_hide/avc_spoof/adb_root…)
  kernel/preinit/                   the preinit stage
NoMount/                            built-in NoMount (fs/nomount -> ../NoMount/kernel/src)
pathmask/                           PathMask/procguard LKM source + KSU module config
security/selinux/ksu_selinux_hide.h V28 in-tree SELinux engine interface (dormant/rollback path)
security/selinux/ss/services.c      V28 clean policydb snapshot + answer engine (dormant)
ci/                                 build / package / verify / fetch_toolchain / repro-date / manager-version
anykernel/                          AnyKernel3 template (BLOCK=/dev/block/by-name/boot)
patches/                            port sources and historical patches (not part of the build)
docs/                               BUILD / FEATURES / CHANGELOG / ARCHITECTURE-V12 / RELEASE-v28 / RELEASE-v29 / this file
```

---

## 4. Runtime layers

| Layer | Entry | Key files | Switch |
|---|---|---|---|
| KernelSU | `kernelsu_init()` | `KernelSU/kernel/core/init.c` + `hook/` + `runtime/ksud_integration` | `CONFIG_KSU` |
| SUSFS 2.4.0 | `susfs_init` + `CMD_SUSFS_*` ioctl | `fs/susfs.c` + 16 hosts | `CONFIG_KSU_SUSFS*` + `CONFIG_KSU_SUSFS_INLINE_HOOK` |
| NoMount 2.3.1 | `fs_initcall(nomount_init)` | `NoMount/kernel/src/nomount.c` | `CONFIG_NOMOUNT` |
| PathMask | module load | `pathmask/src/*.c` (kretprobe + kallsyms) | loaded at runtime |
| SELinux hiding (V29) | `ksu_selinux_hide_init()` | `KernelSU/kernel/feature/selinux_hide*.c` (selinuxfs hooks + hide list + fake status) | `CONFIG_KSU` + feature `selinux_hide` (ID=4) |
| V28 SELinux engine (dormant) | `ksu_selinux_hide_capture_clean_policy()` | `security/selinux/ksu_selinux_hide.h`, `ss/services.c`, `selinuxfs.c`, `hooks.c` | `ksu_selinux_hide_active()` always false |
| Kernel extension center | `ksu_extension_*` | `KernelSU/kernel/extension/` (KPM off, the rest available) | manager / `ksud extension` |
| Built-in Zygisk | ksud side | built into manager 35114 (NyaZygisk), no Zygisk Next module needed | `ksud zygisk on/off` |

Runtime self-checks:

```bash
su -c 'ksud debug version'          # Kernel Version: 35114 (ksud 3.0.0, uapi: 6)
su -c 'ksud susfs features'         # 10 items
su -c 'ksud feature list'           # su_compat/kernel_umount/sulog/adb_root/selinux_hide/avc_spoof/shell_su_adb_only/mount_hide
su -c 'ksud extension list'         # cpu_spoof/umount_paths/susfs/version_spoof available, KPM NOT_SUPPORTED
su -c 'ksud zygisk status'          # fully_active / zygote injected
su -c 'lsmod | grep -E "pathmask|procguard"'
su -c 'dmesg | grep -iE "selinux_hide|nomount"'
```

---

## 5. Build and gates

```bash
OUT=/path/to/out bash ci/build.sh       # reproducible build; writes $OUT/build.log and $OUT/ksu-version.txt
OUT=/path/to/out bash ci/package.sh     # AK3 + modules + dist/Image.gz
OUT=/path/to/out bash pathmask/build.sh # PathMask LKM (vermagic must match)
bash ci/verify.sh && bash ci/verify-features.sh && bash ci/verify-log.sh build.log
```

- `ci/build.sh`: sanitizes PATH, pins `KBUILD_BUILD_*`, sets `LOCALVERSION=""`, cleans `generated`
  from the source tree, sets `LDFLAGS_BUILD_ID=`; reads and pins KSU_VERSION from
  `ci/manager-version.txt`.
- `ci/package.sh`: the `KSU_VERSION` in `build-info.txt` is taken from `$OUT/ksu-version.txt`
  (no longer hard-coded); entry mtimes and zip order are fixed.
- Gates: image ≤28 MiB, PathMask vermagic, 65 feature checks, zero `warning:`/`error:` in the
  build log.
- CI: triggered by pushes to `main` / `v*` tags; tag builds automatically publish a Release.

**Note**: the V29 kernel KSU_VERSION is pinned to **35114**, matching the manager versionCode.
The manager versionCode formula is `KSU_VERSION = 30000 + upstream main commit count + 996`
(V29: 30000 + 4118 + 996 = **35114**). For reproducibility `ci/build.sh` prefers the value pinned
in `ci/manager-version.txt` (currently `35114`), passed via `KSU_VERSION_OVERRIDE`; an explicit
environment variable still takes precedence. The full version string is
`v3.0.0-r1-35114@a22x`. The new builtin branch uses a unity build (single translation unit
`core/init.o`) and `-std=gnu17`, and KPM stays disabled (`# CONFIG_KPM is not set`) — see
[BUILD.md](BUILD.en.md) section 11.

---

## 6. Configuration matrix

| Capability | Switch | Dependency |
|---|---|---|
| Root | `CONFIG_KSU=y` | — |
| SUSFS | `CONFIG_KSU_SUSFS` + 9 sub-items + `CONFIG_KSU_SUSFS_INLINE_HOOK` | requires `CONFIG_KSU` |
| NoMount | `CONFIG_NOMOUNT=y` | — |
| SELinux hiding | upstream builtin engine (feature `selinux_hide` ID=4) | `CONFIG_KSU && SECURITY_SELINUX` |
| Kernel extension center | no dedicated config (`extension/`) | `CONFIG_KSU` |
| KPM | **off** (`# CONFIG_KPM is not set`) | manager extension center shows `NOT_SUPPORTED` |

---

## 7. Invariants (must be followed before changing code)

1. Filtering always fails open; `uid < 10000` is never filtered;
2. Never block selinuxfs globally, intercept only by query type;
3. Do not touch `system_server` / `zygote` / `app_zygote` / UID 1000;
4. Do not change the PackageManager database, do not change system apps;
5. Do not reintroduce `a226b_shield` or the LSPosed companion module;
6. Before flashing you must back up boot and read it back to verify;
7. When replacing the boot image, `vbmeta.digest` in `init/main.c` must be updated in sync;
8. When replacing the kernel you must rebuild PathMask (vermagic binding);
9. When updating the KernelSU upstream source you must keep the 4.14 ABI adaptation points:
   `ksu_su_compat_enabled` (`static_key_true`), the single-argument `ksu_handle_sys_read(fd)`,
   and the app-uid `reboot(0xdeadbeef)` supercall guard;
10. The detector UIDs used by the mount-hiding exemptions are resolved dynamically from
    `packages.list` (since V25); do not hard-code them.

---

## 8. Known issues

| Issue | Description |
|---|---|
| git info of `KSU_VERSION_FULL` | `KernelSU/.git` does not exist, so git walks up to this repository's HEAD; V29 pins it with `KSU_VERSION_OVERRIDE=35114` to `v3.0.0-r1-35114@a22x` |
| Offline build version | pinned by `ci/manager-version.txt` (35114); no longer collapses to this repository's commit count |
| KPM | `NOT_SUPPORTED` (continuation of the V28 remove/disable decision) |
| V28 SELinux engine | kept but dormant (`ksu_selinux_hide_active()` always false); rollback path only |
| Luna 1.4.4.7 | flags the user-installed detection tool app `gr.nikolasspyr.integritycheck` (app level, not a kernel issue) |
| Maple / Hunter item counts | change with detector versions (274 / 106 items in V29); judge by ALL CLEAR / 0 high risk |
| `dist/` historical leftovers | shield-era builds were moved to `dist-shield-20261115`; `dist/` only holds the current release artifacts |

---

## 9. Troubleshooting quick reference

| Symptom | Check first |
|---|---|
| Build reports `static_call.h` / `kvcalloc` / `strncpy_from_user_nofault` | whether KernelSU's 4.14 compatibility layer was overwritten |
| Build reports unity-build / `-std` errors | the unity list and `cflags.mk` under `KernelSU/kernel/kbuild-config/` |
| Module fails to load | whether PathMask was rebuilt for the current kernel (vermagic) |
| Boot panic (`ksu_add_shit_to_list` / `ksu_setprocattr_new`) | whether the new builtin engine is fully initialized; the V28 engine must stay dormant (`ksu_selinux_hide_active()` false); roll back with the V28 boot backup if needed |
| Detector reports a mount anomaly | whether the dynamic exemption from `packages.list` resolves that UID (since V25) |
| Manager reports a version mismatch | `ksud debug version` should be **35114**, the APK versionCode should also be **35114**, and the kernel full version should be `v3.0.0-r1-35114@a22x` |
| Zygisk not working | `ksud zygisk status` / `ksud zygisk info`; confirm the manager shows the Zygisk implementation NyaZygisk |
| SELinux hiding errors | `dmesg \| grep -i selinux_hide` (new engine) |

---

## 10. Documentation index

| File | Contents |
|---|---|
| `docs/ARCHITECTURE-V12.md` | V12/V13 full diff, function-level descriptions, A/B fact grades; V29 architecture changes appended |
| `docs/BUILD.md` | dependencies, toolchain, reproducible build, CI, upstream source and version pinning |
| `docs/FEATURES.md` | feature list and verification methods (V29) |
| `docs/CHANGELOG.md` | change log for V1–V29 |
| `docs/RELEASE-v28.md` | V28 release notes (KPM removal + in-tree SELinux engine) |
| `docs/RELEASE-v29.md` | V29 release notes (new builtin branch + NyaZygisk + upstream SELinux engine) |
| `patches/README.md` | port sources and completed items |
