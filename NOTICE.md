# NOTICE / 第三方代码与许可

> 中文（默认） | [English](NOTICE.en.md)

本项目是 **Samsung Galaxy A22 5G (SM-A226B) 的 Linux 4.14.186 内核集成仓库**，
免费公开、可自行编译。仓库中大部分文件来自三星官方开源内核，
其余为本项目新增的构建脚本、配置、移植代码与文档。

## 许可概览

| 部分 | 许可 | 来源 |
|---|---|---|
| Samsung 4.14.186 内核源码 | GPL-2.0 | Samsung Open Source Release Center |
| 本项目构建脚本、README、patches、SELinux 隐藏适配 | GPL-2.0 | 本仓库 |
| SukiSU-Nova（内核 + 管理器，原 SukiSU-Ultra） | GPL-2.0 | Forgejo：https://git.zako.shirkneko.top:20004/shirkneko/SukiSU（`builtin@57f6030` / 管理器 35114；GitHub `SukiSU-Nova/SukiSU-Nova` 为镜像/历史） |
| SUSFS v2.4.0 | GPL-2.0 | https://gitlab.com/simonpunk/susfs4ksu |
| NoMount v2.3.1（内核部分） | GPL-2.0 | https://github.com/maxsteeel/nomount |
| NoMount Metamodule/WebUI | GPL-3.0 | 同上（未包含在本仓库） |
| PathMask v2.8.3（4.14 移植） | GPL-2.0 | https://github.com/Andrea-lyz/LKM-PathMask |
| AnyKernel3 | 见上游 | https://github.com/osm0sis/AnyKernel3 |

`LICENSE` 为本仓库自有部分与内核源码的 GPL-2.0 文本；上游组件仍以各自仓库的
LICENSE 为准。

## 说明

- V28 起 **KPM / selinux_hook / KPatch-Next / kpimg 均已移除**，V29 继续保持移除/关闭
  （内核 `# CONFIG_KPM is not set`，管理器扩展中心显示 `NOT_SUPPORTED`）；
- V28 的自研 4.14 内建 SELinux 隐藏引擎（`security/selinux/ksu_selinux_hide.h` +
  `ss/services.c` + `selinuxfs.c` + `hooks.c`）**保留在树内但休眠**，
  `ksu_selinux_hide_active()` 恒返回 false，仅作为回滚路径；
- V29 起实际 SELinux 隐藏由**上游 builtin 分支自带引擎**承担
  （`KernelSU/kernel/feature/selinux_hide*.c`，selinuxfs hook + hide list + fake status，
  适配 4.14 + SUSFS），该部分随 SukiSU-Nova 上游以 GPL-2.0 提供；
- V29 的**内置 Zygisk（NyaZygisk）**由 SukiSU-Nova 管理器 35114 / ksud 提供，
  不需要 Zygisk Next 等第三方模块；
- PathMask 明确声明不用于规避游戏反作弊；请遵守其上游免责声明。

## 免费与分发

- 本项目官方发布永久免费，不提供付费版本、付费服务或授权码。
- 允许 fork、修改、自行编译和再分发，但必须：
  - 遵守对应组件的 GPL 许可；
  - 保留原作者、来源链接和本 NOTICE；
  - 不得声称是官方付费独家版本，或删除版权声明。

## 免责声明

- 刷机、解锁 BootLoader、修改 boot 分区均有风险，可能导致数据丢失、
  无法开机或 KNOX 永久熔断。
- 本项目按“现状”提供，不提供任何明示或暗示担保；使用风险由使用者自行承担。
- Samsung、KNOX、SukiSU、SUSFS、NoMount、PathMask 等名称和商标归各自所有者。
