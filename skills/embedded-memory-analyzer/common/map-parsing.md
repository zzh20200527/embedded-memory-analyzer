# 通用 Map 文件解析

## 前提

本模块使用 `.elf` 优先方案（通过 `nm`/`size`/`objdump`）结合 `.map` 文件流式解析。平台特定的段名映射和地址范围由 `platforms/<name>/map-parsing.md` 提供。

## 通用解析步骤

### 1. 段汇总

```bash
# 首选：从 ELF 获取
<toolchain>-size -A <elf_file>

# 备选：从 map 文件解析 (GNU ld 输出)
awk '/^Memory Configuration/,/^Linker script/' <map_file> | head -60
```

段分类：
- **代码段**: `.text`, `.text.*` — 总 Flash 占用
- **只读数据**: `.rodata`, `.rodata.*`, `.constdata` — Flash 占用
- **初始化数据**: `.data`, `.data.*` — RAM 占用（Flash 中有影子副本）
- **未初始化数据**: `.bss`, `.bss.*` — RAM 占用
- **特殊段**: `.noinit`, `.init_array`, `.fini_array` — 见启动分析

### 2. Top-N 符号排序

```bash
# 最大代码符号 Top-30
<toolchain>-nm --size-sort --radix=d <elf_file> | grep -E ' [Tt] ' | tail -30

# 最大 RAM 符号 Top-30 (.data + .bss)
<toolchain>-nm --size-sort --radix=d <elf_file> | grep -E ' [DdBb] ' | tail -30

# 最大只读数据 Top-20
<toolchain>-nm --size-sort --radix=d <elf_file> | grep -E ' [Rr] ' | tail -20
```

### 3. *fill* 碎片统计

```bash
grep '\*fill\*' <map_file> | \
  sed 's/.*0x\([0-9a-f]*\)[[:space:]]*$/\1/' | \
  awk '{sum += strtonum("0x" $0)} END {printf "Total fill: %d bytes\n", sum}'
```

### 4. 未定义引用

```bash
<toolchain>-nm -u <elf_file> | wc -l  # 统计数
<toolchain>-nm -u <elf_file> | head -20  # 前 20 个
```

### 5. 历史对比（如有 last-summary.json）

加载上次分析摘要，计算：
- Flash/RAM/IRAM 总量变化
- 各段增减量
- 新增/膨胀最快的 Top-10 符号
- 消失/缩小的 Top-10 符号

### 6. 保存摘要

将当前分析结果写入 `last-summary.json`：
```json
{
  "flash_total": <int>,
  "ram_total": <int>,
  "sections": {"text": <int>, "rodata": <int>, "data": <int>, "bss": <int>, ...},
  "top_symbols": {"text": [...], "ram": [...], "rodata": [...]},
  "timestamp": "<ISO8601>",
  "platform": "<platform_name>",
  "platform_variant": "<sub_family>"
}
```
