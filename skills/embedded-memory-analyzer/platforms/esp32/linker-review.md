# ESP32 链接脚本审查

## 内建链接脚本

ESP-IDF 根据 `CONFIG_IDF_TARGET` 自动选择内建链接脚本。用户可在项目根目录放置自定义 `*.ld` 文件覆盖（通常在 `build/` 目录下生成最终链接脚本）。

## 审查要点

### 1. 内存区域布局

检查 `Memory Configuration` 中的区域定义与实际芯片是否匹配：
- IRAM/DRAM 比例
- RTC FAST/SLOW 是否存在
- PSRAM 起始地址是否正确

### 2. PSRAM DMA 冲突 🔴

ESP32/S2 上 PSRAM (`0x3F800000+`) **不支持 DMA**。需要检查：
- 搜索 `.ext_ram.*` 段中的符号
- 命名含 `dma`/`buffer`/`desc`/`fifo` 的符号 → 🔴

```bash
# 检查 PSRAM 段中的 DMA 缓冲区
awk '/\.ext_ram\./,/^\./' build/*.map | grep -iE 'dma|buffer|desc|fifo'
```

ESP32-S3 通过 Octal PSRAM 支持 cache-coherent DMA，可放宽此规则。

### 3. 溢出风险评估

| 区域 | 🔴 (>90%) | 🟡 (75-90%) | 🟢 (<75%) |
|------|-----------|-------------|-----------|
| IRAM (128KB) | >115KB | 96-115KB | <96KB |
| DRAM (328KB) | >295KB | 246-295KB | <246KB |
| RTC SLOW (8KB) | >7.2KB | 6-7.2KB | <6KB |
| RTC FAST (8KB) | >7.2KB | 6-7.2KB | <6KB |

### 4. 对齐审计

搜索 `.ld` 文件中的对齐指令：
- `ALIGN(256)` 或更大 → 🟡 过度对齐
- `__attribute__((aligned(N)))` 在源码中 N>64 → 检查是否必要

### 5. Flash 分区匹配

检查链接脚本定义的 FLASH 区域大小是否与 `partitions.csv` 中的 app 分区大小一致。不一致会导致链接通过但 OTA 失败。
