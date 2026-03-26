# 1 Download code 
在开源仓里，我创建了PRTOS 在QEMU ARMv8上的armv8-dev branch.
```
git clone https://github.com/prtos-project/prtos-hypervisor.git
git checkout -b armv8-dev origin/armv8-dev
```

# 2 安装编译环境
工作环境是UB24.04平台(我目前使用的是这个版本，其它发行版还没有测试),

Pls follow http://www.prtos.org/prtos_hypervisor_x86_user_guide/ 安装必备软件包：
然后再用下面命令安装armv8的交叉编译器，QEMU armv8仿真平台：
```
sudo apt install u-boot-tools
sudo apt-get install qemu-system-aarch64
sudo apt install gcc-aarch64-linux-gnu
sudo apt-get install gdb-multiarc
sudo apt-get install grub-pc-bin
```

# 3 执行helloworld分区示例
执行下面的命令，可以运行helloworld 分区示例：
```
cd prtos-hypervisor
cp prtos_config.aarch64 prtos_config
make defconfig
make
cd user/bail/examples/helloworld
make run.aarch64h 
```
输出如下:
```
P0 ("Partition0":0:1) flags: [ SYSTEM ]:
    [0x6000000:0x6000000 - 0x60fffff:0x60fffff] flags: 0x0
[0] Hello World!
[0] Verification Passed
[HYPERCALL] (0x0) Halted

```

# 4 执行Linux SMP 4vCPU 分区示例
执行下面的命令，可以运行Linux SMP 4vCPU分区示例：
```
cd aarch64_port/prtos-hypervisor/
cp prtos_config.aarch64 prtos_config
make defconfig
make
cd user/bail/examples/linux_4vcpu_1partion/
make run.aarch64
```
输出如下:
```
Welcome to Buildroot
buildroot login: root
Password:
# uname -a
Linux buildroot 6.19.9-gc017ea9ffcd3 #2 SMP PREEMPT Sun Mar 22 19:36:34 CST 2026 aarch64 GNU/Linux
# cat /proc/cpuinfo
processor       : 0
BogoMIPS        : 125.00
Features        : fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x0
CPU part        : 0xd08
CPU revision    : 3

processor       : 1
BogoMIPS        : 125.00
Features        : fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x0
CPU part        : 0xd08
CPU revision    : 3

processor       : 2
BogoMIPS        : 125.00
Features        : fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x0
CPU part        : 0xd08
CPU revision    : 3

processor       : 3
BogoMIPS        : 125.00
Features        : fp asimd evtstrm aes pmull sha1 sha2 crc32 cpuid
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x0
CPU part        : 0xd08
CPU revision    : 3

#

```

# 5 执行FreeRTOS Para-Virt分区示例

执行下面的命令，可以运行FreeRTOS Para-Virt分区示例：
```
cd prtos-hypervisor
cp prtos_config.aarch64 prtos_config
make defconfig
make
cd user/bail/examples/freertos_para_virt
make run.aarch64h 
```
输出如下:
```
P0 ("FreeRTOS":0:1) flags: [ SYSTEM ]:
    [0x6000000:0x6000000 - 0x61fffff:0x61fffff] flags: 0x0
FreeRTOS on PRTOS (HW-Virt) starting!
test_software_timer()
Timer[0]:6014410 is set into the Active state.
Timer[1]:60145A0 is set into the Active state.
Timer[2]:60145F0 is set into the Active state.
Timer[3]:6014640 is set into the Active state.
Timer[4]:6014690 is set into the Active state.
TaskA() ticks:0
TaskA() ticks:500
vTimerCallback() Timer:6014410 Stop
TaskA() ticks:1000
TaskA() ticks:1500
vTimerCallback() Timer:60145A0 Stop
TaskA() ticks:2000
TaskA() ticks:2500
vTimerCallback() Timer:60145F0 Stop
TaskA() ticks:3000
TaskA() ticks:3500
vTimerCallback() Timer:6014640 Stop
TaskA() ticks:4000
TaskA() ticks:4500
vTimerCallback() Timer:6014690 Stop
TaskA() ticks:5000
TaskA() ticks:5500
Verification Passed
TaskA() ticks:6000
TaskA() ticks:6500
TaskA() ticks:7000
TaskA() ticks:7500
TaskA() ticks:8000
TaskA() ticks:8500
TaskA() ticks:9000
TaskA() ticks:9500

```

# 6 执行FreeRTOS HW-Virt分区示例

执行下面的命令，可以运行FreeRTOS Para-Virt分区示例：
```
cd prtos-hypervisor
cp prtos_config.aarch64 prtos_config
make defconfig
make
cd user/bail/examples/freertos_hw_virt
make run.aarch64h 
```
输出如下:
```
P0 ("FreeRTOS":0:1) flags: [ SYSTEM ]:
    [0x6000000:0x6000000 - 0x61fffff:0x61fffff] flags: 0x0
FreeRTOS on PRTOS (HW-Virt) starting!
test_software_timer()
Timer[0]:6014410 is set into the Active state.
Timer[1]:60145A0 is set into the Active state.
Timer[2]:60145F0 is set into the Active state.
Timer[3]:6014640 is set into the Active state.
Timer[4]:6014690 is set into the Active state.
TaskA() ticks:0
TaskA() ticks:500
vTimerCallback() Timer:6014410 Stop
TaskA() ticks:1000
TaskA() ticks:1500
vTimerCallback() Timer:60145A0 Stop
TaskA() ticks:2000
TaskA() ticks:2500
vTimerCallback() Timer:60145F0 Stop
TaskA() ticks:3000
TaskA() ticks:3500
vTimerCallback() Timer:6014640 Stop
TaskA() ticks:4000
TaskA() ticks:4500
vTimerCallback() Timer:6014690 Stop
TaskA() ticks:5000
TaskA() ticks:5500
Verification Passed
TaskA() ticks:6000

```

# 6 自动化执行所有裸机应用程序+FreeRTOS+Linux-6.29测试用力

执行命令：
```
bash scripts/run_test.sh --arch aarch64 check-all
```

测试结果：

```
======================================
  Test Report [aarch64]
======================================
  example.001          PASS
  example.002          PASS
  example.003          PASS
  example.004          PASS
  example.005          PASS
  example.006          PASS
  example.007          PASS
  example.008          PASS
  example.009          PASS
  helloworld           PASS
  helloworld_smp       PASS
--------------------------------------
  Total: 11  Pass: 11  Fail: 0  Skip: 0
======================================

```

**NOTE:** 
## 1. armv8-dev是 WIP branch，里面还包含xen内核源码，我目前把xen当函数库使用，后续会移除。 最终该分支的armv8 代码会merge到main 分支和x86平台共存，通过不同的配置文件，来enable不同的版本.
## 2. 也可以Follow `helloworld分区示例的步骤`, 运行上面的各个裸机应用，查看运行效果.