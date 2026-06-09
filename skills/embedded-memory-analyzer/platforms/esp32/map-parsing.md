# ESP32 Map 文件解析

## 段分类提取

### Flash 段 (通过 Cache 访问)
- `.text`、`.text.*` — 代码
- `.rodata`、`.rodata.*` — 只读数据
- `.init_array`、`.ctors` — 构造函数表
- `.fini_array`、`.dtors` — 析构函数表
- `.appdesc` — ESP-IDF 应用描述符
- `.literal` — 字面量池

### IRAM 段
- `.iram0.text`、`.iram0.text.*` — IRAM 代码
- `.iram0.vectors` — 中断向量表

### DRAM 段
- `.data`、`.data.*` — 已初始化数据
- `.bss`、`.bss.*` — 未初始化数据
- `.noinit` — 启动不清零数据
- `.dram0.text`、`.dram0.text.*` — DRAM 代码

### RTC 段
- `.rtc.text` — RTC 唤醒代码 (RTC FAST)
- `.rtc.data` — RTC 保留数据 (RTC SLOW)
- `.rtc.bss` — RTC BSS (RTC SLOW)

### PSRAM 段 (如有)
- `.ext_ram.bss` — PSRAM 中 BSS
- `.ext_ram.data` — PSRAM 中已初始化数据

### LP RAM 段 (仅 C6/H2/P4)
- `.lp.text` — LP RAM 代码
- `.lp.data` — LP RAM 数据
- `.lp.bss` — LP RAM BSS

## 解析命令

### 1. 内存区域配置

```bash
awk '/^Memory Configuration/,/^Linker script/' build/*.map | head -60
```

记录每个内存区域的名称、起始地址、大小。

### 2. 段汇总（首选 ELF，备选 map）

```bash
# 首选方法
xtensa-esp32-elf-size -A build/*.elf

# 备选：从 map 文件提取
awk '/^\.text[^a-zA-Z]/,/^\./' build/*.map | grep -E '^    0x' | tail -1
```

### 3. Top-N 大符号

```bash
# Flash 最大函数 Top-30
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E ' [Tt] ' | tail -30

# RAM 最大变量 Top-30 (.data + .bss)
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E ' [DdBb] ' | tail -30

# IRAM 符号 Top-20
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep '.iram0' | tail -20

# .rodata 最大符号 Top-20
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E ' [Rr] ' | tail -20
```

### 4. *fill* 碎片统计

```bash
grep '\*fill\*' build/*.map | \
  sed 's/.*0x\([0-9a-f]*\)[[:space:]]*$/\1/' | \
  awk '{sum += strtonum("0x" $0)} END {printf "Total fill: %d (0x%x)\n", sum, sum}'
```

### 5. 弱符号检测

```bash
xtensa-esp32-elf-nm -a build/*.elf | grep -E ' [AVW] '
```

### 6. 段地址范围警告阈值

| 段 | 使用率 🔴 | 使用率 🟡 |
|----|---------|---------|
| IRAM | >80% (>102KB) | >60% (>77KB) |
| DRAM | >90% | >75% |
| RTC SLOW | >90% (>7.2KB) | >75% (>6KB) |
| RTC FAST | >90% (>7.2KB) | >75% (>6KB) |
