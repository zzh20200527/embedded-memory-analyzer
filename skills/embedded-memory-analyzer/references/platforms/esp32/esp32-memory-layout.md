# ESP32 内存布局参考

## 芯片内存地址映射

### ESP32 (XTensa LX6)
| 区域 | 起始地址 | 大小 | 总线 | 用途 |
|------|---------|------|------|------|
| IRAM | 0x40070000 | ~192KB | 指令总线 | 关键代码、ISR、向量表 |
| DRAM | 0x3FFB0000 | ~328KB | 数据总线 | .data, .bss, 堆栈 |
| Flash 缓存 | 0x40000000 | 4MB | 指令总线 | .text, .rodata (通过 cache 访问) |
| Flash 缓存(数据) | 0x3F400000 | 4MB | 数据总线 | .rodata (通过 cache 访问) |
| RTC FAST | 0x400C0000 | 8KB | 指令总线 | 深度睡眠唤醒代码 |
| RTC SLOW | 0x50000000 | 8KB | 数据总线 | 深度睡眠保留数据 |
| PSRAM | 0x3F800000 | 可选(2-8MB) | 数据总线 | 堆、大缓冲区 |

### ESP32-S2 (XTensa LX7)
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40020000 | ~192KB |
| DRAM | 0x3FFB0000 | ~248KB |
| RTC FAST | 0x400C0000 | 8KB |
| RTC SLOW | 0x50000000 | 8KB |

### ESP32-C3 (RISC-V)
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40380000 | ~192KB (部分被 ROM 占用) |
| DRAM | 0x3FC80000 | ~400KB |
| RTC SLOW | 0x50000000 | 8KB |

### ESP32-S3 (XTensa LX7)
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40370000 | ~512KB |
| DRAM | 0x3FC80000 | ~512KB |
| RTC FAST | 0x400C0000 | 8KB |
| RTC SLOW | 0x50000000 | 8KB |
| PSRAM | 0x3C000000 | 可选(2-8MB) |
| PSRAM(数据) | 0x3F800000 | 可选 |

### ESP32-C6 (RISC-V)
| 区域 | 起始地址 | 大小 |
|------|---------|------|
| IRAM | 0x40380000 | ~192KB |
| DRAM | 0x3FC80000 | ~512KB |
| RTC SLOW | 0x50000000 | 8KB |
| LP RAM | 0x50008000 | 16KB |

## ESP-IDF 目标架构标识

| sdkconfig 值 | 架构 | 工具链前缀 |
|-------------|------|-----------|
| CONFIG_IDF_TARGET="esp32" | XTensa LX6 | xtensa-esp32-elf- |
| CONFIG_IDF_TARGET="esp32s2" | XTensa LX7 | xtensa-esp32s2-elf- |
| CONFIG_IDF_TARGET="esp32s3" | XTensa LX7 | xtensa-esp32s3-elf- |
| CONFIG_IDF_TARGET="esp32c3" | RISC-V | riscv32-esp-elf- |
| CONFIG_IDF_TARGET="esp32c6" | RISC-V | riscv32-esp-elf- |
| CONFIG_IDF_TARGET="esp32h2" | RISC-V | riscv32-esp-elf- |
| CONFIG_IDF_TARGET="esp32p4" | RISC-V | riscv32-esp-elf- |

## 关键大小限制

- IRAM 可用: ~128KB (ESP32)，减去 ROM 占用和 cache 后实际空间更少
- DRAM 可用: ESP32 上 .data + .bss + heap 总计 ~328KB，其中 heap 通常占 70-80%
- Flash cache: 16KB/32KB 指令 cache line + 8KB 数据 cache line (ESP32)
- 中断向量表固定占用 IRAM ~4KB
- RTC FAST 内存: 只有 ESP32/S2/S3 可用，8KB

## 段到内存区域的映射规则

| 链接段 | 目标内存区域 | 备注 |
|--------|-------------|------|
| .text | Flash (通过指令 cache) | 默认代码段 |
| .iram0.text | IRAM | 通过 IRAM_ATTR 放入 |
| .rodata | Flash (通过数据 cache) | 只读常量 |
| .data | DRAM | 初始化的全局变量 |
| .bss | DRAM | 未初始化的全局变量 |
| .noinit | DRAM | 启动不清零的数据 |
| .rtc.text | RTC FAST | 深度睡眠代码 |
| .rtc.data/.rtc.bss | RTC SLOW | 深度睡眠数据 |
| .ext_ram.bss | PSRAM | 通过 EXT_RAM_ATTR 放入 |

## 常用属性宏

| 宏 | 对应段 | 用途 |
|----|-------|------|
| IRAM_ATTR | .iram0.text | ISR/Flash cache 禁用期间执行的函数 |
| DRAM_ATTR | .dram0.text | Flash cache 禁用期间执行的函数 |
| RTC_DATA_ATTR | .rtc.data | 深度睡眠保留的变量 |
| RTC_NOINIT_ATTR | .rtc_noinit | 深度睡眠保留但热启动不清零 |
| RTC_IRAM_ATTR | .rtc.text | 深度睡眠唤醒代码 |
| EXT_RAM_ATTR | .ext_ram | PSRAM 中的变量 |
| SOC_EXTRAM_DATA_ATTR | .ext_ram.data | PSRAM 中的数据 |

## ESP-IDF Map 文件段命名约定

ESP-IDF ld 脚本中常用的段名校前缀对应关系：
- .iram0.* → IRAM 区域 (0x40070000+)
- .dram0.* → DRAM 区域 (0x3FFB0000+)
- .flash.* → Flash 映射区域
- .rtc.* → RTC 区域
- .ext_ram.* → PSRAM 区域
- .lp.* → LP RAM (ESP32-C6/H2/P4)
