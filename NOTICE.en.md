# NOTICE / third-party code and licenses

> [中文](NOTICE.md) | **English**

This is a **Linux 4.14.186 kernel integration repository for the Samsung Galaxy A22 5G
(SM-A226B)**, free and public, buildable by anyone. Most files come from Samsung's
official open-source kernel release; the rest are build scripts, configuration,
porting code and documentation added by this project.

## License overview

| Part | License | Source |
|---|---|---|
| Samsung 4.14.186 kernel source | GPL-2.0 | Samsung Open Source Release Center |
| This project's scripts, README, patches, SELinux hiding adaptation | GPL-2.0 | this repository |
| SukiSU-Nova (kernel + manager, formerly SukiSU-Ultra) | GPL-2.0 | Forgejo: https://git.zako.shirkneko.top:20004/shirkneko/SukiSU (`builtin@57f6030` / manager 35114; GitHub `SukiSU-Nova/SukiSU-Nova` is a mirror/historical) |
| SUSFS v2.4.0 | GPL-2.0 | https://gitlab.com/simonpunk/susfs4ksu |
| NoMount v2.3.1 (kernel part) | GPL-2.0 | https://github.com/maxsteeel/nomount |
| NoMount metamodule/WebUI | GPL-3.0 | same, not shipped here |
| PathMask v2.8.3 (4.14 port) | GPL-2.0 | https://github.com/Andrea-lyz/LKM-PathMask |
| AnyKernel3 | see upstream | https://github.com/osm0sis/AnyKernel3 |

`LICENSE` contains the GPL-2.0 text for this project's own parts and the kernel
source; upstream components remain under the LICENSE of their own repositories.

## Notes

- Since V28, **KPM / selinux_hook / KPatch-Next / kpimg have all been removed**, and V29 keeps
  them removed/disabled (kernel `# CONFIG_KPM is not set`; the manager extension center shows
  `NOT_SUPPORTED`);
- the V28 in-house 4.14 SELinux hiding engine (`security/selinux/ksu_selinux_hide.h` +
  `ss/services.c` + `selinuxfs.c` + `hooks.c`) is **kept in the tree but dormant**:
  `ksu_selinux_hide_active()` always returns false and it only serves as a rollback path;
- since V29 the actual SELinux hiding is provided by the **engine shipped with the upstream
  builtin branch** (`KernelSU/kernel/feature/selinux_hide*.c`: selinuxfs hooks + hide list +
  fake status, adapted to 4.14 + SUSFS), which is provided by upstream SukiSU-Nova under
  GPL-2.0;
- the V29 **built-in Zygisk (NyaZygisk)** is provided by the SukiSU-Nova manager 35114 / ksud;
  no third-party module such as Zygisk Next is needed;
- PathMask explicitly states that it must not be used to bypass game anti-cheat; follow its
  upstream disclaimer.

## Free distribution

- Official releases of this project are permanently free: no paid versions, paid
  services or license keys.
- Forking, modifying, building and redistributing are allowed, but you must:
  - comply with the GPL license of each component;
  - keep the original authors, source links and this NOTICE;
  - not claim to be the official paid/exclusive build, or remove copyright notices.

## Disclaimer

- Flashing, unlocking the bootloader and modifying the boot partition are risky and
  may cause data loss, a non-booting device or permanent KNOX tripping.
- This project is provided "as is", without any express or implied warranty; you
  use it at your own risk.
- Samsung, KNOX, SukiSU, SUSFS, NoMount, PathMask and other names/trademarks belong
  to their respective owners.
