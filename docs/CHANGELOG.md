# 更新记录 / Changelog

> 中文 | [English](CHANGELOG.en.md)

> ## ⬆ 重大更新（Major Update）：V29 — 2026-11-29
> **深度移植上游新 builtin 分支（builtin@57f6030）**：内核集成结构重构（unity build / 新 hook /
> runtime / preinit / 扩展中心），SELinux 隐藏切换为**上游 builtin 引擎**、V28 引擎休眠保留；
> SukiSU-Nova 升级 **35114** 并带来**内置 Zygisk（NyaZygisk）**。
> 实测：Maple Ultra **ALL CLEAR（274/274）**、Hunter 6.72 **高风险 0**、Luna 1.4.4.7 **6/8**。
> 详见 [V29](#v29--2026-11-29----重大更新major-update) / [RELEASE-v29](RELEASE-v29.md)。

## V29 — 2026-11-29 · ⬆ 重大更新（Major Update）

**主题（重大更新）：把内核集成深度移植到上游新 builtin 分支（builtin@57f6030），跟随管理器 35114 引入内置 Zygisk（NyaZygisk）与内核扩展中心；SELinux 隐藏层切换为上游 builtin 自带引擎，V28 的 in-tree clean-policydb 引擎保留但休眠（回滚路径）。**

### 背景 / 版本
- 上游仓库迁移到官方 Forgejo：`https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`
  （GitHub `SukiSU-Nova/SukiSU-Nova` 为镜像/历史）；内核集成分支 = **`builtin@57f6030`**；
- 管理器 SukiSU-Nova **v3.0.0-r1**（versionCode **35114**，`com.sukisu.nova`），
  由 main 分支 CI 构建（提交数 4118 → 35114）；
- 内核 KSU_VERSION **35114**（`ci/manager-version.txt`），完整版本串 `v3.0.0-r1-35114@a22x`；
  ksud 同步更新为 35114 版（`ksud 3.0.0 (uapi: 6)`）；
- SUSFS 仍为 **v2.4.0**（4.14 端口，按 v2.4.0 ABI 编写，使用 `CONFIG_KSU_SUSFS_INLINE_HOOK`）；
  NoMount v2.3.1、PathMask v2.8.3 不变。

### 架构移植（新 builtin 分支）
- unity build：核心编译为单编译单元 `core/init.o`；
- 新 `hook/{arm,arm64,lsm}`（替代旧的分散 hook 布局）；
- `runtime/ksud_integration`、`preinit/`、`extension/`（扩展中心）、`feature/`（新特性）；
- 4.14 ABI 适配：`ksu_su_compat_enabled` 改为 `static_key_true`（fs/exec.c、fs/open.c、fs/stat.c）；
  `ksu_handle_sys_read(fd)` 1 参数（fs/read_write.c）；保留 app-uid `reboot(0xdeadbeef)`
  supercall 防护（`KernelSU/kernel/supercall/supercall.c` 对 uid≥10000 直接返回 `-EINVAL`）。

### SELinux 隐藏引擎更换
- 实际隐藏改由**上游 builtin 自带引擎**承担：`KernelSU/kernel/feature/selinux_hide.c` /
  `selinux_hide_arm64.c` / `selinux_hide_susfs.c`（selinuxfs hook + hide list + fake status page，
  适配 4.14 + SUSFS）；
- 与 SUSFS 的协作走 `CONFIG_KSU_SUSFS_INLINE_HOOK`，引擎以运行时
  `transaction_ops.write` / `/validatetrans` 包装接管；
- `selinux_hide` 特性开关（ID=4）仍由管理器控制；
- **V28 in-tree clean-policydb 引擎保留但休眠**：`security/selinux/ksu_selinux_hide.h`、
  `ss/services.c`、`selinuxfs.c`、`hooks.c` 保留树内，`ksu_selinux_hide_active()` 恒返回 false，
  作为回滚路径，不与新引擎同时生效。

### 移除 / 新增
- 移除/关闭：KPM 保持 V28 决策（`# CONFIG_KPM is not set`，管理器扩展中心显示
  **NOT_SUPPORTED**）；
- 新增：**内置 Zygisk（NyaZygisk）**（`ksud zygisk on/off/status/info/switch/modules/config`，
  无需 Zygisk Next 模块，管理器「Zygisk 实现」显示 `NyaZygisk`）；
- 新增：**内核扩展中心**（cpu_spoof / umount_paths / susfs / version_spoof **AVAILABLE**，
  dynamic_manager **DISABLED**）；
- 新增：`mount_hide`（feature ID=16，过滤 isolated/app 进程的 mount 视图）、
  `avc_spoof`（10003）原生支持；
- 新增命令：`ksud kernel spoof-uname` / `spoof-cpu`；`ksud susfs ...`（sus_path UID filter 等）。

### 修复
- 启动 panic 修复：首次移植后开机连续两次 panic（① `ksu_add_shit_to_list`：规则下发时
  hide-list 未初始化；② `ksu_setprocattr_new`：LSM setprocattr 路径）。根因是「保留 V28
  in-tree 引擎 + 中和新引擎」的混合方案使新引擎只初始化一半；改为**完整启用新上游引擎、
  V28 引擎休眠**后启动稳定。已保留 V28 boot 备份。

### 实测（SM-A226B，内核 4.14.186-27218697）
- 管理器 35114：工作中 / Built-in / 版本 35114-6 / 内核完整版本 `v3.0.0-r1-35114@a22x` /
  SuSFS v2.4.0 (SUSFS Inline Hook) / Zygisk 实现 NyaZygisk；
- 内置 Zygisk：`fully_active=true`，monitor `zygisk-ptrace64`、daemon `zygiskd64`，
  zygote injected（64 位），正常服务 duck-toolbox / hma_oss_zygisk / zygisk_lsposed /
  oh_my_keymint / playintegrityfix；
- Maple Ultra 3.0.0：**完美 ALL CLEAR，274/274，0 危险 0 可疑（94.7s）**；
- Hunter 6.72：**高风险 0**（106 项，未评估 4）；
- Luna 1.4.4.7：**6/8**，不再报「Root环境/发现KernelSU」，唯一提示为用户已安装的检测工具
  `gr.nikolasspyr.integritycheck`（应用层，不是内核问题）。

### 升级
1. 先备份 boot（TWRP 或 `dd if=/dev/block/by-name/boot of=/data/local/tmp/boot-v28-backup.img`）；
2. 刷 V29 AK3 zip 或 `ksud boot-kernel` 方式刷入 Image（产物含 AK3 / Image.gz / SHA256SUMS）；
3. 覆盖安装管理器 35114 APK（`com.sukisu.nova`），并把 `/data/adb/ksud` 更新到 35114 版
   （`mv` 旧文件 → 复制新文件 → `chmod 755` → `chcon u:object_r:ksu_file:s0`）；
4. 管理器确认「版本 35114-6 / NyaZygisk」，`ksud zygisk on` 启用内置 Zygisk；
5. 验证：`ksud feature list`、`ksud zygisk status`、`ksud extension list`。

### 已知项
- KPM `NOT_SUPPORTED`（V28 决策延续）；
- Luna 会标记用户已安装的检测工具应用（应用层，不是内核问题）；
- Maple / Hunter 条目数会随版本变化（274 / 106），以 ALL CLEAR / 0 高危为准。

## V28 — 2026-11-24 · ⬆ 重大更新（Major Update）


**主题（重大更新）：移除 KPM 垫片，用 LKM（main 分支）同款逻辑在 4.14 内核内实现 SELinux 深度隐藏；这是本项目自 V12 架构以来最大的一次隐藏层重构。**

V27 的"通过"是假象：Maple 的 oracle 在 carrier 10s 绑定超时时会短暂"干净"，
但真实探针仍然把设备识别为 Root。V28 按 LKM 实现重做：

### 移除
- 删除 `security/selinux/selinux_hook_kpm/`（KPM 热补丁 shim，10 文件 4.7k 行）、
  `include/linux/selinux_hook_kpm.h`、`security/selinux/selinux_query_filter.{c,h}`；
- 还原被 KPM 内联补丁改写的 12 个内核函数（selinuxfs/services/status/hooks/
  security/libfs），去掉 `__kp_*` 包装与 `CONFIG_SECURITY_SELINUX_HOOK_KPM/
  QUERY_FILTER` 配置；
- `status.c` 保持三星原厂 0/0 行为 + App 视角假状态页（V27 语义，保留）。

### 新增（LKM 语义，4.14 内建）
- `security/selinux/ksu_selinux_hide.h` + `ss/services.c` 引擎：
  - `ksu_selinux_hide_capture_clean_policy()`：在 KernelSU 改写 live policy **之前**
    （`apply_kernelsu_rules()` 入口）序列化原厂 policydb，独立解析出
    `ksu_clean_policy{policydb, sidtab}` 与原始 policy blob；
  - `ksu_selinux_hide_context_to_sid/sid_to_context/compute_av()`：完全在 clean
    policydb 上解析上下文、计算 avd（`seqno=1`），等价 main 分支
    `my_write_context/my_write_access`；
- `selinuxfs.c`：编译期把 `write_op[SEL_ACCESS/SEL_CONTEXT]` 换成
  `ksu_sel_write_access/ksu_sel_write_context`；App（uid≥10000）读
  `/sys/fs/selinux/policy` 时返回 clean blob（mmap/read 同源）；
- `hooks.c`：`selinux_setprocattr()` 对 App 写 `/proc/self/attr/current` 的
  隐藏上下文返回 **-EINVAL**（clean policydb 中不存在该类型，等价 LKM
  `my_setprocattr` 的解析失败语义）。

### 关键取证（Maple 进程堆 + 内核查询环）
- carrier 探针写 `/proc/self/attr/current` 得到 `EPERM(1)` 会被 DirtySepolicy 记为
  `INCONCLUSIVE` → "SELinux策略访问异常"；改成 **EINVAL(22)** 后即为
  `NORMAL_EINVAL`。
- 此前 KSU/Magisk/LSPosed 类型被识别，是因为 live 策略与 `su` 等三星原厂类型
  直接暴露在 policy/context 查询里；clean policydb 应答后全部 `EINVAL`。

### 实测（最终干净版，设备已刷入）
- Maple Ultra 2.8.2：**完美！ALL CLEAR，282/282 项完美，0 危险 / 0 可疑**（34.8s）；
- Hunter 6.72：**未发现风险，您的设备未发现问题！**（108 项，高风险 0 / 未评估 4 /
  不可用 0 / 超时 0）；
- `dmesg`：`ksu_selinux_hide: captured clean policy (1522149 bytes)`；
- `/sys/fs/selinux/status`：root=真实页、App=`1 0 1 0 1`；
- 无 `/proc/ksu_hide` 等诊断节点（干净版已移除调试埋点）。

### 补充：supercall 侧信道收敛（同日二次提交）

- `KernelSU/kernel/supercall/dispatch.c`：`reboot(0xdeadbeef, ...)` 的 app（uid≥10000）
  调用直接返回 `-EINVAL`，与 stock 一致；
- `kernel/reboot.c`：app（uid≥10000）完全不进入 `ksu_handle_sys_reboot()`，
  root/ksud 的 SUSFS/supercall 路径保留（管理器与模块功能实测正常）；
- 结论：Maple 的 "APatch supercall 键长时序比" 与 "内核超级调用特征
  kernelsu_traits_count" 来自对 reboot supercall 挂钩的时序/行为观测；app 侧
  绕过可减少暴露，但 A22 上该项本身按 Maple 自己的说明"受性能波动影响可能不稳定
  出现"——实测同一内核连续多轮为 ALL CLEAR 与偶发 1 项并存，与 SELinux 隐藏无关。

## V27 — 2026-11-24

**主题：消除 Maple/DuckDetector 的“SELinux 策略兼容/查询服务异常”（应急方案一）**

调查结论（对照三星原厂 `t24` 源码 + DirtySepolicy 判据 + Maple 进程堆取证）：

1. `security/selinux/ss/status.c` 从 V7 起被改成“现代内核干净值”
   （`sequence=4`、`policyload=1`，且冻结 seqlock 自增），而**三星原厂 4.14 是
   `sequence=0`、`policyload=0`**。DuckDetector 对 `<6.10` 内核的干净基线正是 0/0，
   因此状态页被判定为“Modern initial status counters”。
2. KPM `selinux_hook` 对 access/context 写把原函数放到 clean policydb 下执行，
   连**调用者的权限检查顺序**也一起改变：畸形查询返回 `EINVAL(22)`，而 stock 是
   `EACCES(13)`（Maple 原生 oracle 的 `control0..3 malformed vs stock` 记录）。

修复：
- `status.c` 恢复三星原厂逻辑（初始 0/0 + 正常 seqlock 自增 + policyload=seqno）；
- `selinuxfs.c` 的 `sel_open_handle_status()` 对 **App（uid≥10000）** 返回一张
  fake status page：`version=1, sequence=0, enforcing=1, policyload=0, deny_unknown=1`，
  read 与 mmap 看到同一页；root/管理器仍读真实页；
- KPM 的 `before_sel_write_access()` / `before_sel_write_context()` 移除
  clean-policydb 重定向（保留脏上下文/配对过滤与 seqno 修正），恢复 stock 的
  权限检查与解析顺序。

实测（V27 刷入后）：
- `/sys/fs/selinux/status`：root 与 App 视角均为 `1 0 1 0 1`；
- Maple Ultra 日常：285 项，**SELinux 侧信道项消失**（283 完美）；
- 残留的 APatch supercall 时序、KernelSU 侧信道两项为历史已知波动项，与本次修复无关。

后续（方案二）：弃用 KPM，把 main/LKM 分支的完整 `selinux_hide.c`
（write_op 自答 + fake status page + LSM hook）移植进 4.14 builtin。

## V26 — 2026-11-23

**主题：修复 `selinux_hook` clean-policy 重定向导致的 kernel panic（BUG at services.c:686）**

现象：设备在 2026-11-23 20:39 左右自行重启，`sys.boot.reason=kernel_panic`。
pstore / `last_kmsg` 现场：

```
kernel BUG at security/selinux/ss/services.c:686!
context_struct_compute_av+0x570  (BUG_ON(!sattr))
security_compute_av -> avc_compute_av -> avc_has_perm
sel_write_access+0xb8
pid 17728 comm=sh uid=10285
```

根因：
- 内置的 `selinux_hook`（`security/selinux/selinux_hook_kpm/selinux_hook.c`）按
  **当前 UID** 判断是否把 AV 计算切到 clean policydb；
- `su <应用UID>`（KernelSU 的 uid 切换）会造出 **应用 UID + ksu 域** 的进程；
- 该组合在 clean 快照里没有对应的 ksu 类型，`flex_array_get(type_attr_map_array,
  scontext->type - 1)` 返回 NULL，stock 代码里的 `BUG_ON(!sattr)` 直接 panic。

修复（两层）：
1. `before_context_struct_compute_av_policydb()`：重定向到 clean policydb 之前，
   用新增的 `clean_policydb_contexts_valid()` 校验源/目标上下文的类型号是否落在
   clean 快照的 `nprim` 与 `type_attr_map_array` 内；不满足则退回 live policydb；
2. `security/selinux/ss/services.c`：把 `BUG_ON(!sattr)/BUG_ON(!tattr)` 改为
   范围检查 + `pr_warn_ratelimited` + fail-closed 返回，任何越界上下文都只导致
   本次 AV 计算被拒绝，不再重启整机。

验证：修复标记已进 `vmlinux`（`clean redirect refused` / `compute_av context type out of range`），
`VERIFY_OK`、65/65 门禁通过。刷入后复测命令：
`su 10285 -c 'echo u:r:untrusted_app:s0 u:object_r:ksu_file:s0 file read > /sys/fs/selinux/access'`
应当返回 EINVAL 而不是 panic。

## V25 — 2026-11-23

**主题：内核级动态挂载豁免（根治“挂载间隙”）**

原因（实测）：`fs/proc_namespace.c` 的挂载隐藏按 UID 豁免春秋/Hunter，而 UID 是硬编码。
设备在 2026-11-22/23 又重装过检测器：

| 应用 | 旧 UID | 实测 UID |
|---|---|---|
| com.chunqiunativecheck | 10265 | **10303** |
| com.zhenxi.hunter | 10267 | **10281** |

同一台设备用不同 UID 读取 `/proc/self/mountinfo` 中 6 个原厂挂载的可见数：
root=6、**10303=0**、10265=6、**10281=0** —— 春秋看到 0 条，于是报“挂载间隙”。

修复（内核级，不再依赖编译期 UID）：
- 新增 `a226b_refresh_exempt_uids()`：内核直接读取 `/data/system/packages.list`，
  按包名前缀 `com.chunqiu` / `com.zhenxi` 解析出当前 UID，最多缓存 8 个；
- 在 `mounts_open_common()` 打开挂载表时刷新，节流 30 秒，正常读取只走内存缓存；
- `a226b_hide_mount_line()` 改为查缓存；旧 UID（10296/10272/10265/10267/10303/10281/
  10298/10310）保留为 `/data` 尚不可读时的兜底；
- 该 Samsung 4.14 树回填了新版 `kernel_read()` 签名（`ssize_t kernel_read(file, buf, count, &pos)`），
  代码按此调用。

验证：`VERIFY_OK`、65/65 门禁通过；刷入后
`su 10303 -c 'grep -cE "by-name/(metadata|cache|sec_efs|efs|omr)|loop5" /proc/self/mountinfo'`
应返回 6（当前为 0）。

## V23 — 2026-11-22

**主题：对齐管理器 35081（翻译提交，内核无变化）**

- 管理器 **35081**（= 30000 + 4085 + 996），对应提交是 pt-BR 翻译补全
  （SukiSU-Nova/SukiSU-Nova#1060），只改 `manager/` 的资源文件；
- 公开仓库仍未变：`main`/`dev`=`1439545f`、`builtin`=`4bec532d`，
  `manager-ci` 标签=`c60f21b9`；
- 本版只重编：`KSU_VERSION_OVERRIDE=35081`，内核代码与 V22 完全一致。

验证：`VERIFY_OK`、65/65 门禁通过，版本串 `v3.0.0-7f22b889@main`。

## V22 — 2026-11-22

**主题：对齐 Telegram 渠道管理器 35073（源码无更新）**

- 管理器 versionCode **35073**（= 30000 + 提交数 4077 + 996），比 35070 多 3 个构建提交；
- 公开仓库未变：`main`=`1439545f`、`builtin`=`4bec532d`、`dev`=`1439545f`、
  `manager-ci` 标签=`c60f21b9`；35070/35073 的构建提交均不在公开分支，属 CI 私有提交；
- 二进制层面（对 35070 包）uapi 6、feature 8 项、SUSFS 命令集一致，无需内核改动；
- 本版仅重编：`KSU_VERSION_OVERRIDE=35073`。

验证：`VERIFY_OK`、65/65 门禁通过，版本串 `v3.0.0-26ba349c@main`。

## V21 — 2026-11-22

**主题：对齐 Telegram 渠道的新管理器 35070（源码无更新）**

- 新管理器：`SukiSU_Nova_v3.0.0-r1_35070`（ksud `manager-ci-1-g33f33d36`，uapi 仍 6）；
  已装旧包是 `35061`（ksud `g08145d34`）；
- 与公开仓库对比：`main`=`1439545f`、`builtin`=`4bec532d`、`dev`=`1439545f` 均未变；
  新包的构建 commit `33f33d36` 在公开仓库查不到（`manager-ci` 标签现指向 `c60f21b9`），
  属未公开的 CI 提交，**没有内核源码可同步**；
- 二进制对比：uapi 6、feature 8 项（含 `avc_spoof`）、SUSFS 命令集与旧包完全一致，
  因此只需把内核 `KSU_VERSION` 对齐到 **35070**；
- 插件：KernelSU / SUSFS / NoMount / PathMask 均无更新（V20 已是最新）。

验证：`VERIFY_OK`、65/65 门禁通过，镜像版本串 `v3.0.0-ee9421d4@main`。

## V20 — 2026-11-22

**主题：NoMount 上游新修复 + 管理器 v3.0.0-r1**

- 管理器升级到 **v3.0.0-r1**，但 versionCode 仍是 **35061**（构建号未变），内核侧不需要改版本；
- NoMount 内核驱动同步到上游 `6849f00`（*kernel: resolve virtual backing paths*）：
  新增 `nm_unwrap_virtual_backing()`，在解析 backing 路径时解开嵌套的虚拟 inode，
  避免规则指向另一个 NoMount 虚拟路径时校验失败；只改 `nomount.c`（41 行），
  `NoMount/` 现与上游逐字节一致；
- 插件盘点：KernelSU `builtin@4bec532d`、SUSFS 4.14 补丁（md5 未变）、PathMask v2.8.3
  **均无更新**；
- 本版包含 V19 的挂载豁免 UID 修复（春秋 10265 / Hunter 10267）。

验证：`VERIFY_OK`、65/65 feature 检查通过，镜像版本串 `v3.0.0-b3b854eb@main`。

## V19 — 2026-11-21

**主题：修春秋“挂载间隙”——出厂重置后 UID 变了**

原因：`fs/proc_namespace.c` 的挂载隐藏按 UID 豁免春秋和 Hunter，但豁免值是硬编码的
（10296 / 10272）。2026-11-21 出厂重置后两个应用重新分配了 UID：
`com.chunqiunativecheck` = **10265**、`com.zhenxi.hunter` = **10267**。
于是春秋不再被豁免，`metadata`/`cache`/`efs`/`omr`/`loop5` 被隐藏，它比对原厂布局后
报“挂载间隙”。实测（同一台设备）：

| UID | 6 个目标挂载可见数 |
|---|---|
| 0 | 6 |
| 10265（春秋实际） | 0 |
| 10267（Hunter 实际） | 0 |
| 10296 / 10272（旧值） | 6 |

修复：豁免表改为四个常量（新旧 UID 都保留，恢复旧备份也能用），并把判断拆成
`uid < 10000 || !dev` 的 fail-open 与豁免判断两段。

验证：`VERIFY_OK`、65/65 门禁通过；刷入后用
`su 10265 -c 'grep -cE "by-name/(metadata|cache|sec_efs|efs|omr)|loop5" /proc/self/mountinfo'`
应返回 6。

## V18 — 2026-11-21

**主题：补上 KSU feature `avc_spoof`（ID 10003），修“内核不支持此特性”**

根因：AVC 日志伪装在 SukiSU-Nova 里是 **KernelSU 的 feature**（`avc_spoof`，ID 10003），
不是 SUSFS 的功能。管理器按 ID 查询；我们的 `builtin@4bec532d` 快照里没有这个 feature，
`ksud feature list` 返回 `[NOT_SUPPORTED] avc_spoof (ID=10003)`，UI 自然显示“不支持”。
V17 之前把 SUSFS 的静态键默认打开只是让内核侧代码可执行，并没有让管理器识别到 feature。

修复：
- `KernelSU/uapi/feature.h` + `kernel/include/uapi/feature.h`：加入
  `KSU_FEATURE_AVC_SPOOF = 10003`（与上游 ID 一致）；
- 新增 `kernel/feature/avc_spoof_compat.c` + `avc_spoof.h`：注册 feature 处理器，
  get/set 直接开关 `susfs_is_avc_log_spoofing_enabled`（真正的改写已在
  `security/selinux/avc.c` 里，等价于上游的 `slow_avc_audit` kprobe 方案）；
- `policy/feature.c`：为 10003 注册名字 `avc_spoof`（否则按名字查询失败）；
- `extension/extension.c`：`forced_mask`/`forced_pending` 改名 `ext_*`，避免
  `KSU_FEATURE_MAX` 增大后与 feature.c 的同名位图在同一编译单元冲突；
- `selinux.c` 里 V17 的“启动即启用”已移除，改由 feature 管理（默认 enabled=1，
  仍可用管理器开关关闭）。

验证：镜像内含 `avc_spoof` 符号与字符串，65/65 门禁通过；刷入后
`ksud feature list` 应显示 `[ENABLED] avc_spoof (ID=10003)`。

## V17 — 2026-11-21

**主题：AVC 日志伪装默认启用 + 版本对齐 35061**

- `KernelSU/kernel/selinux/selinux.c`：在 `susfs_set_batch_sid()` 里，sid 解析成功后
  自动 `static_branch_enable(&susfs_is_avc_log_spoofing_enabled)`。
  上游只在用户态发 `CMD_SUSFS_ENABLE_AVC_LOG_SPOOFING` 时才打开；本机 KSU 模块已按用户
  要求删除，没人再发这个 ioctl，导致 `security/selinux/avc.c` 的伪装分支永远不执行。
  现在改为内核启动时自启用，仍可用 ioctl 关闭；
- 该功能作用：AVC 审计日志里若 `tcontext` 是 `u:r:ksu:s0`，替换为
  `u:r:priv_app:s0:c512,c768`（`tsid` 也替换为 priv_app 的 sid），避免日志暴露 root 域；
- 管理器 versionCode 到 **35061**，构建用 `KSU_VERSION_OVERRIDE=35061`；uapi 仍 6；
- 插件盘点：Nova `builtin@4bec532d`、SUSFS 4.14 补丁（md5 未变）、NoMount `dcd77d03`、
  PathMask v2.8.3 **均无更新**。

验证：`VERIFY_OK`、65/65 feature 检查通过，镜像内含
`avc log spoofing enabled at boot` 字符串。刷入后可用
`dmesg | grep -i "avc log spoofing"` 确认。

## V16 — 2026-11-21

**主题：NoMount 2.3.1 + 内核版本号对齐管理器 35049**

- NoMount 内核驱动由 v2.3.0 升级到上游 **v2.3.1**（`dcd77d0`）：Kconfig `select KEYS`、
  export_operations 代理、UID bloom 扩到 16 words、启动与规则建立路径精简；
  `NoMount/kernel/src` 与上游逐字节一致（本地无改动）；
- 管理器 versionCode 已到 **35049**（其版本号随发布递增，不再等于 Nova 仓库提交数公式）；
  内核通过 `KSU_VERSION_OVERRIDE=35049` 对齐，`uapi` 仍为 6；
- SUSFS：上游 4.14 补丁与 V15 相同（md5 一致），无更新；
- PathMask：上游 `Andrea-lyz/LKM-PathMask` 最新仍为 v2.8.3，无更新；
- KernelSU：Nova `builtin` 仍为 `4bec532d`，无代码更新。

验证：`VERIFY_OK`、65/65 feature 检查通过，`build-info` 显示 NoMount v2.3.1 / KSU 35049。

## V15 — 2026-11-19

**主题：SUSFS 4.14 补丁同步上游 + 内核版本号对齐管理器**

- SUSFS 4.14 补丁同步到上游 `NonGKI_Kernel_Build_2nd` 2026-11-18 状态（版本号仍为 v2.4.0，
  但包含实质修复）：SUS_PATH 改用 `i_state` 标记、`susfs_kvmalloc`、`kernel_read` 签名检测、
  移除 `susfs_get_data_path` 等；
- `fs/susfs.c`、`fs/namei.c`、`fs/readdir.c`、`include/linux/susfs{,_def}.h` 换为上游新版；
  保留本地改动：`susfs_contains()` 辅助函数（`kernel/kallsyms.c` 符号隐藏使用）、
  `filename_lookup()` 导出（KSU faccessat/stat 使用）、`fs/Makefile` 的 NoMount 行；
- `KernelSU/kernel/Makefile` 版本公式改为与管理器一致：`30000 + 上游 main 提交数 + 996`
  （原来是 `- 4001`，导致内核 30007 与管理器 35000+ 永远对不上）；
- 新增构建期覆盖开关 `KSU_VERSION_OVERRIDE`，本次按当前管理器对齐为 **35040**；
- 其余插件无更新：NoMount `master` 仍为 `7914458`（v2.3.0），PathMask 为本地实现无上游。

实机待验证；`ksud susfs features` 应仍为 10 项。

## V14 — 2026-11-18

**主题：跟随 SukiSU 更名 SukiSU-Nova（完全适配）**

- 上游 `SukiSU-Ultra` 更名 **`SukiSU-Nova`**，内置源码同步到 `builtin@4bec532d`；
- 包名：`com.sukisu.ultra` → **`com.sukisu.nova`**（内核 `KSU_PACKAGE_NAME` 默认值），
  旧 Ultra 管理器不再被识别；
- 版本公式：`40000+N-2815` → **`30000+N-4001`**；上游 main 当前 4008 提交 →
  `KSU_VERSION` **30007**，完整版本串 `v3.0.0-<sha>@main`（管理器 v3.0.0 的最低要求即 `v3.0.0`）；
- uapi 版本仍为 **6**，与管理器 v3.0.0 一致，无需移植新接口；
- `main` 分支新增的 701 行 uapi（manager / sulog / selinux 新命令）属 GKI 线，
  非 GKI 4.14 走 `builtin`，本次不引入；
- 保留全部 5 处 4.14 兼容改动（KPM 编译排除、`static_call.h` 守卫、`ksu_kvcalloc`、
  `strncpy_from_user_nofault` 别名、`selinux_hide_compat.c`）；
- `ci/verify-features.sh` 的版本串断言由 `v4.3.0-r2` 更新为 `v3.0.0`。

## V13 — 2026-11-15

**主题：跟随上游重编（内核源码无改动）**

- SukiSU 版本号随上游 `main` 前进（3994 → 3998 提交），`KSU_VERSION` 41179 → **41183**，
  与设备管理器 versionCode 41183 精确配对；
- 内核源码与 V12 完全相同（同一提交 `9877efbd4`），功能集合无变化；
- 修复 `ci/package.sh` 把 `KSU_VERSION` 硬编码为 41179 的问题：改由 `ci/build.sh`
  从编译日志提取真实值写入 `$OUT/ksu-version.txt`，打包时读取；
- 新增 `docs/ARCHITECTURE-V12.md`（全量 diff 与函数级审计）与 `docs/REPO-MASTER.md`（仓库总览）；
- 修正 README / FEATURES / patches 中过期的版本号与"未移植"描述。

实机：已刷入并正常开机；`ksud debug version` = 41183，SUSFS 10 项 feature 全开。


## V8 — 2026-11-14

### 修复

- **zram LRU writeback NULL deref（随机重启根因）**：
  `is_bdev_avail()` 只检查了 `zram->bdev->bd_disk`，没有检查 `zram->bdev`。
  三星 LRU writeback 在未配置 backing device 时仍会调用
  `zram_add_to_writeback_list()`，`zram->bdev == NULL` 时访问 `NULL + 0x80`
  直接 Oops。现增加 `!zram->bdev` 判断，未配置 writeback 时安全跳过。
- **PathMask 4.14 写类 hook**：
  - `write_op_policy=eacces` 的 `O_CREAT` 判断改用 4.14 的 `regs[2]`，
    不再把 `dfd` 当 `pt_regs` 解引用（`0xffffffac` panic）；
  - 写类 syscall hook 改用 `SyS_*` 入口并按真实寄存器取路径；
  - 已实机验证 `touch`/`mkdir` 返回 `EACCES`，无 panic。

其余与 V7 相同：SukiSU 41179、SUSFS 2.4.0、NoMount 2.3.0、PathMask 4.14、
selinux_hook 内置 KPM、无 KPatch/kpimg。


## V7 后续修复 — PathMask 4.14 写类 hook

修复 PathMask 4.14 移植里两个会导致内核 panic 的问题：

- `sys_openat_entry` 在 `write_op_policy=eacces` 时把 `regs[0]` 当成
  `struct pt_regs *` 解引用；4.14 的 `SyS_openat` 参数是真实的
  `(dfd, filename, flags, mode)`，dfd=-100 时会访问 `0xffffffac` 并 oops。
  现在 4.14 直接读 `regs[2]` 的 `O_CREAT`。
- 写类 syscall hook（mkdirat/unlinkat/renameat/renameat2/linkat/symlinkat）
  仍硬编码 `__arm64_sys_*`，4.14 上注册失败且参数按 5.x pt_regs 读取。
  现在统一使用 `SyS_*`，并按真实寄存器取路径。

已实机验证：`touch` / `mkdir` 在隐藏目标上返回 `EACCES`，无 panic；
`rmmod` 正常。


本文件记录 V1–V7 每个版本**更新了什么、修复了什么**。Release 页面有对应卡刷包。

---

## V7 — 2026-11-14

**主题：NoMount 2.2.0 → 2.3.0**

更新：

- NoMount 内核驱动升级到上游 `v2.3.0-720`（commit `ab93ee3`），`NOMOUNT_BASE_VERSION "23"`；
- 规则改为 inode 基准：目标 rename/move 后仍指向同一数据，unlink 后自动重绑；
- 预打开 backing file 缓存：只读重定向 open+read+close 接近原生性能；
- 虚拟 inode 常驻 dcache，revalidate 改 O(1)；
- readdir 游标带哈希片段，并发增删规则不跳项/不重复。

修复：

- 单规则 + `--uid-range` 时 `nm_select_rule` 的 OOB 读；
- leaf RCU 退休、虚拟 dentry 恢复 `s_op` 顺序、`nm clear rules` 阻塞等 UAF/卡死问题；
- xattr 走 LSM 检查、虚拟 inode 清 SUID/SGID、虚拟 dentry 的 unlink/rename/rmdir 由 NoMount 接管；
- 跨 sb 代理 inode，修 FUSE / user-namespace bind mount 崩溃与空 dentry 解引用；
- kernfs 超级块不再劫持 `s_op`，修 `cgroup2` panic。

其余组件（SukiSU 41179、SUSFS 2.4.0、PathMask、selinux_hook、V6 的 `/access` 修复）不变。

---

## V6 — 2026-11-14

**主题：修掉 `/sys/fs/selinux/access` 固定应答指纹**

修复：

- KPM 1.1.6.1 的 `write_clean_access_seqno_response()` 原先把应答写死为
  `0 0 0 0 1 0`，这是公开资料记录过的旧版 selinux_hook 指纹，
  native 检测器会把它判为 FolkPatch/APatch；
- v4 原生过滤层 `security/selinux/selinux_query_filter.c` 里也有一份同样字符串；
- 两处统一改为真内核形状：

  ```
  0 ffffffff 0 ffffffff 1 0
  ```

  （allowed、0xffffffff、auditallow、auditdeny、seqno=1、flags）
- seqno 仍固定为干净值，DirtySepolicy 的 seqno 判据继续被隐藏。

结果：NativeCheck 的 `FolkPatch/APatch` 与 `检测SELinux Policy时发现可疑问题`
全部消失，KPM 全功能保留。

---

## V5 — 2026-11-14

**主题：selinux_hook 1.1.6.1 全量源码编入**

更新：

- 把 4521 行 / 124 函数的 KPM 源码编进内核（`security/selinux/selinux_hook_kpm/`）；
- 新增 `hook_wrap/unhook` 注册表垫片、`hook_fargsN_t` 参数块；
- 12 个真实 hook 接线：`sel_write_access`、`sel_write_context`、
  `security_read_policy`、`simple_read_from_buffer`、`sel_read_handle_status`、
  `sel_mmap_handle_status`、`selinux_status_update_policyload`、
  `security_setprocattr`、`selinux_setprocattr`、`context_struct_compute_av`、
  `string_to_context_struct`、`selinux_complete_init`；
- 启用 clean-policy 引擎：启动快照、独立 policydb、policy/AV/context 重定向；
- 4.14 无 `selinux_status_update_seqlock` / `selinux_policy_commit`，
  按源码 `if (addr)` 跳过（N/A）。

结果：`检测SELinux Policy时发现可疑问题` 消失；但 `/access` 固定应答
导致 `FolkPatch/APatch` 间歇回归（V6 修）。

---

## V4 — 2026-11-14

**主题：status 伪造 + 常开原生过滤层**

更新：

- `security/selinux/ss/status.c`：`sequence` 固定 4、`policyload` 固定 1；
- 新增 `security/selinux/selinux_query_filter.c`：常开过滤 access/context、
  seqno 探针、procattr（硬编码 su/apd/apatch/kpatch/kpm/kernelsu/susfs）；
- defconfig 增加 `CONFIG_SECURITY_SELINUX_QUERY_FILTER=y`。

结果：为 V5 的 clean-policy 引擎铺路；单独 v4 仍未彻底解决 SELinux 检测。

---

## V3 — 2026-11-14

**主题：移除 KPatch-Next / kpimg**

修复：

- 镜像内不再追加 KPatch-Next `kpimg`；
- 不再需要 KPatch-Next 模块 / `kpatch` 命令 / selinux_hook `.kpm` 加载器；
- `FolkPatch/APatch` 检测消失。

遗留：`检测SELinux Policy时发现可疑问题` 仍在。

---

## V2 — 2026-11-13

**主题：修“隐藏 SELinux 修改”开关 + KPM 双版本**

更新：

- 修 SukiSU 管理器“隐藏 SELinux 修改”开关在 4.14 上不可用、开启后不联动 KPM 的问题；
- 提供两个 AK3 包：标准版（无 KPM）与 KPM 版（kpimg + KPatch-Next + selinux_hook 模块）；
- 新增原生 UID 隐藏、兼容层修复（`ksu_kvcalloc`、`strncpy_from_user_nofault` 等）。

结果：可开机；NativeCheck 报 `FolkPatch/APatch`（kpimg）与 `SELinux Policy`。

---

## V1 — 2026-11-13

**主题：初始集成**

- Samsung `SM-A226B_13_Opensource` 4.14.186 基线；
- SukiSU-Ultra `builtin` v4.3.0-r2 / 41179；
- SUSFS v2.4.0（NonGKI 4.14 移植 + BakaSU 4.14.186 修复，18 个文件）；
- NoMount 2.2.0 内置；
- PathMask 4.14 LKM（`pathmask.ko` + `procguard.ko`）；
- AnyKernel3：`do.devicecheck=0`、`BLOCK=/dev/block/by-name/boot`、无 init_boot。

结果：可开机，基础功能可用；后续版本在此之上做 SELinux 反检测。
