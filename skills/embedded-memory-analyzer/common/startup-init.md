# 初始化与启动审计 (通用)

> 本模块执行平台无关的启动审计。平台特定的 noinit 行为和 RTC 初始化由平台模块处理。

## 1. Constructor 审计 🔴

### 提取 .init_array/.ctors

```bash
# 提取 .init_array 函数
<toolchain>-objdump -j .init_array -s <elf_file> 2>/dev/null | head -30

# 或从 map 文件提取
awk '/\.init_array/,/^\./' <map_file> | grep -E '0x[0-9a-f]+[[:space:]]+0x[0-9a-f]+' | head -20
```

### 风险标记

Constructor 中调用 RTOS API → 🔴 **调度器未启动，panic 风险**。

```bash
# 提取 .init_array 函数列表
<toolchain>-objdump -t <elf_file> | grep init_array

# 对每个函数，检查是否调用了 FreeRTOS API
```

Constructor 中的安全操作：
- ✅ 全局数据初始化
- ❌ `xTaskCreate`、`xSemaphoreCreate`、`vTaskDelay` 等
- ❌ 任何依赖调度器运行的操作
- ❌ I/O 操作（printf/ESP_LOGI 需要锁）

### 启动延迟评估

估算所有 constructor 的总代码大小 → 评估启动延迟。

## 2. .bss 清零开销

```bash
# .bss 段大小
<toolchain>-size -A <elf_file> | grep '\.bss'
```

- .bss 总量 >1KB → 🟡 建议评估 `.noinit` 可行性
- 启动时 memset 耗时与 .bss 大小成正比

### .noinit 候选

以下变量应考虑 `.noinit`：
- 初始化后立即被重写的变量
- 不需要声明时清空的变量
- 大缓冲区（网络栈、文件系统缓存）

## 3. .noinit 审计

### 热重启安全

```bash
# 提取 .noinit 符号
<toolchain>-nm <elf_file> | grep noinit | head -20
```

- `.noinit` 变量在热重启（看门狗复位）后保留原值
- 检查 `.noinit` 变量是否正确重新初始化 → 否则使用脏数据 🔴
- 应放在 `.bss` 但在 `.noinit` 的变量 → 🟡（热重启不会重置）

### 错误使用检测

搜索源码中 `__attribute__((section(".noinit")))` 并检查：
- 变量在首次初始化前是否被读取？
- 热重启路径中是否有重初始化逻辑？

## 4. 启动路径检查

通用启动路径分析：

```
Reset Vector
  → .data 段复制 (Flash → RAM)
  → .bss 段清零
  → .init_array / .ctors 执行
  → C++ 静态对象构造 (如适用)
  → main() / app_main()
    → RTOS 初始化
    → 调度器启动
```

标记：
- Constructor 中调用 RTOS API 🔴
- 初始化顺序依赖（Constructor A 依赖 Constructor B 已执行）→ 🟡
- 长时间初始化路径 → 🟡（影响启动时间，可能触发看门狗）
