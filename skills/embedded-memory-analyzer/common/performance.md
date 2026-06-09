# 性能、Cache 与功耗 (通用)

> 合并原 P14 功耗 + 原 P17 Cache/TCM + 原 P8 LTO 性能部分。
> 平台特定部分由 `platforms/<name>/cache-dma.md` 和 `power-sleep.md` 处理。

---

## 一、热点函数分析

### 1. 识别 CPU 热点

从 P2 符号表 + P7 IRAM/CCM 归因交叉分析：

```bash
# 最大代码符号
<toolchain>-nm --size-sort --radix=d <elf_file> | grep -E ' [Tt] ' | tail -20

# 高频调用模式检测（反汇编 call/bl 目标统计）
<toolchain>-objdump -d <elf_file> | grep -E 'call|bl' | awk '{print $NF}' | sort | uniq -c | sort -rn | head -20
```

### 2. 快速内存放置建议

| 函数特征 | 应放位置 | 风险等级 |
|---------|---------|---------|
| ISR / ISR 调用链 | IRAM / ITCM | 不在 → 🔴 |
| 循环中高频调用（CRC/DSP/编解码） | IRAM / ITCM | 不在 → 🟡 |
| 仅初始化/配置阶段 | Flash | 放在 IRAM → 🟢 浪费 |
| 错误处理/日志 | Flash | 放在 IRAM → 🟢 浪费 |

---

## 二、Cache / TCM 分析（通用框架）

> 平台特定检测逻辑见 `platforms/<name>/cache-dma.md`

### Cache Line 抖动

同一 cache line（通常 32B）内热/冷函数混布 → 缓存利用率低。

```bash
# 提取相邻符号地址
<toolchain>-nm --numeric-sort <elf_file> | grep -E ' [Tt] ' | head -50
```

建议：通过 ld 脚本 `KEEP`/`SORT` 将热点函数连续排列。

### DMA 约束（通用检查）

DMA 缓冲区必须位于 DMA 可访问的内存区域：
- ESP32/S2: PSRAM 不可 DMA → 检查 `.ext_ram.*` 中 `dma`/`buffer`/`desc`/`fifo` 命名符号
- STM32: CCM/DTCM 不可 DMA → DMA 缓冲区必须在普通 SRAM

```bash
# 通用检查模式
<toolchain>-nm <elf_file> | grep -iE 'dma|buffer|desc|fifo|transfer'
# 交叉参考段归属 → 判断是否在 DMA 禁用区域
```

---

## 三、编译性能优化

### LTO 性能影响

- LTO 跨编译单元内联 → 减少调用开销，但可能增加代码体积
- LTO 可消除部分抽象层开销（CMSIS HAL、ESP-IDF driver wrapper）
- 代价：编译时间 2-3x

### Flash 等待状态（如平台支持）

| Flash 频率 | 等待状态 | CPU 吞吐影响 |
|-----------|---------|-------------|
| 高速 (≥80MHz) | 低 | 🟢 最优 |
| 中速 (40MHz) | 中 | 🟡 |
| 低速 (≤20MHz) | 高 | 🟡 明显性能下降 |

```bash
# 从平台配置中提取 Flash 频率
grep -E "FLASHFREQ|FLASHSIZE" sdkconfig 2>/dev/null || \
grep -E "HCLK|SYSCLK" Makefile .ioc 2>/dev/null
```

---

## 四、功耗分析（通用框架）

> 平台特定低功耗模式见 `platforms/<name>/power-sleep.md`

### Tickless 空闲

- `configUSE_TICKLESS_IDLE` 未启用 → 🟡 空闲时持续 tick 唤醒，增加平均功耗
- Tick 频率过高（如 1000Hz） → 🟡 每秒 1000 次唤醒
- 建议：低功耗设备 Tick 100Hz + Tickless

### 定时器合并

- 多个低频定时器任务 → 🟢 可合并为单一定时器
- 减少上下文切换和唤醒次数

### 睡眠保留内存

- 需要深度睡眠保留的变量必须在平台睡眠保留区域（RTC/备份域 SRAM）
- 睡眠保留区域内不必要的变量 → 🟢 可释放
- PSRAM/外部 SDRAM 睡眠掉电 → 所有数据丢失 🔴

```bash
# 检查睡眠保留属性
grep -rn "RTC_DATA_ATTR\|RTC_NOINIT_ATTR\|__attribute__.*backup" --include="*.c" --include="*.h"
```

### 唤醒代码评估

唤醒路径代码量 → 影响唤醒延迟：

```bash
# 统计唤醒代码段大小
<toolchain>-size -A <elf_file> | grep -E "\.rtc\.text|\.wakeup"
```

建议唤醒代码控制在 2KB 以内。
