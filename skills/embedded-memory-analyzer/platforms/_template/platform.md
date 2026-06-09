# [Platform Name] Platform Definition

> Copy this template to create a new platform adapter.
> Replace all `[placeholder]` values. Delete sections marked `(if applicable)` if the platform doesn't support that feature.

## Platform Identity

| 属性 | 值 |
|------|-----|
| 平台名 | [e.g. STM32, GD32, nRF52, MSP430] |
| 厂商 | [e.g. STMicroelectronics] |
| 架构 | [e.g. ARM Cortex-M4, RISC-V, AVR] |
| RTOS | [e.g. FreeRTOS, ThreadX, Zephyr, bare-metal] |
| 构建系统 | [e.g. CMake + Kconfig, Makefile, IAR, Keil, PlatformIO] |
| 工具链前缀 | [e.g. arm-none-eabi-, riscv-none-embed-] |

## Sub-family Detection

| 标识符 | 架构 | 特殊内存 | 说明 |
|--------|------|---------|------|
| [e.g. stm32f407] | [Cortex-M4F] | [CCM 64KB] | [说明] |

## Memory Regions

| 区域 | 起始地址 | 典型大小 | 用途 |
|------|---------|---------|------|
| Flash | [0x08000000] | [varies] | 代码 + 只读数据 |
| SRAM | [0x20000000] | [varies] | .data, .bss, 堆栈 |
| [Special SRAM] | [e.g. CCM 0x10000000] | [64KB] | 紧耦合内存，零等待 |

*(If applicable)* List per-sub-family variants in sub-sections.

## Section → Memory Mapping

| 链接段 | 目标内存 | 放入方式 |
|--------|---------|---------|
| .text | Flash | 默认 |
| .rodata | Flash | const |
| .data | SRAM | 初始化全局变量 |
| .bss | SRAM | 未初始化全局变量 |
| [.ccmram / .ramfunc] | [CCM / ITCM] | [section attribute] |

## Platform-Specific Attribute Macros

| 宏/属性 | 对应段 | 用途 |
|---------|-------|------|
| [PLATFORM_FAST] | [.fast_code] | [实时关键代码] |
| [PLATFORM_RETAIN] | [.noinit] | [备份域保留] |

## Key Capacity Limits

- [Memory region]: [size and constraints]
- [Special considerations: e.g. DMA cannot access CCM]

*(If applicable)* Add sub-family specific limits.

## Platform Capabilities

| 能力 | 支持 | 对应分析模块 |
|------|------|-------------|
| 双核/多核 | [Yes/No] | [Phase 9 §6 or N/A] |
| 低功耗模式 | [levels] | [power-sleep.md] |
| 外部内存 | [PSRAM/SDRAM] | [linker-review.md] |
| 分区表/Flash Layout | [format] | [storage-layout.md] |
| Kconfig 特征映射 | [Yes/No] | [Phase 12 or platform-specific] |
| 看门狗 | [WDT type] | [watchdog.md] |
| Cache/TCM | [type] | [cache-dma.md] |
| 磨损均衡/NVS | [type] | [Phase 18 or platform-specific] |

## Required Files Checklist

When implementing a new platform, create these files (check as done):

- [ ] `platform.md` — Platform identity, memory regions, capabilities (this file)
- [ ] `discovery.md` — How to identify the project and collect build artifacts
- [ ] `map-parsing.md` — Platform-specific section names, address ranges, parsing commands
- [ ] `linker-review.md` — Linker script audit rules specific to this platform
- [ ] `freertos-config.md` — RTOS config audit (rename if not FreeRTOS: e.g. `threadx-config.md`)
- [ ] `storage-layout.md` — Flash layout / partition format specific to this platform
- [ ] `power-sleep.md` — Low-power mode analysis (skip if not applicable)
- [ ] `cache-dma.md` — Cache/TCM/DMA constraints (skip if not applicable)
- [ ] `kconfig-features.md` — Build-system feature → memory mapping (skip if no Kconfig)
- [ ] `watchdog.md` — Watchdog configuration audit (skip if not applicable)

## Platform Inheritance

If this platform is closely related to an existing one, specify the base:

```yaml
inherits_from: [e.g. stm32f4]
overrides:
  - "memory regions (CCM: 64KB → 128KB)"
  - "DMA: CCM now DMA-accessible on this sub-family"
```
