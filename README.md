# SM-A226B-SukiSU-Ultra-Kernel

> ## ⬆ 重大更新（Major Update）：V29 — 2026-11-29
> **内核深度移植到上游新 builtin 分支（builtin@57f6030）**，SukiSU-Nova 升级到
> **v3.0.0-r1 / KSU_VERSION 35114**；SELinux 隐藏改由**上游 builtin 自带引擎**承担，
> V28 的 in-tree clean-policydb 引擎保留但休眠（回滚路径）。
> 新增**内置 Zygisk（NyaZygisk）**与**内核扩展中心**。
> 实测：Maple Ultra **ALL CLEAR（274/274）**、Hunter 6.72 **高风险 0**、Luna 1.4.4.7 **6/8**。
> 详见 [CHANGELOG V29](docs/CHANGELOG.md) / [发布说明](docs/RELEASE-v29.md)。

[![Build kernel](https://github.com/kazaf080726/SM-A226B-SukiSU-Ultra-Kernel/actions/workflows/build.yml/badge.svg)](https://github.com/kazaf080726/SM-A226B-SukiSU-Ultra-Kernel/actions/workflows/build.yml)

> Samsung Galaxy A22 5G（SM-A226B / a22x / MediaTek MT6833）Linux 4.14.186 内核源码与卡刷包
>
> **内核级 Root：SukiSU-Nova**（原 SukiSU-Ultra；builtin@57f6030，v3.0.0-r1 / KSU_VERSION 35114，
> 完整版本串 `v3.0.0-r1-35114@a22x`）
>
> 🌐 中文（默认） | [English](README.en.md)

本仓库是 **SM-A226B 的完整内核源码**（基于三星官方 `SM-A226B_13_Opensource`），
集成 SukiSU-Nova、SUSFS、NoMount、PathMask；V29 起内核跟随上游新 builtin 分支，
SELinux 隐藏由**上游 builtin 自带引擎**承担（V28 的 in-tree 引擎休眠保留作为回滚路径），
并支持**内置 Zygisk（NyaZygisk）**；KPM 保持移除/关闭。

所有源码与构建产物永久免费公开，可自行编译、修改、再分发（遵循各组件 GPL 许可）。

---

## 一、当前版本（V29 · 重大更新）

| 组件 | 版本 / 说明 |
|---|---|
| 内核 | Linux 4.14.186，Samsung `SM-A226B_13_Opensource` |
| Root | SukiSU-Nova `builtin@57f6030`（原 SukiSU-Ultra），v3.0.0-r1，KSU_VERSION **35114**（构建期覆盖，对齐管理器）；完整版本串 `v3.0.0-r1-35114@a22x` |
| 管理器 / ksud | SukiSU-Nova **v3.0.0-r1**（versionCode **35114**，包名 `com.sukisu.nova`）/ **ksud 35114**（`ksud 3.0.0 (uapi: 6)`） |
| SUSFS | **v2.4.0**（Non-GKI 4.14 移植，`CONFIG_KSU_SUSFS_INLINE_HOOK`） |
| NoMount | **v2.3.1**（内核驱动内置） |
| PathMask | 4.14 移植（`pathmask.ko` + `procguard.ko`，KSU 模块） |
| SELinux 隐藏 | **上游 builtin 引擎（V29）**：selinuxfs hook + hide list + fake status page，适配 4.14+SUSFS；V28 in-tree clean-policydb 引擎**保留但休眠**（回滚路径） |
| 内置 Zygisk | **NyaZygisk**（ksud 内置，无需 Zygisk Next 模块） |
| 内核扩展 | 扩展中心：cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**，dynamic_manager DISABLED，KPM **NOT_SUPPORTED** |
| 反检测 | 上游 SELinux 隐藏引擎、App 视角 fake status、`mount_hide`（16）/ `avc_spoof`（10003）、app-uid supercall 隔离 |
| KernelPatch / kpimg | **无**（0 痕迹，不需要 KPatch-Next 模块） |

设备只有 `boot` 分区，没有 `init_boot`；AnyKernel3 刷写路径
`/dev/block/by-name/boot`，`do.devicecheck=0`。

---

## 二、版本历史（Releases）

| 版本 | 主要内容 | 结果 |
|---|---|---|
| **V1** | SukiSU + SUSFS 2.4.0 + NoMount 2.2.0 + PathMask 初始集成 | 可开机 |
| **V2** | 修 SukiSU 管理器“隐藏 SELinux 修改”开关在 4.14 不可用；提供 KPM（kpimg）与标准两版 | 可开机；NativeCheck 报 `FolkPatch/APatch` + `SELinux Policy` |
| **V3** | 彻底移除 KPatch-Next / kpimg | `FolkPatch/APatch` 消失，`SELinux Policy` 仍在 |
| **V4** | status 伪造（sequence=4 / policyload=1）+ 常开原生 SELinux 过滤层 | 为 V5 的 clean-policy 引擎铺路 |
| **V5** | selinux_hook 1.1.6.1 **全量源码编入**，12 个 hook 接线，clean-policy 快照/重定向 | `SELinux Policy` 消失；`FolkPatch/APatch` 间歇回归 |
| **V6** | 修 `/sys/fs/selinux/access` 固定应答指纹（KPM + 原生过滤两处） | **两项误报全部消失，全功能生效** |
| **V7** | NoMount 2.2.0 → **2.3.0**（inode 规则、预打开缓存、OOB/UAF 修复、安全加固、启动提速） | 稳定基线 |
| **V8** | zram `is_bdev_avail()` NULL bdev 修复；PathMask 4.14 写钩子 `SyS_*` 适配 | 修复随机重启 |
| **V9** | 对 app UID 隐藏原厂 metadata/cache/efs/omr 与 loop5 挂载 | 小骨 MountInfo/Loop 通过 |
| **V10** | 春秋（UID 10296）保留完整挂载视图，修“挂载间隙” | NativeCheck 通过 |
| **V11** | `init/main.c` 注入 `androidboot.vbmeta.digest` | Bootloader/TEE 危险项消失 |
| **V12** | Hunter（UID 10272）排除在挂载隐藏之外 | Hunter 红屏消除 |
| **V13** | 仅重编：KSU 版本随上游 main 前进到 **41183**，源码与 V12 相同；新增全仓库审计与总览文档 | 上一版 |
| **V14** | SukiSU 更名 **SukiSU-Nova**：内置源码升级到 `builtin@4bec532d`，包名改 `com.sukisu.nova`，完整版本串 `v3.0.0`；5 处 4.14 兼容改动全部保留 | 上一版 |
| **V15** | SUSFS 4.14 补丁同步上游（SUS_PATH `i_state` 等修复）；内核版本公式改为与管理器一致，输出 **35040** | 上一版 |
| **V16** | NoMount 升级 **2.3.1**（KEYS select、export_operations 代理、启动优化）；版本对齐管理器 **35049** | 上一版 |
| **V17** | AVC 日志伪装改为内核默认启用（不依赖 KSU 模块）；版本对齐 35061 | 上一版 |
| **V18** | 补上 KSU feature avc_spoof（ID 10003），管理器可识别并开关 AVC 伪装 | 上一版 |
| **V19** | 修春秋“挂载间隙”：重置后 UID 变为 10265/10267，豁免表同步更新 | 上一版 |
| **V20** | NoMount 同步上游 6849f00（虚拟 backing 路径解析）；管理器 r1（版本号仍 35061） | 上一版 |
| **V21** | 对齐 Telegram 渠道管理器 35070（源码未变，仅版本对齐） | 上一版 |
| **V22** | 对齐 Telegram 渠道管理器 35073（源码未变，仅版本对齐） | 上一版 |
| **V23** | 对齐管理器 35081（翻译提交，源码未变，仅版本对齐） | 上一版 |
| **V25** | 内核级动态挂载豁免：解析 `packages.list` 取春秋/Hunter 当前 UID，根治重置后“挂载间隙” | 上一版 |
| **V26** | 修复 selinux_hook clean-policy 重定向在“应用UID+root域”组合下的 kernel panic | 上一版 |
| **V27** | SELinux 隐藏对齐原厂：状态页回退 0/0 + App 视角假状态页 + 去掉 clean-policy 重定向 | 上一版 |
| **V28** | 移除 KPM，内建 LKM 同款 SELinux 隐藏（clean policydb 快照 + 自答 access/context + policy blob + setprocattr 语义） | 上一版 |
| **V29** | 深度移植上游新 builtin 分支（`builtin@57f6030`）：SukiSU-Nova 35114、内置 Zygisk（NyaZygisk）、内核扩展中心；SELinux 隐藏改用上游 builtin 引擎，V28 引擎休眠保留 | 当前推荐版本 |

每个 Release 都附对应卡刷包与更新说明。

> V7 的 AnyKernel3 包已在 SM-A226B 实机验证，可正常开机。

---

## 三、功能清单

### 3.1 SukiSU-Nova（`CONFIG_KSU`，原 SukiSU-Ultra）
- 内核集成分支：上游官方 Forgejo `builtin@57f6030`
  （`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`；GitHub
  `SukiSU-Nova/SukiSU-Nova` 为镜像/历史）；
- 管理器 **v3.0.0-r1**（versionCode **35114**，包名 `com.sukisu.nova`，旧 Ultra 包不再被识别）；
  内核 KSU_VERSION **35114**（`ci/manager-version.txt`），完整版本串 `v3.0.0-r1-35114@a22x`；
- 源码位于 `KernelSU/`，`drivers/kernelsu -> ../KernelSU/kernel`；新 builtin 分支结构：
  `core/`（unity build，单编译单元 `core/init.o`）、`hook/{arm,arm64,lsm}`、
  `runtime/ksud_integration`、`preinit/`、`extension/`（扩展中心）、`feature/`（新特性）；
- 4.14 ABI 适配：`ksu_su_compat_enabled` 改为 `static_key_true`（`fs/exec.c`、`fs/open.c`、
  `fs/stat.c`）、`ksu_handle_sys_read(fd)` 1 参数（`fs/read_write.c`）、app-uid
  `reboot(0xdeadbeef)` supercall 防护（`supercall/supercall.c` 对 uid≥10000 直接 `-EINVAL`）；
- 4.14 兼容层：`static_call.h` 版本守卫、`ksu_kvcalloc`、`strncpy_from_user_nofault` 别名、
  KPM 在 4.14 关闭（`# CONFIG_KPM is not set`）。

### 3.2 SUSFS v2.4.0（`CONFIG_KSU_SUSFS`）
- `fs/susfs.c` + `include/linux/susfs.h` + `include/linux/susfs_def.h`；
- 18 个内核文件合并（NonGKI 4.14 移植 + BakaSU 4.14.186 修复）；
- 已开启：SUS_PATH、SUS_MOUNT、SUS_KSTAT、SPOOF_UNAME、SPOOF_CMDLINE、
  OPEN_REDIRECT、SUS_MAP、HIDE_KSU_SUSFS_SYMBOLS、PRIORITY_UID_FILTER、ENABLE_LOG；
- V29 新 builtin 分支按 v2.4.0 ABI 编写，使用 `CONFIG_KSU_SUSFS_INLINE_HOOK`。

### 3.3 NoMount v2.3.1（`CONFIG_NOMOUNT`）
- 源码位于 `NoMount/`，`fs/nomount -> ../NoMount/kernel/src`，内置驱动；
- 2.3.0/2.3.1：inode 基准规则、预打开 backing file 缓存、O(1) revalidate、
  readdir 并发修复、OOB/UAF 修复、xattr LSM 检查、跨 sb 代理 inode、启动提速。

### 3.4 PathMask 4.14
- `pathmask/`：`pathmask.ko` + `procguard.ko`，KSU 模块 WebUI 配置隐藏路径/UID；
- 与内核同一次构建，vermagic 匹配。

### 3.5 SELinux 隐藏（V29 上游 builtin 引擎）
- V29 起实际隐藏由**上游新 builtin 分支自带引擎**承担：
  `KernelSU/kernel/feature/selinux_hide.c` / `selinux_hide_arm64.c` /
  `selinux_hide_susfs.c`（selinuxfs hook + hide list + fake status page，
  适配 4.14 + SUSFS）；
- 与 SUSFS 协作：4.14 使用 `CONFIG_KSU_SUSFS_INLINE_HOOK`，引擎通过运行时
  `transaction_ops.write` / `/validatetrans` 包装接管，不改写 SUSFS 持有的源码；
- `selinux_hide` 特性开关（ID=4）继续由管理器控制；
- **V28 in-tree clean-policydb 引擎保留但休眠**：`security/selinux/ksu_selinux_hide.h`、
  `ss/services.c`、`selinuxfs.c`、`hooks.c` 仍在树内，`ksu_selinux_hide_active()` 恒返回
  false，仅作为回滚路径；两套实现不会同时生效。

### 3.6 反检测细节
- **SELinux 隐藏引擎**：上游 builtin 引擎维护 hide list 并在 selinuxfs 查询路径上作答，
  隐藏域查询返回 `EINVAL`；App 视角 fake status page（4.14：`1 0 1 0 1`，
  root/管理器读真实页）；
- **mount_hide（feature ID=16）**：过滤 isolated/app 进程的 mount 视图，V29 原生支持；
- **avc_spoof（feature ID=10003）**：内核默认启用的 AVC 日志伪装，管理器可开关；
- **supercall 隔离**：`KernelSU/kernel/supercall/supercall.c` 对 uid≥10000 的
  `reboot(0xdeadbeef)` 直接返回 `-EINVAL`，与 stock 不可区分，避免 APatch/KernelSU
  时序/特征检测。

### 3.7 内置 Zygisk（NyaZygisk）
- 管理器 35114 起内置 Zygisk 实现，无需 Zygisk Next 等第三方模块；
- 命令：`ksud zygisk on|off|status|info|switch|modules|config`；
- 实测 `zygote_injected: true`（64 位 injected），monitor `zygisk-ptrace64`、
  daemon `zygiskd64`，可以服务 LSPosed / HMA / OhMyKeymint / PIF 等模块；
- 管理器「Zygisk 实现」显示 `NyaZygisk`（v2.5/v2.6）；原有 Zygisk Next 模块可保留或切换。

### 3.8 内核扩展中心
- 扩展中心由管理器 35114 与内核 `extension/` 对接，`ksud extension list` 可查看状态；
- 扩展 ID：KPM=0、cpu_spoof=1、umount_paths=2、dynamic_manager=3、susfs=4、version_spoof=5；
- V29 状态：cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**，
  dynamic_manager **DISABLED**，KPM **NOT_SUPPORTED**（V28 移除/关闭决策延续）；
- 新增命令：`ksud kernel spoof-uname` / `spoof-cpu`；`ksud susfs ...`
  （含 sus_path UID filter 等）。

---

## 四、仓库结构

```
.
├── arch/arm64/configs/a22x_defconfig   # 默认配置
├── KernelSU/                           # SukiSU-Nova 源码（builtin@57f6030）
│   └── kernel/{core,hook,runtime,preinit,extension,feature}/  # unity build / 新 hook / 扩展中心
├── KernelSU/kernel/feature/selinux_hide*.c  # V29 上游 SELinux 隐藏引擎（实际生效）
├── NoMount/                            # NoMount v2.3.1（内核 + 模块）
├── pathmask/                           # PathMask 4.14 LKM 与 KSU 模块
├── security/selinux/ksu_selinux_hide.h # V28 内建 SELinux 隐藏引擎接口（休眠保留）
├── security/selinux/ss/services.c      # V28 clean policydb 快照 + 应答引擎（休眠保留）
├── security/selinux/selinuxfs.c        # V28 access/context/policy 包装（休眠保留）
├── security/selinux/hooks.c            # V28 setprocattr 隐藏语义（休眠保留）
├── security/selinux/ss/status.c        # status 页（原厂值 + App fake page）
├── anykernel/                          # AnyKernel3 模板
├── ci/                                 # 构建/打包脚本（manager-version.txt = 35114）
├── docs/                               # 构建、功能、变更、架构审计、仓库总览、发布说明
└── out/                                # 构建输出（不入库）
```

`drivers/kernelsu`、`fs/nomount` 是符号链接，指向上面两个子项目。

---

## 五、构建（WSL / Ubuntu）

依赖：

```bash
sudo apt-get update
sudo apt-get install -y build-essential bc bison flex libssl-dev libelf-dev \
    lz4 device-tree-compiler python3 zip unzip cpio rsync curl git zlib1g-dev
```

工具链（AOSP clang-r383902 + GCC 4.9 binutils）：

```bash
bash ci/fetch_toolchain.sh          # 下载到 ./toolchain（约 330 MB）
```

编译：

```bash
export ARCH=arm64
export PATH="$PWD/toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PWD/toolchain/clang/host/linux-x86/clang-r383902/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-androidkernel-
export CLANG_TRIPLE=aarch64-linux-gnu-

make O=out a22x_defconfig
make O=out -j"$(nproc)" KCFLAGS=-w \
     CONFIG_SECTION_MISMATCH_WARN_ONLY=y LDFLAGS_BUILD_ID=
```

产物：`out/arch/arm64/boot/Image`、`Image.gz`。

或直接：

```bash
bash ci/build.sh      # 可复现构建
bash ci/package.sh    # 生成 dist/A226B-...zip（AnyKernel3）
bash pathmask/build.sh
```

可选：用 ccache 加速重复构建（只复用输入完全相同的编译单元）：

```bash
export USE_CCACHE=1
bash ci/build.sh
```

---

## 六、刷写与升级（V29）

1. **先备份 boot**：TWRP → Backup → Boot，或
   `dd if=/dev/block/by-name/boot of=/data/local/tmp/boot-v28-backup.img`；
2. **刷入内核**：TWRP → Install → 刷 Release 里的 V29 `A226B-...zip`
   （AK3，`do.devicecheck=0`），或用 `ksud boot-kernel` 方式刷入 `Image`
   （仓库产物含 AK3 / Image.gz / SHA256SUMS）；
3. **安装管理器 35114**：覆盖安装 **SukiSU-Nova v3.0.0-r1** 管理器 APK
   （versionCode **35114**，包名 `com.sukisu.nova`），无需再安装旧 `com.sukisu.ultra`；
4. **更新 ksud**：把 `/data/adb/ksud` 换为 35114 版（旧 ksud 可能在运行）：

   ```bash
   mv /data/adb/ksud /data/adb/ksud.old
   # 复制 35114 版 ksud 到 /data/adb/ksud
   chmod 755 /data/adb/ksud
   chcon u:object_r:ksu_file:s0 /data/adb/ksud
   ```

5. **确认**：管理器首页/设置确认「版本 35114-6」「Zygisk 实现 NyaZygisk」；
   `ksud zygisk on` 启用内置 Zygisk；需要路径隐藏时再刷 `A226B-PathMask-4.14.zip`
   并在 KSU 管理器里配置。

> 机型无 `init_boot`；不要刷到 `boot` 以外的分区。完整说明见
> [RELEASE-v29](docs/RELEASE-v29.md)。

---

## 七、验证

```bash
# 编译期
grep -E 'CONFIG_(KSU|NOMOUNT|KSU_SUSFS_INLINE_HOOK)=' out/.config
nm out/vmlinux | grep -E 'ksu_selinux_hide_init|ksu_selinux_hide_running'   # V29 上游引擎
nm out/vmlinux | grep -E 'ksu_selinux_hide_active|ksu_selinux_hide_capture_clean_policy'  # V28 休眠引擎
nm out/vmlinux | grep -E 'kp_hook_before|selinux_hook_kpm_builtin_init' && echo LEGACY || echo "KPM removed"

# 全功能收尾检查（CI 同一脚本，65 项）
bash ci/verify-features.sh

# CI 构建日志必须零 warning / error
bash ci/verify-log.sh build.log

# 设备端
su -c 'ksud debug version'    # 35114
su -c 'ksud feature list'     # mount_hide / avc_spoof / selinux_hide 等
su -c 'ksud extension list'
su -c 'ksud zygisk status'
dmesg | grep -i selinux_hide
dmesg | grep -i nomount
```

---

## 八、语言 / Translations

文档提供中英双语（中文为主）：

| 中文 | English |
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

GitHub Releases 页面同时包含中文与 English 说明；NoMount 模块 WebUI 自带
`en.json`/`zh.json` 等多语言。

---

## 九、许可与致谢

- Samsung 4.14.186 内核源码：GPL-2.0；
- SukiSU-Nova：GPL-2.0；SUSFS：GPL-2.0；NoMount：GPL-2.0；PathMask：GPL-2.0；
  AnyKernel3：见上游。
- 详细第三方声明见 [NOTICE.md](NOTICE.md) / [NOTICE.en.md](NOTICE.en.md)。

本项目免费公开，不卖包、不设付费墙；刷机有风险，请自行承担。
