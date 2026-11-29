# Feature inventory

> [中文](FEATURES.md) | **English**

This document explains what this kernel changed, where each feature lives, and how to verify it.
Baseline: Samsung official `SM-A226B_13_Opensource` (Linux 4.14.186, MT6833 / a22x).
Current version: **V29** (SukiSU-Nova 35114 / `builtin@57f6030`; SELinux hiding is provided by
the upstream builtin engine).

```
Layer 0  Samsung stock 4.14.186
Layer 1  SUSFS v2.4.0 (Non-GKI 4.14 port, INLINE_HOOK)      fs/susfs.c + 18 kernel files
Layer 2  SukiSU-Nova builtin@57f6030 / KSU_VERSION 35114    KernelSU/ -> drivers/kernelsu
Layer 3  NoMount v2.3.1 (VFS redirection)                   NoMount/ -> fs/nomount
Layer 4  PathMask 4.14 (LKM)                                pathmask/
Layer 5  upstream builtin SELinux hiding engine (V29)       KernelSU/kernel/feature/selinux_hide*.c
Layer 6  V28 in-tree clean-policydb engine (dormant)        security/selinux/ksu_selinux_hide.h + ss/services.c + selinuxfs.c + hooks.c
Layer 7  built-in Zygisk (NyaZygisk, ksud side) + extension center   manager/ksud + KernelSU/kernel/extension/
```

## 1. SUSFS v2.4.0 (`CONFIG_KSU_SUSFS`)

- Version: `include/linux/susfs.h` → `SUSFS_VERSION "v2.4.0"`, `NON-GKI` for 4.14;
- Implementation: `fs/susfs.c`, `include/linux/susfs.h`, `include/linux/susfs_def.h`;
- Enabled: SUS_PATH, SUS_MOUNT, SUS_KSTAT, SPOOF_UNAME,
  SPOOF_CMDLINE_OR_BOOTCONFIG, OPEN_REDIRECT, SUS_MAP,
  HIDE_KSU_SUSFS_SYMBOLS, PRIORITY_UID_FILTER, ENABLE_LOG;
- the V29 new builtin branch is written against the v2.4.0 ABI; SUSFS cooperates with the
  kernel through `CONFIG_KSU_SUSFS_INLINE_HOOK` (SUSFS itself needs no upgrade);
- userspace interface: `CMD_SUSFS_*` ioctl (`susfs_def.h`), issued by the susfs4ksu module;
  manager 35114 adds the `ksud susfs ...` subcommands (including the sus_path UID filter, etc.).

## 2. SukiSU-Nova (`CONFIG_KSU`, formerly SukiSU-Ultra)

- `KernelSU/` source, `drivers/kernelsu -> ../KernelSU/kernel`;
- Version: v3.0.0-r1 / KSU_VERSION **35114** (pinned by `ci/manager-version.txt`), full version
  string `v3.0.0-r1-35114@a22x`; kernel integration branch `builtin@57f6030`
  (Forgejo: `https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`);
- new builtin branch layout:
  - `core/`: unity build, single translation unit `core/init.o`;
  - `hook/{arm,arm64,lsm}`: new hook layout;
  - `runtime/ksud_integration`: the ksud integration runtime;
  - `preinit/`: the preinit stage;
  - `extension/`: the extension center;
  - `feature/`: new features (selinux_hide, mount_hide, avc_spoof, adb_root, etc.);
- 4.14 ABI adaptations: `ksu_su_compat_enabled` → `static_key_true` (fs/exec.c, fs/open.c,
  fs/stat.c); `ksu_handle_sys_read(fd)` takes one argument (fs/read_write.c); app-uid
  `reboot(0xdeadbeef)` returns `-EINVAL` directly in `supercall/supercall.c`; KPM disabled on
  4.14 (`# CONFIG_KPM is not set`);
- feature IDs: su_compat(0), kernel_umount(1), sulog(2), adb_root(3), selinux_hide(4),
  shell_su_adb_only(6), mount_hide(16), avc_spoof(10003).

## 3. SELinux hiding (V29 upstream builtin engine + dormant V28 engine)

- **Active implementation**: `KernelSU/kernel/feature/selinux_hide.c`, `selinux_hide_arm64.c`,
  `selinux_hide_susfs.c` (shipped by the upstream builtin branch):
  - selinuxfs hooks: takes over `open_handle_status` / `write_op` / `validatetrans` paths;
  - hide list: hiding rules are dispatched by the manager/ksud;
  - fake status page: app-side fake status page (`sequence=0` / `policyload=0` on 4.14);
  - SUSFS cooperation: `selinux_hide_susfs.c` takes over `transaction_ops.write` /
    `/validatetrans` through runtime wrappers (`CONFIG_KSU_SUSFS_INLINE_HOOK`);
- feature switch: `selinux_hide` (ID=4) is controlled by the manager;
- **dormant/rollback path (V28 in-tree clean-policydb engine)**:
  - `security/selinux/ksu_selinux_hide.h`: public interface;
  - `security/selinux/ss/services.c`: clean policydb snapshot / `context_to_sid` /
    `sid_to_context` / `compute_av(seqno=1)`;
  - `security/selinux/selinuxfs.c`: access/context/policy wrappers;
  - `security/selinux/hooks.c`: setprocattr hiding semantics;
  - `ksu_selinux_hide_active()` always returns false — the two engines never run together.

## 4. NoMount v2.3.1 (`CONFIG_NOMOUNT`)

- `NoMount/`, `fs/nomount -> ../NoMount/kernel/src`;
- Version: `NOMOUNT_BASE_VERSION "23"`;
- 2.3.0/2.3.1 features: inode baseline rules, pre-opened backing-file cache, O(1) revalidate,
  readdir concurrency fixes, OOB/UAF fixes, xattr LSM checks, cross-sb proxy inodes, faster boot.

## 5. PathMask 4.14 (`pathmask/`)

- `pathmask.ko`: path hiding;
- `procguard.ko`: process/UID protection;
- built in the same build as the kernel with matching vermagic; KSU module WebUI configuration.

## 6. Built-in Zygisk (NyaZygisk)

- Since manager 35114 a built-in Zygisk implementation ships with ksud; no third-party module
  such as Zygisk Next is needed;
- commands: `ksud zygisk on|off|status|info|switch|modules|config`;
- measured `zygote_injected: true` (64-bit injected), monitor `zygisk-ptrace64`,
  daemon `zygiskd64`; serves modules such as duck-toolbox / hma_oss_zygisk / zygisk_lsposed /
  oh_my_keymint / playintegrityfix;
- on-device verification: `ksud zygisk status` / `ksud zygisk info`.

## 7. Kernel extension center

- Kernel side: `KernelSU/kernel/extension/` (the extension framework + cpu_spoof / umount_paths /
  version_spoof / susfs_extension / dynamic_manager / kpm);
- extension IDs: KPM=0, cpu_spoof=1, umount_paths=2, dynamic_manager=3, susfs=4, version_spoof=5;
- V29 states: cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**;
  dynamic_manager **DISABLED**; KPM **NOT_SUPPORTED** (the V28 remove/disable decision continues);
- commands: `ksud extension list`, `ksud kernel spoof-uname` / `spoof-cpu`.

## 8. KPM (historical note)

- Since V28 KPM has been removed/disabled entirely, and V29 keeps that decision: the kernel has
  `# CONFIG_KPM is not set` and the manager extension center shows `NOT_SUPPORTED`;
- therefore there is no `.kpm` loader / KPatch-Next / kpimg dependency anymore, and
  `strings Image | grep -icE 'kpimg|KernelPatch'` is 0;
- the historical `security/selinux/selinux_hook_kpm/` and selinux_hook KPM were deleted in V28;
  this document no longer maintains their description.

## 9. Build switches and verification

```bash
grep -E 'CONFIG_(KSU|NOMOUNT|KSU_SUSFS_INLINE_HOOK|KALLSYMS)' out/.config
grep -E '^# CONFIG_KPM is not set' out/.config
nm out/vmlinux | grep -E 'ksu_selinux_hide_init|ksu_selinux_hide_running'    # V29 upstream engine
nm out/vmlinux | grep -E 'ksu_selinux_hide_active|ksu_selinux_hide_capture_clean_policy'  # V28 dormant engine
nm out/vmlinux | grep -w nomount_init
strings out/arch/arm64/boot/Image | grep -icE 'kpimg|KernelPatch'   # 0

# on device
su -c 'ksud debug version'      # 35114
su -c 'ksud feature list'
su -c 'ksud extension list'
su -c 'ksud zygisk status'
```
