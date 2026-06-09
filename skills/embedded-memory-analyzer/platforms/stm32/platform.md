# STM32 Platform Definition

## Platform Identity

| 属性 | 值 |
|------|-----|
| 平台名 | STM32 |
| 厂商 | STMicroelectronics |
| 架构 | ARM Cortex-M0/M0+/M3/M4/M7/M33 |
| RTOS | FreeRTOS (CMSIS-RTOS v1/v2 封装), ThreadX (Azure RTOS), bare-metal |
| 构建系统 | STM32CubeIDE (.ioc + Makefile/CMake), Keil MDK (.uvprojx), IAR EWARM, PlatformIO, CMake |
| 工具链前缀 | `arm-none-eabi-` |

## Sub-family Detection

从源码、Makefile、或 .ioc 文件中检测具体型号：

| 系列 | 内核 | 特殊内存 | Flash (typical) | SRAM (typical) |
|------|------|---------|----------------|----------------|
| STM32F1xx | Cortex-M3 | 无 | 16KB-1MB | 4-96KB |
| STM32F4xx | Cortex-M4F | CCM 64KB | 256KB-2MB | 128-384KB |
| STM32F7xx | Cortex-M7F | ITCM 16KB, DTCM 64KB, L1 Cache | 512KB-2MB | 256-512KB |
| STM32H7xx | Cortex-M7+M4 | ITCM 64KB, DTCM 128KB, L1 Cache | 1-2MB | 512KB-1MB |
| STM32G0xx | Cortex-M0+ | 无 | 16-512KB | 8-144KB |
| STM32G4xx | Cortex-M4F | CCM 32KB | 128-512KB | 32-128KB |
| STM32L0xx | Cortex-M0+ | 备份域寄存器 | 16-192KB | 2-20KB |
| STM32L4xx | Cortex-M4F | 备份域 SRAM (4KB) | 256KB-1MB | 64-320KB |
| STM32L5xx | Cortex-M33 | 备份域 SRAM, TrustZone | 256-512KB | 256KB |
| STM32WBxx | Cortex-M4+M0 | 双核, SRAM 共享 | 256KB-1MB | 128-256KB |

## Memory Regions

### 典型 STM32F4xx (以 STM32F407 为例)

| 区域 | 起始地址 | 大小 | 用途 |
|------|---------|------|------|
| Flash | 0x08000000 | 1MB | 代码 + 只读数据 |
| SRAM1 | 0x20000000 | 112KB | .data, .bss, 堆栈 |
| SRAM2 | 0x2001C000 | 16KB | 额外 SRAM |
| CCM SRAM | 0x10000000 | 64KB | 紧耦合内存（零等待，仅数据） |
| 备份域 SRAM | 0x40024000 | 4KB | VBAT 供电保留 |
| Peripheral | 0x40000000 | - | 外设寄存器 |

### 典型 STM32H7xx

| 区域 | 起始地址 | 大小 | 用途 |
|------|---------|------|------|
| Flash | 0x08000000 | 2MB | 代码 + 只读数据 |
| DTCM | 0x20000000 | 128KB | 紧耦合数据（M7 独占，零等待） |
| ITCM | 0x00000000 | 64KB | 紧耦合指令（M7 独占，零等待） |
| SRAM1 | 0x24000000 | varies | 系统 SRAM |
| SRAM2 | varies | varies | 系统 SRAM |
| Backup SRAM | 0x38800000 | 4KB | VBAT 供电保留 |
| L1 I-Cache | - | 16KB | M7 指令缓存 |
| L1 D-Cache | - | 16KB | M7 数据缓存 |

## Section → Memory Mapping

| 链接段 | 目标内存 | 放入方式 | 平台备注 |
|--------|---------|---------|---------|
| .text | Flash | 默认 | |
| .rodata | Flash | const | |
| .data | SRAM | 初始化全局变量 | |
| .bss | SRAM | 未初始化全局变量 | |
| .noinit | SRAM | `__attribute__((section(".noinit")))` | 热重启保留 |
| .ccmram | CCM SRAM | `__attribute__((section(".ccmram")))` | 仅 F4/G4 系列 |
| .ramfunc | SRAM | `__attribute__((section(".ramfunc"), long_call))` | Flash 编程期间调用 |
| .itcm_text | ITCM | `__attribute__((section(".itcm_text")))` | H7/F7 零等待指令 |
| .backup_sram | 备份域 SRAM | `__attribute__((section(".backup_sram")))` | VBAT 域保留 |
| .dtcm_data | DTCM | `__attribute__((section(".dtcm_data")))` | H7/F7 零等待数据 |

## Platform-Specific Attribute Macros

| 宏/属性 | 对应段 | 用途 | 适用系列 |
|---------|-------|------|---------|
| `__attribute__((section(".ccmram")))` | .ccmram | CCM 数据 | F4/F7/G4 |
| `__attribute__((section(".ramfunc")))` | .ramfunc | SRAM 中的函数 | 全系列 |
| `__attribute__((section(".itcm_text")))` | .itcm_text | ITCM 指令 | H7/F7 |
| `__attribute__((section(".dtcm_data")))` | .dtcm_data | DTCM 数据 | H7/F7 |
| `__attribute__((section(".backup_sram")))` | .backup_sram | VBAT 保留 | L4/L5/H7 |
| `__attribute__((section(".noinit")))` | .noinit | 热启动不清零 | 全系列 |
| `__attribute__((aligned(N)))` | (any) | 控制对齐 | 全系列 |
| `__attribute__((packed))` | (any) | 紧凑结构体 | 全系列 |

## Key Capacity Limits

- **Flash**: 随系列变化（16KB - 2MB），需从 linker script 或芯片手册确认
- **SRAM**: 总大小因系列而异
- **CCM (F4/F7/G4)**: 64KB/32KB — 仅数据，**不支持 DMA**
- **ITCM (H7/F7)**: 64KB/16KB — 零等待指令，仅 CPU 访问
- **DTCM (H7/F7)**: 128KB/64KB — 零等待数据，仅 CPU 访问
- **备份域 SRAM**: 4KB — VBAT 供电时保留，无需 RTC
- **堆栈**: 通常放在 SRAM 最高地址处（`_estack` 符号）

## Platform Capabilities

| 能力 | 支持 | 备注 |
|------|------|------|
| 双核/多核 | STM32H7 (M7+M4), STM32WB (M4+M0) | Phase 9 §6 |
| CCM/TCM 分析 | F4/F7/G4/H7 | 替代 ESP32 IRAM 概念 |
| L1 Cache (M7) | F7/H7 | 类似 ESP32 Flash Cache |
| MPU 配置 | 全系列 | Phase 4 扩展 |
| DMA 约束 | 全系列 (CCM/DTCM/ITCM 不可 DMA) | 类似 ESP32 PSRAM 约束 |
| 低功耗模式 | STOP/STANDBY/SLEEP 多级 | Phase 14 |
| 看门狗 | IWDG (独立) + WWDG (窗口) | Phase 16 |
| Flash 耐久度 | 10k-100k 擦写周期 | Phase 18 |
| 备份域保留 | L4/L5/F7/H7 | 替代 ESP32 RTC 概念 |
| 分区表 | 无标准格式，需手动指定 Flash Layout | Phase 10 简化版 |
| Kconfig | CubeMX 生成，非 ESP-IDF 式 Kconfig | Phase 12 简化版 |
| C++ 支持 | 可选 (通常 -fno-exceptions -fno-rtti) | Phase 11 |
