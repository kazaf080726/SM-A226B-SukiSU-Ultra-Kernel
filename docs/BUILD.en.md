# Build & reproducibility

> [中文](BUILD.md) | **English**

This repository already **bundles** the SukiSU (`KernelSU/`) and NoMount (`NoMount/`) source,
so there is no need to clone the subprojects; `drivers/kernelsu` and `fs/nomount` are symbolic links.

Current kernel integration version: **V29** (SukiSU-Nova `builtin@57f6030` / KSU_VERSION **35114**).

## 1. Dependencies

Ubuntu 22.04 / 24.04 / 26.04 (WSL2 also works):

```bash
sudo apt-get update
sudo apt-get install -y build-essential bc bison flex libssl-dev libelf-dev \
    lz4 device-tree-compiler python3 zip unzip cpio rsync curl git zlib1g-dev
```

## 2. Toolchain

The `CC` path in the top-level `Makefile` is hard-coded, so the toolchain must be placed in `toolchain/` at the repository root:

```bash
bash ci/fetch_toolchain.sh     # AOSP clang-r383902 + GCC 4.9 binutils, about 330 MB
```

The two directories required:

```
toolchain/clang/host/linux-x86/clang-r383902/bin/clang
toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin/aarch64-linux-androidkernel-
```

## 3. Building

```bash
export ARCH=arm64
export PATH="$PWD/toolchain/gcc/linux-x86/aarch64/aarch64-linux-android-4.9/bin:$PWD/toolchain/clang/host/linux-x86/clang-r383902/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-androidkernel-
export CLANG_TRIPLE=aarch64-linux-gnu-

make O=out a22x_defconfig
make O=out -j"$(nproc)" KCFLAGS=-w \
     CONFIG_SECTION_MISMATCH_WARN_ONLY=y LDFLAGS_BUILD_ID=
```

Outputs:

```
out/arch/arm64/boot/Image
out/arch/arm64/boot/Image.gz
```

You can also use the scripts directly:

```bash
bash ci/build.sh          # pins KBUILD_BUILD_USER/HOST/TIMESTAMP, reproducible
bash ci/package.sh        # AnyKernel3 zip -> dist/
bash pathmask/build.sh    # PathMask LKM + KSU module zip -> dist/
```

`JOBS=n` controls parallelism; `OUT=...` changes the output directory.

## 4. Key configuration

In `arch/arm64/configs/a22x_defconfig`:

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

Notes: since V29 SELinux hiding is provided by the upstream builtin engine and SUSFS
cooperates through `CONFIG_KSU_SUSFS_INLINE_HOOK`; the V28 in-tree clean-policydb engine
is still compiled (dormant, `ksu_selinux_hide_active()` always false), and
`CONFIG_SECURITY_SELINUX_HOOK_KPM` / `CONFIG_SECURITY_SELINUX_QUERY_FILTER` no longer
exist; KPM stays disabled (`# CONFIG_KPM is not set`; the manager extension center shows
`NOT_SUPPORTED`).

## 5. Reproducible build

`ci/build.sh` pins:

- `KBUILD_BUILD_USER=A226B`, `KBUILD_BUILD_HOST=a22x`, `KBUILD_BUILD_VERSION=1`;
- `KBUILD_BUILD_TIMESTAMP` is taken from `ci/repro-date.txt` (incremented with each
  release; V29 is `2026-11-29 00:00:00 UTC`);
- `LOCALVERSION=""`, to prevent `setlocalversion` from appending `+`.

The same source + the same `repro-date.txt` should yield a byte-for-byte identical `Image`.

## 6. Common issues

- **`linux/static_call.h: No such file`**: 4.14 has no such header, and a version guard already
  exists on the SukiSU side; if you get this error after updating KernelSU, check
  `KernelSU/kernel/kernel_includes.h`.
- **`access_ok()` argument count**: 4.14 takes 2 arguments; the new builtin branch's 4.14 ABI
  adaptation already handles this.
- **`kvcalloc` / `strncpy_from_user_nofault` undefined**: 4.14 does not have them; use the
  `ksu_kvcalloc` / `ksu_strncpy_from_user_nofault` compatibility layer.
- **`ksu_su_compat_enabled` type**: since V29 it is a `static_key_true` (`fs/exec.c`,
  `fs/open.c`, `fs/stat.c`); call sites should use
  `static_branch_likely(&ksu_su_compat_enabled)`.
- **`ksu_handle_sys_read` arguments**: the 4.14 ABI is `ksu_handle_sys_read(fd)` with a single
  argument (`fs/read_write.c`); do not revert to the upstream multi-argument version.
- **Broken symbolic links**: cloning on Windows requires symlink support to be enabled, or just
  build inside WSL/Linux.

## 7. ccache (optional)

`ci/build.sh` supports `USE_CCACHE=1` to wrap clang with ccache:

```bash
export USE_CCACHE=1
export CCACHE_DIR="$PWD/.ccache"   # default is .ccache under the repository
bash ci/build.sh
```

ccache is addressed by preprocessed content and only reuses compilation units whose inputs are
exactly identical; source changes invalidate entries as expected.
It is enabled by default in GitHub Actions, which caches `.ccache` via `actions/cache`
(limit 1.5 GB per run).

## 8. GitHub Actions

The repository ships `.github/workflows/build.yml`, which uses the same `ci/` scripts as local builds:

- push to `main` (source/config changes) → automatically build, package, and upload Actions artifacts;
- push a `v*` tag → additionally create/update a GitHub Release with the AnyKernel3 and PathMask packages attached;
- `workflow_dispatch` → manually trigger a single run;
- the toolchain is cached with `actions/cache`, so the second build does not download it again;
- at the end of the build, `ci/verify-features.sh` is forced to run (65 checks: configs, symbols,
  the SELinux engine, Image markers, PathMask, AnyKernel3); if any single check is missing the run
  fails, no artifacts are uploaded and no Release is published;
- the build log is scanned by `ci/verify-log.sh`; any `warning:` / `error:` /
  `Syntax error` makes the run fail, guaranteeing every build log is clean.

Artifacts are on the Actions run page under Artifacts, already separated by type:

- `A226B-Image-<run>`: `Image.gz`
- `A226B-AnyKernel3-<run>`: kernel flashable zip
- `A226B-Modules-<run>`: kernel module package (if any)
- `A226B-PathMask-<run>`: PathMask module package
- `A226B-verify-logs-<run>`: `build.log`, `feature-verify.txt`, `ccache-stats.txt`

---

## 9. Upstream source (V29 new builtin branch)

The V29 kernel integration comes from the `builtin` branch of SukiSU-Nova's official Forgejo repository:

```bash
git clone --depth 1 --branch builtin \
    https://git.zako.shirkneko.top:20004/shirkneko/SukiSU /tmp/sukisu
# kernel integration branch = builtin @ 57f6030
```

- Official repository: `https://git.zako.shirkneko.top:20004/shirkneko/SukiSU`
  (GitHub `SukiSU-Nova/SukiSU-Nova` is a mirror/historical);
- this repository already bundles the corresponding source (`KernelSU/`); the clone above is only
  for verifying the upstream identity;
- the manager is built by main-branch CI (commit count 4118 → versionCode 35114); the manager APK
  and ksud must both be **35114** (`ksud 3.0.0 (uapi: 6)`).

## 10. SukiSU version pinning (`ci/manager-version.txt`)

The V29 kernel KSU_VERSION is pinned to **35114**, matching the manager's versionCode:

- `ci/manager-version.txt` contains one line of plain digits (currently `35114`);
- when the `KSU_VERSION_OVERRIDE` environment variable is not set, `ci/build.sh` reads that file
  and passes it to `KernelSU/kernel/Makefile`;
- the resulting full version string is `v3.0.0-r1-<KSU_VERSION>@a22x` (for V29:
  `v3.0.0-r1-35114@a22x`);
- the manager versionCode formula is `30000 + upstream main commit count + 996`
  (V29: 30000 + 4118 + 996 = 35114), but for reproducibility and a stable baseline, releases
  still use the value pinned in `ci/manager-version.txt`;
- an explicit `KSU_VERSION_OVERRIDE` environment variable still takes precedence; GitHub Actions
  also supports temporary overrides via the `ksu_version` input on manual triggers.

## 11. V29 build notes (new builtin branch)

- **unity build**: the core is compiled as a single translation unit `core/init.o`
  (`KernelSU/kernel/kbuild-config/`); new core source files must be added to the unity list —
  do not add per-file Makefile rules for them;
- **`-std=gnu17`**: the unity-build target probes `-std=gnu11` / `-std=gnu17` / higher standards
  via `cc-option` (`kbuild-config/cflags.mk`); V29 is written against gnu17 semantics, so do not
  lower the standard;
- **KPM disabled**: `# CONFIG_KPM is not set`; `extension/kpm*` is not on any feature path and the
  manager extension center shows `NOT_SUPPORTED`;
- **4.14 ABI adaptation points** (must be preserved when updating the upstream source): the
  `static_key_true` type of `ksu_su_compat_enabled`, the single-argument
  `ksu_handle_sys_read(fd)`, and the app-uid `reboot(0xdeadbeef)` supercall guard;
- **SELinux hiding**: the new engine lives in `KernelSU/kernel/feature/selinux_hide*.c` and
  cooperates with SUSFS through `CONFIG_KSU_SUSFS_INLINE_HOOK`; the V28 engine is only the dormant
  rollback path.
