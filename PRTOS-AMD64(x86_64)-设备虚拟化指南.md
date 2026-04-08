# PRTOS AMD64(x86_64) 设备虚拟化指南

## 1. 文档目的

本文档目标是说明四件事：

1. `virtio_linux_demo_2p_amd64` 这个示例能演示哪些设备虚拟化功能。
2. 这些功能在 PRTOS amd64 平台上的实现机制是什么。
3. 当前 AMD64(x86_64)平台设备虚拟化方案的工程约束和适用边界是什么。
4. 用户应如何构建、启动、观察和验证该示例。

本文不是简单翻译 README，而是把“功能说明”“实现原理”“补丁意义”“用户操作步骤”统一成一份中文技术说明。

## 2. I/O Virtualization demo based on Virtual I/O Device (VIRTIO)`

`virtio_linux_demo_2p_amd64` 不是只增加了一个示例目录，而是把 amd64 平台的 virtio 设备虚拟化方案正式补成了一套完整能力。

### 2.1 `virtio_linux_demo_2p_amd64` 体现出的直接结论

#### 2.1.1 这是一套正式接入仓库的 amd64 设备虚拟化方案

`virtio_linux_demo_2p_amd64` 涉及到：

- 顶层 `README.md`、`README_zh.md`
- `scripts/run_test.sh`
- `user/bail/examples/virtio_linux_demo_2p_amd64/` 全套示例文件
- `core/include/amd64/vmx.h`、`core/kernel/amd64/vmx.c` 等 VMX 相关代码
- `user/tools/prtoscparser/*` 等配置解析代码

这说明该方案不是零散实验，而是已经纳入：

- 架构层能力
- 配置解析链路
- 示例构建链路
- 自动化测试链路

#### 2.1.2 PRTOS 的 amd64 方案采用的是“硬件虚拟化 + 共享内存 virtio 协议”

`virtio_linux_demo_2p_amd64` 实现可以归纳出两个核心点：

1. 分区本身运行在 VMX 硬件虚拟化环境里。
2. 设备虚拟化本身不是把标准 `virtio-mmio` 直接丢给 Guest，而是用共享内存协议配合前后端用户态服务实现。

因此，这个示例真正证明的不是“Guest 能否直接驱动真实 virtio 控制器”，而是：

- PRTOS 可以让 System 分区统一拥有硬件资源。
- Guest 分区可以通过共享内存获得等价的块、网卡、控制台设备能力。

#### 2.1.3 amd64 平台是当前三种架构里能力最完整的一条路径

对比后续新增的 aarch64、riscv64 版本，amd64 版本具备两个明显优势：

- 用户态可以直接使用 `vmcall` 发起 hypercall。
- Guest 具备更成熟的双控制台交互方式，验证链路更完整。

这意味着，如果用户想先理解 PRTOS 的设备虚拟化方案，amd64 版本是最适合作为基准样例的。

## 3. `virtio_linux_demo_2p_amd64` 能演示的设备虚拟化功能

### 3.1 总体演示目标

`virtio_linux_demo_2p_amd64` 示例演示的是一种典型的分层设备虚拟化模型：

1. Host Linux + QEMU 提供虚拟化实验环境。
2. PRTOS 在其上作为 Type-1 Hypervisor 运行。
3. `System Partition` 拥有硬件资源或宿主侧设备访问能力。
4. `Guest Partition` 不直接拥有真实设备，而是消费 `System Partition` 暴露出来的虚拟设备服务。

这里的关键点在于：

- 真实硬件或 QEMU 暴露的 PCI/串口/中断/I/O 端口主要归 `System Partition` 管控。
- `Guest Partition` 看到的是标准 Linux 可使用的设备对象，例如 `/dev/vda`、`/dev/hvc0`、`tap0`。
- 双方之间的数据交换主要通过共享内存完成，事件通知通过 IPVI 和轮询共同配合。

### 3.2 演示的三类核心虚拟设备

#### 3.2.1 Virtio-Console

该示例演示了虚拟控制台设备。

- Guest 侧对外暴露为 `/dev/hvc0`。
- Guest 前端把写入 `/dev/hvc0` 的字符复制到共享内存中的控制台环形缓冲区。
- System 后端从共享内存读取字符，再输出到 System 分区的 UART 控制台。

它证明了三件事：

- Guest 不必拥有真实 UART，也能获得可用的字符设备。
- 分区间控制台流量可以走共享内存而不是传统串口直通。
- 控制台设备语义可以在用户态前后端之间被完整桥接。

典型验证方式：

- 在 Guest 执行 `echo "Hello PRTOS" > /dev/hvc0`。
- 到 System 控制台确认字符串已经输出。

#### 3.2.2 Virtio-Net × 3

该示例同时演示了 3 个独立虚拟网卡实例：

- `Net0`：bridge 风格
- `Net1`：NAT/loopback 风格
- `Net2`：p2p 风格

Guest 看到的是标准 Linux 网络接口 `tap0`、`tap1`、`tap2`。实际的数据路径是：

1. Guest 把网络包写入共享内存环形槽位。
2. System 后端从共享内存取包。
3. System 后端把包送到自己一侧对应的 TAP 后端或网络路径。
4. 反向收包时，再通过共享内存把数据送回 Guest。

它演示的重点包括：

- 单个 Guest 可以同时使用多个独立虚拟网卡。
- 每个网卡实例可以有不同的网络后端语义。
- 数据面不依赖 Guest 直接操作某个物理网卡寄存器，而是依赖共享内存包环。

典型验证方式：

- 在 Guest ping `10.0.x.1`。
- 在 System ping `10.0.x.2`。
- 检查 `tap0/tap1/tap2` 是否被自动拉起并配置了对应地址。

#### 3.2.3 Virtio-Blk

该示例演示了虚拟块设备。

- Guest 最终使用的是 `/dev/vda`。
- 实际底层由 `virtio_frontend` 把共享内存块请求桥接到 `/dev/nbd0`。
- 为了兼容常见块设备命名，Guest 侧会创建 `/dev/vda -> /dev/nbd0` 的符号链接。
- System 后端可以使用文件后端 `disk.img`，也可以退化成内存盘。

它说明：

- Guest 在没有真实块控制器直通的情况下，也能获得一个可格式化、可挂载、可读写的块设备。
- 块设备不是简单字节流，而是带有请求类型、扇区号、长度、状态码的结构化协议。
- 该协议已覆盖读、写、刷新、查询设备标识等操作语义。

典型验证方式：

- 在 Guest 对 `/dev/vda` 建立 ext2 文件系统。
- 挂载设备。
- 写入测试文件并回读校验。

### 3.3 除设备本身外，示例还演示了哪些协作能力

#### 3.3.1 双 SMP Linux 分区并行运行

该示例不是单分区、单核演示，而是：

- System 分区运行完整 Linux。
- Guest 分区运行完整 Linux。
- 两个分区都拥有 2 个 vCPU。
- 4 个 pCPU 采用固定绑定调度。

这说明 virtio 方案是在真实多核分区环境里设计和验证的，而不是单线程概念模型。

#### 3.3.2 按设备切分共享内存区域

共享内存不是一个大而杂的总区，而是拆成了 5 个独立区域：

- `Virtio_Net0`
- `Virtio_Net1`
- `Virtio_Net2`
- `Virtio_Blk`
- `Virtio_Con`

这种拆分方式的意义是：

- 调试边界清晰。
- 各设备实例状态互不干扰。
- 后续扩展新设备时更容易维护。

#### 3.3.3 数据面与通知面分离

该示例把两类职责分开：

- 数据面通过共享内存实现。
- 通知面通过 IPVI 和轮询实现。

这种设计是当前 PRTOS 设备虚拟化方案的核心工程抽象。

## 4. 为什么 amd64 Guest 没有直接使用标准 `virtio-mmio`

这也是理解当前技术方案最关键的一点。

README 已明确指出，Guest 没有直接采用内核里的标准 `virtio-mmio` 驱动，主要有两个原因：

1. Linux 的 `virtio-mmio` 启动参数解析对 `irq=0` 不友好。
2. PRTOS 当前的 VMX 运行路径不会把 IPVI 门铃直接注入成 Guest 可直接消费的标准外部中断。

因此，当前 amd64 平台采取的是：

- 保留 virtio 设备语义。
- 不强依赖内核原生 `virtio-mmio` 前端。
- 改由用户态 `virtio_frontend` 把共享内存协议转换成 Linux 标准设备对象。

这条路线的优势是：

- 避开 Guest 内核侧中断接线限制。
- 更容易在现有 PRTOS VMX 条件下落地。
- 可以统一块、控制台、网络三类设备的前端实现方式。

## 5. amd64 平台设备虚拟化的当前技术方案

结合 `virtio_linux_demo_2p_amd64` 的 Makefile、XML 配置和源码实现，可以把当前方案概括为下面几层。

### 5.1 计算虚拟化层：VMX 硬件辅助虚拟化

amd64 版本运行在 Intel VT-x / VMX 硬件辅助虚拟化环境里：

- Host 使用 `qemu-system-x86_64` + KVM。
- PRTOS 作为 L1 Hypervisor 运行。
- 两个 Linux 分区作为 VMX 硬件虚拟化分区运行。

这意味着该示例的前提不是纯软件仿真，而是：

- 宿主需要具备 VT-x 能力。
- 用户需要能访问 `/dev/kvm`。

### 5.2 内存布局层：所有关键地址都压在前 1GB

amd64 版本有一个非常重要的地址约束：

- PRTOS 当前使用单个 PDPT 项做 EPT identity-map。
- 因此分区和共享内存地址都必须位于前 1GB 范围内。

当前关键地址布局如下：

| 区域 | 地址 | 大小 | 说明 |
|---|---|---:|---|
| PRTOS Hypervisor | `0x01000000` | 12MB | Hypervisor 自身 |
| System Partition | `0x06000000` | 128MB | System 分区内存 |
| Guest Partition | `0x0E000000` | 128MB | Guest 分区内存 |
| Virtio_Net0 | `0x16000000` | 1MB | 网卡 0 共享区 |
| Virtio_Net1 | `0x16100000` | 1MB | 网卡 1 共享区 |
| Virtio_Net2 | `0x16200000` | 1MB | 网卡 2 共享区 |
| Virtio_Blk | `0x16300000` | 2MB | 块设备共享区 |
| Virtio_Con | `0x16500000` | 256KB | 控制台共享区 |

共享内存区域不会出现在 e820 内存表中，而是通过 `/dev/mem` 由用户态前后端自行映射。这是为了避免 Linux 内核把这些区域当作普通 RAM 管理，从而引入稀疏内存或页管理上的冲突。

### 5.3 设备宿主层：System 分区统一持有硬件资源

`config/resident_sw.xml` 明确体现了当前资源分配模型：

- `System Partition` 是 system 分区。
- 它持有绝大多数实际 IRQ。
- 它持有关键 I/O 端口范围。
- QEMU 暴露出来的 PCI 设备优先由 System 分区探测和使用。

也就是说，当前方案遵循的是“System 分区统一持有硬件，Guest 只消费服务”的模型。

对用户而言，这意味着：

- Guest 的虚拟块/网卡/控制台能力，不是通过直接 PCI 直通获得。
- 它们是通过 System 分区上的后端服务间接得到的。

### 5.4 前后端服务层：用户态 `virtio_backend` + `virtio_frontend`

#### 5.4.1 System 侧后端

System 分区内的 `S99virtio_backend` 会自动：

- 创建 `/dev/net/tun`
- 启动 `prtos_manager`
- 启动 `virtio_backend`
- 配置 `tap0/tap1/tap2` 地址

`virtio_backend` 启动后会：

- 通过 `/dev/mem` 映射 5 个共享内存区域
- 初始化 3 个 net、1 个 blk、1 个 console 设备
- 进入 1ms 轮询循环处理请求

#### 5.4.2 Guest 侧前端

Guest 分区内的 `S99virtio_guest` 会自动：

- 把 `ttyS1` 切换到轮询模式
- 启动 `getty`，使 COM2 可以通过 telnet 登录
- 启动 `virtio_frontend --all`
- 建立 `/dev/vda -> /dev/nbd0`
- 配置 `tap0/tap1/tap2` 地址

`virtio_frontend` 的职责是：

- 通过 `/dev/mem` 访问共享内存
- 建立块设备桥接到 `/dev/nbd0`
- 建立控制台桥接到 `/dev/hvc0`
- 建立网络桥接到 TAP 设备

因此，Guest 最终看到的是标准 Linux 设备语义，而不是 PRTOS 私有抽象。

### 5.5 通知面：amd64 支持真正的用户态 `vmcall` + IPVI

amd64 版本与 aarch64 版本最大的差异在这里。

`lib_prtos_manager/include/prtos_hv.h` 已明确写明：

- `vmcall` 会无条件触发 VM exit。
- 即便在 ring 3 用户态也可以从 VMX non-root 进入 hypervisor。

这意味着 amd64 版本的用户态 hypercall 不是桩实现，而是真正可工作的实现。

当前通知链路是：

1. Guest 前端更新共享内存请求队列和 `doorbell_count`。
2. System 后端轮询发现变化并处理请求。
3. 如果处理了请求且 hypercall 可用，System 后端调用 `prtos_hv_raise_partition_ipvi()`，向 Guest 发送完成门铃。

此外，`Virtio_Con` 末尾 4KB 还被保留为 hypercall mailbox，用于 buffer-based hypercall 场景。这说明 amd64 版本不仅具备共享内存数据面，还具备真正可工作的用户态 hypercall 通道。

### 5.6 QEMU 设备层：PCI 设备使用 legacy INTx 模式

amd64 版本的完整演示模式里，会给 System 分区增加：

- `virtio-net-pci` × 3
- `virtio-blk-pci` × 1

但这些设备不是以现代 virtio/MSI-X 模式使用，而是显式指定：

- `disable-modern=on`
- `vectors=0`

这等价于：

- 强制使用 legacy INTx。
- 禁用 MSI/MSI-X。

这样做的原因很直接：

- 当前 PRTOS 不支持把 MSI-X 中断可靠路由到 L2 分区。
- 因此示例必须回退到更可控的传统中断模式。

这也是当前 amd64 技术方案必须明确告诉用户的工程限制。

### 5.7 控制台层：amd64 版本具备最完整的交互路径

amd64 版本提供了三条交互通道：

- System：COM1 -> 当前终端
- Guest：VGA -> VNC `:5901`
- Guest：COM2 -> telnet `:4321`

其中 Guest 的 COM2 并不依赖完整的中断注入，而是通过 `set_serial_poll` 把 8250 驱动切到 `irq=0` 的轮询模式。这样一来，即使 PRTOS 不把 IRQ3 正常路由给 Guest，用户仍可通过 telnet 登录 Guest。

这正是为什么 amd64 版本是当前最适合做人工验证的架构版本。

## 6. 当前 amd64 方案的适用边界与限制

### 6.1 它展示的是“virtio 语义虚拟化”，不是 Guest 直接驱动真实设备

该方案虽然使用了 virtio 的块、网卡、控制台语义，但 Guest 最终拿到的是用户态前端桥接后的标准设备对象，而不是标准内核 `virtio-mmio` 直连硬件控制器。

因此，它更准确的描述应当是：

- `virtio-over-shared-memory`
- 或“共享内存上的 virtio 设备语义桥接”

### 6.2 它依赖 KVM / VT-x

没有 KVM，amd64 版本就无法进入当前设计的 VMX 运行路径。`scripts/run_test.sh` 也明确把 `/dev/kvm` 可访问性作为运行前提之一。

### 6.3 它当前不适合用现代 virtio PCI 中断模型来理解

由于示例显式禁用了 modern virtio 和 MSI-X，用户不应把该 demo 理解为“PRTOS 已经完整支持现代 virtio PCI 中断栈”。当前更准确的说法是：

- 设备语义层已经建立。
- 通知与中断模型仍偏向当前 PRTOS 可稳定支撑的 legacy 路径。

### 6.4 自动化测试主要验证启动可达，不等于完整设备面回归

`scripts/run_test.sh --arch amd64 check-virtio_linux_demo_2p_amd64` 当前主要验证系统是否能成功启动到登录提示。它并不会自动替代人工执行 `/opt/virtio_test.sh` 对 net/blk/console 三类设备做完整功能检查。

因此文档里需要明确区分：

- 回归构建/启动验证
- 设备功能验证

## 7. amd64 用户操作指南

### 7.1 环境准备

宿主机建议具备以下条件：

- `qemu-system-x86_64`
- KVM 可用，且当前用户能访问 `/dev/kvm`
- `gcc`、`ld`、`make`
- `qemu-img`
- `cpio`
- 一套可用的 Buildroot 根文件系统构建环境
- 一套可用的 Linux 内核源码树

此外，还应确认：

- 仓库根目录下存在 `prtos_config.amd64`
- 示例依赖的 Linux 工作区路径有效：`../native_linux_run_on_qemu_amd64_virt`

### 7.2 构建 Buildroot 根文件系统

```bash
cd buildroot
make qemu_x86_64_defconfig
make menuconfig
```

建议至少开启以下配置：

- `BR2_TARGET_GENERIC_ROOT_PASSWD=1234`
- `BR2_TARGET_ROOTFS_CPIO=y`
- `BR2_PACKAGE_NBD=y`
- `BR2_PACKAGE_NBD_CLIENT=y`
- `BR2_PACKAGE_HTOP=y`
- `BR2_PACKAGE_NCURSES=y`

然后执行：

```bash
make -j$(nproc)
```

构建成功后应得到可嵌入内核的 `rootfs.cpio`。

### 7.3 构建 Linux 内核

```bash
cd linux-6.19.9
make x86_64_defconfig
make menuconfig
```

建议至少确认：

- `CONFIG_BLK_DEV_NBD=y`
- `CONFIG_TUN=y`
- `CONFIG_INITRAMFS_SOURCE=<你的 rootfs.cpio 路径>`

然后执行：

```bash
make -j$(nproc) bzImage
```

最终应得到 `arch/x86/boot/bzImage`，并放在示例 Makefile 所期望的位置。

### 7.4 构建 PRTOS Hypervisor

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor
cp prtos_config.amd64 prtos_config
make defconfig
make
```

### 7.5 构建 amd64 设备虚拟化示例

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor/user/bail/examples/virtio_linux_demo_2p_amd64
make
```

关键构建产物包括：

- `resident_sw.iso`
- `virtio_backend`
- `virtio_frontend`
- `prtos_manager`
- `rootfs_overlay.cpio`
- `guest_rootfs_overlay.cpio`
- `disk.img`（在完整 demo 模式下创建）

### 7.6 启动方式选择

#### 7.6.1 基础模式

```bash
make run.amd64
```

该模式提供：

- System：当前终端
- Guest：VNC `localhost:5901`
- Guest：telnet `localhost:4321`

适合做一般交互验证。

#### 7.6.2 自动化测试模式

```bash
make run.amd64.nographic
```

或：

```bash
make run.amd64.kvm.nographic
```

该模式只暴露 System UART，主要给自动化测试脚本使用。

#### 7.6.3 完整演示模式

```bash
make run.amd64.demo
```

如果不希望依赖 root 配置 TAP，可使用：

```bash
make run.amd64.demo.nat
```

完整演示模式会额外给 QEMU 注入：

- 3 个 `virtio-net-pci`
- 1 个 `virtio-blk-pci`
- `disk.img`

用于展示 System 分区如何探测和消费这些设备，再把能力转发给 Guest。

### 7.7 启动后的推荐观察路径

#### 7.7.1 先看 System 分区是否启动正常

在当前终端应看到：

- Buildroot 启动日志
- `buildroot login:`
- `PRTOS Virtio Backend Daemon`
- `All 5 Virtio devices initialized`

#### 7.7.2 再看 Guest 控制台是否可用

可以用两种方式访问 Guest：

- VNC 访问 VGA 界面
- `telnet localhost 4321`

推荐优先用 telnet，因为它更适合执行命令行测试。

#### 7.7.3 再看前后端是否已经连通

建议重点观察 System 侧日志中是否出现：

- `Net0 frontend connected`
- `Net1 frontend connected`
- `Net2 frontend connected`
- `Blk frontend connected`
- `Console frontend connected`

这些日志意味着 Guest 前端已成功接入后端。

### 7.8 设备功能验证步骤

Guest 登录后，执行：

```bash
/opt/virtio_test.sh
```

该脚本会依次验证：

- 网络接口是否存在、是否能 ping 通 System
- 块设备是否可格式化、挂载、读写
- 控制台 `/dev/hvc0` 是否可把消息送到 System UART
- 共享内存魔数是否正确

如果验证通过，应看到：

- `Verification Passed`

### 7.9 推荐的回归测试方式

#### 7.9.1 启动回归

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor
bash scripts/run_test.sh --arch amd64 check-virtio_linux_demo_2p_amd64
```

这条测试主要验证系统能启动到登录提示，是最稳妥的 CI 回归路径。

#### 7.9.2 控制台回归

```bash
cd /home/chenweis/prtos-project/prtos-hypervisor/user/bail/examples/virtio_linux_demo_2p_amd64
python3 test_login.py
python3 test_com2.py
```

这两条测试分别覆盖：

- System 登录路径
- Guest COM2 / telnet 路径

#### 7.9.3 完整功能回归

当前仓库里最完整的“人工功能验证”路径仍然是：

1. 运行 `make run.amd64` 或 `make run.amd64.demo`
2. 登录 Guest
3. 手工执行 `/opt/virtio_test.sh`

也就是说，完整设备面验证目前依旧以人工确认或扩展脚本为主。

## 8. 给使用者的结论

可以把当前 amd64 平台的设备虚拟化方案概括成一句话：

**PRTOS 已经在 amd64 平台上实现了一套以 VMX 硬件虚拟化为底座、以共享内存为数据面、以用户态前后端桥接标准 Linux 设备语义、并辅以 `vmcall` + IPVI 完成通知的 virtio 设备虚拟化方案。**

如果把它放在当前仓库的多架构背景下理解，可以得出两个务实结论：

- 如果你想理解 PRTOS 设备虚拟化的完整工程形态，amd64 版本是当前最成熟、最完整、最适合交互验证的一版。
- 如果你想评估 PRTOS 对现代 virtio PCI 中断栈的支持程度，则不能直接把这个示例等同于完整 modern virtio 支持，因为当前演示仍依赖 legacy INTx 和用户态桥接路径。

这就是当前 `virtio_linux_demo_2p_amd64` 所代表的真实技术状态。