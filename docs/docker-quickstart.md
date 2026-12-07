# Embedded Linux 实验 Docker 复现 · 快速上手

用 Docker 在本地跑通 ARM 嵌入式 Linux 全链路：crosstool-NG 工具链 → U-Boot → Linux 6.1.193 → BusyBox/NFS 根 → 块设备与 SquashFS → zlib → Buildroot → 应用 → GDB 远程调试。首次全量约 3–4 小时（工具链单独 34m45s），磁盘预留 25 GB，纯 TCG 模拟、无需 KVM。

## 1. 前提条件

| 项 | 要求 |
|---|---|
| 宿主机 | Linux / macOS / Windows + WSL2；x86_64 |
| 内核 | 需带 `nfsd` 模块（`cat /proc/fs/nfsd/versions` 非空） |
| 内存 | ≥ 8 GB（QEMU 目标机 128 MB，编译为主） |
| 磁盘 | ≥ 25 GB（工具链峰值 >3 GB，仓库约 20 GB，镜像约 2 GB） |
| Docker | 20.10+，daemon 必须真正运行（`docker ps` 不报错） |
| 网络 | 能访问 TUNA / codeload.github.com / busybox.net / zlib.net / buildroot.org / ftp.gnu.org |
| 权限 | 容器需 `--privileged`（loop 分区、TAP/Bridge、nfsd） |

## 2. 三步走

```bash
# ① clone
git clone https://github.com/breeze3000/embedded-linux-labs.git
cd embedded-linux-labs
```

```bash
# ② build（首次约 5–10 分钟，取决于镜像源）
docker build -f docker/Dockerfile -t embedded-linux-lab:1.0 docker/
```

```bash
# ③ run（在仓库根目录执行）
docker run -it --name elab --privileged \
  -v "$PWD":/home/user/embedded-linux-labs \
  -w /home/user/embedded-linux-labs \
  embedded-linux-lab:1.0 bash
```

容器内一次性初始化：

```bash
modprobe nfsd 2>/dev/null; cat /proc/fs/nfsd/versions
mkdir -p /srv/tftp && chmod 1777 /srv/tftp
mkdir -p build images nfsroot download
export TOOLCHAIN=/home/user/x-tools/arm-training-linux-musleabihf
export SYSROOT=$TOOLCHAIN/arm-training-linux-musleabihf/sysroot
export PATH=$TOOLCHAIN/bin:$PATH TFTPROOT=/srv/tftp
```

构建自检（全部应有输出）：

```bash
docker run --rm embedded-linux-lab:1.0 bash -lc \
 'qemu-system-arm --version|head -1; gdb-multiarch --version|head -1; \
  mksquashfs -version|head -1; which in.tftpd rpc.nfsd exportfs'
```

## 3. P0–P9 速查

| 阶段 | 做什么 | 关键命令 | 耗时 |
|---|---|---|---|
| P0 | 环境基线与目录 | `uname -a`；`qemu-system-arm --version` | 约 5 min |
| P1 | crosstool-NG 建 musl 工具链 | `./ct-ng arm-training-linux-musleabihf && ./ct-ng build` | **34m45s（实测）** |
| P2 | U-Boot v2023.01 + sd.img + TAP | `make vexpress_ca9x4_defconfig`；`parted -s sd.img mkpart …` | 约 10 min |
| P3 | 内核 6.1.193 + TFTP 引导 | `bash scripts/lab05-kernel/build-kernel.sh`；`bootz 0x61000000 - 0x62000000` | 约 15 min |
| P4 | BusyBox 1.38.0 静态 + NFS 根 | `make ARCH=arm CROSS_COMPILE=arm-linux- defconfig`；`rpc.nfsd 8` | 约 10 min |
| P5 | 设备访问 + SquashFS/ext4 块根 | `mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -b 131072` | 约 15 min |
| P6 | zlib 1.3.1 staging/target | `make DESTDIR=$PWD/build/staging-zlib install` | 约 10 min |
| P7 | Buildroot 2023.02.11 外部 musl 链 | `make -j"$(nproc)"` | 约 40 min |
| P8 | 应用 app/app-dbg + 只读根部署 | `BASE=$PWD bash scripts/lab11-app/build-app.sh` | 约 10 min |
| P9 | gdbserver + gdb-multiarch 远程调试 | `BASE=$PWD bash scripts/lab12-gdb/run-lab12.sh` | 约 20 min |

除 P1 外耗时为经验估值，非日志实测。

常用脚本（必须在仓库树内、以 `BASE=$PWD` 调用）：

```bash
bash scripts/lab05-kernel/build-kernel.sh
bash scripts/lab11-app/build-app.sh && bash scripts/lab11-app/run-lab11.sh
bash scripts/lab12-gdb/build-gdbserver.sh && bash scripts/lab12-gdb/run-lab12.sh
bash scripts/qemu-net/wsl-net-up.sh        # 建 br0(192.168.0.1/24) + tap0
```

## 4. 必踩的坑

| 现象 | 处理 |
|---|---|
| `github.com` 解析到 `127.0.0.1`，clone/下载失败 | 改用 `codeload.github.com` tarball 或 TUNA/USTC 镜像，校验和不变 |
| `https://zlib.net/zlib-1.3.1.tar.gz` 返回 404 | 必须用 `https://www.zlib.net/fossils/zlib-1.3.1.tar.gz` |
| U-Boot `saveenv` 报 `Cannot write to flash` | 改 `CONFIG_ENV_IS_IN_FAT` + `ENV_FAT_DEVICE_AND_PART="0:1"` |
| U-Boot `ping` 超时 | 先以 root 预建 `tap0`/`br0`，QEMU 加 `script=no,downscript=no` |
| 启动报 `VFS: Unable to mount root` | bootargs 加 `rootwait`，并确认 `root=/dev/mmcblk0p2` |
| 目标机写入 `/data` 后复位数据丢失 | 写完执行 `sync`，重启应出现 `recovery complete` |
| Buildroot abort：GCC 版本不匹配 | 改 `toolchain/helpers.mk` 的严格等值比较为"不低于" |
| Buildroot `make` 报莫名规则错误 | 工作目录路径不能含空格或 TAB |
| `qemu-arm hello` 报 `Could not open /lib/ld-musl-armhf.so.1` | 加 `-L "$SYSROOT"` 或改静态链接 `-static` |
| 目标机 `gdbserver: not found` 或 `12345` 连不上 | `LDFLAGS=-static` 重建；确认 `hostfwd=tcp:127.0.0.1:12345-:2345`、guest 手工配 `10.0.2.15` |
| `losetup` 报设备忙、sd.img 被占用 | `pkill -f qemu-system-arm; fuser -v images/sd.img; losetup -a` 后重试 |

另：`ping 114.114.114.114` 100% 丢包是 WSL2 NAT 特性，用 `ping 192.168.0.1` 判定链路。

## 5. 验收清单

- [ ] `docker build` 成功，第 2 节自检全部有输出
- [ ] 容器内 `cat /proc/fs/nfsd/versions` 含 `+3`
- [ ] P1：`qemu-arm -L $SYSROOT ./hello` 输出 `Hello world!`，RC=0
- [ ] P2：`u-boot-v2023.01.tar.gz` SHA256 = `6214cfb0…595c09`
- [ ] P2：`saveenv` 打印 `Saving Environment to FAT... OK`，重启后 `Loading Environment from FAT... OK`
- [ ] P3：`zImage` 5 525 688 B、`dtb` 14 081 B，启动打印 `Linux version 6.1.193`
- [ ] P4：目标机 `BusyBox v1.38.0`，`df -h /` 显示 NFS 挂载
- [ ] P5：`VFS: Mounted root (squashfs filesystem) readonly on device 179:2`
- [ ] P7：出现 `buildroot-vexpress login:`，`ping 192.168.0.1` 0% 丢包
- [ ] P9：`gdb-multiarch -batch` 命中两个断点，末行 `GDB_EXIT_CODE=0`

## 6. 出问题去哪看

| 位置 | 内容 |
|---|---|
| `logs/00-env.log`、`logs/00-p0-install.log` | 宿主版本、已装包、apt 镜像切换 |
| `logs/01-toolchain/` | 工具链 bootstrap、配置、构建、hello 验证 |
| `logs/02-uboot/` | 源码 SHA256、defconfig、FAT 环境、saveenv 会话、tap/tftp |
| `logs/03-kernel/` | 取源、配置、编译、TFTP 部署、bootz 会话 |
| `logs/04-busybox-nfs/` | BusyBox 静态构建、rootfs 树、`/etc/exports`、NFS 启动 |
| `logs/05-devices-blockfs/` | lab7 设备与 `/sys`、SquashFS、ext4 持久性 |
| `logs/06-libs/` | zlib staging/target、`ld-musl-armhf.path` |
| `logs/07-buildroot/` | GCC 检查补丁、构建产物、`sd-buildroot.img` |
| `logs/08-app-debug/` | lab11 编译与镜像、gdbserver 构建、lab12 三份会话日志 |
| `docs/docker-reproduction-guide.md` | 完整指南（版本矩阵、全部命令、失败模式、日志索引） |
