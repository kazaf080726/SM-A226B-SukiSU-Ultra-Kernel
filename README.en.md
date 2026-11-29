# SM-A226B-SukiSU-Ultra-Kernel

> ## ⬆ Major Update: V29 — 2026-11-29
> **The kernel integration is deep-ported to the upstream new builtin branch
> (`builtin@57f6030`)**, and SukiSU-Nova moves to **v3.0.0-r1 / KSU_VERSION 35114**.
> SELinux hiding is now provided by the **upstream builtin engine**; the V28 in-tree
> clean-policydb engine is kept but dormant (rollback path).
> New: **built-in Zygisk (NyaZygisk)** and the **kernel extension center**.
> Measured: Maple Ultra **ALL CLEAR (274/274)**, Hunter 6.72 **0 high risk**,
> Luna 1.4.4.7 **6/8**.
> See [CHANGELOG V29](docs/CHANGELOG.en.md) / [release notes](docs/RELEASE-v29.en.md).

[![Build kernel](https://github.com/kazaf080726/SM-A226B-SukiSU-Ultra-Kernel/actions/workflows/build.yml/badge.svg)](https://github.com/kazaf080726/SM-A226B-SukiSU-Ultra-Kernel/actions/workflows/build.yml)

> Samsung Galaxy A22 5G (SM-A226B / a22x / MediaTek MT6833), Linux 4.14.186
> kernel source and flashable builds
>
> **Kernel-level root: SukiSU-Nova** (formerly SukiSU-Ultra; builtin@57f6030,
> v3.0.0-r1 / KSU_VERSION 35114, full version string `v3.0.0-r1-35114@a22x`)
>
> 🌐 [中文](README.md) | **English**

This repository contains the **complete kernel source for the SM-A226B** (based on
Samsung's official `SM-A226B_13_Opensource` drop) with SukiSU-Nova, SUSFS,
NoMount and PathMask integrated. Starting with V29 the kernel tracks the upstream
new builtin branch; SELinux hiding is provided by the **upstream builtin engine**
(the V28 in-tree engine is kept dormant as a rollback path) and the kernel supports
the **built-in Zygisk (NyaZygisk)**; KPM remains removed/disabled.

All source code and build artifacts are permanently free and public: build it,
modify it, redistribute it (under the GPL terms of each component).

---

## 1. Current version (V29 · Major Update)

| Component | Version / notes |
|---|---|
| Kernel | Linux 4.14.186, Samsung `SM-A226B_13_Opensource` |
| Root | SukiSU-Nova `builtin@57f6030` (formerly SukiSU-Ultra), v3.0.0-r1, KSU_VERSION **35114** (overridden at build time to match the manager); full version string `v3.0.0-r1-35114@a22x` |
| Manager / ksud | SukiSU-Nova **v3.0.0-r1** (versionCode **35114**, package `com.sukisu.nova`) / **ksud 35114** (`ksud 3.0.0 (uapi: 6)`) |
| SUSFS | **v2.4.0** (Non-GKI 4.14 port, `CONFIG_KSU_SUSFS_INLINE_HOOK`) |
| NoMount | **v2.3.1** (built into the kernel driver) |
| PathMask | 4.14 port (`pathmask.ko` + `procguard.ko`, KSU module) |
| SELinux hiding | **Upstream builtin engine (V29)**: selinuxfs hooks + hide list + fake status page, adapted to 4.14+SUSFS; the V28 in-tree clean-policydb engine is **kept but dormant** (rollback path) |
| Built-in Zygisk | **NyaZygisk** (built into ksud, no Zygisk Next module needed) |
| Kernel extensions | Extension center: cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**, dynamic_manager DISABLED, KPM **NOT_SUPPORTED** |
| Anti-detection | upstream SELinux hiding engine, app-side fake status, `mount_hide` (16) / `avc_spoof` (10003), app-uid supercall isolation |
| KernelPatch / kpimg | **None** (zero traces, the KPatch-Next module is not needed) |

The device has only a `boot` partition (no `init_boot`); AnyKernel3 writes to
`/dev/block/by-name/boot` with `do.devicecheck=0`.

---

## 2. Version history (Releases)

| Version | Highlights | Result |
|---|---|---|
| **V1** | Initial integration of SukiSU + SUSFS 2.4.0 + NoMount 2.2.0 + PathMask | Boots |
| **V2** | Fixed the SukiSU manager "hide SELinux modifications" toggle on 4.14; shipped KPM (kpimg) and standard builds | Boots; NativeCheck reported `FolkPatch/APatch` + `SELinux Policy` |
| **V3** | Removed KPatch-Next / kpimg completely | `FolkPatch/APatch` gone, `SELinux Policy` remained |
| **V4** | Status spoofing (sequence=4 / policyload=1) + always-on native SELinux filter layer | Prepared the way for the V5 clean-policy engine |
| **V5** | selinux_hook 1.1.6.1 compiled in from full source, 12 hooks wired, clean-policy snapshot/redirect | `SELinux Policy` gone; `FolkPatch/APatch` intermittently returned |
| **V6** | Fixed the fixed-response fingerprint of `/sys/fs/selinux/access` (KPM + native filter) | **Both false positives gone, fully functional** |
| **V7** | NoMount 2.2.0 → **2.3.0** (inode rules, pre-opened cache, OOB/UAF fixes, hardening, faster boot) | Stable baseline |
| **V8** | zram `is_bdev_avail()` NULL bdev fix; PathMask 4.14 write hook `SyS_*` adaptation | Fixed random reboots |
| **V9** | Hide stock metadata/cache/efs/omr and loop5 mounts from app UIDs | XiaoGu MountInfo/Loop passed |
| **V10** | Keep the full mount view for 春秋 (UID 10296), fixing the "mount gap" | NativeCheck passed |
| **V11** | Inject `androidboot.vbmeta.digest` in `init/main.c` | Bootloader/TEE risk items gone |
| **V12** | Exclude Hunter (UID 10272) from mount hiding | Hunter red screen gone |
| **V13** | Rebuild only: KSU version advanced to **41183** with upstream main, same source as V12; added full repo audit and overview docs | Previous release |
| **V14** | SukiSU renamed **SukiSU-Nova**: builtin source upgraded to `builtin@4bec532d`, package renamed `com.sukisu.nova`, version string `v3.0.0`; all five 4.14 compatibility changes kept | Previous release |
| **V15** | SUSFS 4.14 patches synced upstream (SUS_PATH `i_state` fixes); kernel version formula aligned with the manager, outputs **35040** | Previous release |
| **V16** | NoMount upgraded to **2.3.1** (KEYS select, export_operations proxy, boot optimisation); version aligned to manager **35049** | Previous release |
| **V17** | AVC log spoofing enabled by default in the kernel (manager independent); version aligned to 35061 | Previous release |
| **V18** | Added the KSU `avc_spoof` feature (ID 10003) so the manager can toggle AVC spoofing | Previous release |
| **V19** | Fixed the 春秋 "mount gap": UID becomes 10265/10267 after a reset, exemption table updated | Previous release |
| **V20** | NoMount synced to upstream 6849f00 (virtual backing path resolution); manager r1 (version still 35061) | Previous release |
| **V21** | Aligned to Telegram-channel manager 35070 (source unchanged, version only) | Previous release |
| **V22** | Aligned to Telegram-channel manager 35073 (source unchanged, version only) | Previous release |
| **V23** | Aligned to manager 35081 (translation commits, source unchanged, version only) | Previous release |
| **V25** | Kernel-level dynamic mount exemption: parse `packages.list` for the current 春秋/Hunter UIDs, fixing the post-reset "mount gap" | Previous release |
| **V26** | Fix kernel panic caused by the selinux_hook clean-policy redirect for the "app UID + root domain" combination | Previous release |
| **V27** | Align SELinux hiding with stock: status page back to 0/0, app-side fake status page, remove the clean-policy redirect | Previous release |
| **V28** | Remove KPM, build LKM-equivalent SELinux hiding in-tree (clean policydb snapshot + self-answered access/context + policy blob + setprocattr semantics) | Previous release |
| **V29** | Deep-port to the upstream new builtin branch (`builtin@57f6030`): SukiSU-Nova 35114, built-in Zygisk (NyaZygisk), kernel extension center; SELinux hiding switches to the upstream builtin engine while the V28 engine stays dormant | **Current recommended release** |

Every release ships its own flashable package and update notes.

> The V7 AnyKernel3 package was verified on a real SM-A226B and boots normally.

---

## 3. Feature overview

### 3.1 SukiSU-Nova (`CONFIG_KSU`, formerly SukiSU-Ultra)
- Kernel integration branch: upstream official Forgejo `builtin@57f6030`
  (`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`; GitHub
  `SukiSU-Nova/SukiSU-Nova` is a mirror/historical);
- Manager **v3.0.0-r1** (versionCode **35114**, package `com.sukisu.nova`; the old
  Ultra package is no longer recognised); kernel KSU_VERSION **35114**
  (`ci/manager-version.txt`), full version string `v3.0.0-r1-35114@a22x`;
- Source lives in `KernelSU/`; `drivers/kernelsu -> ../KernelSU/kernel`. New builtin
  branch layout: `core/` (unity build, single translation unit `core/init.o`),
  `hook/{arm,arm64,lsm}`, `runtime/ksud_integration`, `preinit/`, `extension/`
  (extension center), `feature/` (new features);
- 4.14 ABI adaptations: `ksu_su_compat_enabled` becomes `static_key_true`
  (`fs/exec.c`, `fs/open.c`, `fs/stat.c`), `ksu_handle_sys_read(fd)` takes one
  argument (`fs/read_write.c`), and the app-uid `reboot(0xdeadbeef)` supercall guard
  is kept (`supercall/supercall.c` returns `-EINVAL` for uid≥10000);
- 4.14 compatibility layer: `static_call.h` version guards, `ksu_kvcalloc`,
  `strncpy_from_user_nofault` aliases, KPM disabled on 4.14
  (`# CONFIG_KPM is not set`).

### 3.2 SUSFS v2.4.0 (`CONFIG_KSU_SUSFS`)
- `fs/susfs.c` + `include/linux/susfs.h` + `include/linux/susfs_def.h`;
- 18 kernel files merged (NonGKI 4.14 port + BakaSU 4.14.186 fixes);
- Enabled: SUS_PATH, SUS_MOUNT, SUS_KSTAT, SPOOF_UNAME, SPOOF_CMDLINE,
  OPEN_REDIRECT, SUS_MAP, HIDE_KSU_SUSFS_SYMBOLS, PRIORITY_UID_FILTER, ENABLE_LOG;
- the V29 new builtin branch is written against the v2.4.0 ABI and uses
  `CONFIG_KSU_SUSFS_INLINE_HOOK`.

### 3.3 NoMount v2.3.1 (`CONFIG_NOMOUNT`)
- Source lives in `NoMount/`; `fs/nomount -> ../NoMount/kernel/src`, built-in driver;
- 2.3.0/2.3.1: inode baseline rules, pre-opened backing-file cache, O(1) revalidate,
  readdir concurrency fixes, OOB/UAF fixes, xattr LSM checks, cross-sb proxy inodes,
  boot-time speedups.

### 3.4 PathMask 4.14
- `pathmask/`: `pathmask.ko` + `procguard.ko`, KSU module WebUI to configure hidden
  paths / UIDs;
- Built in the same pass as the kernel, vermagic matches.

### 3.5 SELinux hiding (V29 upstream builtin engine)
- From V29 the actual hiding is provided by the **engine shipped with the upstream
  new builtin branch**: `KernelSU/kernel/feature/selinux_hide.c` /
  `selinux_hide_arm64.c` / `selinux_hide_susfs.c` (selinuxfs hooks + hide list +
  fake status page, adapted to 4.14 + SUSFS);
- cooperation with SUSFS: on 4.14 the kernel uses
  `CONFIG_KSU_SUSFS_INLINE_HOOK`; the engine takes over
  `transaction_ops.write` / `/validatetrans` through runtime wrappers instead of
  rewriting the sources owned by SUSFS;
- the `selinux_hide` feature switch (ID=4) is still controlled by the manager;
- **the V28 in-tree clean-policydb engine is kept but dormant**:
  `security/selinux/ksu_selinux_hide.h`, `ss/services.c`, `selinuxfs.c`, `hooks.c`
  remain in the tree, `ksu_selinux_hide_active()` always returns false, and the code
  only serves as a rollback path; the two implementations never run at the same time.

### 3.6 Anti-detection details
- **SELinux hiding engine**: the upstream builtin engine keeps a hide list and
  answers selinuxfs queries, hidden types return `EINVAL`; app-side fake status page
  on 4.14 shows `1 0 1 0 1` while root/the manager read the real page;
- **mount_hide (feature ID=16)**: filters the mount view of isolated/app processes,
  natively supported since V29;
- **avc_spoof (feature ID=10003)**: AVC log spoofing enabled by default in the
  kernel, toggleable from the manager;
- **supercall isolation**: `KernelSU/kernel/supercall/supercall.c` returns `-EINVAL`
  directly for `reboot(0xdeadbeef)` from uid≥10000, making app-side calls
  indistinguishable from stock and avoiding APatch/KernelSU timing/trait detection.

### 3.7 Built-in Zygisk (NyaZygisk)
- Since manager 35114 a built-in Zygisk implementation is included; no third-party
  module such as Zygisk Next is needed;
- commands: `ksud zygisk on|off|status|info|switch|modules|config`;
- measured `zygote_injected: true` (64-bit injected), monitor `zygisk-ptrace64`,
  daemon `zygiskd64`; serves modules such as LSPosed / HMA / OhMyKeymint / PIF;
- the manager's "Zygisk implementation" shows `NyaZygisk` (v2.5/v2.6); an existing
  Zygisk Next module can be kept or switched.

### 3.8 Kernel extension center
- The extension center connects manager 35114 with the kernel `extension/` code;
  `ksud extension list` shows the state;
- extension IDs: KPM=0, cpu_spoof=1, umount_paths=2, dynamic_manager=3, susfs=4,
  version_spoof=5;
- V29 states: cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**,
  dynamic_manager **DISABLED**, KPM **NOT_SUPPORTED** (the V28 remove/disable
  decision continues);
- new commands: `ksud kernel spoof-uname` / `spoof-cpu`; `ksud susfs ...`
  (including the sus_path UID filter, etc.).

---

## 4. Repository layout

```
.
├── arch/arm64/configs/a22x_defconfig   # default configuration
├── KernelSU/                           # SukiSU-Nova source (builtin@57f6030)
│   └── kernel/{core,hook,runtime,preinit,extension,feature}/  # unity build / new hooks / extension center
├── KernelSU/kernel/feature/selinux_hide*.c  # V29 upstream SELinux hiding engine (active)
├── NoMount/                            # NoMount v2.3.1 (kernel + module)
├── pathmask/                           # PathMask 4.14 LKM and KSU module
├── security/selinux/ksu_selinux_hide.h # V28 in-kernel SELinux hiding interface (kept dormant)
├── security/selinux/ss/services.c      # V28 clean policydb snapshot + answer engine (kept dormant)
├── security/selinux/selinuxfs.c        # V28 access/context/policy wrappers (kept dormant)
├── security/selinux/hooks.c            # V28 setprocattr hiding semantics (kept dormant)
├── security/selinux/ss/status.c        # status page (stock values + app fake page)
├── anykernel/                          # AnyKernel3 template
├── ci/                                 # build/package scripts (manager-version.txt = 35114)
├── docs/                               # build, features, changelog, architecture, repo overview, release notes
└── out/                                # build output (not committed)
```

`drivers/kernelsu` and `fs/nomount` are symlinks into the two subprojects above.

---

## 5. Building (WSL / Ubuntu)

Dependencies:

```bash
sudo apt-get update
sudo apt-get install -y build-essential bc bison flex libssl-dev libelf-dev \
    lz4 device-tree-compiler python3 zip unzip cpio rsync curl git zlib1g-dev
```

Toolchain (AOSP clang-r383902 + GCC 4.9 binutils):

```bash
bash ci/fetch_toolchain.sh          # downloads to ./toolchain (~330 MB)
```

Build:

```bash
export ARCH=arm64
export PATH="$PWD/toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PWD/toolchain/clang/host/linux-x86/clang-r383902/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-androidkernel-
export CLANG_TRIPLE=aarch64-linux-gnu-

make O=out a22x_defconfig
make O=out -j"$(nproc)" KCFLAGS=-w \
     CONFIG_SECTION_MISMATCH_WARN_ONLY=y LDFLAGS_BUILD_ID=
```

Artifacts: `out/arch/arm64/boot/Image`, `Image.gz`.

Or simply:

```bash
bash ci/build.sh      # reproducible build
bash ci/package.sh    # produces dist/A226B-...zip (AnyKernel3)
bash pathmask/build.sh
```

Optional: ccache to speed up repeated builds (only reuses translation units with
identical inputs):

```bash
export USE_CCACHE=1
bash ci/build.sh
```

---

## 6. Flashing and upgrading (V29)

1. **Back up boot first**: TWRP → Backup → Boot, or
   `dd if=/dev/block/by-name/boot of=/data/local/tmp/boot-v28-backup.img`;
2. **Flash the kernel**: TWRP → Install → flash the V29 `A226B-...zip`
   (AK3, `do.devicecheck=0`), or flash the `Image` with `ksud boot-kernel`
   (the repository artifacts include the AK3 zip, `Image.gz` and `SHA256SUMS`);
3. **Install manager 35114**: install the **SukiSU-Nova v3.0.0-r1** manager APK
   (versionCode **35114**, package `com.sukisu.nova`) over the old one; the old
   `com.sukisu.ultra` package is no longer needed;
4. **Update ksud**: replace `/data/adb/ksud` with the 35114 build (the old ksud may
   still be running):

   ```bash
   mv /data/adb/ksud /data/adb/ksud.old
   # copy the 35114 ksud to /data/adb/ksud
   chmod 755 /data/adb/ksud
   chcon u:object_r:ksu_file:s0 /data/adb/ksud
   ```

5. **Confirm**: in the manager's home/settings page confirm "version 35114-6" and
   "Zygisk implementation NyaZygisk"; run `ksud zygisk on` to enable the built-in
   Zygisk; if you need path hiding, flash `A226B-PathMask-4.14.zip` and configure it
   in the KSU manager.

> This device has no `init_boot`; never flash a partition other than `boot`. See
> [RELEASE-v29](docs/RELEASE-v29.en.md) for the full instructions.

---

## 7. Verification

```bash
# build time
grep -E 'CONFIG_(KSU|NOMOUNT|KSU_SUSFS_INLINE_HOOK)=' out/.config
nm out/vmlinux | grep -E 'ksu_selinux_hide_init|ksu_selinux_hide_running'   # V29 upstream engine
nm out/vmlinux | grep -E 'ksu_selinux_hide_active|ksu_selinux_hide_capture_clean_policy'  # V28 dormant engine
nm out/vmlinux | grep -E 'kp_hook_before|selinux_hook_kpm_builtin_init' && echo LEGACY || echo "KPM removed"

# full feature check (same script as CI, 65 checks)
bash ci/verify-features.sh

# CI build log must have zero warnings / errors
bash ci/verify-log.sh build.log

# on device
su -c 'ksud debug version'    # 35114
su -c 'ksud feature list'     # mount_hide / avc_spoof / selinux_hide, etc.
su -c 'ksud extension list'
su -c 'ksud zygisk status'
dmesg | grep -i selinux_hide
dmesg | grep -i nomount
```

---

## 8. Languages / Translations

Documentation is bilingual (Chinese is the primary language):

| Chinese | English |
|---|---|
| [README.md](README.md) | [README.en.md](README.en.md) |
| [docs/CHANGELOG.md](docs/CHANGELOG.md) | [docs/CHANGELOG.en.md](docs/CHANGELOG.en.md) |
| [docs/ARCHITECTURE-V12.md](docs/ARCHITECTURE-V12.md) | [docs/ARCHITECTURE-V12.en.md](docs/ARCHITECTURE-V12.en.md) |
| [docs/REPO-MASTER.md](docs/REPO-MASTER.md) | [docs/REPO-MASTER.en.md](docs/REPO-MASTER.en.md) |
| [docs/BUILD.md](docs/BUILD.md) | [docs/BUILD.en.md](docs/BUILD.en.md) |
| [docs/FEATURES.md](docs/FEATURES.md) | [docs/FEATURES.en.md](docs/FEATURES.en.md) |
| [docs/RELEASE-v28.md](docs/RELEASE-v28.md) | [docs/RELEASE-v28.en.md](docs/RELEASE-v28.en.md) |
| [docs/RELEASE-v29.md](docs/RELEASE-v29.md) | [docs/RELEASE-v29.en.md](docs/RELEASE-v29.en.md) |
| [NOTICE.md](NOTICE.md) | [NOTICE.en.md](NOTICE.en.md) |
| [pathmask/README.md](pathmask/README.md) | [pathmask/README.en.md](pathmask/README.en.md) |
| [patches/README.md](patches/README.md) | [patches/README.en.md](patches/README.en.md) |

GitHub Releases contain both Chinese and English notes; the NoMount module WebUI
ships its own `en.json` / `zh.json` (and more) locales.

---

## 9. License and credits

- Samsung 4.14.186 kernel source: GPL-2.0;
- SukiSU-Nova: GPL-2.0; SUSFS: GPL-2.0; NoMount: GPL-2.0; PathMask: GPL-2.0;
  AnyKernel3: see upstream.
- Full third-party notices: [NOTICE.md](NOTICE.md) / [NOTICE.en.md](NOTICE.en.md).

This project is free and public: no paid builds, no paywall. Flashing is at your
own risk.
