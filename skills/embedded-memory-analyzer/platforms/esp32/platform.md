# ESP32 Platform Definition

## Platform Identity

| 属性 | 值 |
|------|-----|
| 平台名 | ESP32 |
| 厂商 | Espressif |
| 架构 | XTensa LX6/LX7 (ESP32/S2/S3), RISC-V (ESP32-C3/C6/H2/P4) |
| RTOS | FreeRTOS (ESP-IDF 内置) |
| 构建系统 | CMake + Kconfig (ESP-IDF) |
| 工具链前缀 (XTensa) | `xtensa-esp32-elf-` / `xtensa-esp32s2-elf-` / `xtensa-esp32s3-elf-` |
| 工具链前缀 (RISC-V) | `riscv32-esp-elf-` |

## Sub-family Detection

从 `sdkconfig` 的 `CONFIG_IDF_TARGET` 值确定子芯片：

| CONFIG_IDF_TARGET | 架构 | 工具链前缀 | 双核 |
|-------------------|------|-----------|------|
| esp32 | XTensa LX6 | xtensa-esp32-elf- | 是 |
| esp32s2 | XTensa LX7 | xtensa-esp32s2-elf- | 否 |
| esp32s3 | XTensa LX7 | xtensa-esp32s3-elf- | 是 |
| esp32c3 | RISC-V | riscv32-esp-elf- | 否 |
| esp32c6 | RISC-V | riscv32-esp-elf- | 否 |
| esp32h2 | RISC-V | riscv32-esp-elf- | 否 |
| esp32p4 | RISC-V | riscv32-esp-elf- | 否 |

## Memory Regions (per sub-family)

### ESP32
| 区域 | 起始地址 | 典型大小 | 总线 | 用途 |
|------|---------|---------|------|------|
| IRAM | 0x40070000 | ~192KB | 指令总线 | 关键代码、ISR、向量表 |
| DRAM | 0x3FFB0000 | ~328KB | 数据总线 | .data, .bss, 堆栈 |
| Flash 缓存 (I-side) | 0x40000000 | 4MB | 指令总线 | .text (通过 cache) |
| Flash 缓存 (D-side) | 0x3F400000 | 4MB | 数据总线 | .rodata (通过 cache) |
| RTC FAST | 0x400C0000 | 8KB | 指令总线 | 深度睡眠唤醒代码 |
| RTC SLOW | 0x50000000 | 8KB | 数据总线 | 深度睡眠保留数据 |
| PSRAM | 0x3F800000 | 可选(2-8MB) | 数据总线 | 堆、大缓冲区 |

### ESP32-S2
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40020000 | ~192KB |
| DRAM | 0x3FFB0000 | ~248KB |
| RTC FAST | 0x400C0000 | 8KB |
| RTC SLOW | 0x50000000 | 8KB |

### ESP32-S3
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40370000 | ~512KB |
| DRAM | 0x3FC80000 | ~512KB |
| RTC FAST | 0x400C0000 | 8KB |
| RTC SLOW | 0x50000000 | 8KB |
| PSRAM | 0x3C000000 | 可选(2-8MB) |
| PSRAM(数据) | 0x3F800000 | 可选 |

### ESP32-C3
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40380000 | ~192KB |
| DRAM | 0x3FC80000 | ~400KB |
| RTC SLOW | 0x50000000 | 8KB |

### ESP32-C6
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40380000 | ~192KB |
| DRAM | 0x3FC80000 | ~512KB |
| RTC SLOW | 0x50000000 | 8KB |
| LP RAM | 0x50008000 | 16KB |

## Section → Memory Mapping

| 链接段 | 目标内存 | 放入方式 |
|--------|---------|---------|
| .text | Flash (通过指令 cache) | 默认 |
| .iram0.text / .iram0.vectors | IRAM | IRAM_ATTR |
| .rodata | Flash (通过数据 cache) | const |
| .data | DRAM | 初始化全局变量 |
| .bss | DRAM | 未初始化全局变量 |
| .noinit | DRAM | `__attribute__((noinit))` |
| .dram0.text | DRAM | DRAM_ATTR |
| .rtc.text | RTC FAST | RTC_IRAM_ATTR |
| .rtc.data / .rtc.bss | RTC SLOW | RTC_DATA_ATTR / RTC_NOINIT_ATTR |
| .ext_ram.bss / .ext_ram.data | PSRAM | EXT_RAM_ATTR |
| .lp.* | LP RAM (C6/H2/P4) | LP_RAM_ATTR |

## Platform-Specific Attribute Macros

| 宏 | 对应段 | 用途 |
|----|-------|------|
| IRAM_ATTR | .iram0.text | ISR / Flash cache 禁用期间的函数 |
| DRAM_ATTR | .dram0.text | Flash cache 禁用期间执行的函数 |
| RTC_DATA_ATTR | .rtc.data | 深度睡眠保留变量 |
| RTC_NOINIT_ATTR | .rtc_noinit | 深度睡眠保留 + 热启动不清零 |
| RTC_IRAM_ATTR | .rtc.text | 深度睡眠唤醒代码 |
| EXT_RAM_ATTR | .ext_ram | PSRAM 中的变量 |
| SOC_EXTRAM_DATA_ATTR | .ext_ram.data | PSRAM 中已初始化数据 |

## Key Capacity Limits

- IRAM 可用: ~128KB (ESP32, 减去 ROM 和 cache 占用)
- DRAM 可用: ~328KB total (ESP32), heap 建议 70-80%
- RTC SLOW: 8KB — 极度稀缺
- RTC FAST: 8KB (仅 ESP32/S2/S3)
- Flash cache: 16KB/32KB instruction + 8KB data (ESP32)
- PSRAM DMA 限制: ESP32/S2 上 PSRAM 不可 DMA; ESP32-S3 支持

## Platform Capabilities

| 能力 | 支持 | 对应阶段 |
|------|------|---------|
| 双核 SMP | ESP32/S3 | Phase 9 §6 |
| RTC 深度睡眠 | 全系 | Phase 14 |
| PSRAM | ESP32/S3/S2 可选 | Phase 4 §2, Phase 15 |
| partitions.csv | 全系 | Phase 10 |
| Kconfig 特征映射 | 全系 | Phase 12 |
| 看门狗 (TWDT+IWDT) | 全系 | Phase 16 |
| Flash Cache | 全系 | Phase 17 |
| NVS 磨损 | 全系 | Phase 18 |
| C++ RTTI/异常 | 可选 | Phase 11 |
| LP RAM | C6/H2/P4 | Phase 14 |
