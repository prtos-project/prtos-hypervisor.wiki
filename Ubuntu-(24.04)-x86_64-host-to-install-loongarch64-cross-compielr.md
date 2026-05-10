```
sudo apt update
sudo apt install gcc-14-loongarch64-linux-gnu g++-14-loongarch64-linux-gnu
```
安装后，默认的命令会非常长（例如 loongarch64-linux-gnu-gcc-14）。为了方便使用，你可以创建一个简化的软链接，这样你就可以直接用 loongarch64-gcc 这种通用的名字了：
```
sudo ln -s /usr/bin/loongarch64-linux-gnu-gcc-14 /usr/bin/loongarch64-linux-gnu-gcc
sudo ln -s /usr/bin/loongarch64-linux-gnu-g++-14 /usr/bin/loongarch64-linux-gnu-g++
```
利用loongarch64交叉编译器 编译QEMU

```
sudo apt install -y python3-sphinx python3-sphinx-rtd-theme
wget https://download.qemu.org/qemu-11.0.0-rc4.tar.xz
tar xvJf qemu-11.0.0-rc4.tar.xz
cd qemu-11.0.0-rc4
CC=gcc ./configure   --target-list=loongarch64-softmmu,loongarch64-linux-user   --enable-kvm    --prefix=/home/chenweis/loongarch64_workspace/qemu-install
make -j18
make install

```

build buildroot and linux kernel 
```
cd loongarch64_workspace/
git clone https://github.com/buildroot/buildroot.git
cd buildroot/
make qemu_loongarch64_virt_efi_defconfig
make menuconfig
make -j18
tar xvf linux-6.19.9.tar.xz
cd linux-6.19.9/
make ARCH=loongarch CROSS_COMPILE=loongarch64-linux-gnu- loongson64_defconfig
make ARCH=loongarch CROSS_COMPILE=loongarch64-linux-gnu- menuconfig
make ARCH=loongarch CROSS_COMPILE=loongarch64-linux-gnu- vmlinux -j$(nproc)

```

The auto script to build buildroot and linux kernel:
```
set -e

BUILDROOT_DIR=/home/chenweis/loongarch64_workspace/buildroot
LINUX_DIR=/home/chenweis/loongarch64_workspace/linux-6.19.9
INITRAMFS_CPIO=/home/chenweis/loongarch64_workspace/buildroot/output/images/rootfs.cpio
CROSS=loongarch64-linux-gnu-

echo "=== Step 1: Configure and build Buildroot ==="
cd "$BUILDROOT_DIR"
make qemu_loongarch64_virt_efi_defconfig

if grep -q '^BR2_TARGET_GENERIC_ROOT_PASSWD=' .config; then
  sed -i 's/^BR2_TARGET_GENERIC_ROOT_PASSWD=.*/BR2_TARGET_GENERIC_ROOT_PASSWD="1234"/' .config
else
  echo 'BR2_TARGET_GENERIC_ROOT_PASSWD="1234"' >> .config
fi

grep -q '^BR2_TARGET_ROOTFS_CPIO=y' .config || echo 'BR2_TARGET_ROOTFS_CPIO=y' >> .config
grep -q '^BR2_PACKAGE_NBD=y' .config || echo 'BR2_PACKAGE_NBD=y' >> .config
grep -q '^BR2_PACKAGE_NBD_CLIENT=y' .config || echo 'BR2_PACKAGE_NBD_CLIENT=y' >> .config
grep -q '^BR2_PACKAGE_HTOP=y' .config || echo 'BR2_PACKAGE_HTOP=y' >> .config

make olddefconfig
make -j"$(nproc)"

echo "=== Buildroot done ==="
ls -l "$INITRAMFS_CPIO"

echo "=== Step 2: Configure and build Linux 6.19.9 ==="
cd "$LINUX_DIR"
make ARCH=loongarch CROSS_COMPILE="$CROSS" loongson64_defconfig

# Copy DTB from PRTOS example to kernel tree for BUILTIN_DTB
EXAMPLE_DTB_DIR="$(dirname "$0")/../prtos-project/prtos-hypervisor/user/bail/examples/linux_4vcpu_1partion_loongarch64"
if [ -f "$EXAMPLE_DTB_DIR/linux_guest.dts" ]; then
  cp "$EXAMPLE_DTB_DIR/linux_guest.dts" arch/loongarch/boot/dts/
fi

scripts/config --file .config \
  -e BLK_DEV_NBD \
  -e TUN \
  -d STRICT_DEVMEM \
  -e CMDLINE_FORCE \
  -e BUILTIN_DTB \
  -d SERIO_I8042 \
  -d KEYBOARD_ATKBD \
  -d MOUSE_PS2 \
  --set-str INITRAMFS_SOURCE "$INITRAMFS_CPIO" \
  --set-str BUILTIN_DTB_NAME "linux_guest" \
  --set-str CMDLINE "console=ttyS0,115200 earlycon=uart8250,mmio,0x1fe001e0 mem=512M@0x80000000 i8042.noaux i8042.nokbd i8042.nopnp nokaslr"

make ARCH=loongarch CROSS_COMPILE="$CROSS" olddefconfig

# Create initramfs overlay to fix userspace crashes in LVZ guest
echo "=== Creating initramfs overlay ==="
gcc -o usr/gen_init_cpio usr/gen_init_cpio.c 2>/dev/null || true
cat > /tmp/prtos_init.sh << 'INITEOF'
#!/bin/sh
/bin/mount -t proc proc /proc 2>/dev/null
/bin/mount -t sysfs sysfs /sys 2>/dev/null
/bin/mount -t devtmpfs devtmpfs /dev 2>/dev/null
if [ ! -e /dev/console ]; then
    /bin/mknod /dev/console c 5 1 2>/dev/null
fi
if [ -e /dev/console ]; then
    exec 0</dev/console 2>/dev/null
    exec 1>/dev/console 2>/dev/null
    exec 2>/dev/console 2>/dev/null
fi
/bin/mount -a 2>/dev/null
/bin/hostname -F /etc/hostname 2>/dev/null
/bin/mkdir -p /dev/pts /dev/shm /run/lock/subsys 2>/dev/null
/bin/ln -sf /proc/self/fd /dev/fd 2>/dev/null
/bin/ln -sf /proc/self/fd/0 /dev/stdin 2>/dev/null
/bin/ln -sf /proc/self/fd/1 /dev/stdout 2>/dev/null
/bin/ln -sf /proc/self/fd/2 /dev/stderr 2>/dev/null
/sbin/syslogd 2>/dev/null
/sbin/klogd 2>/dev/null
if [ -x /etc/init.d/S01seedrng ]; then
    /etc/init.d/S01seedrng start 2>/dev/null
fi
echo ""
echo "Welcome to Buildroot"
echo ""
while true; do
    /sbin/getty -L console 0 vt100
    sleep 1
done
INITEOF
chmod +x /tmp/prtos_init.sh

cat > /tmp/initramfs_list.txt << 'EOF'
file /init /tmp/prtos_init.sh 0755 0 0
EOF
usr/gen_init_cpio /tmp/initramfs_list.txt > /tmp/overlay.cpio 2>/dev/null
cat "$INITRAMFS_CPIO" /tmp/overlay.cpio > /tmp/rootfs_fixed.cpio

# Update INITRAMFS_SOURCE to use the fixed cpio
scripts/config --file .config --set-str INITRAMFS_SOURCE "/tmp/rootfs_fixed.cpio"
make ARCH=loongarch CROSS_COMPILE="$CROSS" olddefconfig

make ARCH=loongarch CROSS_COMPILE="$CROSS" vmlinux -j"$(nproc)"

echo "=== Linux build done ==="
ls -l "$LINUX_DIR/vmlinux"
grep -nE '^CONFIG_INITRAMFS_SOURCE=|^CONFIG_BLK_DEV_NBD=|^CONFIG_TUN=|^CONFIG_STRICT_DEVMEM=|^CONFIG_CMDLINE_FORCE=|^CONFIG_CMDLINE=|^CONFIG_BUILTIN_DTB=|^CONFIG_SERIO_I8042=' .config



```
