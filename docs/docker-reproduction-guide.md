# Embedded Linux 实验 Docker 复现指南

> 本文档由 `embedded-linux-labs` 仓库中的真实执行记录（`logs/` 下 P0–P9 日志、`scripts/` 下脚本）反推重写，
> 所有命令、路径、版本号、校验和、镜像尺寸均取自对应日志原文，不含占位路径与占位链接。
> 文档对应仓库状态：`/home/breezy/embedded-linux-labs`（WSL2 Ubuntu 22.04），总占用约 20 GB。

---

## 0. 前置声明（务必先读）

### 0.1 依赖外部网络的资源（必须能访问下列地址）

| 资源 | 真实下载地址 | 体积 / 校验和 | 记录来源 |
|---|---|---|---|
| Ubuntu 基础包 | `https://mirrors.tuna.tsinghua.edu.cn/ubuntu/`（或官方 `http://archive.ubuntu.com/ubuntu/`） | apt 源，约 1–2 GB | `logs/00-apt-mirror-setup.log` |
| crosstool-NG 源码 | 首选 tarball：`https://codeload.github.com/crosstool-ng/crosstool-ng/tar.gz/refs/tags/crosstool-ng-1.27.0`<br>备用：`git clone https://github.com/crosstool-ng/crosstool-ng.git`（`build/ctng-src`） | 源码约 5 MB；本次日志未记录 commit，重建时请记录 `git log -1` 或所用 tarball tag | `logs/01-toolchain/01-bootstrap-build.log` |
| U-Boot v2023.01 | `https://codeload.github.com/u-boot/u-boot/tar.gz/refs/tags/v2023.01` | 23 930 466 B<br>`sha256=6214cfb022f1b99b1a021eae1e09a9671c464bfa012c43e440f49c19e3595c09` | `logs/02-uboot/01-uboot-source-download.log` |
| Linux 内核 6.1.193 | `https://mirrors.tuna.tsinghua.edu.cn/kernel/v6.x/linux-6.1.193.tar.xz`<br>（官方：`https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.1.193.tar.xz`） | `sha256=e47276bbbc8aa191c5421ff2f6e0da87e25073042bc242e4afb1e53ab4ddcd80`（与 kernel.org `sha256sums.asc` 一致） | `logs/03-kernel/02-fetch-source.log` |
| BusyBox 1.38.0 | `https://busybox.net/downloads/busybox-1.38.0.tar.bz2` | `sha256=34f9ea6ff8636f2c9241153b9114eefa9e65674a45318ae1ef95bb5f31c53bb2` | `logs/04-busybox-nfs/02-fetch-busybox.log` |
| zlib 1.3.1 | `https://www.zlib.net/fossils/zlib-1.3.1.tar.gz` | 1 512 791 B<br>`sha256=9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23` | `logs/06-libs/13-lab9-summary.md` |
| Buildroot 2023.02.11 | `https://buildroot.org/downloads/buildroot-2023.02.11.tar.gz` | `sha256=ee894038d8a43fe29d9c8139743a027b3b4fe058d7cd81b63652b93089a29dce` | `logs/07-buildroot/03-tarball-sha256.txt` |
| Buildroot 依赖包镜像 | `https://sources.buildroot.net`（`BR2_PRIMARY_SITE`） | 按包按需下载 | `logs/07-buildroot/06-defconfig.log` |
| GDB 14.2（目标端 gdbserver） | `https://ftp.gnu.org/gnu/gdb/gdb-14.2.tar.xz` | `sha256=2d4dd8061d8ded12b6c63f55e45344881e8226105f4d2a9b234040efa5ce7772` | `logs/08-app-debug/03-probe3.log` |

已知网络坑（来自真实日志）：

- `github.com` 在本实验宿主上被解析到 `127.0.0.1`（`logs/03-kernel/02-fetch-source.log`），
  因此 U-Boot 改用 `codeload.github.com` 断点续传下载 tarball，内核改用 TUNA 镜像下载；
  若复现时 GitHub 不可达，直接把上表 URL 替换为对应 TUNA / USTC 镜像即可，校验和不变。
- `git.kernel.org` 浅克隆曾出现 `early EOF`，`cdn.kernel.org` 限速约 29 KB/s：大文件优先走镜像 + `sha256sum -c` 校验。

### 0.2 下载地址可达性实测（2026-12-07，`curl -sIL`）

复现前请自行确认网络；下表为本机实际返回的 HTTP 状态码：

| 地址 | 状态 |
|---|---|
| `https://mirrors.tuna.tsinghua.edu.cn/kernel/v6.x/linux-6.1.193.tar.xz` | 200 |
| `https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.1.193.tar.xz` | 200 |
| `https://codeload.github.com/u-boot/u-boot/tar.gz/refs/tags/v2023.01` | 200 |
| `https://codeload.github.com/crosstool-ng/crosstool-ng/tar.gz/refs/tags/crosstool-ng-1.27.0` | 200 |
| `https://busybox.net/downloads/busybox-1.38.0.tar.bz2` | 200 |
| `https://www.zlib.net/fossils/zlib-1.3.1.tar.gz` | 200 |
| `https://buildroot.org/downloads/buildroot-2023.02.11.tar.gz` | 200 |
| `https://ftp.gnu.org/gnu/gdb/gdb-14.2.tar.xz` | 200 |
| `https://mirrors.tuna.tsinghua.edu.cn/ubuntu/` | 200 |
| `https://sources.buildroot.net/` | 403（根路径禁止目录列表，属正常；作为 `BR2_PRIMARY_SITE` 仍可用） |
| `https://zlib.net/zlib-1.3.1.tar.gz` | **404**（必须用 `fossils/` 路径） |
| `https://github.com/crosstool-ng/crosstool-ng.git/info/refs` | **000（连接失败，域名被劫持）** → 用上表 codeload tarball 代替 |

### 0.3 宿主平台限制（Docker 化后依然成立）

| 限制项 | 具体影响 | 应对 |
|---|---|---|
| **无 KVM 加速** | WSL2 / Docker Desktop 下 `/dev/kvm` 不可用，`qemu-system-arm` 只能 TCG 软件模拟 | 所有 QEMU 命令均**不加** `-enable-kvm`；启动到 `login:` 约 10–30 s，可接受 |
| **TAP/Bridge 需要网络特权** | `ip tuntap add` / `ip link add type bridge` 需要 `CAP_NET_ADMIN` | 容器以 `--privileged` 启动（本文默认）；日志中真实做法是先用 root 预建 `tap0`，再以普通用户跑 QEMU |
| **NFS 服务端依赖宿主内核 `nfsd`** | 容器内 `rpc.nfsd` 需要宿主内核带 `nfsd` 模块 | 本实验宿主 `/proc/fs/nfsd/versions` = `+3 +4 +4.1 +4.2`（已确认可用）；容器需 `--privileged` |
| **loop 分区扫描需要 `CAP_SYS_ADMIN`** | `losetup -f --show --partscan images/sd.img` 需要 `/dev/loop-control` 及容器 `/dev` 完整设备节点 | `--privileged`；日志中真实使用 `losetup --partscan` 挂出 `/dev/loop0p1..p3` |
| **容器内无 systemd** | 原环境用 `systemctl start nfs-kernel-server` 类操作，容器内不可用 | 改为直接拉起 `rpcbind` / `rpc.nfsd` / `rpc.mountd` / `in.tftpd`（见 §5.5） |
| **路径与用户名固定** | `logs/` 中大量绝对路径为 `/home/user/embedded-linux-labs`、工具链 `/home/user/x-tools/...`、`/srv/tftp` | 容器内保持同一路径（§3 挂载 + `WORKDIR`），否则 NFS `root=` 参数、`/etc/exports`、`bootargs` 全部要改 |
| **WSL2 NAT 不转发 ICMP** | 目标机 `ping 192.168.0.1`（网关）通，`ping 114.114.114.114` 100% 丢包（`logs/07-buildroot/14-lab10-summary.md`） | 这是预期现象，用"网关可达"作为链路判据，不要用外网 ping 判失败 |

> **关于本机验证程度（如实说明）**：本文的 apt 包名、下载地址、版本号、校验和、镜像尺寸与命令均已在
> Ubuntu 22.04 上校验或取自真实日志；但**本文档未在本机执行 `docker build` 实测**——
> 本机 Docker Desktop 引擎未运行（`docker ps` 报 `open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified`），
> 仅有 WSL 内的 Docker CLI 残留（`/usr/bin/docker -> /mnt/wsl/docker-desktop/cli-tools/usr/bin/docker`）。
> 首次构建请按 §2.3 的校验清单逐项确认。

---

## 1. 版本与校验和矩阵（全部为真实执行值）

| 组件 | 实际版本 | 关键参数 | 记录来源 |
|---|---|---|---|
| 宿主系统 | Ubuntu 22.04.5 LTS，内核 `6.18.33.2-microsoft-standard-WSL2`，x86_64 | — | `logs/00-env.log` |
| 宿主工具 | gcc 11.4.0、make 4.3、git 2.34.1、QEMU 6.2.0、gdb-multiarch 12.1 | — | `logs/00-env.log`、`logs/08-app-debug/00-summary.md` |
| 模拟目标 | `qemu-system-arm -M vexpress-a9 -m 128M`，ARMv7 Cortex-A9 EABIhf | `-display none -serial stdio` | 全部 `scripts/lab06-08-boot/*.py` |
| 交叉工具链 | `arm-training-linux-musleabihf`（crosstool-NG 自建） | GCC 16.2.0 / binutils 2.47 / musl 1.2.6 / 内核头 6.1.175 / cortex-a9 + neon + hard-float / 启用 C++ | `logs/01-toolchain/00-summary.md` |
| 工具链占用 | 317 MB | sysroot 85 MB，`bin/arm-linux-gcc` 为别名软链 | 同上 |
| U-Boot | v2023.01 | `vexpress_ca9x4_defconfig`；环境变量存 FAT（`uboot.env`） | `logs/02-uboot/00-summary.md` |
| 内核 | Linux 6.1.193（`6.1.193+`） | `vexpress_defconfig` 起点；关 `GCC_PLUGINS`、开 `DEVTMPFS_MOUNT` | `logs/03-kernel/00-summary.md` |
| BusyBox | 1.38.0（静态） | `CONFIG_STATIC=y`、`INIT` + `FEATURE_USE_INITTAB`，`TC` 关闭 | `logs/04-busybox-nfs/08-summary.md` |
| Buildroot | 2023.02.11 | 外部 musl 工具链复用 P1 工具链；`BR2_PRIMARY_SITE=https://sources.buildroot.net` | `logs/07-buildroot/14-lab10-summary.md` |
| gdbserver / gdb | gdbserver 14.2（静态 strip 后 629 304 B）/ 宿主 gdb-multiarch 12.1 | `LDFLAGS=-static`，`--disable-gdb --disable-gas --disable-ld` | `logs/08-app-debug/00-summary.md` |

产物尺寸（可用于校验复现是否成功）：

| 产物 | 尺寸 | 来源 |
|---|---|---|
| `images/zImage-6.1.193-vexpress` | 5 525 688 B | `logs/03-kernel/00-summary.md` |
| `images/vexpress-v2p-ca9-6.1.193.dtb` | 14 081 B | 同上 |
| `images/rootfs.squashfs`（lab8 阶段） | 745 472 B | `logs/05-devices-blockfs/06-lab8-images.log` |
| `images/rootfs.squashfs`（lab11 阶段） | 1 306 624 B | `logs/08-app-debug/11-lab11-image.log` |
| `images/rootfs.squashfs`（lab12 最终） | 1 626 112 B，`sha256=d229dcd7f3dfd58820dde6b302cf5778613f30b5f8e450f6245424ddf08bdade` | `logs/08-app-debug/14-lab12-image.log` |
| `build/buildroot/zImage` | 5 524 752 B | `logs/07-buildroot/14-lab10-summary.md` |
| `images/buildroot-rootfs.ext2` | 125 829 120 B | 同上 |
| `images/buildroot-rootfs.tar` | 4 065 280 B | 同上 |
| `build/sdrootfs/bin/busybox` | 1 242 276 B（静态） | `logs/04-busybox-nfs/08-summary.md` |
| `build/lab11/app` / `app-dbg` | 5 416 B / 45 776 B | `logs/08-app-debug/00-summary.md` |

---

## 2. 构建实验镜像

### 2.1 Dockerfile（已去重，可直接构建）

放置为 `<仓库>/docker/Dockerfile`。包清单来自 `logs/00-env.log`（宿主实际安装）与仓库 `README.md` 的运行环境声明，
已逐项在 Ubuntu 22.04 上验证存在（`apt-cache policy` 全部有候选版本，无 `(none)`）。

```dockerfile
# Embedded Linux 实验镜像：与 logs/ 中真实执行环境对齐（Ubuntu 22.04 + QEMU 6.x + musl 交叉链构建依赖）
FROM ubuntu:22.04

ARG DEBIAN_FRONTEND=noninteractive
ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    TZ=Asia/Shanghai

# 包分组（详见下方说明），单层安装后清理 apt 缓存
RUN apt-get update && apt-get install -y --no-install-recommends \
      build-essential bc flex bison libncurses-dev libssl-dev libelf-dev \
      autoconf automake libtool-bin pkg-config gawk gettext texinfo help2man gperf \
      wget curl ca-certificates git xz-utils bzip2 zip unzip cpio rsync \
      file patch diffutils bsdmainutils graphviz less vim sudo kmod \
      qemu-system-arm qemu-user gdb-multiarch gdbserver \
      nfs-kernel-server nfs-common rpcbind tftpd-hpa tftp-hpa \
      squashfs-tools dosfstools mtools e2fsprogs fdisk parted util-linux \
      iproute2 net-tools iptables iputils-ping tcpdump \
      python3 python3-dev python3-pip \
    && rm -rf /var/lib/apt/lists/*

# 与 logs/ 一致的绝对路径约定（脚本 BASE 自动推导，工具链默认在 $HOME/x-tools）
ENV HOME=/home/user \
    REPO=/home/user/embedded-linux-labs \
    TOOLCHAIN=/home/user/x-tools/arm-training-linux-musleabihf \
    TFTPROOT=/srv/tftp
ENV PATH=${TOOLCHAIN}/bin:${PATH}

RUN mkdir -p /home/user/embedded-linux-labs /srv/tftp && chmod 1777 /srv/tftp
WORKDIR /home/user/embedded-linux-labs
CMD ["/bin/bash"]
```

包分组说明（对应真实依赖链）：

- `build-essential bc flex bison libncurses-dev libssl-dev libelf-dev`：内核与 U-Boot 编译（`menuconfig` 需要 ncurses，签名/模块需要 ssl、elf）；
- `autoconf automake libtool-bin pkg-config gawk gettext texinfo help2man gperf`：crosstool-NG 的 `./bootstrap` 与 `configure` 硬依赖（缺 `gperf/texinfo/help2man` 会在 bootstrap 阶段失败）；
- `wget curl git xz-utils bzip2 zip unzip cpio rsync`：源码获取与解包（内核 `.tar.xz`、BusyBox `.tar.bz2`、Buildroot `.tar.gz`）；
- `qemu-system-arm qemu-user`：`vexpress-a9` 系统模拟 + `qemu-arm` 用户态跑工具链验证与 app 冒烟；
- `gdb-multiarch gdbserver`：lab12 远程调试（宿主用 `gdb-multiarch`，目标端 gdbserver 由源码重编）；
- `nfs-kernel-server nfs-common rpcbind tftpd-hpa tftp-hpa`：NFS root 与 TFTP 启动链；
- `squashfs-tools dosfstools mtools e2fsprogs fdisk parted util-linux`：`mksquashfs`/`mkfs.vfat`/`mcopy`/`mkfs.ext4`/`parted`/`losetup`；
- `iproute2 net-tools iptables iputils-ping tcpdump kmod`：TAP 桥接、目标机侧 `ifconfig`、`modprobe nfsd`；
- `python3 python3-dev python3-pip`：`scripts/lab06-08-boot/*.py` 用 pty 驱动 QEMU 会话。

### 2.2 构建命令

```bash
cd /home/user/embedded-linux-labs
docker build -f docker/Dockerfile -t embedded-linux-lab:1.0 docker/
```

### 2.3 构建后自检（逐条应通过）

```bash
docker run --rm embedded-linux-lab:1.0 bash -lc '
  qemu-system-arm --version | head -1
  qemu-arm --version | head -1
  gdb-multiarch --version | head -1
  mksquashfs -version | head -1
  mkfs.vfat --help >/dev/null && echo vfat-tools-ok
  which in.tftpd rpc.nfsd rpc.mountd exportfs python3
  dpkg -l | grep -c "^ii" '
```

期望：`QEMU emulator version 6.2.0`、`mksquashfs version 4.5`、`in.tftpd/rpc.nfsd/rpc.mountd/exportfs` 均有路径输出。

### 2.4 若无外网时的替代路径

| 组件 | 替代做法 |
|---|---|
| apt | 宿主 apt 源换成 TUNA（真实记录见 `logs/00-apt-mirror-setup.log`，原 `sources.list` 备份为 `/etc/apt/sources.list.bak-20261206`），镜像内同法替换后 `apt-get update` |
| 内核 / U-Boot / BusyBox / Buildroot | 先在有网机器下载并核对 §0.1 的 `sha256`，放入仓库 `downloads/`（本仓库现有 `downloads/linux-6.1.193.tar.xz`、`downloads/buildroot-2023.02.11.tar.gz`），构建时直接用本地文件 |
| Buildroot 包 | `BR2_PRIMARY_SITE` 已指向 `https://sources.buildroot.net`；离线时改为本地 `BR2_DL_DIR`（日志中 `downloads/buildroot-dl` 为实际下载缓存目录） |

---

## 3. 启动容器（路径与权限必须对齐）

```bash
# 在宿主仓库根目录执行
docker run -it --name elab --privileged \
  -v "$PWD":/home/user/embedded-linux-labs \
  -w /home/user/embedded-linux-labs \
  embedded-linux-lab:1.0 bash
```

参数逐项理由：

| 参数 | 必要性 |
|---|---|
| `--privileged` | 容器内需要 `losetup --partscan`（`CAP_SYS_ADMIN`）、`ip tuntap`/`ip link add type bridge`（`CAP_NET_ADMIN`）、`rpc.nfsd`（挂 `nfsd` 伪文件系统）、访问 `/dev/loop-control` 与 `/dev/net/tun` |
| `-v "$PWD":/home/user/embedded-linux-labs` | `logs/` 中 NFS `root=`、`/etc/exports`、`nfsroot=` 全部写死该路径；换路径则这些参数必须同步改 |
| `-w /home/user/embedded-linux-labs` | `scripts/*` 的 `BASE="${BASE:-$(dirname $0)/../..}"` 以仓库根为基准，必须在该树内执行 |

> 收紧权限的替代方案（`--cap-add SYS_ADMIN --cap-add NET_ADMIN --cap-add MKNOD --device /dev/net/tun:/dev/net/tun` + 手动 `mknod` loop 设备）本次未实测，不作为默认推荐。

容器内一次性初始化（每次新容器执行）：

```bash
# 1) 确认 nfsd 可用（宿主内核提供）
modprobe nfsd 2>/dev/null; cat /proc/fs/nfsd/versions     # 期望 +3 +4 +4.1 +4.2

# 2) TFTP 根目录（logs/00-env.log 中真实值）
mkdir -p /srv/tftp && chmod 1777 /srv/tftp

# 3) 目录骨架（与 logs/ 一致）
mkdir -p build images nfsroot download logs

# 4) 校验工具链是否已存在（首次为空，走 §5.2 自建）
ls /home/user/x-tools/arm-training-linux-musleabihf/bin 2>/dev/null | head
```

---

## 4. 仓库与日志路径对照（避免找不到文件）

`logs/` 报告中出现的 `labs/labXX/...` 是历史路径表述，仓库实际布局如下（`scripts/` 目录已按实验重组）：

| 日志中的路径 | 仓库实际路径 |
|---|---|
| `labs/lab11/app.c` | `scripts/lab11-app/app.c` |
| `labs/lab11/build-app.sh` | `scripts/lab11-app/build-app.sh` |
| `labs/lab12/lab12.gdb` | `scripts/lab12-gdb/lab12.gdb` |
| `lab/lab5-build-kernel.sh` | `scripts/lab05-kernel/build-kernel.sh` |
| `lab/lab5_boot.py` … `lab/lab8c_boot.py` | `scripts/lab06-08-boot/lab5_boot.py` … `lab8c_boot.py` |
| `lab/lab1/toolchain-hello/` | `lab/lab1/toolchain-hello/`（未搬动） |
| `scripts/qemu-net/wsl-net-up.sh` | 同名，TAP/bridge 建立脚本 |

**已知不一致（使用前需修）**：`scripts/lab11-app/build-app.sh` 与 `scripts/lab12-gdb/run-lab12.sh` 内部仍引用旧 `labs/lab11`、`labs/lab12` 路径。两种处理方式：

```bash
# 方式 A：建立兼容软链（最省事，不改脚本）
cd /home/user/embedded-linux-labs
mkdir -p labs
ln -sfn ../scripts/lab11-app labs/lab11
ln -sfn ../scripts/lab12-gdb labs/lab12

# 方式 B：改脚本内的 BASE 相对路径（略）
```

统一的环境变量（写进容器 shell 即可）：

```bash
export REPO=/home/user/embedded-linux-labs
export TOOLCHAIN=/home/user/x-tools/arm-training-linux-musleabihf
export SYSROOT=$TOOLCHAIN/arm-training-linux-musleabihf/sysroot
export PATH=$TOOLCHAIN/bin:$PATH
export TFTPROOT=/srv/tftp
```

---

## 5. 逐步复现（P0–P9，命令与日志一致）

每个小节结构：**目标 → 真实命令 → 期望结果/断言 → 对应日志**。
执行顺序不可颠倒：P1 工具链是后续全部编译的前置，P2 的 `sd.img` 是 P5 之后所有启动活动的载体。

### 5.1 P0：环境准备与基线核对

```bash
# 系统信息（对应 logs/00-env.log）
cat /etc/os-release | head -3
uname -a
gcc --version | head -1; make --version | head -1; qemu-system-arm --version | head -1

# 关键服务与目录
exportfs -v                      # 此时应为空输出或报 no exports
ls -ld /srv/tftp
```

断言：`Ubuntu 22.04.x`、`QEMU emulator version 6.2.0`、`/srv/tftp` 权限 `1777`。

### 5.2 P1：crosstool-NG 自建 musl 交叉工具链（耗时基准 34m45s）

```bash
# 1) 获取源码并 bootstrap（logs/01-toolchain/01-bootstrap-build.log）
cd /home/user/embedded-linux-labs/build
# 首选：codeload master tarball（本机实测 200；github.com 直连被劫持时仍可用）
# 说明：crosstool-NG 的版本决定它认识哪些组件版本。本次实验用到 GCC 16.2.0 / musl 1.2.6，
#       需要足够新的 crosstool-NG（master 或 1.28+）；若发现 CT_GCC_VERSION 里没有 16.2.0，
#       换更新的 tarball（refs/tags/... 或 refs/heads/master）即可，不影响后续步骤。
curl -L -o ctng.tar.gz \
  https://codeload.github.com/crosstool-ng/crosstool-ng/tar.gz/refs/heads/master
rm -rf ctng-src && mkdir ctng-src && tar -xzf ctng.tar.gz -C ctng-src --strip-components=1
# 备用：git clone https://github.com/crosstool-ng/crosstool-ng.git ctng-src
cd ctng-src && ls config/libc/musl.in >/dev/null && \
  grep -rn "CT_GCC_VERSION" config/comp-libs/gcc.in | head -3
./bootstrap
./configure --enable-local
make -j"$(nproc)"          # 生成 ./ct-ng

# 2) 配置目标三元组与组件版本（关键项，来自 logs/01-toolchain/06-final-config.txt）
./ct-ng arm-training-linux-musleabihf
./ct-ng menuconfig      # 或直接改 .config，必须满足下面 4 条硬性要求
#   CT_LIBC_MUSL=y                 （C 库 musl）
#   CT_TARGET_ALIAS="arm-linux"    （工具前缀别名 arm-linux）
#   CT_LINUX_V_6_1=y / CT_LINUX_VERSION="6.1.175"   （内核头不新于 6.1）
#   CT_ARCH_FLOAT_HW + Cortex-A9 + NEON，启用 C++

# 3) 构建并安装到 $HOME/x-tools（34 分 45 秒，BUILD_RC=0）
./ct-ng build 2>&1 | tee /home/user/embedded-linux-labs/logs/01-toolchain/02-build.log

# 4) 收尾软链（logs 中 bin/arm-linux-gcc 指向 arm-training-linux-musleabihf-gcc）
cd /home/user/x-tools/arm-training-linux-musleabihf/bin
ln -sfn arm-training-linux-musleabihf-gcc arm-linux-gcc
```

验证（真实期望输出）：

```bash
export PATH=$TOOLCHAIN/bin:$PATH
cd /home/user/embedded-linux-labs/lab/lab1/toolchain-hello
arm-linux-gcc -o hello hello.c
file hello
# hello: ELF 32-bit LSB executable, ARM, EABI5 ... interpreter /lib/ld-musl-armhf.so.1
qemu-arm -L "$(arm-linux-gcc -print-sysroot)" ./hello    # 输出 Hello world!，RC=0

arm-linux-gcc -static -o hello.static hello.c
qemu-arm ./hello.static                                   # Hello world!，RC=0
```

坑（真实记录）：

- 不加 `-L` 直接 `qemu-arm hello` 会报 `Could not open '/lib/ld-musl-armhf.so.1'`（RC=255）——属正常，动态链接的 musl 解释器必须由 sysroot 解析。
- 工具链体积 317 MB（`libexec` 114 MB、sysroot 85 MB），构建过程峰值磁盘 >3 GB，预留 5 GB。

对应日志：`logs/01-toolchain/{00-summary.md,02-build.log,03-build.log,04-verify.log,05-hello-verify.log}`

### 5.3 P2：U-Boot v2023.01 + `sd.img` 分区 + TAP/TFTP

**① 取源码与构建**

```bash
cd /home/user/embedded-linux-labs/build
# 断点续传下载（github.com 被劫持时的真实通路）
curl -L -C - -o u-boot-v2023.01.tar.gz \
  https://codeload.github.com/u-boot/u-boot/tar.gz/refs/tags/v2023.01
sha256sum u-boot-v2023.01.tar.gz
# 期望 6214cfb022f1b99b1a021eae1e09a9671c464bfa012c43e440f49c19e3595c09

rm -rf u-boot && mkdir u-boot && tar -xzf u-boot-v2023.01.tar.gz -C u-boot --strip-components=1
cd u-boot
export PATH=$TOOLCHAIN/bin:$PATH CROSS_COMPILE=arm-linux- ARCH=arm
make vexpress_ca9x4_defconfig

# 环境变量改存 FAT 分区（原配置在 flash，QEMU vexpress 无 flash，saveenv 会失败）
./scripts/config --disable CONFIG_ENV_IS_IN_FLASH
./scripts/config --enable  CONFIG_ENV_IS_IN_FAT
./scripts/config --set-str CONFIG_ENV_FAT_INTERFACE "mmc"
./scripts/config --set-str CONFIG_ENV_FAT_DEVICE_AND_PART "0:1"
./scripts/config --set-str CONFIG_ENV_FAT_FILE "uboot.env"
./scripts/config --enable  CONFIG_CMD_EDITENV
./scripts/config --enable  CONFIG_CMD_BOOTD
make olddefconfig

make -j"$(nproc)"
ls -l u-boot u-boot.bin
```

**② 制作 `sd.img`（1 GiB，三分区，尺寸为真实值）**

```bash
cd /home/user/embedded-linux-labs/images
truncate -s 1G sd.img
parted -s sd.img mklabel msdos
parted -s sd.img mkpart primary fat16 1MiB 65MiB      # p1 start=2048 size=131072（bootable, LABEL=boot）
parted -s sd.img mkpart primary 65MiB 73MiB            # p2 start=133120 size=16384（后用于 SquashFS rootfs）
parted -s sd.img mkpart primary 73MiB 1024MiB          # p3 start=149504 size=1947648（ext4 data，LABEL=data）
parted -s sd.img set 1 boot on

mkfs.vfat -F16 -n boot /dev/loop0p1      # 先 losetup -f --show --partscan sd.img
mkfs.ext4 -L data /dev/loop0p3
losetup -d /dev/loop0
fsck.vfat -n sd.img                       # 只读校验，日志中通过
```

真实分区表（`logs/02-uboot/00-summary.md`、`logs/05-devices-blockfs/11-lab8-summary.md`）：
`p1 2048/+131072 type=0e bootable`、`p2 133120/+16384 type=83`、`p3 149504/+1947648 type=83`。

**③ 启动 U-Boot（QEMU 参数与脚本一致）**

```bash
qemu-system-arm -M vexpress-a9 -m 128M -display none -serial stdio \
  -drive file=images/sd.img,format=raw,if=sd \
  -kernel build/u-boot/u-boot \
  -net tap,ifname=tap0,script=no,downscript=no \
  -net nic,model=lan9118
```

**④ TAP / TFTP 网络（WSL2 与容器通用）**

```bash
# scripts/qemu-net/wsl-net-up.sh 的真实做法（容器内以 root 直接执行，去掉 sudo）
ip link del tap0 2>/dev/null; ip link del br0 2>/dev/null
ip link add name br0 type bridge
ip addr add 192.168.0.1/24 dev br0
ip link set br0 up
ip tuntap add dev tap0 mode tap user root
ip link set tap0 up
ip link set tap0 master br0
sysctl -qw net.ipv4.ip_forward=1

# TFTP 服务（容器内无 systemd，直接起进程）
mkdir -p /srv/tftp && chmod 1777 /srv/tftp
in.tftpd --listen --user root --address 0.0.0.0:69 /srv/tftp
```

**⑤ U-Boot 内验证 `saveenv` 持久化（这是 P2 的核心证据）**

```text
U-Boot> setenv ipaddr 192.168.0.100
U-Boot> setenv netmask 255.255.255.0
U-Boot> setenv serverip 192.168.0.1
U-Boot> setenv foo bar
U-Boot> saveenv
Saving Environment to FAT... OK
U-Boot> reset
# 重开后应出现：Loading Environment from FAT... OK，且 printenv foo = bar
U-Boot> ping 192.168.0.1        # host 192.168.0.1 is alive
U-Boot> tftp 0x61000000 textfile.txt
```

断言：`uboot.env` 为 262 144 B，落在 `sd.img` 偏移 1 MiB 的 FAT 分区中（`mcopy`/`mtype sd.img@@1M::uboot.env` 可读，`strings` 中可见 `foo=bar`、`ipaddr=192.168.0.100`）。

坑：普通用户跑 QEMU 时，QEMU 无法以自己的身份调用 `qemu-myifup` 建 tap，必须**先以 root 预建 `tap0` 与 `br0`**（这就是 `wsl-net-up.sh` 的存在原因）。

对应日志：`logs/02-uboot/`（`01-uboot-source*.log`、`03-uboot-defconfig.log`、`04-uboot-env-config.log`、`05-uboot-build.log`、`07/08` saveenv 会话、`09-tap-probe.log`、`10-tap-setup.log`、`11-qemu-tap-tftp.log`、`12-env-image-evidence.log`）

### 5.4 P3：Linux 6.1.193 内核 + TFTP 引导

```bash
cd /home/user/embedded-linux-labs/build
# 镜像下载 + 校验（TUNA；官方 cdn.kernel.org 亦可，校验和相同）
curl -L -C - -O https://mirrors.tuna.tsinghua.edu.cn/kernel/v6.x/linux-6.1.193.tar.xz
echo "e47276bbbc8aa191c5421ff2f6e0da87e25073042bc242e4afb1e53ab4ddcd80  linux-6.1.193.tar.xz" | sha256sum -c -
rm -rf linux && mkdir linux && tar -xf linux-6.1.193.tar.xz -C linux --strip-components=1

# 或直接跑仓库脚本（推荐，脚本内含全部 PATH/ARCH/CROSS_COMPILE 设置）
BASE=/home/user/embedded-linux-labs bash /home/user/embedded-linux-labs/scripts/lab05-kernel/build-kernel.sh
```

脚本等价的关键命令（`scripts/lab05-kernel/build-kernel.sh` 原文逻辑）：

```bash
export PATH=$TOOLCHAIN/bin:$PATH ARCH=arm CROSS_COMPILE=arm-linux-
make -C build/linux vexpress_defconfig
cd build/linux
./scripts/config --disable GCC_PLUGINS --enable DEVTMPFS_MOUNT   # GCC_PLUGINS 在交叉 musl 下易失败；DEVTMPFS_MOUNT 让 /dev 自动挂载
make olddefconfig
make -j"$(nproc)" zImage dtbs
```

产物与校验：

- `arch/arm/boot/zImage` = 5 525 688 B；`arch/arm/boot/dts/vexpress-v2p-ca9.dtb` = 14 081 B；
- `.config` 的 `sha256=12048f68d08771613e25b5ac1a3bdb213b096f3129d2ac903ef8ebb5b03526dd`（可用于确认配置一致）；
- 归档为 `images/zImage-6.1.193-vexpress`、`images/vexpress-v2p-ca9-6.1.193.dtb`、`images/vmlinux-6.1.193`。

TFTP 部署 + U-Boot 引导（`logs/03-kernel/06-tftp-deploy.log`、`07-uboot-bootz-session.log`）：

```bash
cp build/linux/arch/arm/boot/zImage /srv/tftp/zImage
cp build/linux/arch/arm/boot/dts/vexpress-v2p-ca9.dtb /srv/tftp/
```

```text
U-Boot> setenv ipaddr 192.168.0.100
U-Boot> setenv serverip 192.168.0.1
U-Boot> setenv netmask 255.255.255.0
U-Boot> setenv bootargs console=ttyAMA0
U-Boot> tftp 0x61000000 zImage
U-Boot> tftp 0x62000000 vexpress-v2p-ca9.dtb
U-Boot> bootz 0x61000000 - 0x62000000
```

期望：`Linux version 6.1.193`、`Machine model: V2P-CA9`、`Memory: ... 99936K`、识别 `mmcblk0p1/p2/p3`，
最后因无根文件系统出现 `VFS: Cannot open root device` panic——**这是本步的预期结果**，rootfs 在 P4 提供。

坑：本步结束后必须清理残留 QEMU 进程，否则后续 `sd.img` 会被占用（`fuser -v images/sd.img`）：

```bash
pkill -f qemu-system-arm; sleep 2; fuser -v images/sd.img || echo "image free"
```

对应日志：`logs/03-kernel/`（`01-source-probe.log`、`02-fetch-source.log`、`03-kernel-config.log`、`04-kernel-build.log`、`05-artifacts.log`、`06-tftp-deploy.log`、`07-uboot-bootz-session.log`、`08-qemu-cleanup.log`）

### 5.5 P4：BusyBox 1.38.0 静态编译 + NFS root 启动

```bash
cd /home/user/embedded-linux-labs/build
curl -L -C - -O https://busybox.net/downloads/busybox-1.38.0.tar.bz2
echo "34f9ea6ff8636f2c9241153b9114eefa9e65674a45318ae1ef95bb5f31c53bb2  busybox-1.38.0.tar.bz2" | sha256sum -c -
rm -rf busybox-1.38.0 && tar -xf busybox-1.38.0.tar.bz2
cd busybox-1.38.0

export PATH=$TOOLCHAIN/bin:$PATH
make ARCH=arm CROSS_COMPILE=arm-linux- defconfig
# 关键配置（logs/04-busybox-nfs/busybox-1.38.0-static.config）
./scripts/config --enable  CONFIG_STATIC                     # 静态链接，NFS root 下不依赖 musl 解释器
./scripts/config --enable  CONFIG_FEATURE_EDITING
./scripts/config --enable  CONFIG_FEATURE_TAB_COMPLETION
./scripts/config --enable  CONFIG_INIT
./scripts/config --enable  CONFIG_FEATURE_USE_INITTAB        # 允许读取 /etc/inittab
./scripts/config --disable CONFIG_TC                         # 交叉环境下 tc 编译易失败，实验不需要
make ARCH=arm CROSS_COMPILE=arm-linux- olddefconfig
make ARCH=arm CROSS_COMPILE=arm-linux- -j"$(nproc)"
```

安装到 rootfs（真实命令与结果）：

```bash
make ARCH=arm CROSS_COMPILE=arm-linux- \
     CONFIG_PREFIX=/home/user/embedded-linux-labs/nfsroot install
# 结果：413 applets / 435 个文件项，busybox 二进制 1 242 276 B（静态）
file /home/user/embedded-linux-labs/nfsroot/bin/busybox   # statically linked
```

补齐最小 rootfs 骨架（日志中手工创建的文件）：

```bash
cd /home/user/embedded-linux-labs/nfsroot
mkdir -p dev proc sys tmp run var/log var/run root www etc/init.d lib mnt
chmod 1777 tmp
cat > etc/inittab <<'EOF'
::sysinit:/etc/init.d/rcS
::respawn:-/bin/sh
::ctrlaltdel:/sbin/reboot
EOF
cat > etc/init.d/rcS <<'EOF'
#!/bin/sh
mount -t proc none /proc
mount -t sysfs none /sys
mount -t tmpfs none /tmp
/sbin/mdev -s
hostname vexpress
[ -x /usr/sbin/httpd ] && httpd -h /www
echo "rcS: pseudo filesystems mounted, system ready"
EOF
chmod +x etc/init.d/rcS
echo vexpress > etc/hostname
printf 'Hello from vexpress\n' > www/index.html
```

NFS 导出（真实 `/etc/exports` 行，来自 `logs/04-busybox-nfs/06-nfs-export.log`）：

```bash
echo '/home/user/embedded-linux-labs/nfsroot 192.168.0.100(rw,no_root_squash,no_subtree_check)' >> /etc/exports

# 容器内无 systemd，直接拉起（顺序不能反）
rpcbind -w
rpc.nfsd 8
rpc.mountd
exportfs -ra
exportfs -v          # 应看到上面那一行 + fsid=0 由 nfsvers=3 决定
showmount -e 192.168.0.1
```

启动（bootargs 为真实字符串，注意 `nfsvers=3,tcp`）：

```bash
qemu-system-arm -M vexpress-a9 -m 128M -display none -serial stdio \
  -drive file=images/sd.img,format=raw,if=sd \
  -kernel build/u-boot/u-boot \
  -net tap,ifname=tap0,script=no,downscript=no \
  -net nic,model=lan9118
```

```text
U-Boot> setenv bootargs console=ttyAMA0 root=/dev/nfs ip=192.168.0.100:192.168.0.1:192.168.0.1:255.255.255.0::eth0:off nfsroot=192.168.0.1:/home/user/embedded-linux-labs/nfsroot,nfsvers=3,tcp rw
U-Boot> tftp 0x61000000 zImage
U-Boot> tftp 0x62000000 vexpress-v2p-ca9.dtb
U-Boot> bootz 0x61000000 - 0x62000000
```

目标机验证清单（真实输出）：

```sh
busybox | head -1                 # BusyBox v1.38.0 (…) multi-call binary
uname -a                          # Linux (none) 6.1.193+ ... armv7l GNU/Linux
cat /etc/hostname                 # vexpress
cat /proc/cpuinfo | grep -m1 -i model   # ARMv7 Processor rev 0 (v7l) / Cortex-A9
df -h /                           # 192.168.0.1:/home/user/embedded-linux-labs/nfsroot
ifconfig eth0                     # 192.168.0.100，RX/TX 无 error
wget -q -O /tmp/i.html http://127.0.0.1/index.html && cat /tmp/i.html
```

坑：

- `exportfs` 以普通用户执行会提示权限问题（日志中 root 检查 exit code 0 才通过）；
- 目标侧 `root=/dev/nfs` 必须与 `ip=` 同一条 `bootargs`，缺 `nfsvers=3,tcp` 时 QEMU 内核对 NFSv4 握手会超时；
- NFS root 下 `/tmp` 必须 tmpfs，否则 `httpd` 的 pid 文件写入会失败。

对应日志：`logs/04-busybox-nfs/`（`01-probe.log` … `09-rootfs-tree.txt`）、报告 `08-summary.md`

### 5.6 P5：设备访问（实验 7）与块文件系统（实验 8）

**① 设备访问（rootfs 仍为 NFS，日志 `02/03-lab7-*.log`、报告 `10-lab7-summary.md`）**

```sh
ls -l /dev/ttyAMA0 /dev/mmcblk0 /dev/mmcblk0p1        # 字符 204,64；块 179,0 / 179,1
cat /proc/tty/drivers | grep ttyAMA                   # ttyAMA /dev/ttyAMA 204 64-77 serial
cat /proc/partitions                                  # mmcblk0 1048576KB，p1 65536 / p2 8192 / p3 973824
ls /proc/device-tree/                                 # mmci@5000 / smc911x / pl011 等节点
echo LAB7_CHARDEV_WRITE_TO_TTYAMA0 > /dev/ttyAMA0     # 串口回显
dd if=/dev/zero of=/dev/null bs=1024 count=200        # 204800 bytes copied
dd if=/dev/urandom bs=16 count=1 | hexdump -C
dd if=/dev/mmcblk0 bs=512 count=1 | hexdump -C        # MBR：0x1BE 起 type=0e/83/83，末尾 55 aa
dd if=/dev/mmcblk0p1 bs=512 count=1 | hexdump -C      # FAT16 引导扇区，卷标 boot
cat /sys/block/mmcblk0/size                            # 2097152（512B 扇区 → 1 GiB）
cat /sys/class/net/eth0/address                        # 52:54:00:00:00:01
```

**② 把根切到 SD 卡：只读 SquashFS rootfs + ext4 数据区**

```bash
cd /home/user/embedded-linux-labs
rm -rf build/sdrootfs && cp -a nfsroot build/sdrootfs
cat > build/sdrootfs/etc/init.d/rcS <<'EOF'
#!/bin/sh
echo "rcS: root filesystem is read-only SquashFS, setting up writable areas"
mount -t proc none /proc
mount -t sysfs none /sys
[ -e /dev/mmcblk0 ] || mount -t devtmpfs none /dev
mount -t tmpfs none /run
mkdir -p /var/run /var/log
mount -t tmpfs none /var/run
mount -t tmpfs none /var/log
mount -t tmpfs -o mode=1777 none /tmp
i=0; while [ ! -e /dev/mmcblk0p3 ] && [ $i -lt 50 ]; do sleep 0.1; i=$((i+1)); done
mount -t ext4 -o rw,noatime /dev/mmcblk0p3 /data && echo "rcS: /data mounted from /dev/mmcblk0p3 (ext4)"
/sbin/mdev -s
hostname vexpress
[ -x /usr/sbin/httpd ] && httpd -h /www && echo "rcS: httpd started on /www"
echo "rcS: pseudo filesystems mounted, system ready"
EOF
chmod +x build/sdrootfs/etc/init.d/rcS
cp -a nfsroot/etc/init.d/rcS build/sdrootfs/etc/init.d/rcS.nfs-orig

# 制作 SquashFS（真实参数：gzip、block 131072）
mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -b 131072
# 结果：745 472 B，unsquashfs -s 显示 SQUASHFS 4:0 / gzip / block size 131072

# 写入 p2（start sector 133120 = 65 MiB）
LOOP=$(losetup -f --show --partscan images/sd.img)
dd if=images/rootfs.squashfs of=${LOOP}p2 bs=1M conv=notrunc
sync
# p1 放内核/DTB/环境变量
mkdir -p /mnt/p1 && mount ${LOOP}p1 /mnt/p1
cp images/zImage-6.1.193-vexpress /mnt/p1/zImage
cp images/vexpress-v2p-ca9-6.1.193.dtb /mnt/p1/vexpress-v2p-ca9.dtb
umount /mnt/p1
# p3 写初始数据
mkdir -p /mnt/p3 && mount ${LOOP}p3 /mnt/p3
echo "seeded data partition" > /mnt/p3/README.txt
mkdir -p /mnt/p3/upload /mnt/p3/logs
umount /mnt/p3 && losetup -d "$LOOP"
blkid images/sd.img*   # p1 vfat LABEL=boot / p2 squashfs / p3 ext4 LABEL=data
```

U-Boot 侧配置（脱离网络启动的关键，`logs/05-devices-blockfs/11-lab8-summary.md`）：

```text
U-Boot> setenv bootargs console=ttyAMA0 root=/dev/mmcblk0p2 rootwait ro
U-Boot> setenv bootcmd 'fatload mmc 0:1 0x61000000 zImage; fatload mmc 0:1 0x62000000 vexpress-v2p-ca9.dtb; bootz 0x61000000 - 0x62000000'
U-Boot> saveenv
Saving Environment to FAT... OK
U-Boot> reset
```

启动期望（此时 QEMU **不需要加 `-net`**）：

```text
Loading Environment from FAT... OK
Kernel command line: console=ttyAMA0 root=/dev/mmcblk0p2 rootwait ro
squashfs: version 4.0 (2009/01/31) Phillip Lougher
VFS: Mounted root (squashfs filesystem) readonly on device 179:2.
rcS: root filesystem is read-only SquashFS, setting up writable areas
EXT4-fs (mmcblk0p3): mounted filesystem with ordered data mode.
rcS: pseudo filesystems mounted, system ready
```

数据持久性判据（真实现象，务必作为教学要点）：

- 在 `/data` 写入后**不执行 `sync`** 直接复位 → 数据丢失（`08-lab8-sd-reboot-persistence.log`）；
- 执行 `sync` 后热重启 → 数据保留，且 `EXT4-fs (mmcblk0p3): recovery complete` 出现 journal 恢复记录（`09-lab8-data-persistence.log`）。

坑：`rootwait` 必需（MMC 异步探测，否则 `VFS: Unable to mount root`）；`ro` 必需（SquashFS 只读，否则内核反复尝试写根）。

对应日志：`logs/05-devices-blockfs/`（`00-INDEX.md`、`04`–`09`、`12-nfs-vs-block-root.md`）

### 5.7 P6：第三方库 zlib 1.3.1（staging / target 分离）

```bash
cd /home/user/embedded-linux-labs/build
curl -L -O https://www.zlib.net/fossils/zlib-1.3.1.tar.gz
echo "9a93b2b7dfdac77ceba5a558a580e74667dd6fede4585b91eefb60f03b72df23  zlib-1.3.1.tar.gz" | sha256sum -c -
rm -rf zlib-1.3.1 && tar -xzf zlib-1.3.1.tar.gz && cd zlib-1.3.1

export PATH=$TOOLCHAIN/bin:$PATH
CC=arm-linux-gcc AR=arm-linux-ar RANLIB=arm-linux-ranlib CFLAGS="-O2 -fPIC" \
  ./configure --prefix=/usr          # 注意：不要加 --static（会让 configure 关掉 shared）
make -j"$(nproc)"
make DESTDIR=/home/user/embedded-linux-labs/build/staging-zlib install
```

链接验证（真实命令）：

```bash
STAGING=/home/user/embedded-linux-labs/build/staging-zlib
cat > zlib-demo.c <<'EOF'
#include <stdio.h>
#include <string.h>
#include <zlib.h>
int main(void){ char in[]="embedded-linux-labs"; unsigned char out[64]; uLongf n=sizeof out;
  compress(out,&n,(const Bytef*)in,strlen(in)+1); printf("compressed=%lu\n",(unsigned long)n);
  printf("zlib=%s\n", zlibVersion()); return 0; }
EOF
arm-linux-gcc -O2 -Wall -o zlib-demo-dyn zlib-demo.c -I$STAGING/usr/include -L$STAGING/usr/lib -lz
arm-linux-gcc -O2 -Wall -static -o zlib-demo-static zlib-demo.c -I$STAGING/usr/include -L$STAGING/usr/lib -lz
```

目标侧布局（`build/target-lab9`，来自 `logs/06-libs/13-lab9-summary.md`）：

```
opt/vendor/lib/libz.so.1.3.1 (+ libz.so.1 / libz.so 软链)
usr/bin/zlib-demo-dyn、usr/bin/zlib-demo-static
usr/lib/libc.so
lib/ld-musl-armhf.so.1 -> ../usr/lib/libc.so
etc/ld-musl-armhf.path 内容：/lib:/usr/local/lib:/usr/lib:/opt/vendor/lib
```

集成进 SquashFS 并验证（真实结果）：

```bash
mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -noappend -all-root
# 1306624 B；写入 p2（seek=133120）后 blkid 复核三分区类型
```

目标机断言：`/proc/cmdline` 为 `console=ttyAMA0 root=/dev/mmcblk0p2 rootwait ro`；
`ldd /usr/bin/zlib-demo-dyn` 能把 `libz.so.1` 解析到 `/opt/vendor/lib`；
静态程序在 chroot 沙箱中可独立运行；动态程序在缺库时失败、设 `LD_LIBRARY_PATH=/opt/vendor/lib` 后成功。

坑：`https://zlib.net/zlib-1.3.1.tar.gz` 返回 **404**，必须用 `fossils/` 路径（真实记录）。

对应日志：`logs/06-libs/`（`13-lab9-summary.md`、`l9-image.sh.txt` 等）

### 5.8 P7：Buildroot 2023.02.11（外部 musl 工具链）

```bash
cd /home/user/embedded-linux-labs/build
curl -L -O https://buildroot.org/downloads/buildroot-2023.02.11.tar.gz
echo "ee894038d8a43fe29d9c8139743a027b3b4fe058d7cd81b63652b93089a29dce  buildroot-2023.02.11.tar.gz" | sha256sum -c -
tar -xzf buildroot-2023.02.11.tar.gz && cd buildroot-2023.02.11
```

关键配置（`logs/07-buildroot/06-defconfig.log` 原文项）：

```
BR2_TOOLCHAIN_EXTERNAL=y
BR2_TOOLCHAIN_EXTERNAL_CUSTOM=y
BR2_TOOLCHAIN_EXTERNAL_MUSL=y
BR2_TOOLCHAIN_EXTERNAL_CUSTOM_MUSL=y
BR2_TOOLCHAIN_EXTERNAL_PREINSTALLED=y
BR2_TOOLCHAIN_EXTERNAL_PATH="/home/user/x-tools/arm-training-linux-musleabihf"
BR2_TOOLCHAIN_EXTERNAL_PREFIX="arm-training-linux-musleabihf"
BR2_TOOLCHAIN_GCC_AT_LEAST="12"        # 实际工具链是 GCC 16，靠下面的补丁放行
BR2_TOOLCHAIN_HEADERS_AT_LEAST="6.1"
BR2_PRIMARY_SITE="https://sources.buildroot.net"
BR2_INIT_BUSYBOX=y
BR2_LINUX_KERNEL=y
BR2_PACKAGE_BUSYBOX=y
BR2_TARGET_ROOTFS_EXT2=y
BR2_TARGET_ROOTFS_TAR=y
```

**必须打的补丁（真实踩坑）**：`toolchain/helpers.mk` 中的 `check_gcc_version` 要求外部工具链 GCC 主版本**严格等于** `BR2_TOOLCHAIN_GCC_AT_LEAST`（12），
而本实验工具链是 GCC 16.2.0，会被判定不匹配直接 abort。改为"不低于"比较：

```bash
# 修改 toolchain/helpers.mk：把 相等判断 改为 大小于等于比较（原文见 logs/07-buildroot/05-gcc-check-patch.log）
grep -n "GCC_AT_LEAST" toolchain/helpers.mk | head
```

构建与产物：

```bash
make -j"$(nproc)" 2>&1 | tee /home/user/embedded-linux-labs/logs/07-buildroot/10-build.log
# 退出码见 logs/07-buildroot/build.rc
```

| 产物 | 尺寸 / 说明 |
|---|---|
| `output/images/zImage` | 5 524 752 B |
| `output/images/vexpress-v2p-ca9.dtb` | 14 081 B |
| `output/images/rootfs.ext2` | 125 829 120 B（128 MiB） |
| `output/images/rootfs.tar` | 4 065 280 B |
| `images/sd-buildroot.img` | 1 GiB，p1 64 MiB FAT16（zImage/DTB/uboot.env）、p2 128 MiB ext2 rootfs、p3 831 MiB ext4 data |

U-Boot 与启动：

```text
U-Boot> setenv bootargs console=ttyAMA0 root=/dev/mmcblk0p2 rootwait rw
U-Boot> setenv bootcmd 'fatload mmc 0:1 0x61000000 zImage; fatload mmc 0:1 0x62000000 vexpress-v2p-ca9.dtb; bootz 0x61000000 - 0x62000000'
U-Boot> saveenv
```

期望：`VFS: Mounted root (ext4 filesystem)`、`Welcome to Buildroot`、`buildroot-vexpress login:`。
网络：`smsc911x` 驱动下 `eth0` MAC `52:54:00:00:00:01`，手工 `ifconfig eth0 192.168.0.100/24`、`route add default gw 192.168.0.1` 后 `ping 192.168.0.1` 0% 丢包。

坑：

- QEMU 必须**显式加 `-net`**，否则 Buildroot 内核里的 `smsc911x` 无设备，`eth0` 不出现；
- Buildroot 工作目录路径**不能含空格或 TAB**（`make` 会报莫名其妙的规则错误）；
- 外网 ICMP 100% 丢包是 WSL2 NAT 特性，不是故障。

对应日志：`logs/07-buildroot/`（`01-probe.log` … `14-lab10-summary.md`）

### 5.9 P8：应用开发（实验 11，只读根 + 可写数据区）

应用源码 `scripts/lab11-app/app.c`（4 827 B），是零外部依赖的终端小游戏（方向键移动、demo 模式自动跑）。
**不能按讲义用 ncurses**：crosstool-NG sysroot 与 Buildroot target 中都没有 ncurses（`logs/08-app-debug/03-probe3.log` 明确核查过）。

构建（`scripts/lab11-app/build-app.sh` 的真实流程）：

```bash
cd /home/user/embedded-linux-labs
BASE=$PWD bash scripts/lab11-app/build-app.sh
# 等价关键命令：
export PATH=$TOOLCHAIN/bin:$PATH
mkdir -p build/lab11
arm-linux-gcc -O0 -g3 -Wall -Wextra -o build/lab11/app-dbg scripts/lab11-app/app.c
arm-linux-gcc -Os -Wall -Wextra -o build/lab11/app scripts/lab11-app/app.c
arm-linux-strip --strip-unneeded build/lab11/app
qemu-arm -L "$SYSROOT" build/lab11/app --demo      # 冒烟：APP_EXIT=0
```

尺寸（真实值）：`app` 5 416 B（strip 后）、`app-dbg` 45 776 B、`app.c` 4 827 B（`sha256=232681ec1b7ebacfed72d4cd5a1cf35652469fd711942eb61f6e782ab7c53a46`）。

部署（只读根 → 必须重建 SquashFS；调试件放 p3）：

```bash
cp build/lab11/app build/sdrootfs/usr/bin/app
mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -noappend -all-root
# 1 306 624 B，sha256 a999fa57f0e846fdf15d256173ba317104abd912ce39003aaecc8b8a81f2bfa1

LOOP=$(losetup -f --show --partscan images/sd.img)
dd if=images/rootfs.squashfs of=${LOOP}p2 bs=512 seek=133120 conv=notrunc
mkdir -p /mnt/p3 && mount ${LOOP}p3 /mnt/p3
mkdir -p /mnt/p3/lab11 && cp build/lab11/app-dbg build/lab11/app.c /mnt/p3/lab11/
sync && umount /mnt/p3 && losetup -d "$LOOP"
```

验证会话（`scripts/lab11-app/run-lab11.sh` 用 FIFO 自动驱动 QEMU）：

```bash
BASE=/home/user/embedded-linux-labs bash scripts/lab11-app/run-lab11.sh
# 脚本内部等价：
#   pkill qemu-system-arm；建 FIFO；启动
#   qemu-system-arm -M vexpress-a9 -m 128M -display none -serial stdio \
#       -drive file=images/sd.img,format=raw,if=sd -kernel build/u-boot/u-boot
#   然后依次发送：
```

```sh
uname -a
cat /proc/cmdline                       # console=ttyAMA0 root=/dev/mmcblk0p2 rootwait ro
grep -E " / | /data " /proc/mounts      # / 为 squashfs ro；/data 为 ext4 rw
ls -l /usr/bin/app /data/lab11
/usr/bin/app --demo; echo APP_EXIT=$?   # APP_EXIT=0，输出 demo done: score=1 steps=8
poweroff -f
```

坑：`dd` 写入 SquashFS 必须 `conv=notrunc` 且 `seek=133120`（p2 起始扇区），漏掉会覆盖分区表；
`-all-root` 让镜像内文件归属 root，否则目标机 `/usr/bin/app` 权限异常。

对应日志：`logs/08-app-debug/`（`10-lab11-build.log`、`11-lab11-image.log`、`20-lab11-qemu.log`）

### 5.10 P9：远程调试（实验 12，gdbserver + gdb-multiarch over hostfwd）

**① 用源码重建静态 gdbserver（发行版自带的 gdbserver 是动态链接，目标机没有对应库）**

```bash
cd /home/user/embedded-linux-labs/build
curl -O https://ftp.gnu.org/gnu/gdb/gdb-14.2.tar.xz
echo "2d4dd8061d8ded12b6c63f55e45344881e8226105f4d2a9b234040efa5ce7772  gdb-14.2.tar.xz" | sha256sum -c -
tar -xf gdb-14.2.tar.xz

BASE=/home/user/embedded-linux-labs bash scripts/lab12-gdb/build-gdbserver.sh
# 脚本等价核心：
#   SRC=$BASE/build/gdb-14.2；BLD=$BASE/build/gdb-arm-static
#   LDFLAGS="-static" $SRC/configure --host=arm-training-linux-musleabihf \
#       --target=arm-training-linux-musleabihf --disable-werror --disable-nls \
#       --disable-sim --disable-gdb --disable-ld --disable-gas --disable-gprof \
#       --disable-gold --disable-libdecnumber
#   make -j"$(nproc)" all-gdbserver
#   arm-linux-strip --strip-unneeded gdbserver/gdbserver   # 629 304 B
#   安装到 $BASE/build/sdrootfs/usr/bin/gdbserver
```

重建镜像并顺带部署调试件（真实结果见 `14-lab12-image.log`）：

```bash
mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -noappend -all-root
# 1 626 112 B（p2 容量 8 388 608 B）
#   sha256=d229dcd7f3dfd58820dde6b302cf5778613f30b5f8e450f6245424ddf08bdade
LOOP=$(losetup -f --show --partscan images/sd.img)
dd if=images/rootfs.squashfs of=${LOOP}p2 bs=512 seek=133120 conv=notrunc
mkdir -p /mnt/p3/lab12 && mount ${LOOP}p3 /mnt/p3 && cp build/sdrootfs/usr/bin/gdbserver /mnt/p3/lab12/
sync && umount /mnt/p3 && losetup -d "$LOOP"
```

**② 启动带 hostfwd 的 QEMU（user-mode 网络，无需 root/TAP）**

```bash
BASE=/home/user/embedded-linux-labs bash scripts/lab12-gdb/run-lab12.sh
# 脚本内部 QEMU 参数（注意 lan9118 必须写成 -net nic,model=lan9118,netdev=net0）：
#   qemu-system-arm -M vexpress-a9 -m 128M -display none -serial stdio \
#     -drive file=$BASE/images/sd.img,format=raw,if=sd -kernel $BASE/build/u-boot/u-boot \
#     -netdev user,id=net0,hostfwd=tcp:127.0.0.1:12345-:2345 \
#     -net nic,model=lan9118,netdev=net0
```

目标机侧（脚本通过串口自动发送）：

```sh
ifconfig eth0 10.0.2.15 netmask 255.255.255.0 up
ping -c 2 10.0.2.2                                  # user-mode 网关
gdbserver --version                                 # GNU gdbserver (GDB) 14.2
gdbserver 10.0.2.15:2345 /data/lab11/app-dbg --demo >/tmp/gs.log 2>&1 </dev/null &
cat /tmp/gs.log                                     # Process /data/lab11/app-dbg created; pid = …
netstat -ltn | grep 2345                            # LISTEN
```

宿主侧：

```bash
sed -e "s|@APP_DBG@|$BASE/build/lab11/app-dbg|" \
    -e "s|@SYSROOT@|$TOOLCHAIN/arm-training-linux-musleabihf/sysroot|" \
    scripts/lab12-gdb/lab12.gdb > build/lab12-run.gdb
gdb-multiarch -batch -x build/lab12-run.gdb
```

`lab12.gdb` 的真实脚本内容（断点与观察点）：

```gdb
set pagination off
set confirm off
file @APP_DBG@
set sysroot @SYSROOT@
target remote 127.0.0.1:12345
break main
continue
print argc
print argv
break move_player
continue
info args
info locals
print *g
next
print g->px
print g->py
print g->steps
bt
bt 3
continue
print g->score
print g->steps
delete breakpoints
continue
```

期望结果（真实会话）：

- 命中 `main` 与 `move_player`；
- `dir=82`（'R'，向右），`nx/ny` 随移动变化，`steps` 递增：`steps 1→3`；
- `bt` 显示 `move_player` → `run_demo` → `main`；
- 最终 `Child exited with status 0`、`GDB_EXIT_CODE=0`。

坑（真实记录）：

- musl 下 gdbserver 不能绑空主机名，必须显式 `10.0.2.15:2345`；
- gdbserver 必须静态链接，否则目标机报 `not found`；
- QEMU 6.2 中 `lan9118` 不是可插拔设备，`-net nic,model=lan9118,netdev=net0` 必须与 `-netdev` 成对出现；
- user-mode 网络的 guest IP 必须**手工配置**（没有 DHCP）；
- `strace/ltrace` 未纳入本实验，别指望在镜像里直接用。

对应日志：`logs/08-app-debug/`（`12-gdbserver-build.log`、`13-gdbserver-deploy.log`、`14-lab12-image.log`、`15-lab12-net-probe.log`、`20-lab12-session.log`、`21-lab12-target-serial.log`、`22-lab12-gdb-session.log`、`00-summary.md`）

---

## 6. 脚本清单与调用方式

| 脚本 | 作用 | 真实调用 |
|---|---|---|
| `scripts/qemu-net/wsl-net-up.sh` | 建 `br0`(192.168.0.1/24) + `tap0` 并接入桥 | `sudo bash scripts/qemu-net/wsl-net-up.sh` |
| `scripts/qemu-net/wsl-net-down.sh` | 拆桥与 tap，恢复现场 | `sudo bash scripts/qemu-net/wsl-net-down.sh` |
| `scripts/qemu-net/qemu-myifup` | QEMU 手册式 ifup 脚本（把 `$1` 接入 br0） | 由 `-net tap,script=…` 调用，本实验实际用 `script=no` + 预建 tap |
| `scripts/lab01-toolchain/hello.c` | 工具链冒烟源码 | 见 §5.2 |
| `scripts/lab05-kernel/build-kernel.sh` | 内核配置 + 编译，产物 `zImage`/`dtbs` | `BASE=$PWD bash scripts/lab05-kernel/build-kernel.sh` |
| `scripts/lab06-08-boot/lab5_boot.py` … `lab8c_boot.py` | 用 pty 驱动 QEMU，等待 U-Boot 提示符并自动下发命令 | `python3 scripts/lab06-08-boot/lab7_boot.py` |
| `scripts/lab11-app/build-app.sh` | 编译 `app`/`app-dbg`、冒烟、装进 sdrootfs、重建映像、写入 p2/p3 | `BASE=$PWD bash scripts/lab11-app/build-app.sh` |
| `scripts/lab11-app/run-lab11.sh` | FIFO 驱动 QEMU 完成 lab11 全流程取证 | `BASE=$PWD bash scripts/lab11-app/run-lab11.sh` |
| `scripts/lab12-gdb/build-gdbserver.sh` | 静态 gdbserver 构建 + strip + 安装 | `BASE=$PWD bash scripts/lab12-gdb/build-gdbserver.sh` |
| `scripts/lab12-gdb/run-lab12.sh` | hostfwd QEMU + 目标侧 gdbserver + 宿主 gdb-multiarch 全自动会话 | `BASE=$PWD bash scripts/lab12-gdb/run-lab12.sh` |
| `scripts/lab12-gdb/lab12.gdb` | GDB 批处理脚本模板（`@APP_DBG@`、`@SYSROOT@` 占位） | 见 §5.10 |

脚本通用约定：`BASE="${BASE:-$(dirname $0)/../..}"`，`TOOLCHAIN="${TOOLCHAIN:-$HOME/x-tools/arm-training-linux-musleabihf}"`，
日志写入 `logs/<lab>/…`。因此**必须在仓库树内、以 `BASE=$PWD` 方式调用**，否则日志会写到错误位置。

---

## 7. 失败模式速查（均为真实踩过的坑）

| 现象 | 原因 | 处理 |
|---|---|---|
| `saveenv` 报 `Cannot write to flash` | `vexpress_ca9x4_defconfig` 默认 `CONFIG_ENV_IS_IN_FLASH` | 改 `CONFIG_ENV_IS_IN_FAT` + `ENV_FAT_DEVICE_AND_PART="0:1"`（§5.3） |
| U-Boot `ping` 超时 | 未预建 `tap0`，或 `script=no` 但没有 tap | 以 root 先跑 `wsl-net-up.sh`（§5.3 ④） |
| `VFS: Unable to mount root` | 缺 `rootwait`，或 `bootargs` 指向不存在的分区 | 加 `rootwait`；确认 `root=/dev/mmcblk0p2` |
| 目标机数据丢失 | 未 `sync` 就复位 | 写入后 `sync`，期望日志出现 `recovery complete` |
| Buildroot abort：GCC 版本不匹配 | `helpers.mk` 严格等值比较，实际 GCC 16 | 打 `05-gcc-check-patch.log` 中的补丁 |
| Buildroot `make` 报规则错误 | 路径含空格/TAB | 路径改为 `embedded-linux-labs` 之类的纯净名 |
| 工具链 `hello` 报 `Could not open /lib/ld-musl-armhf.so.1` | 动态程序未用 sysroot | `qemu-arm -L "$SYSROOT" ./hello` 或静态链接 |
| gdbserver 在目标机 `not found` | 动态链接 | `LDFLAGS=-static` 重建（§5.10 ①） |
| `gdb-multiarch` 连不上 12345 | `-netdev user` 未加 `hostfwd`，或 guest 未配 IP | 检查 `hostfwd=tcp:127.0.0.1:12345-:2345`，guest 配 `10.0.2.15` |
| `ping 114.114.114.114` 100% 丢包 | WSL2 NAT 不转发 ICMP | 预期现象，用 `ping 192.168.0.1` 判定 |
| `losetup` 报设备忙 | 上次 QEMU/loop 未清理 | `pkill -f qemu-system-arm; fuser -v images/sd.img; losetup -a` 后重试 |

---

## 8. 原 WSL2 环境 → 容器的差异对照

| 原环境做法 | 容器内做法 | 原因 |
|---|---|---|
| `sudo apt install …` | 构建镜像时 `apt-get install`，容器内以 root 运行 | 容器默认 root |
| `systemctl start nfs-kernel-server` | `rpcbind -w; rpc.nfsd 8; rpc.mountd; exportfs -ra` | 容器无 systemd |
| `systemctl start tftpd-hpa` | `in.tftpd --listen --user root --address 0.0.0.0:69 /srv/tftp` | 同上 |
| 普通用户运行 QEMU，root 预建 tap | 容器内 root 直接建 tap/br | 无 sudo 切换必要 |
| 宿主内核提供 `/dev/kvm`（实际不可用） | 不加 `-enable-kvm`，纯 TCG | WSL2/容器无 KVM |
| 20 GB 磁盘占用 | 挂载宿主仓库目录，镜像本身约 2 GB | 大文件不入镜像层 |
| 构建耗时 34m45s（宿主 12 核） | 容器 CPU 直通相同核数，耗时相近 | TCG 与编译都吃 CPU |

---

## 9. 完整验收清单

按顺序断言，全部通过才算复现成功：

- [ ] `docker build` 成功，§2.3 自检全部有输出
- [ ] 容器内 `cat /proc/fs/nfsd/versions` 含 `+3`
- [ ] P1：`qemu-arm -L $SYSROOT ./hello` 输出 `Hello world!`，RC=0
- [ ] P2：`sha256sum u-boot-v2023.01.tar.gz` = `6214cfb0…595c09`
- [ ] P2：U-Boot `saveenv` 打印 `Saving Environment to FAT... OK`，重启后 `Loading Environment from FAT... OK`
- [ ] P2：`uboot.env` 262 144 B，`strings` 可见 `foo=bar`
- [ ] P3：`zImage` 5 525 688 B、`dtb` 14 081 B，启动打印 `Linux version 6.1.193`
- [ ] P4：`BusyBox v1.38.0`，`df -h /` 显示 NFS 挂载，`wget http://127.0.0.1/index.html` 成功
- [ ] P5：`dd if=/dev/mmcblk0 bs=512 count=1 | hexdump -C` 末尾 `55 aa`
- [ ] P5：启动打印 `VFS: Mounted root (squashfs filesystem) readonly on device 179:2`
- [ ] P6：`ldd /usr/bin/zlib-demo-dyn` 解析到 `/opt/vendor/lib/libz.so.1`
- [ ] P7：`buildroot-vexpress login:` 出现，`ping 192.168.0.1` 0% 丢包
- [ ] P8：`/usr/bin/app --demo` 输出 `APP_EXIT=0`、`demo done: score=1 steps=8`
- [ ] P9：`gdb-multiarch -batch` 命中两个断点，末行 `GDB_EXIT_CODE=0`

---

## 10. 日志索引（本文每条事实的出处）

```
logs/
├── 00-env.log                    宿主系统与工具版本、已装包
├── 00-apt-mirror-setup.log       TUNA 源切换与备份
├── 00-p0-install.log             P0 依赖安装记录
├── 01-toolchain/                 P1  crosstool-NG 引导、配置、构建 34m45s、hello 验证
├── 02-uboot/                     P2  源码获取/SHA256、defconfig、FAT 环境改造、saveenv、tap/tftp
├── 03-kernel/                    P3  fetch（TUNA、kernel.org 校验）、config、build、tftp、bootz
├── 04-busybox-nfs/               P4  BusyBox 1.38.0 静态、rootfs 树、/etc/exports、NFS 启动会话
├── 05-devices-blockfs/           P5  lab7 设备与 /sys、lab8 sd 根、SquashFS、ext4 持久性
├── 06-libs/                      P6  zlib 1.3.1 staging/target、ld-musl-armhf.path、lab9 镜像
├── 07-buildroot/                 P7  版本探测、tarball SHA256、GCC 检查补丁、产物、sd-buildroot.img
└── 08-app-debug/                 P8/P9 lab11 编译与镜像、gdbserver 构建、lab12 三份会话日志
```

镜像与中间产物（可通过尺寸快速判断是否复现成功）：
`images/zImage-6.1.193-vexpress`、`images/vexpress-v2p-ca9-6.1.193.dtb`、`images/vmlinux-6.1.193`、
`images/rootfs.squashfs`、`images/sd.img`、`images/sd-buildroot.img`、
`images/buildroot-zImage-2023.02.11`、`images/buildroot-vexpress-v2p-ca9.dtb`、
`images/buildroot-rootfs.ext2`、`images/buildroot-rootfs.tar`、`images/sha256sums.asc`。
