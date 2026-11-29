# Integration notes

> [中文](README.md) | **English**

This repository is based on `Kernel.tar.gz` from Samsung's official
`SM-A226B_13_Opensource` package (Linux 4.14.186, MT6833, `a22x_defconfig`).

Changes relative to the stock source fall into three parts:

## 0. Current state (V29)

This directory documents the **historical porting sources**. The actual component
versions of the current repository are defined by the defconfig and by
`docs/ARCHITECTURE-V12.md` (and its English version; see the V29 section at the end):

| Component | Current version |
|---|---|
| SukiSU-Nova | upstream `builtin@57f6030` (Forgejo), KSU_VERSION **35114** (overridden at build time, matches the manager) |
| SUSFS | v2.4.0 (all 10 features enabled; cooperates with the kernel through `CONFIG_KSU_SUSFS_INLINE_HOOK`) |
| NoMount | v2.3.1 (NOMOUNT_BASE_VERSION 23) |
| SELinux hiding | **V29 upstream builtin engine** (`KernelSU/kernel/feature/selinux_hide*.c`: selinuxfs hooks + hide list + fake status); the V28 in-tree clean-policydb engine is kept but dormant (rollback path) |
| Built-in Zygisk | NyaZygisk (manager 35114 / ksud side, no Zygisk Next needed) |
| PathMask | 4.14 port (LKM) |

## 1. SUSFS (4.14 Non-GKI port, baseline patch v2.3.0, now v2.4.0)

The baseline patch comes from (GPL-2.0):

- https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd
  file: `Patches/Patch/susfs_patch_to_4.14.patch` (SUSFS v2.3.0)
- that patch is a deep 4.14 port of simonpunk's `gki-android12-5.10` branch

How it was applied: `patch -p1 < susfs_patch_to_4.14.patch` in the 4.14.186 source
root, then the rejected hunks in four files (fs/notify/fdinfo.c,
fs/proc/task_mmu.c, fs/super.c, fs/namespace.c) were adapted to 4.14.186.

## 2. KernelSU/BakaSU inline hooks

Using the same project's `Patches/susfs_inline_hook_patches.sh` (SUSFS v2.3
version), the hooks required by BakaSU were added to:

- fs/exec.c            ksu_handle_execveat / _sucompat / post
- fs/open.c            ksu_handle_faccessat
- fs/read_write.c      ksu_handle_sys_read
- fs/stat.c            ksu_handle_stat / ksu_handle_vfs_fstat
- fs/namei.c           export filename_lookup
- drivers/input/input.c ksu_handle_input_handle_event
- kernel/reboot.c      ksu_handle_sys_reboot
- security/selinux/hooks.c  allow init -> su domain

Additional manual edits:

- kernel/sys.c: `ksu_handle_setresuid()` hook (the script skipped it because
  `drivers/kernelsu` was not cloned at that time);
- fs/read_write.c: BakaSU's `ksu_handle_sys_read()` takes three arguments, so the
  call site passes `&buf, &count`;
- fs/proc/task_mmu.c: `return 0` in a void function changed to `return`;
- fs/notify/fdinfo.c: `mask` declaration moved to the top of the function (C does
  not allow declarations after a label).

> Note: since V29 the kernel integration uses the upstream new builtin branch; the 4.14 ABI
> adaptation points are documented in the V29 section of `docs/ARCHITECTURE-V12.md` and in
> [RELEASE-v29](../docs/RELEASE-v29.en.md): `ksu_su_compat_enabled` is a `static_key_true`,
> `ksu_handle_sys_read(fd)` takes one argument, and the app-uid `reboot(0xdeadbeef)` supercall
> guard is kept.

## 3. NoMount v2.3.1

Integrated through upstream's `kernel/setup.sh`:
`fs/nomount -> ../NoMount/kernel/src`, with `CONFIG_NOMOUNT` added to `fs/Kconfig`
and `fs/Makefile`.

## 4. defconfig

Appended to `arch/arm64/configs/a22x_defconfig`:

```
CONFIG_KSU=y
CONFIG_KSU_SUSFS=y
CONFIG_KSU_SUSFS_SUS_PATH=y
CONFIG_KSU_SUSFS_SUS_MOUNT=y
CONFIG_KSU_SUSFS_SUS_KSTAT=y
CONFIG_KSU_SUSFS_SPOOF_UNAME=y
CONFIG_KSU_SUSFS_ENABLE_LOG=y
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y
CONFIG_KSU_SUSFS_OPEN_REDIRECT=y
CONFIG_KSU_SUSFS_SUS_MAP=y
CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y
CONFIG_KSU_SUSFS_INLINE_HOOK=y
CONFIG_NOMOUNT=y
# CONFIG_KPM is not set
```

## Follow-ups completed

- priority UID filter: **enabled since V12**
  (`CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y`, `susfs_is_priority_uid_filtered()`
  wired into `getpriority/setpriority/ioprio`);
- policy-level SELinux hiding: handled by the in-kernel LKM-equivalent engine since V28;
  **since V29 it is handled by the upstream builtin engine**
  (`KernelSU/kernel/feature/selinux_hide*.c`), while the V28 engine
  (`security/selinux/ksu_selinux_hide.h` + `ss/services.c` + `selinuxfs.c` + `hooks.c`)
  is kept dormant as a rollback path; the `selinux_hide` feature switch (ID=4) is controlled
  by the manager;
- KPM: removed/disabled since V28 and kept that way in V29 (the manager extension center
  shows `NOT_SUPPORTED`).

All other path/mount/stat/maps/uname/cmdline/open_redirect/AVC log hiding remains
active.
