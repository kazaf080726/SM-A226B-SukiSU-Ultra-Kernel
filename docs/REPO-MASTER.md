# SM-A226B 仓库总览 / Repository master guide

> 中文 | [English](REPO-MASTER.en.md)

> 面向接手维护的人：一页看懂仓库是什么、由什么组成、怎么构建、运行时怎么工作、哪里不能动。
> [ARCHITECTURE-V12.md](ARCHITECTURE-V12.md) 是 V12/V13 时期的函数级审计档案（历史资料），
> 文末追加了 **V29 架构变化**；V29 的完整变更见 [RELEASE-v29.md](RELEASE-v29.md)。
> 当前基线：**V29**（2026-11-29），内核 4.14.186 / a22x / SM-A226B，
> SukiSU-Nova `builtin@57f6030` / KSU_VERSION **35114**。

---

## 1. 身份

| 项 | 值 |
|---|---|
| 仓库 | `kazaf080726/SM-A226B-SukiSU-Ultra-Kernel` |
| 当前基线 | **V29**（2026-11-29），内核集成分支 `builtin@57f6030` |
| 管理器 / ksud | SukiSU-Nova v3.0.0-r1（versionCode **35114**，`com.sukisu.nova`）/ ksud **35114**（`ksud 3.0.0 (uapi: 6)`） |
| 内核版本串 | `v3.0.0-r1-35114@a22x`（由 `KSU_VERSION_OVERRIDE=35114` 生成） |
| 上游仓库 | Forgejo：`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`（GitHub `SukiSU-Nova/SukiSU-Nova` 为镜像/历史） |
| 分支 | `main`；`shield-archive-20261115` 为废弃历史（C 级，不要用） |

V8 之后每版一个提交；V1–V6 只能从 `docs/CHANGELOG.md` 追溯，无法 diff。
V14 起管理器更名 SukiSU-Nova；V29 起内核集成整体切换到上游新 builtin 分支。

---

## 2. 来源谱系

| 组成 | 上游 | 本地改动 |
|---|---|---|
| 内核主体 | Samsung `SM-A226B_13_Opensource` 4.14.186 | 宿主文件改动 + 4.14 ABI 适配（见 V29 架构变化） |
| KernelSU | SukiSU-Nova `builtin` @ `57f6030`（原 SukiSU-Ultra） | 4.14 ABI 适配 + 本仓库挂载/版本定制（差异见 ARCHITECTURE-V12.md 文末 V29 节） |
| NoMount | `maxsteeel/nomount`（v2.3.1） | `kernel/src` 逐字节一致 |
| SUSFS | NonGKI 4.14 移植补丁（`patches/`），v2.4.0 | 10 个 config + 4.14.186 适配 + Inline Hook |
| SELinux 隐藏 | 上游 builtin 引擎（`KernelSU/kernel/feature/selinux_hide*.c`） | 4.14 + SUSFS 适配；V28 自研 clean-policydb 引擎保留休眠（回滚路径） |
| PathMask / 反检测 / CI | 本项目原创 | — |

重新核对上游身份：

```bash
git clone --depth 1 --branch builtin \
    https://git.zako.shirkneko.top:20004/shirkneko/SukiSU /tmp/k
diff -rq /tmp/k/kernel KernelSU/kernel    # 差异应仅为本仓库的 4.14 适配/定制

git clone --depth 50 https://github.com/maxsteeel/nomount /tmp/n
diff -rq /tmp/n/kernel/src NoMount/kernel/src          # 期望 0 行
```

---

## 3. 目录地图

```
arch/arm64/configs/a22x_defconfig   唯一配置入口（KSU/SUSFS/NOMOUNT/KALLSYMS_ALL；KPM 关闭）
KernelSU/                           内置 SukiSU-Nova（drivers/kernelsu -> ../KernelSU/kernel）
  kernel/core/                      unity build（core/init.c / init.o）
  kernel/hook/{arm,arm64,lsm}/      新 hook 布局
  kernel/runtime/ksud_integration   ksud 集成运行时
  kernel/extension/                 扩展中心（cpu_spoof/umount_paths/susfs/version_spoof…；KPM 关闭）
  kernel/feature/                   新特性（selinux_hide/mount_hide/avc_spoof/adb_root…）
  kernel/preinit/                   preinit 阶段
NoMount/                            内置 NoMount（fs/nomount -> ../NoMount/kernel/src）
pathmask/                           PathMask/procguard LKM 源码 + KSU 模块配置
security/selinux/ksu_selinux_hide.h V28 in-tree SELinux 引擎接口（休眠/回滚路径）
security/selinux/ss/services.c      V28 clean policydb 快照 + 应答引擎（休眠）
ci/                                 build / package / verify / fetch_toolchain / repro-date / manager-version
anykernel/                          AnyKernel3 模板（BLOCK=/dev/block/by-name/boot）
patches/                            移植来源与历史补丁（不参与构建）
docs/                               BUILD / FEATURES / CHANGELOG / ARCHITECTURE-V12 / RELEASE-v28 / RELEASE-v29 / 本文件
```

---

## 4. 运行时各层

| 层 | 入口 | 关键文件 | 开关 |
|---|---|---|---|
| KernelSU | `kernelsu_init()` | `KernelSU/kernel/core/init.c` + `hook/` + `runtime/ksud_integration` | `CONFIG_KSU` |
| SUSFS 2.4.0 | `susfs_init` + `CMD_SUSFS_*` ioctl | `fs/susfs.c` + 16 个宿主 | `CONFIG_KSU_SUSFS*` + `CONFIG_KSU_SUSFS_INLINE_HOOK` |
| NoMount 2.3.1 | `fs_initcall(nomount_init)` | `NoMount/kernel/src/nomount.c` | `CONFIG_NOMOUNT` |
| PathMask | 模块加载 | `pathmask/src/*.c`（kretprobe + kallsyms） | 运行时加载 |
| SELinux 隐藏（V29） | `ksu_selinux_hide_init()` | `KernelSU/kernel/feature/selinux_hide*.c`（selinuxfs hook + hide list + fake status） | `CONFIG_KSU` + feature `selinux_hide`(ID=4) |
| V28 SELinux 引擎（休眠） | `ksu_selinux_hide_capture_clean_policy()` | `security/selinux/ksu_selinux_hide.h`、`ss/services.c`、`selinuxfs.c`、`hooks.c` | `ksu_selinux_hide_active()` 恒 false |
| 内核扩展中心 | `ksu_extension_*` | `KernelSU/kernel/extension/`（KPM 关闭，其余可用） | 管理器/`ksud extension` |
| 内置 Zygisk | ksud 侧 | 管理器 35114 内置（NyaZygisk），无需 Zygisk Next 模块 | `ksud zygisk on/off` |

运行时自检：

```bash
su -c 'ksud debug version'          # Kernel Version: 35114（ksud 3.0.0, uapi: 6）
su -c 'ksud susfs features'         # 10 项
su -c 'ksud feature list'           # su_compat/kernel_umount/sulog/adb_root/selinux_hide/avc_spoof/shell_su_adb_only/mount_hide
su -c 'ksud extension list'         # cpu_spoof/umount_paths/susfs/version_spoof 可用，KPM NOT_SUPPORTED
su -c 'ksud zygisk status'          # fully_active / zygote injected
su -c 'lsmod | grep -E "pathmask|procguard"'
su -c 'dmesg | grep -iE "selinux_hide|nomount"'
```

---

## 5. 构建与门禁

```bash
OUT=/path/to/out bash ci/build.sh       # 可复现构建；写 $OUT/build.log 与 $OUT/ksu-version.txt
OUT=/path/to/out bash ci/package.sh     # AK3 + modules + dist/Image.gz
OUT=/path/to/out bash pathmask/build.sh # PathMask LKM（vermagic 必须匹配）
bash ci/verify.sh && bash ci/verify-features.sh && bash ci/verify-log.sh build.log
```

- `ci/build.sh`：净化 PATH、固定 `KBUILD_BUILD_*`、`LOCALVERSION=""`、清源树 `generated`、`LDFLAGS_BUILD_ID=`；从 `ci/manager-version.txt` 读取并固定 KSU_VERSION。
- `ci/package.sh`：`build-info.txt` 的 `KSU_VERSION` 取自 `$OUT/ksu-version.txt`（不再硬编码），条目 mtime 与 zip 顺序固定。
- 门禁：镜像 ≤28 MiB、PathMask vermagic、65 项 feature 检查、构建日志零 `warning:`/`error:`。
- CI：push `main` / `v*` tag 触发；tag 构建会自动发布 Release。

**注意**：V29 的内核 KSU_VERSION 固定为 **35114**，与管理器 versionCode 一致；
管理器 versionCode 公式为 `KSU_VERSION = 30000 + 上游 main 提交数 + 996`
（V29：30000 + 4118 + 996 = **35114**）。为保证可复现，`ci/build.sh` 优先使用
`ci/manager-version.txt`（当前内容 `35114`）经 `KSU_VERSION_OVERRIDE` 传入，
显式环境变量仍优先；完整版本串为 `v3.0.0-r1-35114@a22x`。
新 builtin 分支采用 unity build（`core/init.o` 单编译单元）与 `-std=gnu17`，
KPM 保持关闭（`# CONFIG_KPM is not set`），详见 [BUILD.md](BUILD.md) 第 11 节。

---

## 6. 配置矩阵

| 能力 | 开关 | 依赖 |
|---|---|---|
| Root | `CONFIG_KSU=y` | — |
| SUSFS | `CONFIG_KSU_SUSFS` + 9 子项 + `CONFIG_KSU_SUSFS_INLINE_HOOK` | 需要 `CONFIG_KSU` |
| NoMount | `CONFIG_NOMOUNT=y` | — |
| SELinux 隐藏 | 上游 builtin 引擎（feature `selinux_hide` ID=4） | `CONFIG_KSU && SECURITY_SELINUX` |
| 内核扩展中心 | 无独立 config（`extension/`） | `CONFIG_KSU` |
| KPM | **关闭**（`# CONFIG_KPM is not set`） | 管理器扩展中心显示 `NOT_SUPPORTED` |

---

## 7. 不变量（改代码前必须遵守）

1. 过滤一律 fail-open，`uid < 10000` 永不放过滤；
2. 不全局屏蔽 selinuxfs，只按查询类型拦截；
3. 不动 `system_server` / `zygote` / `app_zygote` / UID 1000；
4. 不改 PackageManager 数据库、不改系统应用；
5. 不重新引入 `a226b_shield` 与 LSPosed 互补模块；
6. 刷机前必须备份 boot 并读回校验；
7. 换 boot 镜像要同步 `init/main.c` 的 `vbmeta.digest`；
8. 换内核必须重编 PathMask（vermagic 绑定）；
9. 更新 KernelSU 上游源码必须保留 4.14 ABI 适配点：`ksu_su_compat_enabled`
   （`static_key_true`）、`ksu_handle_sys_read(fd)` 单参数、app-uid
   `reboot(0xdeadbeef)` supercall 防护；
10. 挂载隐藏豁免的检测器 UID 按 `packages.list` 动态解析（V25 起），不要写死。

---

## 8. 已知问题

| 问题 | 说明 |
|---|---|
| `KSU_VERSION_FULL` 的 git 信息 | `KernelSU/.git` 不存在，git 向上取到本仓库 HEAD；V29 由 `KSU_VERSION_OVERRIDE=35114` 固定为 `v3.0.0-r1-35114@a22x` |
| 离线构建版本号 | 已用 `ci/manager-version.txt`（35114）固定，不再回退到本仓库提交数 |
| KPM | `NOT_SUPPORTED`（V28 移除/关闭决策的延续） |
| V28 SELinux 引擎 | 保留但休眠（`ksu_selinux_hide_active()` 恒 false），仅作回滚路径 |
| Luna 1.4.4.7 | 会标记用户已安装的检测工具应用 `gr.nikolasspyr.integritycheck`（应用层，非内核问题） |
| Maple / Hunter 条目数 | 随检测器版本变化（V29 实测 274 / 106 项），以 ALL CLEAR / 0 高危为准 |
| `dist/` 历史残留 | shield 期构建已移至 `dist-shield-20261115`；`dist/` 只放当前版本产物 |

---

## 9. 排障速查

| 现象 | 先看 |
|---|---|
| 编译报 `static_call.h` / `kvcalloc` / `strncpy_from_user_nofault` | KernelSU 的 4.14 兼容层是否被覆盖 |
| 编译报 unity build / `-std` 相关错误 | `KernelSU/kernel/kbuild-config/` 的 unity 列表与 `cflags.mk` |
| 模块加载失败 | PathMask 是否针对当前内核重编（vermagic） |
| 开机 panic（`ksu_add_shit_to_list` / `ksu_setprocattr_new`） | 新 builtin 引擎初始化是否完整；V28 引擎必须保持休眠（`ksu_selinux_hide_active()` false）；可用 V28 boot 备份回滚 |
| 检测器报挂载异常 | `packages.list` 动态豁免是否解析到该 UID（V25 起） |
| 管理器提示版本不匹配 | `ksud debug version` 应为 **35114**，APK versionCode 亦为 **35114**，内核完整版本 `v3.0.0-r1-35114@a22x` |
| Zygisk 不工作 | `ksud zygisk status` / `ksud zygisk info`，确认管理器显示 Zygisk 实现 NyaZygisk |
| SELinux 隐藏相关报错 | `dmesg \| grep -i selinux_hide`（新引擎） |

---

## 10. 文档索引

| 文件 | 内容 |
|---|---|
| `docs/ARCHITECTURE-V12.md` | V12/V13 全量 diff、函数级说明、A/B 事实等级；文末含 V29 架构变化 |
| `docs/BUILD.md` | 依赖、工具链、可复现构建、CI、上游获取与版本固定 |
| `docs/FEATURES.md` | 功能清单与验证方法（V29） |
| `docs/CHANGELOG.md` | V1–V29 变更记录 |
| `docs/RELEASE-v28.md` | V28 发布说明（KPM 移除 + in-tree SELinux 引擎） |
| `docs/RELEASE-v29.md` | V29 发布说明（新 builtin 分支 + NyaZygisk + 上游 SELinux 引擎） |
| `patches/README.md` | 移植来源与补齐项 |
