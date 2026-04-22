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


