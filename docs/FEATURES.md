# 功能清单 / Feature inventory

> 中文 | [English](FEATURES.en.md)

本文件说明这个内核改了什么、每个功能落在哪里、怎么验证。
基线：三星官方 `SM-A226B_13_Opensource`（Linux 4.14.186，MT6833 / a22x）。
当前版本：**V29**（SukiSU-Nova 35114 / `builtin@57f6030`，SELinux 隐藏由上游 builtin 引擎承担）。

```
Layer 0  三星原厂 4.14.186
Layer 1  SUSFS v2.4.0（Non-GKI 4.14 移植，INLINE_HOOK）      fs/susfs.c + 18 个内核文件
Layer 2  SukiSU-Nova builtin@57f6030 / KSU_VERSION 35114     KernelSU/ -> drivers/kernelsu
Layer 3  NoMount v2.3.1（VFS 重定向）                        NoMount/ -> fs/nomount
Layer 4  PathMask 4.14（LKM）                                pathmask/
Layer 5  上游 builtin SELinux 隐藏引擎（V29 生效）           KernelSU/kernel/feature/selinux_hide*.c
Layer 6  V28 in-tree clean-policydb 引擎（休眠/回滚路径）    security/selinux/ksu_selinux_hide.h + ss/services.c + selinuxfs.c + hooks.c
Layer 7  内置 Zygisk（NyaZygisk，ksud 侧）+ 内核扩展中心     manager/ksud + KernelSU/kernel/extension/
```

## 1. SUSFS v2.4.0（`CONFIG_KSU_SUSFS`）

- 版本：`include/linux/susfs.h` → `SUSFS_VERSION "v2.4.0"`，4.14 为 `NON-GKI`；
- 实现：`fs/susfs.c`、`include/linux/susfs.h`、`include/linux/susfs_def.h`；
- 已开启：SUS_PATH、SUS_MOUNT、SUS_KSTAT、SPOOF_UNAME、
  SPOOF_CMDLINE_OR_BOOTCONFIG、OPEN_REDIRECT、SUS_MAP、
  HIDE_KSU_SUSFS_SYMBOLS、PRIORITY_UID_FILTER、ENABLE_LOG；
- V29 新 builtin 分支按 v2.4.0 ABI 编写，SUSFS 通过 `CONFIG_KSU_SUSFS_INLINE_HOOK`
  与内核协作（SUSFS 本身无需升级）；
- 用户态接口：`CMD_SUSFS_*` ioctl（`susfs_def.h`），由 susfs4ksu 模块下发；
  管理器 35114 新增 `ksud susfs ...` 子命令（含 sus_path UID filter 等）。

## 2. SukiSU-Nova（`CONFIG_KSU`，原 SukiSU-Ultra）

- `KernelSU/` 源码，`drivers/kernelsu -> ../KernelSU/kernel`；
- 版本：v3.0.0-r1 / KSU_VERSION **35114**（`ci/manager-version.txt` 固定），
  完整版本串 `v3.0.0-r1-35114@a22x`；内核集成分支 `builtin@57f6030`
  （Forgejo：`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`）；
- 新 builtin 分支结构：
  - `core/`：unity build，单编译单元 `core/init.o`；
  - `hook/{arm,arm64,lsm}`：新 hook 布局；
  - `runtime/ksud_integration`：ksud 集成运行时；
  - `preinit/`：preinit 阶段；
  - `extension/`：扩展中心；
  - `feature/`：新特性（selinux_hide、mount_hide、avc_spoof、adb_root 等）；
- 4.14 ABI 适配：`ksu_su_compat_enabled` → `static_key_true`（fs/exec.c、fs/open.c、
  fs/stat.c）；`ksu_handle_sys_read(fd)` 1 参数（fs/read_write.c）；app-uid
  `reboot(0xdeadbeef)` 在 `supercall/supercall.c` 直接 `-EINVAL`；KPM 在 4.14 关闭
  （`# CONFIG_KPM is not set`）；
- feature ID：su_compat(0)、kernel_umount(1)、sulog(2)、adb_root(3)、selinux_hide(4)、
  shell_su_adb_only(6)、mount_hide(16)、avc_spoof(10003)。

## 3. SELinux 隐藏（V29 上游 builtin 引擎 + V28 休眠引擎）

- **生效实现**：`KernelSU/kernel/feature/selinux_hide.c`、`selinux_hide_arm64.c`、
  `selinux_hide_susfs.c`（上游 builtin 分支自带）：
  - selinuxfs hook：`open_handle_status` / `write_op` / `validatetrans` 等路径接管；
  - hide list：由管理器/ksud 下发隐藏规则；
  - fake status page：App 视角伪状态页（4.14 为 `sequence=0` / `policyload=0`）；
  - 与 SUSFS 协作：`selinux_hide_susfs.c` 通过运行时包装接管
    `transaction_ops.write` / `/validatetrans`（`CONFIG_KSU_SUSFS_INLINE_HOOK`）；
- 特性开关：`selinux_hide`（ID=4）由管理器控制；
- **休眠/回滚路径（V28 in-tree clean-policydb 引擎）**：
  - `security/selinux/ksu_selinux_hide.h`：对外接口；
  - `security/selinux/ss/services.c`：clean policydb 快照 / `context_to_sid` /
    `sid_to_context` / `compute_av(seqno=1)`；
  - `security/selinux/selinuxfs.c`：access/context/policy 包装；
  - `security/selinux/hooks.c`：setprocattr 隐藏语义；
  - `ksu_selinux_hide_active()` 恒返回 false —— 两套引擎不会同时生效。

## 4. NoMount v2.3.1（`CONFIG_NOMOUNT`）

- `NoMount/`，`fs/nomount -> ../NoMount/kernel/src`；
- 版本：`NOMOUNT_BASE_VERSION "23"`；
- 2.3.0/2.3.1 特性：inode 基准规则、预打开 backing file 缓存、O(1) revalidate、
  readdir 并发修复、OOB/UAF 修复、xattr LSM 检查、跨 sb 代理 inode、启动提速。

## 5. PathMask 4.14（`pathmask/`）

- `pathmask.ko`：路径隐藏；
- `procguard.ko`：进程/UID 保护；
- 与内核同一次构建，vermagic 匹配；KSU 模块 WebUI 配置。

## 6. 内置 Zygisk（NyaZygisk）

- 管理器 35114 起内置 Zygisk 实现（ksud 侧），不需要 Zygisk Next 等第三方模块；
- 命令：`ksud zygisk on|off|status|info|switch|modules|config`；
- 实测 `zygote_injected: true`（64 位 injected）、monitor `zygisk-ptrace64`、
  daemon `zygiskd64`，正常服务 duck-toolbox / hma_oss_zygisk / zygisk_lsposed /
  oh_my_keymint / playintegrityfix 等模块；
- 设备端验证：`ksud zygisk status` / `ksud zygisk info`。

## 7. 内核扩展中心

- 内核侧：`KernelSU/kernel/extension/`（extension 框架 + cpu_spoof / umount_paths /
  version_spoof / susfs_extension / dynamic_manager / kpm）；
- 扩展 ID：KPM=0、cpu_spoof=1、umount_paths=2、dynamic_manager=3、susfs=4、version_spoof=5；
- V29 状态：cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**；
  dynamic_manager **DISABLED**；KPM **NOT_SUPPORTED**（V28 移除/关闭决策延续）；
- 命令：`ksud extension list`、`ksud kernel spoof-uname` / `spoof-cpu`。

## 8. KPM（历史说明）

- V28 起 KPM 已整体移除/关闭，V29 保持该决策：内核 `# CONFIG_KPM is not set`，
  管理器扩展中心显示 `NOT_SUPPORTED`；
- 因此不再有 `.kpm` 加载器 / KPatch-Next / kpimg 依赖，镜像中
  `strings Image | grep -icE 'kpimg|KernelPatch'` 为 0；
- 历史 `security/selinux/selinux_hook_kpm/` 与 selinux_hook KPM 已在 V28 删除，
  本文档不再维护其描述。

## 9. 构建开关与验证

```bash
grep -E 'CONFIG_(KSU|NOMOUNT|KSU_SUSFS_INLINE_HOOK|KALLSYMS)' out/.config
grep -E '^# CONFIG_KPM is not set' out/.config
nm out/vmlinux | grep -E 'ksu_selinux_hide_init|ksu_selinux_hide_running'    # V29 上游引擎
nm out/vmlinux | grep -E 'ksu_selinux_hide_active|ksu_selinux_hide_capture_clean_policy'  # V28 休眠引擎
nm out/vmlinux | grep -w nomount_init
strings out/arch/arm64/boot/Image | grep -icE 'kpimg|KernelPatch'   # 0

# 设备端
su -c 'ksud debug version'      # 35114
su -c 'ksud feature list'
su -c 'ksud extension list'
su -c 'ksud zygisk status'
```
