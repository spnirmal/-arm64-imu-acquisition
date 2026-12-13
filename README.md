# ARM64 Linux IMU Acquisition Architecture Benchmark (`spidev` vs. Linux IIO vs. Zero-Copy `mmap`)

This is an embedded Linux BSP and kernel engineering study comparing three sensor-acquisition architectures on **ARM64 (Raspberry Pi 4B / BCM2711)** at a **1000 Hz** sample rate ($T_s = 1000\ \mu\text{s}$) and **4 MHz** SPI clock.

This project evaluates where userspace and standard kernel subsystem abstractions incur scheduling jitter, context-switch overhead, and memory copies—and implements a custom interrupt-driven, zero-copy `mmap()` ring-buffer driver using **ARMv8 `STLR`/`LDAR` memory barriers** and **64-byte L1 cache-line isolation** to eliminate `read()`/`ioctl()` data-copy syscalls and track overflows over a 62-slot ring buffer.

> **Full Benchmark Report:** Read the complete architectural analysis, 100,000-sample benchmark tables, and PulseView logic analyzer traces in **[docs/REPORT.md](docs/REPORT.md)** or download the self-contained PDF at **[docs/REPORT.pdf](docs/REPORT.pdf)**.

---

## 1. Architectural Comparison Overview

All three implementations target the exact same physical sensor (**InvenSense MPU-6500 / MPU-9250** over `SPI0` at **4 MHz** + hardware `DATA_READY` interrupt on **GPIO 17**) on a shared **Buildroot ARM64** baseline (`arch-a`, `arch-b`, and `arch-c` target builds):

| Architecture | Mechanism | Timestamp Source | Data-Path Copies / Frame | Key Tradeoff Evaluated |
| :--- | :--- | :--- | :--- | :--- |
| **Arch A: Userspace Baseline** | `/dev/spidev0.0` + `/dev/gpiochip0` (`libgpiod` v1 rising-edge events) | Kernel GPIO IRQ (`gpiod_line_event.ts`) | 3 (GPIO event + SPI `tx` `copy_from_user` / `rx` `copy_to_user`) | `poll` + `read` + `ioctl` syscall tax and CFS scheduler coupling under load |
| **Arch B: Mainline Linux IIO** | Upstream `inv-mpu6050-spi` + `iio_triggered_buffer` + `kfifo` (`/dev/iio:device0`) | IIO hard-IRQ pollfunc (`iio_get_time_ns`) | 2 (`SPI` $\rightarrow$ `kfifo` $\rightarrow$ `kfifo_to_user`) | Production kernel subsystem overhead and VFS `read()` copy latency |
| **Arch C: Custom Zero-Copy Driver** | Custom `imu_zerocopy.ko` + `devm_request_threaded_irq` + 4 KB `mmap()` SPSC ring | Hard-IRQ `ktime_get_ns()` | **0** (Direct physical page mapping; `poll()` wakeup only) | Zero data-copy syscalls, cache-line isolation, 62-slot overflow tracking (`dropped_frames`) |

---

## 2. Repository Layout

```text
arm64-driver-comparison/
├── Makefile                                    # Top-level Buildroot build targets (arch-a, arch-b, arch-c)
├── configurations/                             # Architecture-specific Buildroot defconfigs
│   ├── arch-a_defconfig
│   ├── arch-b_defconfig
│   └── arch-c_defconfig
├── buildroot-external/                         # BR2_EXTERNAL tree (DRIVERLAB)
│   ├── Config.in
│   ├── external.desc
│   ├── external.mk
│   ├── board/raspberrypi4-64/
│   │   └── config_4.txt                        # Arch A bootloader config
│   └── package/
│       ├── spi-userspace-acquisition/          # Arch A C++17 userspace package
│       ├── iio-userspace-acquisition/          # Arch B C++17 IIO consumer package
│       ├── imu-zerocopy/                       # Arch C out-of-tree kernel module package
│       └── zerocopy-userspace-acquisition/     # Arch C mmap consumer package
├── device-tree/                                # Per-architecture overlays, kernel fragments & boot configs
│   ├── arch-a/
│   ├── arch-b/
│   │   ├── config.txt
│   │   ├── linux-iio.fragment
│   │   ├── mpu9250-iio-overlay.dts             # Device Tree overlay for Arch B (Mainline IIO)
│   │   ├── mpu9250-iio.dtbo
│   │   └── post-image.sh
│   └── arch-c/
│       ├── config.txt
│       ├── linux-zerocopy.fragment
│       ├── mpu9250-zerocopy-overlay.dts        # Device Tree overlay for Arch C (Zero-Copy Driver)
│       ├── mpu9250-zerocopy.dtbo
│       └── post-image.sh
├── applications/
│   ├── spi-userspace-acquisition/              # Arch A source (spidev + libgpiod) & ARCHITECTURE.md
│   ├── iio-userspace-acquisition/              # Arch B benchmark reader (/dev/iio:device0)
│   └── zerocopy-userspace-acquisition/         # Arch C imu_zerocopy.c module + mmap LDAR/STLR reader
├── benchmarks/                                 # 100k-sample CSVs, PulseView captures & UART logs
│   ├── arch-a/                                 # no-stress/ & stress/ (CSV, PulseView, CS_stuck_low.png)
│   ├── arch-b/                                 # no-stress/ (3_spi_bursts.png) & stress/ (CSV, PulseView)
│   └── arch-c/                                 # no-stress/ (CSV, PulseView, uart_capture.log) & stress/
└── docs/
    ├── REPORT.md                               # Full architectural analysis, benchmarks & PulseView traces
    ├── REPORT.pdf                              # Self-contained PDF export of REPORT.md
    ├── assets/                                 # Copied PulseView logic analyzer captures for docs
    └── buildroot_baseline.md                   # Buildroot commit, version & baseline defconfig notes
```
