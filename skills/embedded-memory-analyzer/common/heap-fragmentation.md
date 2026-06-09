# 堆碎片化与动态分配分析 (通用)

> 完全平台无关的堆分析。平台特定的 PSRAM 堆分离由平台模块处理。

## 1. 堆大小配置评估

### 计算模型

```
自由 RAM = 总 RAM - .data - .bss - .noinit - 栈空间
堆大小 = 动态分配总量 + 碎片余量
```

| 堆占自由 RAM | 风险 |
|-------------|------|
| >85% | 🔴 .bss 和 stack 空间不足 |
| 70-85% | 🟡 需关注 |
| <70% | 🟢 健康 |

```bash
# RAM 段统计
<toolchain>-size -A <elf_file> | grep -E "\.(data|bss|noinit)"
# 总 RAM 从 Memory Configuration 获取
```

## 2. 大块分配检测

### 搜索动态分配调用

```bash
# FreeRTOS
grep -rn "pvPortMalloc\|heap_caps_malloc\|calloc\|malloc" --include="*.c"

# 标准 C (bare-metal)
grep -rn "\bmalloc\b\|\bcalloc\b\|\brealloc\b" --include="*.c"
```

### 风险标记

| 分配大小 | 风险 |
|---------|------|
| >4KB | 🟡 建议评估静态分配 |
| >512B | 🟢 需关注峰值 |
| 周期性 malloc/free | 🟡 碎片风险 |
| 无限循环中的 malloc/free | 🔴 长期运行碎片 |

### 提取大块分配

对每个 `malloc` 调用，尝试提取请求的字节数（从参数上下文推断）。

## 3. 长期运行稳定性

### 周期性分配检测

```bash
# 搜索循环中的 malloc
grep -rn "while\|for.*{" --include="*.c" -A20 | grep "malloc\|pvPortMalloc"
```

- 无限循环中反复 malloc/free → 🔴 碎片累积
- 每次事件分配的临时缓冲区 → 🟡 建议用静态或栈分配

### 最大空闲块监控

检查是否使用了 `heap_caps_get_largest_free_block()` 或等效 API：

```bash
grep -rn "heap_caps_get_largest_free_block\|xPortGetFreeHeapSize" --include="*.c"
```

建议在关键代码路径中监控最大空闲块。

## 4. 静态分配候选识别

### 全局 scope 的 malloc 结果

```bash
# 搜索全局变量被赋值为 malloc 结果
grep -rn "^\w.*=.*malloc\|^\w.*=.*pvPortMalloc" --include="*.c"
```

- 如果分配后永不释放 → 🟢 改用静态数组
- 使用 `xTaskCreateStatic` 替代 `xTaskCreate` → 🟢
- 使用 `xQueueCreateStatic` 替代 `xQueueCreate` → 🟢

### 替代建议

```c
// ❌ 动态分配
static uint8_t *buf;
void init(void) { buf = pvPortMalloc(4096); }

// ✅ 静态分配
static uint8_t buf[4096];
void init(void) { /* buf already allocated */ }
```

## 5. 内存分配器健康检查

```bash
# 堆相关 API 使用
grep -rn "vPortFree\|free\|realloc" --include="*.c"
```

- malloc/free 不配对 → 🟡 内存泄漏
- realloc 频繁使用 → 🟡 碎片高峰（realloc 可能分配新块+拷贝）
- 未检查 malloc 返回值 → 🔴 NULL 返回导致崩溃
