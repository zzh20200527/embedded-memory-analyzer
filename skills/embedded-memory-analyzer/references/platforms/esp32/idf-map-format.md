# ESP-IDF Map File 格式参考

## 概述

ESP-IDF 生成的 map 文件位于 `build/<project>.map`，是 GNU ld 的标准 MAP 格式输出。
大小通常 1-5MB。解析时应使用流式处理（awk/sed/grep），避免全文读入 context。

## Map 文件结构

一个典型的 ESP-IDF map 文件包含以下区域：

```
1. Memory Configuration        ← 内存区域定义
2. Linker script and memory map  ← 各 section 的符号映射
3. Discarded input sections    ← 被 --gc-sections 丢弃的段
4. OUTPUT_FILES                ← 输出文件
5. Cross Reference Table       ← 符号引用表（可选）
```

## 区域 1: Memory Configuration

```
Memory Configuration

Name             Origin             Length             Attributes
FLASH            0x000000003f400000 0x0000000000200000 xr
DRAM             0x000000003ffb0000 0x0000000000051800 rw
IRAM             0x0000000040070000 0x0000000000030000 xr
DROM             0x000000003f400000 0x0000000000200000 r
IROM             0x0000000040000000 0x0000000000200000 xr
RTC_IRAM         0x00000000400c0000 0x0000000000002000 xr
RTC_DATA         0x0000000050000000 0x0000000000002000 rw
RTC_DRAM         0x000000003ff80000 0x0000000000004000 rw

Linker script and memory map
```

| 区域名 | ESP32 起始地址 | 典型大小 | 说明 |
|--------|---------------|---------|------|
| FLASH | 0x3f400000 | 2MB | Flash 映射 |
| DRAM | 0x3ffb0000 | ~328KB | 数据 RAM |
| IRAM | 0x40070000 | 192KB | 指令 RAM |
| DROM | 0x3f400000 | 2MB | 数据只读 (Flash cache) |
| IROM | 0x40000000 | 2MB | 指令只读 (Flash cache) |
| RTC_IRAM | 0x400c0000 | 8KB | RTC 代码 |
| RTC_DATA | 0x50000000 | 8KB | RTC 数据 |
| RTC_DRAM | 0x3ff80000 | 16KB | RTC 数据 (别名) |

## 区域 2: Linker script and memory map

这是 map 文件的核心部分，分为多个 section 条目。

### Section 条目格式

每个 section 的输出格式如下：

```
.text
    0x0000000040000000       0x74
 build/main/./main.c.o(.literal)
    0x0000000040000000       0x74 build/main/./main.c.o
    0x0000000040000000                app_main
    0x0000000040000074                . = ALIGN (0x4)
 *(.text .text.*)

 .text.app_main
    0x0000000040000074      0x1c4
    0x0000000040000074      0x1c4 build/main/./main.c.o
    0x0000000040000074                app_main
```

关键解析规则：
- 第一行：section 名称 (如 .text)
- 第二行：`    起始地址      大小`
- 子条目：`    起始地址      大小  对象文件.o`
- 符号行：`    起始地址                符号名`
- `*fill*` 条目表示对齐填充

### *fill* 碎片检测

```
    0x0000000040000784      0x3c /build/...
    *fill*    0x00000000400007c0        0x4
    0x00000000400007c0      0x30 /build/...
```

`*fill*` 条目表示对齐产生的 padding。累计所有 *fill* 条目的大小可估算对齐浪费。

### Discarded input sections

```
/DISCARD/
```

列出所有被 --gc-sections 丢弃的 section。分析此区域可以找出：
- 未使用的函数/数据
- 因缺少 `__attribute__((used))` 而意外丢弃的关键代码
- 可以移除以减少固件体积的模块

## 常用解析命令

### 内存配置
```
awk '/^Memory Configuration/,/^Linker script/' build/*.map | head -60
```

### 各段大小
```
# 从 .elf 获取（首选）
xtensa-esp32-elf-size -A build/*.elf

# 从 map 文件（备选）
awk '/^\.text[^a-zA-Z]/,/^\./' build/*.map | grep -E '^    0x' | tail -1
```

### Top-N 最大函数 (.text)
```
# 按函数大小降序，取前 30
awk '/\.text\.app_main/,/\.text./' build/*.map | \
  grep -E '^[[:space:]]+0x[0-9a-f]+[[:space:]]+0x[0-9a-f]+[[:space:]]+[^*/]' | \
  grep -v 'ALIGN' | sort -k2 -r | head -30
```

### Top-N 最大全局变量 (.bss)
```
# 从 .elf 读取 bss 段符号
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | head -30

# 或交叉 objdump
xtensa-esp32-elf-objdump -t build/*.elf | grep -E '\.[bd]ss' | sort -k5 -r | head -30
```

### *fill* 累计
```
# 所有 *fill* 的累计填充量
grep '\*fill\*' build/*.map | sed 's/.*0x\([0-9a-f]*\)[[:space:]]*$/\1/' | \
  awk '{sum += strtonum("0x" $0)} END {printf "Total fill bytes: %d (0x%x)\n", sum, sum}'
```

### 弱符号
```
# 列出所有强/弱符号
xtensa-esp32-elf-nm -a build/*.elf | grep -E ' [AVW] '
```

## ESP-IDF 特定 section 命名

### 标准 section
| section 名 | 所在的 ld 脚本 | 存放内容 |
|-----------|--------------|---------|
| .text | esp32.ld | 普通代码 |
| .iram0.text | esp32.ld | IRAM 代码 |
| .dram0.text | esp32.ld | DRAM 代码 |
| .rodata | esp32.ld | 只读数据 |
| .data | esp32.ld | 初始化数据 |
| .bss | esp32.ld | 未初始化数据 |
| .noinit | esp32.ld | 启动不清零 |
| .rtc.text | rtc.ld | RTC 代码 |
| .rtc.data | rtc.ld | RTC 数据 |
| .rtc.bss | rtc.ld | RTC BSS |
| .ext_ram.bss | esp32.ld | PSRAM BSS |
| .ext_ram.data | esp32.ld | PSRAM 数据 |

### 编译器生成的 section
| section 名 | 说明 |
|-----------|------|
| .init_array | C/C++ 构造函数表 |
| .fini_array | 析构函数表 |
| .appdesc | ESP-IDF 应用描述符 |
| .flash.text | 显式放在 Flash 的代码 |
| .flash.rodata | 显式放在 Flash 的只读数据 |
| .literal | 字面量池 |
| .symtab | 符号表 |
| .strtab | 字符串表 |
| .debug_* | 调试信息 (DWARF) |

## xtensa-esp32-elf-size 输出示例

```
  section             size        addr
  .rtc.text             72  0x400c0000
  .iram0.vectors      1296  0x40070000
  .iram0.text         5424  0x40070510
  .dram0.data         1232  0x3ffb0000
  .dram0.bss          6480  0x3ffb04d0
  .flash.text       527632  0x40000000
  .flash.rodata     124384  0x3f400000
  Total             666720
```

## 工具链选择

| 目标芯片 | 工具链前缀 | size/nm/objdump 命令 |
|---------|-----------|-------------------|
| ESP32 | xtensa-esp32-elf- | xtensa-esp32-elf-size |
| ESP32-S2 | xtensa-esp32s2-elf- | xtensa-esp32s2-elf-size |
| ESP32-S3 | xtensa-esp32s3-elf- | xtensa-esp32s3-elf-size |
| ESP32-C3/C6/H2 | riscv32-esp-elf- | riscv32-esp-elf-size |

## partitions.csv 格式

```
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x4000,
otadata,  data, ota,     0xd000,  0x2000,
phy_init, data, phy,     0xf000,  0x1000,
factory,  app,  factory, 0x10000, 1M,
ota_0,    app,  ota_0,   ,        1M,
ota_1,    app,  ota_1,   ,        1M,
nvs_key,  data, nvs_keys, ,       0x1000,
```

字段说明：
- `Name`: 分区名
- `Type`: app / data 或 0/1
- `SubType`: 子类型 (factory / ota_0 / ota_1 / nvs / phy / spiffs 等)
- `Offset`: 起始偏移（可为空，由工具链自动计算）
- `Size`: 大小（0xNNN / 1M / 64K 等人类可读格式）
- `Flags`: 可选标志（encrypted / readonly）
- `#` 开头的行是注释
- 空 Offset 表示紧接着上一个分区的末尾
- 分区必须对齐到 4KB (0x1000)

Phase 2/4/5/7/8/10 可并行执行；Phase 3 依赖 Phase 2 的符号表数据；Phase 6 和 Phase 9 随后运行。

---

### Phase 1: 项目发现与上下文收集

扫描当前目录向上查找，定位 ESP-IDF 项目根目录（同时包含 CMakeLists.txt 和 sdkconfig）。

收集清单：
1. 项目根目录路径
2. 构建目录 build/ 中的文件：*.map（选最大的）、sdkconfig、project.elf 或 *.elf
3. 链接脚本：**/*.ld（排除 build/ 下的生成文件）
4. FreeRTOS 配置文件：搜索 FreeRTOSConfig.h（可能在 main/、components/ 目录下）
5. 分区表：搜索 partitions.csv（通常在项目根目录或 build/ 下）
6. 编译选项文件：各级 CMakeLists.txt（main/ 和 components/ 目录下）
7. 源码概览：main/ 和 components/ 下的 .c 和 .h 文件
8. 从 sdkconfig 提取关键配置：CONFIG_IDF_TARGET、CONFIG_ESPTOOLPY_FLASHSIZE、CONFIG_SPIRAM、CONFIG_COMPILER_OPTIMIZATION_*、CONFIG_COMPILER_LTO、CONFIG_FREERTOS_*
9. 检查是否有 .cpp 文件（C++ 项目识别）

---

### Phase 2: Map 文件解析与分析

解析步骤：

1. 提取内存区域配置：awk '/^Memory Configuration/,/^Linker script/' <mapfile> | head -60
   记录每个内存区域的名称、起始地址、大小。

2. 段（Section）汇总：优先使用 xtensa-esp32-elf-size -A <elf>；否则从 map 文件提取。
   分类统计：
   - Flash 段：.text、.rodata、.init_array、.fini_array、.appdesc
   - DRAM 段：.data、.bss、.noinit
   - IRAM 段：.iram0.text、.iram0.vectors
   - RTC 段：.rtc.text、.rtc.data、.rtc.bss
   - PSRAM 段（如有）：.ext_ram.bss、.ext_ram.data

3. Top-N 符号排序：
   - Flash (.text) Top-30 最大函数
   - Flash (.rodata) Top-20 最大只读数据
   - RAM (.data + .bss + .noinit) Top-30 最大变量
   - IRAM (.iram0.text) Top-20 符号

4. 碎片检测：统计 map 文件中 *fill* 条目的累计大小，估算对齐 padding 浪费。

5. 历史对比：读取 .claude/embedded-memory-analyzer/last-summary.json（如存在），计算 Flash/RAM/IRAM 总量变化、各段增减量、新增/膨胀最快的 Top-10 符号。

6. 保存摘要：将本次分析的结构化数据写入 last-summary.json。

---

### Phase 3: 符号定义与存储类优化

交叉分析 map 文件符号表和源码，检测存储类使用问题：

1. 存储类审计：
   - 缺 static：全局符号仅在单个 .c 文件中被引用 → 应加 static，减小符号表、加速链接
   - 缺 const：.data 段中从未被写入的变量 → 应加 const 移入 .rodata（Flash），节省 RAM
   - 应 inline：≤20 字节且被调用 >5 次的小函数 → 消除 call/return 开销
   - 头文件缺 extern：.h 中 int foo; 而不是 extern int foo; → 每个包含的编译单元都重复定义

2. 段放置合理性（ESP32 特化）：
   - IRAM_ATTR 审计：IRAM 中的函数是否确实需要（ISR/Flash关键路径）？ISR 是否都标记了 IRAM_ATTR？
     - IRAM 中非 ISR 函数 → 🟡 浪费宝贵 IRAM（仅 ~128KB）
     - ISR 不在 IRAM → 🔴 Flash cache miss 导致不可控中断延迟
   - DRAM_ATTR 审计：确认 DRAM 中的函数是否真的需要（flash cache 禁用期间执行）
   - RTC 内存审计：RTC_DATA_ATTR/RTC_NOINIT_ATTR 使用是否合理，深度睡眠保留是否正确

3. 栈溢出风险：
   - 搜索 >512B 的局部数组、VLA（可变长数组）、递归调用
   - 与 FreeRTOS 任务栈大小交叉对比，标记可能栈溢出的任务

4. 编译器行为风险：
   - 缺 volatile：ISR 修改的全局变量未标记 volatile → 编译器可能优化掉更新
   - 多余 volatile：不必要的 volatile 阻止优化 → 增加体积和访问次数
   - --gc-sections 风险：关键代码/数据缺少 __attribute__((used)) / KEEP() → 可能被丢弃
   - 意外内联：调试关键函数或 ISR 中被自动内联 → 无法设断点或 IRAM 膨胀

5. 符号冲突与命名：
   - 同名 static 符号在多个编译单元中重复 → 统计重复代码量
   - 弱符号 (WEAK) 是否被预期外的强符号覆盖
   - 符号名 >50 字符 → .strtab 膨胀（C++ name mangling 主要来源）

---

### Phase 4: 链接脚本审查

1. 内存区域布局：IRAM/DRAM 比例、RTC FAST/SLOW 利用、PSRAM 配置
2. PSRAM DMA 冲突 🔴：DMA 缓冲区（命名含 dma/buffer/desc/fifo）在 PSRAM 地址范围（0x3F800000+）
3. 溢出风险评估：区域使用率 >90% 🔴，75-90% 🟡，<75% 🟢
4. 对齐审计：过度对齐产生的空隙
5. Flash 分区匹配：链接脚本 FLASH 大小 vs partitions.csv app 分区大小

---

### Phase 5: 模块化与接口设计评估

1. 编译单元粒度：扫描所有 .c 文件行数，>2000 行 🟡，>5000 行 🔴
2. 全局变量分布：按目录/模块统计，>15 个 🟡，>30 个 🔴
3. 头文件依赖：循环依赖（include 图拓扑检查）、链深度 >5、包含但未使用的头文件
4. 模块内聚性：按目录统计内部符号引用率，<50% 需重新审视模块边界
5. 接口隔离度：extern 泄漏 — 模块是否直接访问其他模块的内部变量

---

### Phase 6: FreeRTOS 配置与资源分析

1. 配置审计：
   | 配置项 | 检查内容 | 建议值 |
   |--------|---------|--------|
   | configTOTAL_HEAP_SIZE | vs 自由 DRAM | 70-80% 自由 DRAM |
   | configMAX_PRIORITIES | vs 实际最大优先级 | 实际最大 + 3（每级~40B） |
   | configMAX_TASK_NAME_LEN | vs 实际最长名 | 实际最长 + 1 |
   | configMINIMAL_STACK_SIZE | 是否合理 | ≥ 768 字 |
   | configCHECK_FOR_STACK_OVERFLOW | 当前值 | 建议设为 2 |
   | configASSERT | 是否定义 | 强烈建议定义 |
   | configUSE_MUTEX_PRIORITY_INHERITANCE | 是否启用 | 必须启用 |
   | configUSE_TRACE_FACILITY | 是否启用 | 无需则关闭（省 ~4KB） |
   | configUSE_IDLE_HOOK | 是否启用 | 无需则关闭 |
   | configUSE_TICK_HOOK | 是否启用 | 无需则关闭 |
   | configSUPPORT_STATIC_ALLOCATION | 是否启用 | OTA 场景建议启用 |

2. 任务栈审计：
   - 搜索 xTaskCreate/xTaskCreateStatic/xTaskCreatePinnedToCore 调用
   - 提取：任务名、栈大小（字）、优先级、核心绑定
   - 估算任务函数栈帧（局部变量 + 调用链），与声明栈对比
   - 标记：栈 < configMINIMAL_STACK_SIZE 🔴、栈 > 8192 🟡、栈恰好 2048/4096 🟡

3. 内核对象统计：
   - 分类统计：信号量 ~64B / 互斥量 ~72B / 递归互斥量 ~84B / 队列 ~76B+N×elem / 事件组 ~48B+4B / 定时器 ~56B / Stream/Message Buffer ~88B+buf
   - create/delete 不配对检查 → 内存泄漏风险

---

### Phase 7: 初始化与启动审计

1. Constructor 审计：提取 .init_array/.ctors 段函数，标记 FreeRTOS API 调用风险 🔴（调度器未启动→panic）、评估启动延迟、检测初始化顺序依赖
2. .bss 清零开销：估算启动 memset 耗时，>1KB 的 .bss 变量建议评估 .noinit 可行性
3. .noinit 审计：热重启安全性检查（是否正确重新初始化？应在 .noinit 却在 .bss 的变量→丢失关键状态）
4. C++ 静态对象（如项目含 C++）：全局对象析构函数在嵌入式永不调用 → 资源泄漏

---

### Phase 8: 编译优化与垃圾收集审计

1. 优化级别：sdkconfig 和各模块 CMakeLists 的一致性检查
2. LTO 评估：若未启用 → 预期 5-15% Flash 节省；若已启用 → 兼容性检查
3. --gc-sections 效果：KEEP()/EXTERN() 保留的符号、孤儿函数（已定义无调用者）
4. 未使用代码：public 函数（非 static/非 ISR/非 callback）无调用者
5. 编译器警告：建议 -Wall -Wextra
6. -fno-common 兼容性：多个编译单元同名非 static 未初始化全局变量

---

### Phase 9: 并发安全与 RTOS API 合规

1. 共享数据保护 🔴：
   - ≥2 task/ISR 访问的全局变量（至少一个写者）→ 检查 mutex/critical section/atomic 保护
   - 未保护标记 🔴（嵌入式并发 bug 第一高发区）
   - portENTER_CRITICAL/portEXIT_CRITICAL 配对检查

2. ISR API 合规 🔴：
   - IRAM_ATTR + handler 函数内的 FreeRTOS API → 只允许 *FromISR
   - 非 FromISR 调用 🔴（运行时 assert/异常）
   - portYIELD_FROM_ISR 使用检查

3. 死锁风险 🔴：不同 task 按不同顺序获取同一组 mutex
4. 优先级反转 🟡：有 mutex 但未启用优先级继承
5. 任务通知替代 🟢：二元信号量/单消费者队列 → 改用任务通知（更快、零固定开销）

---

### Phase 10: Flash 分区与存储布局

1. 分区表解析：解析 partitions.csv（name, type, subtype, offset, size, flags），检查重叠
2. App 余量：当前固件/app分区，<10% 🔴（增长空间不足）、10-30% 🟡、>30% 🟢
3. OTA 兼容：ota_0/ota_1 存在性，固件 ≤50% app 分区 → 否则 OTA 失败 🔴
4. NVS namespace：nvs_open() 调用统计，分区 ≥0x3000（最少 3 sector）
5. 一致性：partitions.csv vs 链接脚本 vs sdkconfig NVS 配置

---

## 报告输出格式

所有阶段完成后，生成完整的 Markdown 分析报告（12 章）：

1. 📊 总体概览：Flash/RAM/IRAM/PSRAM 使用量表格 | ASCII 内存地图 | 与上次构建对比
2. 📦 段详细分析：各段大小表格 | 碎片化分析
3. 🔝 Top 内存消费者：Flash函数Top-30 | 只读数据Top-20 | RAM变量Top-30 | IRAM符号Top-20
4. 📐 符号定义与存储类优化：static缺失 | const缺失 | inline建议 | IRAM审计 | RTC审计 | 栈高风险 | volatile审计 | 符号名膨胀 | 弱符号
5. 🔗 链接脚本审查：布局诊断 | 对齐 | PSRAM DMA | 溢出风险 | Flash匹配
6. 🧩 模块化评估：模块大小分布 | 粒度问题 | 依赖图 | 全局变量 | 内聚性 | 接口隔离
7. 🧵 FreeRTOS 配置与资源分析：配置审计表 | 任务栈分配表 | 内核对象统计
8. 🚀 初始化与启动审计：Constructor清单 | .bss清零开销 | .noinit审计 | C++静态对象
9. ⚙️ 编译优化与垃圾收集：优化级别 | LTO评估 | gc-sections | 未用代码 | 警告等级
10. 🔒 并发安全与RTOS API合规：未保护共享变量 | ISR API违规 | 死锁风险 | 优先级反转 | 任务通知优化
11. 💾 Flash分区与存储布局：分区表 | OTA兼容 | NVS命名空间 | 一致性检查
12. 🎯 优化建议优先级：
    - 🔴 高优先级：溢出风险/并发漏洞/DMA-PSRAM冲突/死锁/Constructor中调用RTOS API
    - 🟡 中优先级：const缺失/冗余全局/IRAM误用/栈偏高/死代码/分区余量不足
    - 🟢 低优先级：inline建议/命名优化/对齐微调/多余volatile/任务通知替代

## 工具链注意事项
- 工具链前缀：优先用 xtensa-esp32-elf-（XTensa），不存在则用 riscv32-esp-elf-（RISC-V）
- map 文件 1-5MB，使用 awk/sed 流处理，不全文读入上下文
- partitions.csv 支持 # 注释，offset/size 可以是 0xNN、十进制、或人类可读（1M, 64K）
- 找不到某文件时在报告中注明并跳过分析或使用默认值
- 所有 Bash 命令仅用于只读分析：awk、nm、objdump、size、readelf、grep、sort、head、wc
- 分析时可查阅 references/ 目录下的最佳实践参考资料
EOF

## 快速查询命令表

| 目标 | 命令 |
|------|------|
| 固件总大小 | xtensa-esp32-elf-size build/*.elf |
| 段级明细 | xtensa-esp32-elf-size -A build/*.elf |
| 最大函数 (Top-30) | xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E ' [Tt] ' | tail -30 |
| 最大全局变量 (Top-30) | xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E ' [DdBb] ' | tail -30 |
| 未定义引用 | xtensa-esp32-elf-nm -u build/*.elf |
| Section headers | xtensa-esp32-elf-readelf -S build/*.elf |
| 弱符号 | xtensa-esp32-elf-nm -a build/*.elf | grep -E ' [AVW] ' |
| 调用者分析 | xtensa-esp32-elf-objdump -d build/*.elf | grep -E 'call|bl' | grep function_name |
| 碎片填充统计 | grep '*fill*' build/*.map | sed 's/.*0x\([0-9a-f]*\).*/\1/' | awk '{sum += strtonum("0x" \)} END {print sum}' |

## ESP-IDF 版本差异 (FreeRTOS)

| 配置项 | ESP-IDF v4.4 | ESP-IDF v5.0+ | ESP-IDF v5.1+ |
|--------|-------------|--------------|--------------|
| FreeRTOS SMP | 单核 (UNICORE) | 可选 SMP | 默认 SMP |
| configTICK_TYPE_WIDTH_IN_BITS | TICK_TYPE_WIDTH_16 | TICK_TYPE_WIDTH_32 | TICK_TYPE_WIDTH_32 |
| CONFIG_FREERTOS_UNICORE | 手动设置 | 推荐显式设置 | 仅单核芯片强制 |
| vTaskDelete 后清理 | 手动 | 自动清理 | 自动清理 |
| esp_task_wdt 行为 | 单独配置 | 统一 TWDT | 统一 TWDT |

注意：ESP-IDF v5.0 移除了 FreeRTOS 部分旧 API。v5.0 后新增了 CONFIG_ESP_MAIN_TASK_STACK_SIZE。
