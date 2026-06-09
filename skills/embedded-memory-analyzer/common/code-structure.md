# 代码架构与死代码分析 (通用)

> 合并原 P5 模块化评估 + 原 P8 编译优化/死代码。完全平台无关。

## 1. 编译单元粒度

```bash
find . -name "*.c" -exec wc -l {} + | sort -rn | head -20
```

| 行数 | 风险 |
|------|------|
| >5000 | 🔴 严重过粗 |
| >2000 | 🟡 需拆分 |
| <100 | 🟢 合理（过细检查是否为 stub） |

## 2. 全局变量分布

按目录/模块统计全局变量数量：

```bash
<toolchain>-nm <elf_file> | grep -E ' [DdBb] ' | \
  sed 's/.*\/\([^/]*\)\.o/\1/' | sort | uniq -c | sort -rn | head -20
```

| 每个模块 | 风险 |
|---------|------|
| >30 | 🔴 紧耦合 |
| >15 | 🟡 需审查 |

## 3. 头文件依赖分析

```bash
# 统计 #include 数量
grep -c "^#include" **/*.c 2>/dev/null | sort -t: -k2 -rn | head -20

# 循环依赖检测：include 链深度 >5
```

- 包含但未使用的头文件 → 🟢 冗余依赖

## 4. 模块内聚性

按目录统计内部符号引用率：
- 内聚性 = 内部引用 / (内部引用 + 外部引用)
- <50% → 🟡 模块边界需重新审视

## 5. 接口隔离度

- 模块间直接访问非 public 的内部变量 → 🟡 extern 泄漏
- 头文件中声明但未定义为全局符号的函数 → 死接口

## 6. 优化级别检查

```bash
# Makefile
grep -E "^CFLAGS.*-O" Makefile 2>/dev/null
# CMake
grep -E "CMAKE_C_FLAGS.*-O" CMakeLists.txt 2>/dev/null
```

| 级别 | 适用阶段 | 备注 |
|------|---------|------|
| -O0 | 调试 | 不做优化，最大体积 |
| -Og | 调试 | 优化不影响调试体验 |
| -Os | 生产 | 体积优先（嵌入式推荐） |
| -O2 | 生产 | 速度优先 |

## 7. LTO 评估

```bash
grep -rn "flto\|LTO\|CONFIG_COMPILER_LTO" CMakeLists.txt Makefile sdkconfig 2>/dev/null
```

- 未启用 → 🟡 LTO 可节省 5-15% Flash
- 已启用 → 检查编译兼容性

## 8. --gc-sections 与死代码

```bash
# 被丢弃的段
awk '/Discarded input sections/,/^$/' <map_file> | head -50
# KEEP()/EXTERN() 保留的符号
grep -rn "KEEP\|EXTERN" *.ld 2>/dev/null | head -20
```

### 孤儿函数检测

已定义但无调用者的 public 函数（非 static、非 ISR、非 callback）：

```bash
# 提取定义的全局函数
<toolchain>-nm <elf_file> | grep -E ' [T] ' | awk '{print $3}' > defined.txt
# 提取调用目标
<toolchain>-objdump -d <elf_file> | grep -E 'call|bl' | awk '{print $NF}' | sort -u > called.txt
# diff defined.txt called.txt
```

## 9. 调试符号开销

```bash
<toolchain>-size -A <elf_file> | grep -E "debug_"
```

生产固件建议 strip（`-s` 链接选项）。

## 10. 编译器警告建议

```bash
grep -E "Wall|Wextra|Werror" Makefile CMakeLists.txt 2>/dev/null
```

建议所有编译单元启用：`-Wall -Wextra`
额外推荐：`-Wshadow -Wformat=2 -Wundef`

## 11. -fno-common 兼容性

多个 `.c` 中同名非 static 未初始化全局变量，`-fno-common` 模式下报错。

```bash
grep -rn "int [a-zA-Z_][a-zA-Z0-9_]*;" --include="*.c" | grep -v "static\|extern\|=" | sort | uniq -d
```
