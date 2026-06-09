# ESP32 Cache 与 DMA 分析

## Cache 架构

ESP32 Flash Cache 分为两条总线：

| Cache | 大小 | 访问来源 | 用途 |
|-------|------|---------|------|
| 指令 Cache (I-side) | 16KB/32KB | I-bus (0x40000000) | .text 代码读取 |
| 数据 Cache (D-side) | 8KB | D-bus (0x3F400000) | .rodata 常量读取 |

Cache line 大小：32 字节（对齐窗口）。

## IRAM_ATTR 覆盖率审计

### 必须标记 IRAM_ATTR 的场景

1. **所有 ISR 函数** 🔴 — 否则 Flash cache miss 导致中断延迟不可控
2. **Flash cache 禁用期间的代码** — Flash 写入/擦除操作
3. **被 ISR 间接调用的函数** — 调用链上的所有函数都需 IRAM_ATTR

### 误用检测

以下函数不应标记 IRAM_ATTR：
- 仅初始化期间调用 → 🟢 从 IRAM 移回 Flash
- 错误处理/日志 → 🟢 低频调用
- 低频配置函数 → 🟢

### IRAM 使用率

| 使用率 | 风险 |
|--------|------|
| >80% (>102KB) | 🔴 严重不足 |
| >60% (>77KB) | 🟡 需关注 |
| <60% | 🟢 健康 |

```bash
# IRAM 段统计
xtensa-esp32-elf-size -A build/*.elf | grep -E '\.iram0'
# IRAM 中非 ISR 函数检测
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E ' [Tt] ' | grep 'iram'
```

## Cache Line 抖动检测

检查同一 cache line (32B 对齐窗口) 内是否混布了热/冷函数：
- 热函数（高频 ISR）+ 冷函数（初始化）在同一 cache line → 🟡 Cache 利用率低
- 建议：通过 ld 脚本的 KEEP/SORT 将热点函数连续排列

```bash
# 提取 .text 中相邻符号的地址偏移
xtensa-esp32-elf-nm --numeric-sort build/*.elf | grep -E ' [Tt] ' | head -50
```

## DMA 与内存区域 🔴

### ESP32 / ESP32-S2

- PSRAM (0x3F800000+) **不支持 DMA**
- DMA 缓冲区必须位于 DRAM (0x3FFB0000) 或 Flash
- 检测：搜索 `.ext_ram.*` 段中含 `dma`/`buffer`/`desc`/`fifo` 的符号

```bash
# PSRAM DMA 冲突检查
awk '/\.ext_ram\./,/^\./' build/*.map | grep -iE 'dma|buffer|desc|fifo|transfer'
```

### ESP32-S3

- Octal PSRAM (8 线) 支持 cache-coherent DMA
- 标记为 🟢 无需特殊处理，但需确认使用了正确的 PSRAM 类型

## Flash 等待状态

从 `sdkconfig` 读取 Flash 配置：

```bash
grep -E "CONFIG_ESPTOOLPY_FLASHFREQ|CONFIG_ESPTOOLPY_FLASHSIZE" sdkconfig
```

| Flash 频率 | 等待状态 | 性能影响 |
|-----------|---------|---------|
| 80MHz | 低 | 最快代码执行 |
| 40MHz | 中 | 中等 |
| 20MHz | 高 | 明显性能下降 |

高频率 + 大 Flash 组合可能导致更多等待状态 → 🟡 标记
