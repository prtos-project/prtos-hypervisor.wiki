# PRTOS AArch64 设备虚拟化指南

## 1. 文档目的

本文档基于以下两部分内容整理：

- `user/bail/examples/virtio_linux_demo_2p_amd64/README.md`
- `git show 0234359913220e3ecafbca10120061ed05a09197`

目标是说明三件事：

1. `virtio_linux_demo_2p_amd64` 这个示例到底演示了哪些设备虚拟化能力。
2. 这些能力迁移到 ARMv8/AArch64 平台后，PRTOS 当前采用的技术方案是什么。
3. 用户在 AArch64 平台上应该如何构建、启动、观察和验证该示例。

本文重点不是逐行翻译 README，而是把“可演示能力”“实现机制”“当前限制”“用户操作步骤”统一成一份中文说明。

## 2. `virtio_linux_demo_2p_amd64` 能演示的设备虚拟化能力

### 2.1 总体演示目标

`virtio_linux_demo_2p_amd64` 演示的是一种“系统分区持有硬件、来宾分区消费虚拟设备”的设备虚拟化模式。

它不是把真实设备直接直通给 Guest，而是采用下面这条链路：

1. `System Partition` 持有硬件资源或宿主侧设备访问能力。
2. `System Partition` 内的 `virtio_backend` 负责把这些能力包装成共享内存上的虚拟设备服务。
3. `Guest Partition` 内的 `virtio_frontend` 从共享内存读取请求和响应，再桥接成 Linux 可以直接使用的标准设备或网络接口。
4. 两个分区之间用共享内存承载数据面，用 IPVI 或轮询承载通知面。

这套设计说明的不是“某一个 virtio 驱动能否跑起来”，而是 PRTOS 在双 Linux 分区场景下，已经可以把块设备、控制台和网络设备统一抽象为“共享内存 virtio 服务”。

### 2.2 演示了哪些虚拟设备

#### 2.2.1 Virtio-Console

该示例演示了虚拟控制台设备。

- Guest 侧对用户暴露为 `/dev/hvc0`。
- 底层并没有直接把真实串口映射给 Guest。
- Guest 用户态前端把写入 `/dev/hvc0` 的数据转存到共享内存环形缓冲区。
- System 侧后端从共享内存读出字符，再输出到 System 分区控制台。

它展示的核心点是：

- PRTOS 可以让 Guest 获得一个“像字符设备一样可用”的虚拟终端。
- 这个虚拟终端的数据路径完全不依赖 Guest 拥有真实 UART。
- 控制台 I/O 可以通过共享内存跨分区转发。

#### 2.2.2 Virtio-Net × 3

该示例同时演示了 3 个虚拟网络设备实例：

- `Net0`：bridge 风格链路
- `Net1`：NAT/loopback 风格链路
- `Net2`：p2p 风格链路

Guest 看到的是 `tap0`、`tap1`、`tap2` 这类标准 Linux 网络接口，System 和 Guest 两侧通过共享内存包环交换报文。System 侧后端再把包送到对应的 TAP 后端。

它展示的核心点是：

- 单个 Guest 可以同时消费多个独立的虚拟网卡实例。
- 数据面是共享内存包环，而不是直接依赖某个物理网卡 MMIO 寄存器模型。
- 后端可以为不同网卡实例配置不同网络语义。

从验证角度看，README 给出的典型验证方式是：

- Guest ping System 对应地址。
- 检查 TAP 口是否被自动拉起。
- 观察 System/Guest 两侧的 `10.0.x.x/24` 地址是否正确配置。

#### 2.2.3 Virtio-Blk

该示例演示了虚拟块设备。

- Guest 侧最终使用的是 `/dev/vda`。
- 实际上它是由 `virtio_frontend` 把共享内存中的块请求桥接到 `/dev/nbd0`，再建立 `/dev/vda -> /dev/nbd0` 的兼容映射。
- System 侧后端可以使用文件后端，也可以退化为内存盘。

它展示的核心点是：

- Guest 可以在不拥有真实块控制器的情况下，得到一个可格式化、可挂载、可读写的块设备。
- 请求类型不仅是简单读写，还包含 `FLUSH`、`GET_ID` 等控制语义。
- 这说明共享内存协议已经不只是“传数据”，而是已经具备块设备请求队列的结构化语义。

README 中的验证路径是：

- 对 `/dev/vda` 建 ext2 文件系统。
- 挂载该设备。
- 写入测试文件并回读校验。

### 2.3 演示了哪些分区与虚拟化协作能力

除了三类虚拟设备本身，这个示例还同时演示了 PRTOS 的几项关键能力。

#### 2.3.1 双 SMP Linux 分区共存

- System 分区运行完整 Linux。
- Guest 分区运行完整 Linux。
- 两边都是 SMP 分区，各自拥有 2 个 vCPU。
- 调度表采用固定 pCPU 绑定方式。

这说明该设备虚拟化方案不是单核样例，而是建立在双分区、双 SMP、固定调度的可复现实验环境上。

#### 2.3.2 共享内存分设备切片

README 中把共享内存拆成了 5 个区域：

- 3 个 net 区域
- 1 个 blk 区域
- 1 个 console 区域

这意味着每个设备实例都有独立的共享内存窗口、独立的魔数、独立的队列状态。这种做法的优势是：

- 容易调试。
- 容易按设备隔离问题。
- 后续扩展新设备时不需要重新设计单一大而杂的总线共享区。

#### 2.3.3 IPVI 门铃与采样通道

amd64 README 里定义了 6 个 IPVI：

- `0..4`：Guest 到 System，每个设备一个门铃。
- `5`：System 到 Guest，作为完成通知。

此外还有两个 8 字节采样通道作为控制面补充。

这说明 PRTOS 在设计上希望把：

- 数据面放在共享内存。
- 事件通知放在轻量级虚拟中断或轻量级通道。

这也是后续移植到其他架构时最值得保留的抽象。

### 2.4 为什么 Guest 侧没有直接使用标准 `virtio-mmio`

amd64 README 特别指出，Guest 没有直接依赖内核里的标准 `virtio-mmio` 驱动，而是采用用户态前端桥接，原因有两点：

1. Linux 的 `virtio-mmio` 命令行解析对 `irq=0` 不友好。
2. PRTOS 的 VMX 运行路径不会把 IPVI 门铃直接注入成 Guest 可消费的外部中断。

因此，该示例真正演示的是：

- “virtio 语义”可以保留。
- 但“前端一定在内核 virtio-mmio 驱动里实现”并不是必须条件。
- 在当前 PRTOS 条件下，用户态前端 + 共享内存协议 + 轮询/门铃，是一条更现实的工程路径。

## 3. 从补丁 `0234359913220e3ecafbca10120061ed05a09197` 可以看出什么

该补丁的提交标题是：

`[amd64][qemu] Add I/O Virtualization demo both for riscv64 and aarch64 platform`

这说明仓库已经把原先先在 amd64 上成型的演示方案，向 `aarch64` 和 `riscv64` 两个架构扩展。

### 3.1 补丁体现出的核心结论

#### 3.1.1 共享内存 virtio 模型是跨架构复用的

补丁新增了完整的：

- `virtio_linux_demo_2p_aarch64`
- `virtio_linux_demo_2p_riscv64`

并同步引入了：

- 配置 XML
- 后端与前端源码
- rootfs overlay
- 管理器接口
- 启动脚本
- README

这说明该方案的“核心协议层”并不是 x86 专属，而是：

- 共享内存队列模型可复用。
- 设备前后端结构可复用。
- 架构相关部分主要集中在启动方式、虚拟中断能力和设备树描述上。

#### 3.1.2 AArch64 的主要问题不是数据面，而是启动链路

补丁说明里直接点出了 AArch64 的关键问题：

- `resident_sw_image` 大约有 103MB。
- 预编译 U-Boot 的 `CONFIG_SYS_BOOTM_LEN` 默认限制不够。

因此补丁给出的解决方案是：

- 从 `../u-boot` 源码自动构建定制 U-Boot。
- 把 `CONFIG_SYS_BOOTM_LEN` 提升到 `0x10000000`。
- 设置 `CONFIG_PREBOOT="bootm 0x40200000 - ${fdtcontroladdr}"`。

这说明 AArch64 版本已经不是“能不能有 virtio 协议”的问题，而是“怎么把大镜像可靠启动起来”的问题。

#### 3.1.3 AArch64 版本已经形成独立可运行示例

补丁不只是增加了一份 README，而是把：

- Makefile
- 配置 XML
- U-Boot 构建逻辑
- 自动化测试入口

都补齐了。这意味着它已经是仓库中的一等示例，而不是停留在概念说明。

## 4. ARMv8/AArch64 平台当前的设备虚拟化技术方案

结合 `virtio_linux_demo_2p_aarch64` 目录下的实现，可以把当前方案概括为下面五层。

### 4.1 计算虚拟化层：EL2 硬件辅助虚拟化

AArch64 示例运行在 ARMv8 硬件辅助虚拟化模式上：

- Hypervisor 位于 EL2。
- 两个 Linux 分区作为硬件虚拟化分区运行。
- GIC 采用 GICv3/vGIC 模型。
- 分区内 SMP 启动通过 PSCI 配合完成。

这部分说明的是“Guest CPU 如何跑起来”。

在仓库里，AArch64 相关的另外两个例子也能帮助理解当前现状：

- `freertos_para_virt_aarch64`：说明在 EL1 内核态可以通过 hypercall 做准虚拟化。
- `freertos_hw_virt_aarch64`：说明 PRTOS 可以通过 stage-2 trap/emulation 处理 GIC 访问，让原生代码在 hw-virt 下运行。

这两点共同表明，PRTOS 在 ARMv8 上的 CPU/中断虚拟化基础已经具备，只是 Linux 用户态设备虚拟化还需要避开 EL0 无法直接发 HVC 的限制。

### 4.2 设备数据面：共享内存 virtio 区域

AArch64 版本把 5 个设备区域固定布置在以下 IPA：

| 区域 | 地址 | 大小 | 用途 |
|---|---|---:|---|
| `Virtio_Net0` | `0x20000000` | 1MB | 虚拟网卡 0 |
| `Virtio_Net1` | `0x20100000` | 1MB | 虚拟网卡 1 |
| `Virtio_Net2` | `0x20200000` | 1MB | 虚拟网卡 2 |
| `Virtio_Blk`  | `0x20300000` | 2MB | 虚拟块设备 |
| `Virtio_Con`  | `0x20500000` | 256KB | 虚拟控制台 |

其工作方式与 amd64 版一致：

- System 侧 `virtio_backend` 通过 `/dev/mem` 把这 5 个区域 mmap 进用户态。
- Guest 侧 `virtio_frontend` 也通过 `/dev/mem` 映射相同区域。
- 双方通过共享内存中的 head/tail、状态位、doorbell 计数器和数据槽交换请求与响应。

这说明当前 ARMv8 平台上的设备虚拟化，核心仍然是“共享内存协议”，而不是直通某个 MMIO virtio 总线控制器。

### 4.3 设备服务层：System 后端 + Guest 前端

当前方案的职责划分如下。

#### 4.3.1 System Partition

System 分区承担“设备服务提供者”角色：

- 自动启动 `prtos_manager`
- 自动启动 `virtio_backend`
- 自动创建 `/dev/net/tun`
- 自动配置 `tap0`、`tap1`、`tap2`

也就是说，System 分区相当于虚拟设备宿主。

#### 4.3.2 Guest Partition

Guest 分区承担“设备消费者”角色：

- 自动启动 `virtio_frontend --all`
- 建立 `/dev/nbd0` 并映射为 `/dev/vda`
- 建立 `/dev/hvc0`
- 建立并配置 `tap0`、`tap1`、`tap2`

也就是说，Guest 最终拿到的是标准 Linux 设备语义，而不是某个 PRTOS 私有接口。

### 4.4 通知面：当前实际采用“门铃计数器 + 轮询”

这是 AArch64 方案里最重要的现实限制。

从 XML 配置看，AArch64 版本依然定义了 6 个 IPVI，和 amd64 保持一致。但从代码实现看，当前用户态路径实际上采用的是“轮询优先”。

关键事实有两个：

1. `lib_prtos_manager/include/prtos_hv.h` 明确写明：AArch64 下 EL0 用户态不能直接执行 HVC，因此 `prtos_vmcall()` 被桩化为返回 `-1`。
2. `system_partition/src/main.c` 中的主循环会每 1ms 轮询各设备共享内存队列和 `doorbell_count`，即使没有可用 hypercall，也能继续工作。

因此，AArch64 当前的实际通知方案是：

- 设备请求和完成事件先写入共享内存中的 doorbell 计数器。
- 前后端线程通过固定间隔轮询发现变化。
- 如果未来有可用的 EL1/内核代理 hypercall 通道，IPVI 可以重新发挥作用。

这意味着：

- 从“协议设计”上看，AArch64 仍然保留了 IPVI 语义。
- 从“当前可运行实现”上看，真正落地的是 polling 模式。

这是文档里必须说清楚的地方，否则用户会误以为 AArch64 已经像 amd64 一样完成了用户态门铃通知闭环。

### 4.5 启动链路：U-Boot + `mkimage` + QEMU loader

ARMv8 版本的另一个核心技术点是启动方式。

当前方案不是直接把 `resident_sw` 当成内核运行，而是采用：

1. 先把 `resident_sw` 用 `objcopy` 转成裸二进制 `resident_sw.bin`。
2. 再用 `mkimage` 生成 U-Boot 可识别的 `resident_sw_image`。
3. 启动 QEMU 时用 `-bios u-boot.bin` 先运行 U-Boot。
4. 用 `-device loader,file=./resident_sw_image,addr=0x40200000,force-raw=on` 把镜像预加载到内存。
5. 利用 U-Boot 的 `preboot` 自动执行 `bootm 0x40200000 - ${fdtcontroladdr}`。

之所以要这样做，是因为两分区 Linux 镜像叠加后体积较大，必须通过定制 U-Boot 放宽 `bootm` 长度限制。

## 5. AArch64 版本当前能演示到什么程度

从“设计能力”和“当前用户可直接操作能力”两个维度，需要分开看。

### 5.1 设计层面已经具备的能力

当前 AArch64 示例已经具备以下完整设计：

- 双 Linux SMP 分区
- 3 个虚拟网卡实例
- 1 个虚拟块设备实例
- 1 个虚拟控制台实例
- 共享内存设备协议
- IPVI 逻辑编号保留
- 自动启动前后端
- U-Boot 启动闭环

### 5.2 当前仓库里可直接验证的能力

当前仓库中最稳妥、最直接的验证路径是：

- 构建成功
- QEMU 能成功经过 U-Boot 启动 PRTOS
- System 分区能进入 Linux 登录提示
- `virtio_backend` 和 `virtio_frontend` 能随系统初始化启动

自动化测试 `scripts/run_test.sh --arch aarch64 check-virtio_linux_demo_2p_aarch64` 当前也主要验证“是否成功启动到登录提示”。

### 5.3 当前需要注意的限制与不一致点

#### 5.3.1 Guest 直接控制台能力有限

`linux_guest.dts` 和 `start_guest.S` 把 Guest 定义为“无直接 UART，主要依赖 virtio-console”。因此在 AArch64 场景里，Guest 不是 amd64 那种天然具备 VGA/telnet 双控制台的体验。

#### 5.3.2 Guest init 脚本中仍保留了串口轮询逻辑

`guest_partition/rootfs_overlay/etc/init.d/S99virtio_guest` 仍包含 `ttyS1`、`getty`、`set_serial_poll` 的逻辑，这更像是从其他架构沿用下来的兼容代码。

但按照当前 AArch64 的设备树定义，用户不应把它当作主要交互入口；当前应以 `/dev/hvc0` 所代表的 virtio-console 路径为主。

#### 5.3.3 测试脚本中的共享内存检查地址仍需谨慎看待

`guest_partition/rootfs_overlay/opt/virtio_test.sh` 中共享内存检查仍读取 `0x16000000` 一组地址，这与 AArch64 版本 XML/头文件中实际使用的 `0x20000000` 一组地址并不一致。

因此，AArch64 用户在看该脚本输出时，应把它理解为“辅助脚本”，而不是当前版本最权威的地址依据。地址权威来源应以：

- `config/resident_sw.xml`
- `system_partition/include/virtio_be.h`

为准。

## 6. AArch64 用户操作指南

下面给出一套按当前仓库结构整理过的推荐操作步骤。

### 6.1 环境准备

宿主机建议满足以下工具依赖：

- `qemu-system-aarch64`
- `aarch64-linux-gnu-gcc`
- `aarch64-linux-gnu-ld`
- `aarch64-linux-gnu-objcopy`
- `dtc`
- `mkimage`
- `cpio`
- `make`

此外，还需要：

- PRTOS 仓库根目录存在 `prtos_config.aarch64`
- `../u-boot` 目录存在 U-Boot 源码
- 示例依赖的 Linux 工作区路径有效：`../native_linux_run_on_qemu_a57_virt`

如果这些路径不存在，优先先把外部依赖补齐，否则示例无法完整构建。

### 6.2 构建 Buildroot 根文件系统

```bash
cd buildroot
make qemu_aarch64_virt_defconfig
make menuconfig
```

至少确认下列选项：

- `BR2_TARGET_GENERIC_ROOT_PASSWD=1234`
- `BR2_TARGET_ROOTFS_CPIO=y`
- `BR2_PACKAGE_NBD=y`
- `BR2_PACKAGE_NBD_CLIENT=y`

然后执行：

```bash
make -j$(nproc)
```

目标产物是 `rootfs.cpio`，后续会被嵌入 Linux Image。

### 6.3 构建 AArch64 Linux 内核

```bash
cd linux-6.19.9
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
make menuconfig
```

至少确认下列选项：

- `CONFIG_BLK_DEV_NBD=y`
- `CONFIG_TUN=y`
- `CONFIG_INITRAMFS_SOURCE=<你的 rootfs.cpio 路径>`

然后执行：

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- -j$(nproc) Image
```

### 6.4 构建 PRTOS Hypervisor

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor
cp prtos_config.aarch64 prtos_config
make defconfig
make
```

### 6.5 构建 AArch64 设备虚拟化示例

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor/user/bail/examples/virtio_linux_demo_2p_aarch64
make
```

成功后，关键产物包括：

- `resident_sw`
- `container.bin`
- `virtio_backend`
- `virtio_frontend`
- `prtos_manager`
- `rootfs_overlay.cpio`
- `guest_rootfs_overlay.cpio`

### 6.6 构建定制 U-Boot

如果直接运行 `make run.aarch64`，Makefile 会自动尝试从 `/home/chenweis/prtos-project/u-boot` 构建 U-Boot。

等价的手工过程如下：

```bash
cd /home/chenweis/prtos-project/u-boot
make qemu_arm64_defconfig
scripts/config --set-val CONFIG_SYS_BOOTM_LEN 0x10000000
scripts/config --set-str CONFIG_PREBOOT 'bootm 0x40200000 - ${fdtcontroladdr}'
make -j$(nproc) CROSS_COMPILE=aarch64-linux-gnu-
```

构建出的 `u-boot.bin` 会被示例目录下的 `u-boot/` 使用。

### 6.7 启动示例

推荐直接执行：

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor/user/bail/examples/virtio_linux_demo_2p_aarch64
make run.aarch64
```

该命令会自动完成：

1. 清理旧产物。
2. 重建 `resident_sw`。
3. 重建或复用定制 U-Boot。
4. 生成 `resident_sw_image`。
5. 用 `qemu-system-aarch64` 启动。

实际启动命令等价于：

```bash
qemu-system-aarch64 \
    -machine virt,gic_version=3 \
    -machine virtualization=true \
    -cpu cortex-a72 \
    -machine type=virt \
    -m 4096 \
    -smp 4 \
    -bios ./u-boot/u-boot.bin \
    -device loader,file=./resident_sw_image,addr=0x40200000,force-raw=on \
    -nographic -no-reboot
```

### 6.8 启动后应该观察什么

推荐按以下顺序观察启动日志。

#### 6.8.1 先看 U-Boot 是否接管启动

如果 U-Boot 配置正确，应该能看到它自动执行 `bootm`，然后跳转进入 PRTOS 镜像。

#### 6.8.2 再看 System 分区是否起来

System 分区是当前 AArch64 场景里最稳定的观察窗口。正常情况下应看到：

- Buildroot/Linux 启动日志
- 登录提示 `buildroot login:`
- `S99virtio_backend` 自动启动
- `virtio_backend` 打印共享内存映射和初始化信息

#### 6.8.3 再看前后端是否已经自动启动

建议重点观察这些关键日志语义：

- `PRTOS Virtio Backend Daemon`
- `All 5 Virtio devices initialized`
- `Waiting for Guest Partition to connect`
- `NetX frontend connected`
- `Blk frontend connected`
- `Console frontend connected`

即使 AArch64 当前主要依赖轮询，只要前后端都正确运行，上述连接日志仍然应该是最直接的健康信号。

### 6.9 推荐的验证方式

#### 6.9.1 最稳妥的回归验证

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor
bash scripts/run_test.sh --arch aarch64 check-virtio_linux_demo_2p_aarch64
```

当前这条自动化测试主要验证“系统是否能完整启动到登录提示”。对持续集成来说，这是最稳定的一条回归路径。

#### 6.9.2 想验证完整设备面时的建议做法

如果你想进一步验证 net/blk/console 三类设备，而不是只看启动成功，当前建议采用下面任一方法：

1. 在 Guest init 脚本中让 `virtio_frontend --all` 启动后自动执行 `/opt/virtio_test.sh`。
2. 给 Guest 临时补一条可用 UART 控制台，便于登录后手工执行 `virtio_test.sh`。
3. 增加一个更明确的 Guest 自检日志，把 `/dev/vda`、`/dev/hvc0`、`tap0/1/2` 的结果直接打到共享控制台或采样通道。

原因很简单：当前 AArch64 版本的“设备协议能力”是完整的，但“Guest 交互入口”还没有像 amd64 那样现成好用。

## 7. 给使用者的结论

可以把当前 AArch64 方案概括成一句话：

**PRTOS 已经把 amd64 上的共享内存 virtio 设备虚拟化模型移植到了 ARMv8/AArch64，并形成了可构建、可启动、可自动化回归的双 Linux 分区示例；当前最主要的工程现实是用户态 HVC 不可用，所以设备通知路径实际上依赖轮询，而不是完整的用户态 IPVI 门铃闭环。**

从使用角度看，当前你应当这样理解它：

- 如果你的目标是验证“PRTOS 在 ARMv8 上是否已经具备双分区 Linux + 共享内存 virtio 基础框架”，答案是肯定的。
- 如果你的目标是获得“像 amd64 一样现成可交互的完整 Guest 演示体验”，当前版本还需要补强 Guest 可观测性和自检链路。

这也是当前 AArch64 设备虚拟化方案最准确、最务实的结论。