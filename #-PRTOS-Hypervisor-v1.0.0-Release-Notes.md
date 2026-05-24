# PRTOS Hypervisor v1.0.0 Release Notes

**Release Date**: 2026-05-24  

---

## Overview

PRTOS Hypervisor v1.0.0 is the first full-platform release delivering hardware-assisted virtualization across **five processor architectures**: x86 (i386), AArch64 (ARMv8), RISC-V 64, AMD64 (x86_64), and LoongArch64. This release provides a production-ready embedded Type-1 hypervisor with deterministic real-time scheduling, strict spatial and temporal isolation, and comprehensive VirtIO I/O virtualization support.

---

## Supported Platforms

| Platform | Virtualization Mode | Hardware Extensions | Guest OS Support |
|---|---|---|---|
| x86 (i386) | Para-virtualization | Shadow Page Tables | BAIL, FreeRTOS |
| AArch64 (ARMv8) | HW-Virt + Para-Virt | EL2/vGIC/Stage-2 | Linux 6.19, FreeRTOS, BAIL |
| AMD64 (x86_64) | HW-Virt + Para-Virt | Intel VT-x/VMX/EPT | Linux 6.19, FreeRTOS, BAIL |
| RISC-V 64 (RV64) | HW-Virt + Para-Virt | H-extension/SBI HSM | Linux 6.19, FreeRTOS, BAIL |
| LoongArch64 | HW-Virt + Para-Virt | LVZ (GCFG/GTLBC/GID) | Linux 6.19, FreeRTOS, BAIL |

---

## What's New

### Multi-Architecture Hardware Virtualization

- **AArch64**: ARM VHE (Virtualization Host Extensions) at EL2, vGIC v3 interrupt virtualization, Stage-2 page table (VTTBR_EL2) for memory isolation
- **AMD64**: Intel VT-x/VMX with EPT (Extended Page Tables), direct APIC virtualization for interrupt delivery
- **RISC-V 64**: H-extension with `hgatp` G-stage address translation (Sv39x4), SBI HSM for SMP hart management
- **LoongArch64**: LVZ (Loongson Virtualization) with GCFG-controlled CSR/TLB/timer trapping, GID-based TLB isolation, GSPR exception-driven VM exit handling

### Linux 6.19 SMP Guest Support (4 Platforms)

All four 64-bit platforms boot unmodified Linux 6.19.9 SMP kernels with 4 vCPUs:
- Login via serial console (`root`/`1234`)
- Full SMP scheduling with all vCPUs visible in `/proc/cpuinfo`
- Embedded Buildroot initramfs rootfs with BusyBox userspace

### Mixed-OS Demos (4 Platforms)

Linux (3 vCPUs, hardware-virtualization) + FreeRTOS (1 vCPU, para-virtualization) running simultaneously with shared-memory inter-partition communication:
- `mix_os_demo_aarch64`
- `mix_os_demo_riscv64`
- `mix_os_demo_amd64`
- `mix_os_demo_loongarch64`

### VirtIO I/O Virtualization (4 Platforms)

Dual-partition Linux demos with VirtIO-based inter-partition networking over shared memory:
- `virtio_linux_demo_2p_aarch64`
- `virtio_linux_demo_2p_riscv64`
- `virtio_linux_demo_2p_amd64`
- `virtio_linux_demo_2p_loongarch64`

### Automated Test Framework

Unified test script (`scripts/run_test.sh`) supporting all 5 architectures with:
- 37 example test cases
- Automated QEMU-based boot verification
- Deterministic pass/fail reporting

---

## Test Results

### x86 (i386)
```
Total: 27  Pass: 11  Fail: 0  Skip: 16
```

### AArch64
```
Total: 27  Pass: 17  Fail: 0  Skip: 10
```

### RISC-V 64
```
Total: 27  Pass: 16  Fail: 0  Skip: 11
```

### AMD64 (x86_64)
```
Total: 27  Pass: 16  Fail: 0  Skip: 11
```

### LoongArch64
```
Total: 32  Pass: 16  Fail: 0  Skip: 16
```

All platform-specific tests pass. SKIP results indicate tests belonging to other architectures.

---

## Platform-Specific Details

### x86 (i386)

- **Virtualization**: Para-virtualization with shadow page tables
- **Scheduling**: Cyclic scheduling with configurable time slots
- **Examples**: 11 passing tests (examples 001-009, helloworld, helloworld_smp)
- **Boot**: ISO image via QEMU `-cdrom` option

### AArch64 (ARMv8)

- **Virtualization**: ARM VHE at EL2 with Stage-2 translation
- **Interrupt Controller**: vGIC v3 with LPI/SGI support
- **Boot**: U-Boot (`u-boot.bin`) + `mkimage` uImage format
- **SMP**: 4 vCPUs via PSCI power management
- **QEMU**: `-machine virt,gic_version=3 -machine virtualization=true -cpu cortex-a72`

### RISC-V 64

- **Virtualization**: H-extension with G-stage translation (Sv39x4)
- **SMP**: SBI HSM (Hart State Management) for multi-hart boot
- **Boot**: OpenSBI firmware (`-bios default`) + flat binary kernel
- **QEMU**: `-machine virt -cpu rv64 -smp 4 -m 1G`

### AMD64 (x86_64)

- **Virtualization**: Intel VT-x/VMX with EPT
- **Memory**: Identity-maps first 1GB; all partition addresses below 0x40000000
- **Boot**: ISO image via QEMU `-cdrom` option
- **KVM Support**: Optional `-enable-kvm` for native hardware acceleration
- **QEMU**: `-machine virt -smp 4 -m 1024`

### LoongArch64

- **Virtualization**: LVZ hardware-assisted virtualization (GCFG, GTLBC, GID)
- **Timer**: Host timer polling at TB boundaries for single-threaded TCG; periodic timer re-arm via `csrwr TCFG`
- **SMP**: Cross-CPU timer wake for multi-CPU partition scheduling
- **Boot**: RSW (Resident Software) stub, no U-Boot needed
- **QEMU**: `-accel tcg,thread=single -nodefaults -nic none -machine virt -cpu max -smp 4 -m 2G`
- **Linux Guest**: 4 vCPUs, Buildroot rootfs with `rng-seed` in DTB for fast CRNG initialization

---

## Build Instructions

### Quick Start (All Platforms)

```bash
git clone https://github.com/prtos-project/prtos-hypervisor.git
cd prtos-hypervisor

# Select platform: x86, aarch64, riscv64, amd64, or loongarch64
cp prtos_config.<platform> prtos_config
make defconfig
make

# Run tests
bash scripts/run_test.sh --arch <platform> check-all
```

### LoongArch64 Specific Requirements

- **Cross-compiler**: `loongarch64-linux-gnu-gcc` (GCC 14.x recommended)
- **QEMU**: Custom build with LVZ TCG support (see `loongarch64_getting_started.md`)
- **Linux Guest**: Pre-built vmlinux with embedded Buildroot initramfs
- **Build Script**: `buildroot_linux_configure_build.sh` automates Buildroot + Linux kernel build

---

## Known Limitations

1. **LoongArch64 TCG Performance**: Guest Linux boot takes ~5 minutes under TCG emulation (vs ~30s on other platforms with native QEMU support). This is inherent to software-emulated LVZ in single-threaded TCG mode.
2. **LoongArch64 QEMU**: Requires a custom QEMU build with LVZ TCG patches (not upstream QEMU).
3. **x86 (i386)**: Only para-virtualization is supported (no hardware-assisted VT-x on 32-bit).

---

## Documentation

| Document | Description |
|---|---|
| `README.md` | Project overview and quick start for all platforms |
| `doc/design/prtos_tech_report.md` | Technical architecture report |
| `doc/getting_started/<arch>_getting_started.md` | Platform-specific getting started guides |
| `doc/getting_started/<arch>_api_reference.md` | Platform-specific API references |
| `AGENTS.md` | AI agent guidance for automated development |

---

## Contributors

PRTOS Hypervisor is developed by the PRTOS community. See [Contribution Guide](doc/contribution_guide/contribution_guide.md) for how to participate.

---

## License

GPL v2. See `COPYING` for details.