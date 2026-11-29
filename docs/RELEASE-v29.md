# V29 发布说明 — 重大更新（Major Update）

> 中文 | [English](RELEASE-v29.en.md)

**日期：** 2026-11-29  
**内核：** Linux 4.14.186（Samsung SM-A226B / Galaxy A22 5G）  
**Root：** SukiSU-Nova builtin@57f6030 · KSU_VERSION 35114  
**管理器 / ksud：** SukiSU-Nova v3.0.0-r1（versionCode 35114）/ ksud 3.0.0 (uapi: 6)  
**标签：** `v29`

---

## 一、为什么是重大更新

V29 把内核集成从旧 builtin 分支（`builtin@4bec532d`）**深度移植到上游新的 builtin 分支
（`builtin@57f6030`）**，并跟随管理器 35114 引入**内置 Zygisk（NyaZygisk）**与
**内核扩展中心**。同时，SELinux 隐藏层更换为**上游 builtin 分支自带引擎**，V28 的
in-tree clean-policydb 引擎保留但休眠（回滚路径）。这是内核集成分支与隐藏引擎的
双重架构级变更，不是小修补。

## 二、版本与来源

| 项 | 值 |
|---|---|
| 上游仓库 | 官方 Forgejo：`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`（GitHub `SukiSU-Nova/SukiSU-Nova` 为镜像/历史） |
| 内核集成分支 | `builtin` @ `57f6030` |
| 管理器 | SukiSU-Nova **v3.0.0-r1**（versionCode **35114**，包名 `com.sukisu.nova`），由 main 分支 CI 构建（提交数 4118 → 35114） |
| 内核 KSU_VERSION | **35114**（`ci/manager-version.txt`），完整版本串 `v3.0.0-r1-35114@a22x` |
| ksud | **35114** 版（`ksud 3.0.0 (uapi: 6)`） |
| SUSFS | **v2.4.0**（4.14 端口，无需升级；新 builtin 分支按 v2.4.0 ABI 编写，使用 `CONFIG_KSU_SUSFS_INLINE_HOOK`） |
| NoMount / PathMask | NoMount **v2.3.1** / PathMask **v2.8.3**（不变） |

## 三、架构变化（V29 重点）

### 3.1 移植新 builtin 分支

- **unity build**：核心代码编译为单编译单元 `core/init.o`；
- 新 `hook/{arm,arm64,lsm}` 目录，替代旧的分散 hook 布局；
- `runtime/ksud_integration`：内核与 ksud 的集成运行时；
- `preinit/`：preinit 阶段；
- `extension/`：扩展中心（cpu_spoof / umount_paths / susfs / version_spoof 等）；
- `feature/`：新特性（mount_hide、selinux_hide、avc_spoof、adb_root 等）。

### 3.2 SELinux 隐藏引擎更换

- V29 起**实际隐藏由上游 builtin 分支自带引擎承担**：
  `KernelSU/kernel/feature/selinux_hide.c` / `selinux_hide_arm64.c` / `selinux_hide_susfs.c`，
  基于 selinuxfs hook + hide list + fake status page，适配 4.14 + SUSFS；
- 与 SUSFS 的协作：4.14 使用 `CONFIG_KSU_SUSFS_INLINE_HOOK`，引擎以运行时包装接管
  `transaction_ops.write` / `/validatetrans`，不改写 SUSFS 持有的源码；
- `selinux_hide` 特性开关（ID=4）继续由管理器控制；
- **V28 in-tree clean-policydb 引擎保留但休眠**：`security/selinux/ksu_selinux_hide.h`、
  `ss/services.c`、`selinuxfs.c`、`hooks.c` 仍在树内，`ksu_selinux_hide_active()` 恒返回
  false，仅作为回滚路径；两套实现不会同时生效。

### 3.3 4.14 ABI 适配

- `ksu_su_compat_enabled` 改为 `static_key_true`（`fs/exec.c`、`fs/open.c`、`fs/stat.c`）；
- `ksu_handle_sys_read(fd)` 为 1 参数（`fs/read_write.c`）；
- 保留 V28 的 app-uid supercall 防护：`KernelSU/kernel/supercall/supercall.c` 对
  `uid >= 10000` 的 `reboot(0xdeadbeef)` 直接返回 `-EINVAL`。

### 3.4 KPM

保持 V28 的**移除/关闭**决策：`# CONFIG_KPM is not set`，管理器扩展中心显示 KPM
**NOT_SUPPORTED**；其余扩展可用（见下）。

## 四、新功能

### 4.1 内置 Zygisk（NyaZygisk）

- 无需 Zygisk Next 等第三方模块；由管理器 35114 与配套 ksud 提供，V29 内核已支持；
- 命令：`ksud zygisk on|off|status|info|switch|modules|config`；
- 管理器「Zygisk 实现」显示 `NyaZygisk`（v2.5/v2.6）；
- 实测 `zygote_injected: true`（64 位 injected），monitor `zygisk-ptrace64`、
  daemon `zygiskd64`，可服务 LSPosed / HMA / OhMyKeymint / PIF 等模块。

### 4.2 内核扩展中心

| ID | 扩展 | V29 状态 |
|---|---|---|
| 0 | KPM | **NOT_SUPPORTED** |
| 1 | cpu_spoof | AVAILABLE |
| 2 | umount_paths | AVAILABLE |
| 3 | dynamic_manager | DISABLED |
| 4 | susfs | AVAILABLE |
| 5 | version_spoof | AVAILABLE |

### 4.3 新特性与命令

- `mount_hide`（feature ID=16）：过滤 isolated/app 进程的 mount 视图，V29 原生支持；
- `avc_spoof`（feature ID=10003）：原生支持；
- `ksud kernel spoof-uname` / `spoof-cpu`；`ksud susfs ...`（含 sus_path UID filter 等）。

## 五、启动 panic 修复记录

首次移植后，V29 连续两次在开机时 panic（设备进入 TWRP）：

1. `ksu_add_shit_to_list`：规则下发时 hide-list 尚未初始化；
2. `ksu_setprocattr_new`：LSM setprocattr 路径。

根因：当时采用「保留 V28 in-tree 引擎 + 中和新引擎」的混合方案，导致新引擎只初始化了
一半。修复：改为**完整启用新上游引擎、V28 引擎休眠**后，启动恢复稳定。

回滚保障：已保留 V28 boot 备份 `/data/local/tmp/boot-v28-backup.img`。

## 六、实测结果（SM-A226B，内核 4.14.186-27218697）

| 项目 | 结果 |
|---|---|
| 管理器 | 工作中 / Built-in / 版本 **35114-6** / 内核完整版本 `v3.0.0-r1-35114@a22x` / SuSFS v2.4.0 (SUSFS Inline Hook) / Zygisk 实现 NyaZygisk |
| 内置 Zygisk | `fully_active=true`，monitor `zygisk-ptrace64`、daemon `zygiskd64`、zygote injected（64 位）；正常服务模块 duck-toolbox / hma_oss_zygisk / zygisk_lsposed / oh_my_keymint / playintegrityfix |
| Maple Ultra 3.0.0 | **完美 ALL CLEAR，274/274，0 危险 0 可疑（94.7s）** |
| Hunter 6.72 | **高风险 0**（106 项，未评估 4） |
| Luna 1.4.4.7 | **6/8**；不再报「Root环境/发现KernelSU」；唯一提示为用户已安装的检测工具 `gr.nikolasspyr.integritycheck`（应用层，不是内核问题） |
| 稳定性 | 正常开机，无 panic；V28 boot 备份保留 |

## 七、升级步骤

1. **备份 boot**：TWRP 中备份，或

   ```bash
   dd if=/dev/block/by-name/boot of=/data/local/tmp/boot-v28-backup.img
   ```

2. **刷入内核**：刷 V29 的 AK3 zip，或用 `ksud boot-kernel` 方式刷入 Image
   （仓库产物含 AK3 / Image.gz / SHA256SUMS）；
3. **安装管理器 35114**：覆盖安装 `com.sukisu.nova` 管理器 APK
   （v3.0.0-r1 / versionCode 35114），并把 `/data/adb/ksud` 更新到 35114 版
   （旧 ksud 可能在运行）：

   ```bash
   mv /data/adb/ksud /data/adb/ksud.old
   # 把 35114 版 ksud 复制到 /data/adb/ksud
   chmod 755 /data/adb/ksud
   chcon u:object_r:ksu_file:s0 /data/adb/ksud
   ```

4. **确认与启用**：管理器 → 设置/首页确认「版本 35114-6」「Zygisk 实现 NyaZygisk」；
   `ksud zygisk on` 启用内置 Zygisk（若原来装了 Zygisk Next 模块，可保留或切换）；
5. **验证**：

   ```bash
   ksud feature list      # mount_hide / avc_spoof / selinux_hide 等
   ksud zygisk status
   ksud extension list
   ```

## 八、产物与校验

- `A226B-SukiSU-SUSFS240-NoMount-20261129.zip`（AnyKernel3 卡刷包）
- `A226B-SukiSU-SUSFS240-NoMount-modules-20261129.zip`（内核模块包，如有）
- `A226B-PathMask-4.14-20261129.zip`
- `Image.gz`
- `SHA256SUMS.txt`

校验方式：

```bash
sha256sum -c SHA256SUMS.txt
```

AK3 包内 `build-info.txt` 记录 `KSU_VERSION`、SUSFS 版本与构建时间。

## 九、已知项

- KPM：`NOT_SUPPORTED`（V28 移除/关闭决策的延续，管理器扩展中心可见）；
- Luna 会标记用户已安装的检测工具应用 `gr.nikolasspyr.integritycheck`（属应用层，
  不是内核问题）；
- Maple / Hunter 新版条目数会随版本变化（本次 274 / 106 项），以 **ALL CLEAR / 0 高危**
  为准；
- V28 in-tree SELinux 引擎休眠保留（回滚路径，当前不生效）。

## 十、回滚

- 恢复 V28 boot：TWRP 终端执行

  ```bash
  dd if=/data/local/tmp/boot-v28-backup.img of=/dev/block/by-name/boot
  ```

  重启即可；
- 如需完全回到 V28 状态，再覆盖安装 35081 版管理器并同步更新 ksud
  （内核、ksud、管理器三者版本必须一致）。
