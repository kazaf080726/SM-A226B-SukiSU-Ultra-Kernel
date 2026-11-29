# V29 Release Notes — Major Update

**Date:** 2026-11-29  
**Kernel:** Linux 4.14.186 (Samsung SM-A226B / Galaxy A22 5G)  
**Root:** SukiSU-Nova builtin@57f6030 · KSU_VERSION 35114  
**Manager / ksud:** SukiSU-Nova v3.0.0-r1 (versionCode 35114) / ksud 3.0.0 (uapi: 6)  
**Tag:** `v29`

> [中文](RELEASE-v29.md) | **English**

---

## 1. Why this is a major update

V29 **deep-ports the kernel integration from the old builtin branch (`builtin@4bec532d`)
to the upstream new builtin branch (`builtin@57f6030`)**, and follows manager 35114 in
introducing the **built-in Zygisk (NyaZygisk)** and the **kernel extension center**.
At the same time, the SELinux hiding layer switches to the **engine shipped by the
upstream builtin branch**, while the V28 in-tree clean-policydb engine is kept but
dormant (rollback path). This is an architectural change on both the kernel
integration branch and the hiding engine, not a small patch.

## 2. Version and provenance

| Item | Value |
|---|---|
| Upstream repository | Official Forgejo: `https://git.zako.shirkneko.top:20004/shirkneko/SukiSU` (GitHub `SukiSU-Nova/SukiSU-Nova` is a mirror/historical) |
| Kernel integration branch | `builtin` @ `57f6030` |
| Manager | SukiSU-Nova **v3.0.0-r1** (versionCode **35114**, package `com.sukisu.nova`), built by main-branch CI (commit count 4118 → 35114) |
| Kernel KSU_VERSION | **35114** (`ci/manager-version.txt`); full version string `v3.0.0-r1-35114@a22x` |
| ksud | version **35114** (`ksud 3.0.0 (uapi: 6)`) |
| SUSFS | **v2.4.0** (4.14 port, no upgrade needed; the new builtin branch is written against the v2.4.0 ABI and uses `CONFIG_KSU_SUSFS_INLINE_HOOK`) |
| NoMount / PathMask | NoMount **v2.3.1** / PathMask **v2.8.3** (unchanged) |

## 3. Architecture changes (V29 focus)

### 3.1 Port to the new builtin branch

- **unity build**: the core is compiled as a single translation unit, `core/init.o`;
- new `hook/{arm,arm64,lsm}` directories replacing the old scattered hook layout;
- `runtime/ksud_integration`: the kernel/ksud integration runtime;
- `preinit/`: the preinit stage;
- `extension/`: the extension center (cpu_spoof / umount_paths / susfs / version_spoof, etc.);
- `feature/`: new features (mount_hide, selinux_hide, avc_spoof, adb_root, etc.).

### 3.2 SELinux hiding engine switch

- From V29 the **actual hiding is provided by the upstream builtin branch engine**:
  `KernelSU/kernel/feature/selinux_hide.c` / `selinux_hide_arm64.c` / `selinux_hide_susfs.c`,
  based on selinuxfs hooks + a hide list + a fake status page, adapted to 4.14 + SUSFS;
- cooperation with SUSFS: on 4.14 the kernel uses `CONFIG_KSU_SUSFS_INLINE_HOOK` and the
  engine takes over `transaction_ops.write` / `/validatetrans` through runtime wrappers
  instead of rewriting the sources owned by SUSFS;
- the `selinux_hide` feature switch (ID=4) is still controlled by the manager;
- **the V28 in-tree clean-policydb engine is kept but dormant**:
  `security/selinux/ksu_selinux_hide.h`, `ss/services.c`, `selinuxfs.c`, `hooks.c` remain
  in the tree, `ksu_selinux_hide_active()` always returns false, and the code only serves
  as a rollback path; the two implementations never run at the same time.

### 3.3 4.14 ABI adaptations

- `ksu_su_compat_enabled` becomes `static_key_true` (`fs/exec.c`, `fs/open.c`, `fs/stat.c`);
- `ksu_handle_sys_read(fd)` takes one argument (`fs/read_write.c`);
- the V28 app-uid supercall guard is kept: `KernelSU/kernel/supercall/supercall.c`
  returns `-EINVAL` directly for `reboot(0xdeadbeef)` from `uid >= 10000`.

### 3.4 KPM

The V28 **remove/disable** decision is kept: `# CONFIG_KPM is not set`, and the manager
extension center shows KPM as **NOT_SUPPORTED**; the other extensions remain available
(see below).

## 4. New features

### 4.1 Built-in Zygisk (NyaZygisk)

- No third-party module such as Zygisk Next is needed; it is provided by manager 35114
  and the matching ksud, and the V29 kernel already supports it;
- commands: `ksud zygisk on|off|status|info|switch|modules|config`;
- the manager's "Zygisk implementation" shows `NyaZygisk` (v2.5/v2.6);
- measured: `zygote_injected: true` (64-bit injected), monitor `zygisk-ptrace64`,
  daemon `zygiskd64`; it serves modules such as LSPosed / HMA / OhMyKeymint / PIF.

### 4.2 Kernel extension center

| ID | Extension | V29 state |
|---|---|---|
| 0 | KPM | **NOT_SUPPORTED** |
| 1 | cpu_spoof | AVAILABLE |
| 2 | umount_paths | AVAILABLE |
| 3 | dynamic_manager | DISABLED |
| 4 | susfs | AVAILABLE |
| 5 | version_spoof | AVAILABLE |

### 4.3 New features and commands

- `mount_hide` (feature ID=16): filters the mount view of isolated/app processes,
  natively supported since V29;
- `avc_spoof` (feature ID=10003): natively supported;
- `ksud kernel spoof-uname` / `spoof-cpu`; `ksud susfs ...` (including the sus_path UID
  filter, etc.).

## 5. Boot panic fix log

After the first port, V29 panicked twice in a row at boot (the device booted into TWRP):

1. `ksu_add_shit_to_list`: the hide list was not initialized yet when rules were dispatched;
2. `ksu_setprocattr_new`: the LSM setprocattr path.

Root cause: at that time the hybrid approach of "keeping the V28 in-tree engine + neutering
the new engine" was used, which left the new engine only half-initialized. Fix: after
switching to **fully enabling the new upstream engine with the V28 engine dormant**, boot
became stable again.

Rollback safety: the V28 boot backup is kept at `/data/local/tmp/boot-v28-backup.img`.

## 6. Measured results (SM-A226B, kernel 4.14.186-27218697)

| Item | Result |
|---|---|
| Manager | Working / Built-in / version **35114-6** / kernel full version `v3.0.0-r1-35114@a22x` / SuSFS v2.4.0 (SUSFS Inline Hook) / Zygisk implementation NyaZygisk |
| Built-in Zygisk | `fully_active=true`, monitor `zygisk-ptrace64`, daemon `zygiskd64`, zygote injected (64-bit); modules duck-toolbox / hma_oss_zygisk / zygisk_lsposed / oh_my_keymint / playintegrityfix served normally |
| Maple Ultra 3.0.0 | **Perfect, ALL CLEAR, 274/274, 0 dangerous / 0 suspicious (94.7s)** |
| Hunter 6.72 | **0 high risk** (106 items, 4 not evaluated) |
| Luna 1.4.4.7 | **6/8**; no longer reports "Root environment / KernelSU found"; the only warning is the user-installed detection tool `gr.nikolasspyr.integritycheck` (app level, not a kernel issue) |
| Stability | Boots normally, no panics; V28 boot backup kept |

## 7. Upgrade steps

1. **Back up boot**: use TWRP's backup, or

   ```bash
   dd if=/dev/block/by-name/boot of=/data/local/tmp/boot-v28-backup.img
   ```

2. **Flash the kernel**: flash the V29 AnyKernel3 zip, or flash the Image with
   `ksud boot-kernel` (the repository artifacts include the AK3 zip, `Image.gz` and
   `SHA256SUMS`);
3. **Install manager 35114**: install the `com.sukisu.nova` manager APK
   (v3.0.0-r1 / versionCode 35114) over the old one, and update `/data/adb/ksud` to
   version 35114 (the old ksud may still be running):

   ```bash
   mv /data/adb/ksud /data/adb/ksud.old
   # copy the 35114 ksud to /data/adb/ksud
   chmod 755 /data/adb/ksud
   chcon u:object_r:ksu_file:s0 /data/adb/ksud
   ```

4. **Confirm and enable**: in the manager's settings/home page confirm
   "version 35114-6" and "Zygisk implementation NyaZygisk"; run `ksud zygisk on` to enable
   the built-in Zygisk (if a Zygisk Next module was installed, keep it or switch);
5. **Verify**:

   ```bash
   ksud feature list      # mount_hide / avc_spoof / selinux_hide, etc.
   ksud zygisk status
   ksud extension list
   ```

## 8. Artifacts and verification

- `A226B-SukiSU-SUSFS240-NoMount-20261129.zip` (AnyKernel3 flashable zip)
- `A226B-SukiSU-SUSFS240-NoMount-modules-20261129.zip` (kernel modules, if any)
- `A226B-PathMask-4.14-20261129.zip`
- `Image.gz`
- `SHA256SUMS.txt`

Verify with:

```bash
sha256sum -c SHA256SUMS.txt
```

The `build-info.txt` inside the AK3 package records `KSU_VERSION`, the SUSFS version and
the build timestamp.

## 9. Known items

- KPM: `NOT_SUPPORTED` (continuation of the V28 remove/disable decision; visible in the
  manager extension center);
- Luna flags the user-installed detection tool `gr.nikolasspyr.integritycheck` (app level,
  not a kernel issue);
- Maple / Hunter item counts change with their versions (274 / 106 this time); judge by
  **ALL CLEAR / 0 high risk**;
- the V28 in-tree SELinux engine is kept dormant (rollback path, not active).

## 10. Rollback

- Restore the V28 boot: in a TWRP terminal run

  ```bash
  dd if=/data/local/tmp/boot-v28-backup.img of=/dev/block/by-name/boot
  ```

  and reboot;
- to fully return to the V28 state, reinstall the 35081 manager and update ksud to the
  matching version (kernel, ksud and manager versions must agree).
