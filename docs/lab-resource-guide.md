# 实验资源使用说明

## 一、这份说明怎么用

| 你要做的事 | 看哪份 |
|---|---|
| 第一次上手，想先跑通全流程 | 《Docker复现快速上手》（`docs/docker-quickstart.md`） |
| 动手做某个实验，要精确命令与断言 | 《Embedded Linux 实验 Docker 复现指南》（`docs/docker-reproduction-guide.md`）对应小节 |
| 命令报错、现象对不上 | 本文第六节「卡住了怎么办」→ 再查完整指南第 7 节失败模式速查 |
| 要查某个数字（尺寸、sha256、版本） | 完整指南第 1 节版本矩阵、第 10 节日志索引 |
| 课后交实验记录 | 本文第七节「实验记录要求」 |

阅读顺序：本文第一节至第三节 → 快速上手第 2、3 节（环境与三步走）→ 做实验时对照本文第四节逐阶段查完整指南。

## 二、开工前准备

环境检查清单（全部满足才动手）：

```bash
# 1) Docker 必须真正在跑
docker ps

# 2) 磁盘余量 ≥ 25 GB
df -h .

# 3) 内存 ≥ 8 GB
free -g
```

装 Docker、克隆仓库、构建镜像、启动容器：

```bash
# 装 Docker（Ubuntu / WSL2）
curl -fsSL https://get.docker.com | sudo sh
sudo usermod -aG docker $USER
newgrp docke
```

```bash
# 克隆两个仓库到同一级目录：labs 用来做实验，tutorial 用来查文档
git clone https://github.com/breeze3000/embedded-linux-labs.git
git clone https://github.com/breeze3000/embedded-linux-tutorial.git
cd embedded-linux-labs
```

```bash
# 构建实验镜像
docker build -f docker/Dockerfile -t embedded-linux-lab:1.0 docker/
```

```bash
# 启动容器（必须在仓库根目录执行）
docker run -it --name elab --privileged \
  -v "$PWD":/home/user/embedded-linux-labs \
  -w /home/user/embedded-linux-labs \
  embedded-linux-lab:1.0 bash
```

构建自检（每条都要有输出）：

```bash
docker run --rm embedded-linux-lab:1.0 bash -lc \
 'qemu-system-arm --version|head -1; qemu-arm --version|head -1; \
  gdb-multiarch --version|head -1; mksquashfs -version|head -1; \
  which in.tftpd rpc.nfsd rpc.mountd exportfs python3'
```

## 三、每次做实验的固定动作

启动容器（已有容器用 `start`，新开终端用 `exec`）：

```bash
docker start -ai elab
# 或另开终端
docker exec -it elab bash
```

容器内初始化（每次新容器执行一次）：

```bash
modprobe nfsd 2>/dev/null; cat /proc/fs/nfsd/versions    # 应含 +3 +4 +4.1 +4.2
mkdir -p /srv/tftp && chmod 1777 /srv/tftp
mkdir -p build images nfsroot download logs
```

设置环境变量（每个新 shell 都要执行）：

```bash
export REPO=/home/user/embedded-linux-labs
export TOOLCHAIN=/home/user/x-tools/arm-training-linux-musleabihf
export SYSROOT=$TOOLCHAIN/arm-training-linux-musleabihf/sysroot
export PATH=$TOOLCHAIN/bin:$PATH
export TFTPROOT=/srv/tftp
```

兼容旧路径软链（`scripts/lab11-app`、`scripts/lab12-gdb` 内部仍引用 `labs/`）：

```bash
cd $REPO && mkdir -p labs
ln -sfn ../scripts/lab11-app labs/lab11
ln -sfn ../scripts/lab12-gdb labs/lab12
```

## 四、P0–P9 实验指引

| 阶段 | 实验内容 | 动手前读 | 动手命令 | 成功标志 |
|---|---|---|---|---|
| P0 | 环境基线与目录骨架 | 完整指南 §5.1 | `uname -a; qemu-system-arm --version \| head -1; ls -ld /srv/tftp` | `QEMU emulator version 6.2.0`、`/srv/tftp` 权限 `1777` |
| P1 | crosstool-NG 建 musl 交叉工具链 | 完整指南 §5.2 | `./ct-ng arm-training-linux-musleabihf && ./ct-ng build` | `qemu-arm -L $SYSROOT ./hello` 输出 `Hello world!`，RC=0 |
| P2 | U-Boot v2023.01 + sd.img + TAP/TFTP | 完整指南 §5.3 | `make vexpress_ca9x4_defconfig`；`parted -s sd.img mkpart primary fat16 1MiB 65MiB` | `saveenv` 打印 `Saving Environment to FAT... OK`，重启后 `Loading Environment from FAT... OK` |
| P3 | Linux 6.1.193 内核 + TFTP 引导 | 完整指南 §5.4 | `bash scripts/lab05-kernel/build-kernel.sh`；U-Boot 内 `bootz 0x61000000 - 0x62000000` | 打印 `Linux version 6.1.193`、`Machine model: V2P-CA9`，末尾 `VFS: Cannot open root device` 属预期 |
| P4 | BusyBox 1.38.0 静态 + NFS 根启动 | 完整指南 §5.5 | `make ARCH=arm CROSS_COMPILE=arm-linux- defconfig`；`rpc.nfsd 8; rpc.mountd; exportfs -ra` | 目标机 `BusyBox v1.38.0`、`df -h /` 显示 NFS 挂载、`wget http://127.0.0.1/index.html` 成功 |
| P5 | 设备访问 + SquashFS 只读根 + ext4 数据区 | 完整指南 §5.6 | `mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -b 131072` | `VFS: Mounted root (squashfs filesystem) readonly on device 179:2`，`/data` 可写且 `sync` 后重启保留 |
| P6 | zlib 1.3.1 staging/target 分离 | 完整指南 §5.7 | `make DESTDIR=$PWD/build/staging-zlib install`；`mksquashfs build/sdrootfs images/rootfs.squashfs -comp gzip -noappend -all-root` | `ldd /usr/bin/zlib-demo-dyn` 解析到 `/opt/vendor/lib/libz.so.1` |
| P7 | Buildroot 2023.02.11 外部 musl 链 | 完整指南 §5.8 | `make -j"$(nproc)"`（先打 `toolchain/helpers.mk` 的 GCC 检查补丁） | 出现 `Welcome to Buildroot`、`buildroot-vexpress login:` |
| P8 | 应用 app/app-dbg + 只读根部署 | 完整指南 §5.9 | `BASE=$PWD bash scripts/lab11-app/build-app.sh`；`BASE=$PWD bash scripts/lab11-app/run-lab11.sh` | `/usr/bin/app --demo` 输出 `demo done: score=1 steps=8`，`APP_EXIT=0` |
| P9 | gdbserver + gdb-multiarch 远程调试 | 完整指南 §5.10 | `BASE=$PWD bash scripts/lab12-gdb/build-gdbserver.sh`；`BASE=$PWD bash scripts/lab12-gdb/run-lab12.sh` | 命中 `main` 与 `move_player` 两个断点，末行 `GDB_EXIT_CODE=0` |

顺序不可颠倒：P1 是后续全部编译的前置，P2 的 `sd.img` 是 P5 之后所有启动活动的载体。所有脚本必须在仓库树内以 `BASE=$PWD` 调用，否则日志写到错误位置。

## 五、每做完一个实验怎么自检

P0–P2：

- [ ] `docker ps` 有输出、`docker build` 无报错，第二节自检命令每条都有路径或版本号
- [ ] 容器内 `cat /proc/fs/nfsd/versions` 含 `+3`
- [ ] `u-boot-v2023.01.tar.gz` 的 `sha256sum` = `6214cfb0…595c09`
- [ ] `uboot.env` 为 262 144 B，`strings` 中能看到自己设的 `foo=bar`

P3–P5：

- [ ] `images/zImage-6.1.193-vexpress` = 5 525 688 B，`vexpress-v2p-ca9-6.1.193.dtb` = 14 081 B
- [ ] 启动打印 `Linux version 6.1.193` 且识别 `mmcblk0p1/p2/p3`
- [ ] 目标机 `df -h /` 显示 NFS 挂载，`cat /etc/hostname` 为 `vexpress`
- [ ] `dd if=/dev/mmcblk0 bs=512 count=1 | hexdump -C` 末尾是 `55 aa`
- [ ] `images/rootfs.squashfs`（lab8 阶段）为 745 472 B

P6–P9：

- [ ] `ldd /usr/bin/zlib-demo-dyn` 解析到 `/opt/vendor/lib/libz.so.1`
- [ ] `images/rootfs.squashfs`（lab11 阶段）为 1 306 624 B；（lab12 最终）1 626 112 B、sha256 `d229dcd7…bdade`
- [ ] `build/lab11/app` 5 416 B、`app-dbg` 45 776 B
- [ ] `buildroot-vexpress login:` 出现，目标机 `ping 192.168.0.1` 0% 丢包
- [ ] `gdb-multiarch -batch` 输出 `Child exited with status 0`、`GDB_EXIT_CODE=0`

## 六、卡住了怎么办

| 报错关键词 | 原因 | 处理 |
|---|---|---|
| `Cannot write to flash`（saveenv 失败） | `vexpress_ca9x4_defconfig` 默认把环境变量存 flash，QEMU 无 flash | `./scripts/config --disable CONFIG_ENV_IS_IN_FLASH --enable CONFIG_ENV_IS_IN_FAT`，并设 `ENV_FAT_DEVICE_AND_PART="0:1"`、`ENV_FAT_FILE="uboot.env"`，再 `make olddefconfig` |
| `VFS: Unable to mount root` | bootargs 缺 `rootwait`，或 `root=` 指向不存在的分区 | 加 `rootwait`，确认 `root=/dev/mmcblk0p2`；`ls /dev/mmcblk0*` 核实分区 |
| `VFS: Cannot open root device` | 本阶段（P3）还没有 rootfs | P3 的预期结果，继续做 P4 提供根文件系统 |
| NFS 挂不上、`nfs: server not responding` | 服务未起、`/etc/exports` 未生效、bootargs 缺 `nfsvers=3,tcp` | `rpcbind -w; rpc.nfsd 8; rpc.mountd; exportfs -ra; exportfs -v`，再用 `showmount -e 192.168.0.1` 验证；bootargs 补齐 `root=/dev/nfs ip=… nfsroot=…,nfsvers=3,tcp` |
| `Could not open '/lib/ld-musl-armhf.so.1'`（工具链 hello） | 动态链接程序未指定 sysroot | 改 `qemu-arm -L "$SYSROOT" ./hello`，或用 `arm-linux-gcc -static` 重编 |
| Buildroot abort：GCC 版本不匹配 | `toolchain/helpers.mk` 要求 GCC 主版本严格等于 `BR2_TOOLCHAIN_GCC_AT_LEAST`，实际是 GCC 16 | 把该处等值比较改成"不低于"比较，参照 `logs/07-buildroot/05-gcc-check-patch.log` |
| Buildroot `make` 报莫名的规则错误 | 工作目录路径含空格或 TAB | 换到无空格路径再构建，如 `/home/user/embedded-linux-labs` |
| `gdbserver: not found`（目标机） | 发行版 gdbserver 是动态链接，目标机缺库 | `LDFLAGS="-static"` 从源码重建：`bash scripts/lab12-gdb/build-gdbserver.sh`，再重建 SquashFS |
| `gdb-multiarch` 连不上 `127.0.0.1:12345` | 未加 `hostfwd`，或 guest 未配 IP（user 网络无 DHCP） | QEMU 加 `-netdev user,id=net0,hostfwd=tcp:127.0.0.1:12345-:2345 -net nic,model=lan9118,netdev=net0`；目标机 `ifconfig eth0 10.0.2.15 netmask 255.255.255.0 up` |
| `losetup` 报设备忙 / `sd.img` 被占用 | 上次 QEMU 或 loop 未清理 | `pkill -f qemu-system-arm; sleep 2; fuser -v images/sd.img; losetup -a`，确认空闲后重试 |
| QEMU 进程残留、后续命令行为异常 | 上一阶段 QEMU 未退出 | `pkill -f qemu-system-arm`，`fuser -v images/sd.img` 确认镜像已释放 |
| `github.com` 解析到 `127.0.0.1`、clone 失败 | 宿主 hosts 劫持了 GitHub 域名 | 改用 `codeload.github.com` 的 tarball（如 U-Boot `refs/tags/v2023.01`），或换 TUNA/USTC 镜像，sha256 不变 |
| `zlib-1.3.1.tar.gz` 返回 404 | 官网旧版本已移入 `fossils/` 目录 | 用 `https://www.zlib.net/fossils/zlib-1.3.1.tar.gz` |
| `ping 114.114.114.114` 100% 丢包 | WSL2 NAT 不转发 ICMP | 属预期，用 `ping 192.168.0.1`（网关）判定链路是否通 |
| U-Boot `ping` 超时 | 未预建 `tap0`/`br0`，或启动 QEMU 时没写 `script=no` | 先以 root 跑 `bash scripts/qemu-net/wsl-net-up.sh`，QEMU 加 `-net tap,ifname=tap0,script=no,downscript=no` |
| 目标机写入后复位数据丢失 | 未 `sync` 就复位 | 写 `/data` 后执行 `sync`，重启应出现 `EXT4-fs (mmcblk0p3): recovery complete` |

## 七、实验记录要求

每个阶段留下的证据，缺一不可：

| 阶段 | 要留的证据 | 存放位置 |
|---|---|---|
| P0 | `uname -a`、`qemu-system-arm --version`、`ls -ld /srv/tftp` 输出 | `logs/00-env.log` 追加 |
| P1 | `ct-ng build` 完整输出、`BUILD_RC`、`hello` 的 `file` 与 `qemu-arm` 运行结果、工具链体积 | `logs/01-toolchain/` |
| P2 | tarball `sha256sum`、分区表（`parted -s sd.img print`）、`saveenv`/`reset` 会话、`uboot.env` 大小与 `strings` 证据 | `logs/02-uboot/` |
| P3 | 内核镜像与 DTB 尺寸（`ls -l`）、`.config` 的 sha256、`bootz` 会话、`pkill` 清理记录 | `logs/03-kernel/` |
| P4 | BusyBox 二进制尺寸与 `file` 结果、`exportfs -v`、目标机 `df -h /` 与 `wget` 输出 | `logs/04-busybox-nfs/` |
| P5 | `hexdump` MBR（`55 aa`）、SquashFS 尺寸与 `unsquashfs -s`、`/proc/mounts` 中 `/` 与 `/data`、`sync` 前后持久性对比 | `logs/05-devices-blockfs/` |
| P6 | staging 安装清单、`ldd` 解析结果、`.path` 文件内容、镜像尺寸 | `logs/06-libs/` |
| P7 | defconfig 关键项、补丁 diff、`make` 退出码、`zImage`/`rootfs.ext2`/`rootfs.tar` 尺寸 | `logs/07-buildroot/` |
| P8 | `app.c` 的 sha256、`app`/`app-dbg` 尺寸、`/proc/cmdline`、`APP_EXIT`、SquashFS sha256 | `logs/08-app-debug/` |
| P9 | gdbserver 尺寸与 `--version`、`netstat` 监听行、gdb 会话全文、`GDB_EXIT_CODE` | `logs/08-app-debug/` |

记录规范：

```bash
# 命令输出统一带重定向留存（示例）
bash scripts/lab05-kernel/build-kernel.sh 2>&1 | tee logs/03-kernel/$(date +%m%d)-build.log

# 产物尺寸与校验和
ls -l images/*.squashfs images/zImage-* images/*.dtb images/*.img
sha256sum images/rootfs.squashfs images/sd.img
```

每条结论必须能对应到一份日志文件里的原始输出行；截图不算证据，会话文本要落盘。

## 八、文档索引

本文与快速上手、完整指南位于教程仓库 `embedded-linux-tutorial`；`logs/`、`scripts/`、`images/`、`downloads/` 位于实验仓库 `embedded-linux-labs`。两个仓库需同时克隆到同一级目录。

| 文档 / 目录 | 所在仓库 | 用途 | 路径 |
|---|---|---|---|
| 实验资源使用说明（本文） | tutorial | 课堂流程、每阶段指引与自检 | `docs/lab-resource-guide.md` |
| Docker复现快速上手 | tutorial | 一页纸跑通：三步走 + 速查表 + 11 条坑 | `docs/docker-quickstart.md` |
| Embedded Linux 实验 Docker 复现指南 | tutorial | 完整命令、版本矩阵、失败模式、日志索引 | `docs/docker-reproduction-guide.md` |
| 教程终稿（理论基础与 QEMU 实践） | tutorial | 原理讲解与实验讲义正文 | `book/嵌入式Linux系统开发教程（理论基础与QEMU实践）_终稿2026-12-07.docx`（同名 `.pdf`） |
| 定稿过程报告 | tutorial | 排版规范校验、目录核对、复查结论 | `reports/` |
| 实验索引与运行环境 | labs | 各阶段实验目标清单、宿主与容器环境声明 | `docs/lab-index.md`、`docs/environment.md` |
| 实验日志目录 | labs | 全部原始执行记录，第七节证据的来源 | `logs/`（`00-env.log`、`01-toolchain/` … `08-app-debug/`） |
| 脚本目录 | labs | 各阶段自动化脚本 | `scripts/`（`qemu-net/`、`lab05-kernel/`、`lab11-app/`、`lab12-gdb/` 等） |
| 镜像构建定义 | labs | 按完整指南 §2.1 自行创建，仓库默认不含 | `docker/Dockerfile` |

