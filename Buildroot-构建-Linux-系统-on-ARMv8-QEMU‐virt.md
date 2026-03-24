# 1. 环境准备
在开始之前，确保宿主机（My Machine is UB24.04）安装了必要的构建工具：
```
sudo apt update
sudo apt install build-essential libncurses-dev binutils gawk \
git subversion perl python3-dev python3-setuptools python3-libxml2 \
wget bc cpio unzip rsync

sudo apt install build-essential libncurses-dev qemu-system-arm git bc bison flex
sudo apt-get update
sudo apt-get install libssl-dev
```

# 2. 编译文件系统

```
# 下载源码
git clone https://github.com/buildroot/buildroot.git
cd buildroot

# 加载 ARMv8 QEMU 默认配置
make qemu_aarch64_virt_defconfig

# 进入图形化界面进行微调 (可选)
make menuconfig
```
在 menuconfig 中进行以下调整：
**Kernel** 取消勾选 Linux Kernel (因为我们要用手动编译的Linux Kernel)。

**Toolchain** 建议保持默认，或者确保其生成的库与你手动编译内核的工具链版本兼容。

**System configuration** 设置 Root 密码和登录 Shell。

**Filesystem images** 确保勾选 ext4 root file system。

**Target options** Target Architecture (AArch64 (little endian))

**Target packages** 可以勾选 Show packages that are also provided by busybox，然后添加 dropbear (SSH) 或 htop 方便后续测试。

**Filesystem images** 确认勾选了 ext2/3/4 且选中 rev4。

编译代码：
```
#配置 buildroot 生成 rootfs.cpio
sed -i 's/# BR2_TARGET_ROOTFS_CPIO is not set/BR2_TARGET_ROOTFS_CPIO=y\nBR2_TARGET_ROOTFS_CPIO_NONE=y/' .config
make olddefconfig
make -j18
```

# 3. 编译Linux Kernel

```
wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.19.9.tar.xz 
tar xvf linux-6.19.9.tar.xz
export ARCH=arm64
export CROSS_COMPILE=aarch64-linux-gnu-
cd linux-6.19.9/
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig

#配置 Linux 内核嵌入 initramfs, 路径信息更加自己的目录调整
sed -i 's|^CONFIG_INITRAMFS_SOURCE=""$|CONFIG_INITRAMFS_SOURCE="/home/chenweis/hdd/Repo/linux_workspace/buildroot/output/images/rootfs.cpio"|' .config
#编译Linux 内核
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- olddefconfig
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j18
```

# 3. 运行Linux on ARMv8 QEMU

```
#!/bin/bash

# 定义路径（根据你的实际位置修改）
KERNEL_PATH="/home/chenweis/linux_os_workspace/linux-6.19.9/arch/arm64/boot/Image"
ROOTFS_PATH="/home/chenweis/linux_os_workspace/buildroot/output/images/rootfs.ext4"

qemu-system-aarch64 \
    -M virt \
    -cpu cortex-a57 \
    -smp 2 \
    -m 1024 \
    -kernel $KERNEL_PATH \
    -append "root=/dev/vda rw console=ttyAMA0 loglevel=8" \
    -drive file=$ROOTFS_PATH,if=virtio,format=raw \
    -nographic

```

