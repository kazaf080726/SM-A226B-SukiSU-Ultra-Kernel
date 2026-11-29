# 构建与可复现性 / Build & reproducibility

> 中文 | [English](BUILD.en.md)

本仓库已**内置** SukiSU（`KernelSU/`）与 NoMount（`NoMount/`）源码，
不需要再 clone 子项目；`drivers/kernelsu` 与 `fs/nomount` 是符号链接。

当前内核集成版本：**V29**（SukiSU-Nova `builtin@57f6030` / KSU_VERSION **35114**）。

## 1. 依赖

Ubuntu 22.04 / 24.04 / 26.04（WSL2 亦可）：

```bash
sudo apt-get update
sudo apt-get install -y build-essential bc bison flex libssl-dev libelf-dev \
    lz4 device-tree-compiler python3 zip unzip cpio rsync curl git zlib1g-dev
```

## 2. 工具链

顶层 `Makefile` 里 `CC` 的路径是硬编码的，工具链必须放在仓库根目录的 `toolchain/`：

```bash
bash ci/fetch_toolchain.sh     # AOSP clang-r383902 + GCC 4.9 binutils，约 330 MB
```

需要的两个目录：

```
toolchain/clang/host/linux-x86/clang-r383902/bin/clang
toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-androidkernel-
```

## 3. 编译

```bash
export ARCH=arm64
export PATH="$PWD/toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PWD/toolchain/clang/host/linux-x86/clang-r383902/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-androidkernel-
export CLANG_TRIPLE=aarch64-linux-gnu-

make O=out a22x_defconfig
make O=out -j"$(nproc)" KCFLAGS=-w \
     CONFIG_SECTION_MISMATCH_WARN_ONLY=y LDFLAGS_BUILD_ID=
```

产物：

```
out/arch/arm64/boot/Image
out/arch/arm64/boot/Image.gz
```

也可以直接用脚本：

```bash
bash ci/build.sh          # 固定 KBUILD_BUILD_USER/HOST/TIMESTAMP，可复现
bash ci/package.sh        # AnyKernel3 zip -> dist/
bash pathmask/build.sh    # PathMask LKM + KSU 模块 zip -> dist/
```

`JOBS=n` 控制并行度，`OUT=...` 换输出目录。

## 4. 关键配置

`arch/arm64/configs/a22x_defconfig` 中：

```
CONFIG_KSU=y
CONFIG_KSU_SUSFS=y
CONFIG_KSU_SUSFS_SUS_PATH=y
CONFIG_KSU_SUSFS_SUS_MOUNT=y
CONFIG_KSU_SUSFS_SUS_KSTAT=y
CONFIG_KSU_SUSFS_SPOOF_UNAME=y
CONFIG_KSU_SUSFS_SPOOF_CMDLINE_OR_BOOTCONFIG=y
CONFIG_KSU_SUSFS_OPEN_REDIRECT=y
CONFIG_KSU_SUSFS_SUS_MAP=y
CONFIG_KSU_SUSFS_ENABLE_LOG=y
CONFIG_KSU_SUSFS_HIDE_KSU_SUSFS_SYMBOLS=y
CONFIG_KSU_SUSFS_PRIORITY_UID_FILTER=y
CONFIG_KSU_SUSFS_INLINE_HOOK=y
CONFIG_NOMOUNT=y
CONFIG_KALLSYMS_ALL=y
# CONFIG_KPM is not set
```

说明：V29 起 SELinux 隐藏由上游 builtin 引擎承担，SUSFS 使用
`CONFIG_KSU_SUSFS_INLINE_HOOK` 协作；V28 in-tree clean-policydb 引擎仍编译在树内
（休眠，`ksu_selinux_hide_active()` 恒 false），不再有
`CONFIG_SECURITY_SELINUX_HOOK_KPM` / `CONFIG_SECURITY_SELINUX_QUERY_FILTER`；
KPM 保持关闭（`# CONFIG_KPM is not set`，管理器扩展中心显示 `NOT_SUPPORTED`）。

## 5. 可复现构建

`ci/build.sh` 会固定：

- `KBUILD_BUILD_USER=A226B`、`KBUILD_BUILD_HOST=a22x`、`KBUILD_BUILD_VERSION=1`；
- `KBUILD_BUILD_TIMESTAMP` 取 `ci/repro-date.txt`（每次发版递增，V29 为 `2026-11-29 00:00:00 UTC`）；
- `LOCALVERSION=""`，避免 `setlocalversion` 追加 `+`。

同样的源码 + 同样的 `repro-date.txt` 应得到逐字节相同的 `Image`。

## 6. 常见问题

- **`linux/static_call.h: No such file`**：4.14 没有该头，SukiSU 侧已做版本守卫；
  若你更新 KernelSU 后报错，检查 `KernelSU/kernel/kernel_includes.h`。
- **`access_ok()` 参数数量**：4.14 是 2 参数；新 builtin 分支的 4.14 ABI 适配已处理。
- **`kvcalloc` / `strncpy_from_user_nofault` 未定义**：4.14 没有，使用
  `ksu_kvcalloc` / `ksu_strncpy_from_user_nofault` 兼容层。
- **`ksu_su_compat_enabled` 类型**：V29 起它是 `static_key_true`（`fs/exec.c`、`fs/open.c`、
  `fs/stat.c`），调用点应使用 `static_branch_likely(&ksu_su_compat_enabled)`。
- **`ksu_handle_sys_read` 参数**：4.14 ABI 为 `ksu_handle_sys_read(fd)` 单参数
  （`fs/read_write.c`），不要按上游多参数版本改回。
- **符号链接失效**：在 Windows 上 clone 需开启 symlink 支持，或直接在 WSL/Linux 里构建。

## 7. ccache（可选）

`ci/build.sh` 支持 `USE_CCACHE=1`，用 ccache 包住 clang：

```bash
export USE_CCACHE=1
export CCACHE_DIR="$PWD/.ccache"   # 默认就是仓库下 .ccache
bash ci/build.sh
```

ccache 按预处理内容寻址，只复用输入完全相同的编译单元；源码改动会正常失效。
GitHub Actions 已默认开启，并用 `actions/cache` 缓存 `.ccache`（单次上限 1.5GB）。

## 8. GitHub Actions

仓库自带 `.github/workflows/build.yml`，与本地同一套 `ci/` 脚本：

- push 到 `main`（源码/配置变化）→ 自动编译、打包、上传 Actions 产物；
- push `v*` tag → 额外创建/更新 GitHub Release，挂 AnyKernel3 与 PathMask 包；
- `workflow_dispatch` → 手动触发一次；
- 工具链用 `actions/cache` 缓存，第二次构建不再重复下载；
- 构建末尾强制跑 `ci/verify-features.sh`（65 项：config、符号、SELinux 引擎、
  Image 标记、PathMask、AnyKernel3），任何一项缺失即失败，不会上传产物或发 Release；
- 构建日志由 `ci/verify-log.sh` 扫描，出现任何 `warning:` / `error:` /
  `Syntax error` 都会让 CI 失败，保证每条构建日志都是干净的。

产物在 Actions run 页面的 Artifacts 里，已按类型分开：

- `A226B-Image-<run>`：`Image.gz`
- `A226B-AnyKernel3-<run>`：内核卡刷包
- `A226B-Modules-<run>`：内核模块包（如有）
- `A226B-PathMask-<run>`：PathMask 模块包
- `A226B-verify-logs-<run>`：`build.log`、`feature-verify.txt`、`ccache-stats.txt`

---

## 9. 上游获取（V29 新 builtin 分支）

V29 内核集成自 SukiSU-Nova 官方 Forgejo 仓库的 `builtin` 分支：

```bash
git clone --depth 1 --branch builtin \
    https://git.zako.shirkneko.top:20004/shirkneko/SukiSU /tmp/sukisu
# 内核集成分支 = builtin @ 57f6030
```

- 官方仓库：`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`
  （GitHub `SukiSU-Nova/SukiSU-Nova` 为镜像/历史）；
- 本仓库已内置对应源码（`KernelSU/`），上面的 clone 只用于核对上游身份；
- 管理器由 main 分支 CI 构建（提交数 4118 → versionCode 35114），
  管理器 APK 与 ksud 需同为 **35114**（`ksud 3.0.0 (uapi: 6)`）。

## 10. SukiSU 版本固定（`ci/manager-version.txt`）

V29 的内核 KSU_VERSION 固定为 **35114**，与管理器 versionCode 一致：

- `ci/manager-version.txt` 写一行纯数字（当前 `35114`）；
- 未设置环境变量 `KSU_VERSION_OVERRIDE` 时，`ci/build.sh` 读取该文件并传给
  `KernelSU/kernel/Makefile`；
- 构建出的完整版本串为 `v3.0.0-r1-<KSU_VERSION>@a22x`（V29 即
  `v3.0.0-r1-35114@a22x`）；
- 管理器 versionCode 的推导公式为 `30000 + 上游 main 提交数 + 996`
  （V29：30000 + 4118 + 996 = 35114），但为保证可复现与基线稳定，发版仍以
  `ci/manager-version.txt` 固定值为准；
- 显式环境变量 `KSU_VERSION_OVERRIDE` 仍然优先；GitHub Actions 也支持手动触发时
  通过 `ksu_version` 输入临时覆盖。

## 11. V29 构建注意事项（新 builtin 分支）

- **unity build**：核心代码编译为单编译单元 `core/init.o`
  （`KernelSU/kernel/kbuild-config/`），新增核心源文件必须加入 unity 列表，
  不要按逐文件编译去加 Makefile 规则；
- **`-std=gnu17`**：unity build 目标通过 `cc-option` 依次尝试
  `-std=gnu11` / `-std=gnu17` / 更高标准（`kbuild-config/cflags.mk`）；
  V29 按 gnu17 语义编写，不要改回更低标准；
- **KPM 关闭**：`# CONFIG_KPM is not set`，`extension/kpm*` 不参与功能路径，
  管理器扩展中心显示 `NOT_SUPPORTED`；
- **4.14 ABI 适配点**（升级上游源码时必须保留）：
  `ksu_su_compat_enabled` 的 `static_key_true`、`ksu_handle_sys_read(fd)` 单参数、
  app-uid `reboot(0xdeadbeef)` supercall 防护；
- **SELinux 隐藏**：新引擎在 `KernelSU/kernel/feature/selinux_hide*.c`，
  与 SUSFS 通过 `CONFIG_KSU_SUSFS_INLINE_HOOK` 协作；V28 引擎只做休眠回滚路径。
