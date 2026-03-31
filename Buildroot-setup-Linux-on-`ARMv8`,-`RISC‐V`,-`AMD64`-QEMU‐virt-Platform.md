# 1 Buildroot setup Linux on ARMv8 QEMU‐virt Platform
## 1.1 环境准备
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

## 1.2. 编译文件系统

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
`Kernel`: 取消勾选 Linux Kernel (因为我们要用手动编译的Linux Kernel)。

`Toolchain`: 建议保持默认，或者确保其生成的库与你手动编译内核的工具链版本兼容。

`System configuration`: 设置 Root 密码和登录 Shell。

`Filesystem images`: 确保勾选 ext4 root file system。

`Target options`:Target Architecture (AArch64 (little endian))

`Target packages`: 可以勾选 Show packages that are also provided by busybox，然后添加 dropbear (SSH) 或 htop 方便后续测试。

`Filesystem images`: 确认勾选了 ext2/3/4 且选中 rev4。

编译代码：
```
#配置 buildroot 生成 rootfs.cpio
sed -i 's/# BR2_TARGET_ROOTFS_CPIO is not set/BR2_TARGET_ROOTFS_CPIO=y\nBR2_TARGET_ROOTFS_CPIO_NONE=y/' .config
make olddefconfig
make -j18
```

## 1.3. 编译Linux Kernel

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

## 1.4. 运行Linux on ARMv8 QEMU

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
# 2 Buildroot setup Linux on RISC-V QEMU‐virt Platform
## 2.1 环境准备
```
# 安装必要的工具
sudo apt-get update
sudo apt-get install -y build-essential git libncurses5-dev libssl-dev \
     bc flex bison device-tree-compiler qemu-system-misc gcc-riscv64-linux-gnu
sudo apt update
sudo apt install libgnutls28-dev

# 创建工作目录
mkdir -p ~/riscv_workspace
cd ~/riscv_workspace
```

## 2.2 编译U-Boot
```
# 下载U-Boot源码
git clone https://github.com/u-boot/u-boot.git
cd u-boot

# 配置交叉编译工具链
export CROSS_COMPILE=riscv64-linux-gnu-
export ARCH=riscv

# 配置U-Boot (针对QEMU RISC-V)
make qemu-riscv64_smode_defconfig
# 编译U-Boot
make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- -j$(nproc)
# 生成的文件: u-boot.bin
cd ..
```

## 2.3 使用Buildroot构建文件系统

```
# 下载Buildroot
git clone https://github.com/buildroot/buildroot.git
cd buildroot

# 配置Buildroot
make qemu_riscv64_virt_defconfig

# 自定义配置（可选）
make menuconfig
# 在配置中：
# - Target options -> Target Architecture: RISCV
# - Target options -> Target Architecture Variant: Generic RISC-V
# - Toolchain -> Custom kernel headers series: 根据你的内核版本选择
# - System configuration -> 设置root密码等
# - Filesystem images -> cpio the root filesystem： 生成 rootfs.cpio镜像，用于linxu ramfs
# 编译文件系统
make -j$(nproc)

# 生成的文件: output/images/rootfs.ext2
cd ..

```

## 2.4 编译Linux内核

```
# 下载Linux内核源码
tar xvf linux-6.19.9.tar.xz
cd linux-6.19.9
# 设置交叉编译环境
#export CROSS_COMPILE=riscv64-linux-gnu-
#export ARCH=riscv

# 使用默认配置
make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu- defconfig

# 可选：自定义配置
# make menuconfig


#配置 Linux 内核嵌入 initramfs, 路径信息根据自己的目录调整
sed -i 's|^CONFIG_INITRAMFS_SOURCE=""$|CONFIG_INITRAMFS_SOURCE="/home/chenweis/riscv_workspace/buildroot/output/images/rootfs.cpio"|' .config
#编译Linux 内核

# 重新应用依赖关系并编译
make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu-  olddefconfig
make ARCH=riscv CROSS_COMPILE=riscv64-linux-gnu-  Image -j$(nproc)

# 生成的文件: arch/riscv/boot/Image
cd ..
```

## 2.5 创建启动脚本并在QEMU RISC-V Virt平台启动Linux

```
cd linux-6.19.9

# 使用 objcopy 创建原始二进制文件
riscv64-linux-gnu-objcopy -O binary vmlinux arch/riscv/boot/Image.bin

# 检查新文件
file arch/riscv/boot/Image.bin
echo "New Image format: $(file arch/riscv/boot/Image.bin)"

cd ..

# 使用新的 Image 文件
cat > run-qemu-imagebin.sh << 'EOF'
#!/bin/bash

KERNEL_PATH="./linux-6.19.9/arch/riscv/boot/Image.bin"
ROOTFS_PATH="./buildroot/output/images/rootfs.ext2"

echo "Using manually created Image.bin..."
echo "Kernel format: $(file $KERNEL_PATH)"
echo ""

qemu-system-riscv64 \
    -machine virt \
    -cpu rv64 \
    -smp 1 \
    -m 1G \
    -bios default \
    -kernel "$KERNEL_PATH" \
    -append "root=/dev/vda rw console=ttyS0 earlycon" \
    -drive file="$ROOTFS_PATH",format=raw,id=hd0 \
    -device virtio-blk-device,drive=hd0 \
    -netdev user,id=net0 \
    -device virtio-net-device,netdev=net0 \
    -nographic
EOF

chmod +x run-qemu-imagebin.sh
./run-qemu-imagebin.sh

```

# 3 Buildroot setup Linux on RISC-V QEMU‐virt Platform

## 3.1 Build Buildroot (x86_64 rootfs with htop and root password "1234"):
``` 
cd /home/chenweis/amd64_linux_workspace/
git clone https://github.com/buildroot/buildroot.git
cd buildroot
make qemu_x86_64_defconfig
sed -i 's/^BR2_TARGET_GENERIC_ROOT_PASSWD=""$/BR2_TARGET_GENERIC_ROOT_PASSWD="1234"/' .config
sed -i 's/^# BR2_TARGET_ROOTFS_CPIO is not set$/BR2_TARGET_ROOTFS_CPIO=y/' .config
echo "BR2_PACKAGE_HTOP=y" >> .config
echo "BR2_PACKAGE_NCURSES=y" >> .config
make olddefconfig
make -j$(nproc)
```

## 3.2 Build Linux kernel (x86_64 with embedded initramfs):
```
cd /home/chenweis/amd64_linux_workspace/
wget https://www.kernel.org/pub/linux/kernel/v6.x/linux-6.19.9.tar.xz
linux-6.19.9
tar xvf linux-6.19.9.tar.xz
make x86_64_defconfig
sed -i 's|^CONFIG_INITRAMFS_SOURCE=""$|CONFIG_INITRAMFS_SOURCE="/home/chenweis/amd64_linux_workspace/buildroot/output/images/rootfs.cpio"|' .config
scripts/config --enable CONFIG_PVH
scripts/config --enable CONFIG_SERIAL_8250
scripts/config --enable CONFIG_SERIAL_8250_CONSOLE
scripts/config --enable CONFIG_VIRTIO
scripts/config --enable CONFIG_VIRTIO_PCI
scripts/config --enable CONFIG_VIRTIO_NET
scripts/config --enable CONFIG_VIRTIO_BLK
scripts/config --enable CONFIG_SMP
make olddefconfig
make -j$(nproc) bzImage
```

## 3.3 run linux on amd64 QEMU
```
qemu-system-x86_64 \
	-m 512 \
	-smp 4 \
	-kernel $(KERNEL) \
	-append "console=ttyS0 earlycon" \
	-nographic \
	-no-reboot
```
