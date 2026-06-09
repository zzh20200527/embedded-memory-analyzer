# 内存属性优化 (通用)

> 合并原 P3 存储类优化 + 原 P13 Struct 对齐。覆盖数据与代码的存放位置和排列效率。

---

## 一、C 存储类审计

### 1. 缺 static

**规则**：全局符号仅在单个 `.c` 中被引用 → 应加 `static`。

```bash
<toolchain>-nm <elf_file> | grep -E ' [TDBC] ' > global_symbols.txt
# 对每个符号，检查跨文件引用 → 单文件引用则标记 🟡
```

效益：减小符号表 (`.symtab`/`.strtab`)，加速链接，允许 `--gc-sections` 更积极裁剪。

### 2. 缺 const

**规则**：`.data` 段中从未被写入的变量 → 应加 `const` 移入 `.rodata`（Flash）。

```bash
<toolchain>-nm <elf_file> | grep -E ' [Dd] ' > data_symbols.txt
# 对比源码中的写操作 → 无写操作则标记 🟡
```

效益：每个 const 变量节省 RAM（Flash 远大于 RAM）。

### 3. 应 inline

**规则**：≤20 字节且被调用 >5 次的小函数 → 建议 `static inline`。

```bash
<toolchain>-objdump -d <elf_file> | \
  awk '/^[0-9a-f]+ <[^>]+>:/{n=$0; getline; print length($0), n}' | sort -n | head -30
```

效益：消除 call/return 开销。风险：过度 inline → `.text` 膨胀。

### 4. 头文件缺 extern

**规则**：`.h` 中 `int foo;` → 每个包含的 `.c` 重复定义。

```bash
grep -rn "^[a-zA-Z_][a-zA-Z0-9_]* [a-zA-Z_][a-zA-Z0-9_]*;" --include="*.h" | \
  grep -v "extern\|static\|typedef\|return\|sizeof\|if\|for\|while"
```

### 5. volatile 审计

**缺 volatile 🔴**：ISR 和 task 间共享的全局变量未标记 volatile → 编译器可能优化掉更新。

```bash
grep -rn "IRAM_ATTR\|__attribute__.*interrupt" --include="*.c" -A20 | \
  grep -E "^\s+[a-zA-Z_].*\s*="
```

**多余 volatile 🟢**：不必要的 volatile 阻止优化，增加体积和访问延迟。

### 6. 符号冲突

```bash
# 同名 static 符号跨编译单元
<toolchain>-nm <elf_file> | grep -E ' [tT] ' | awk '{print $3}' | sort | uniq -d

# 弱符号覆盖检测
<toolchain>-nm -a <elf_file> | grep -E ' [AVW] '

# 符号名膨胀 (>50 字符，C++ name mangling 主因)
<toolchain>-nm <elf_file> | awk '{print $3}' | awk 'length>50' | wc -l
```

### 7. --gc-sections 风险

关键代码/数据缺少 `__attribute__((used))` 或 `KEEP()` → 可能被丢弃。

```bash
awk '/Discarded input sections/,/^$/' <map_file> | head -50
```

---

## 二、Struct 对齐优化

### 8. 对齐规则速查

| 类型 | 对齐 |
|------|------|
| uint8_t / char / bool | 1 |
| uint16_t / short | 2 |
| uint32_t / float / pointer (32-bit) | 4 |
| uint64_t / double / pointer (64-bit) | 8 |
| struct | 最宽成员的对齐 |

### 9. 可疑 struct 搜索

扫描 `uint8_t + uint32_t` 等混合成员排列的 struct：

```bash
grep -rn "struct\|typedef struct" --include="*.h" --include="*.c" | head -50
```

**经典浪费模式**：
```c
// ❌ 12 字节（填充 6）→ 浪费 50%
struct { uint8_t a; uint32_t b; uint8_t c; };
// ✅ 8 字节（填充 2）
struct { uint32_t b; uint8_t a; uint8_t c; };
```

### 10. 填充浪费评估

对 `.data` + `.bss` 中用量大的 struct，从 P2 最大 RAM 符号中筛选：

| 浪费比例 | 风险 |
|---------|------|
| >40% | 🔴 严重浪费 |
| >20% | 🟡 建议重排 |
| 累计 >2KB | 🔴 |
| 累计 >500B | 🟡 |

### 11. __attribute__((packed)) 审计

```bash
grep -rn "packed" --include="*.h" --include="*.c" | head -20
```

- 频繁访问 + packed → 🟡 字节级非对齐访问降低性能
- ARM Cortex-M0 上非对齐访问 → Hard Fault 🔴
- 仅在硬件寄存器映射、协议包头等场景使用 packed

### 12. enum 大小

```bash
grep -rn "enum" --include="*.h" -A10 | grep -E "=.*0x[0-9a-fA-F]{4,}"
```

编译器可能用 `int` 存储小值域 enum → 使用 `-fshort-enums` 压缩。

---

## 三、平台特定属性审计

> 由 `platforms/<name>/platform.md` 提供属性宏列表

通用检查逻辑：
- 快速内存（IRAM/CCM/ITCM）中非 ISR/非关键路径的函数 → 🟡 浪费宝贵空间
- ISR 函数不在快速内存中 → 🔴 不可控延迟
- 睡眠保留内存（RTC/备份域 SRAM）中不必要的变量 → 🟢 可释放
- 需要睡眠保留但未标记的变量 → 🔴 深度睡眠数据丢失
