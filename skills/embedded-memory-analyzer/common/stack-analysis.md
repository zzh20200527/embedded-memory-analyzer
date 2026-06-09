# 栈溢出风险分析 (通用)

> 完全平台无关的栈分析。任务栈审计结合 RTOS 配置。

## 1. 大局部变量检测

### 局部数组

```bash
# 搜索 >512B 的局部数组
grep -rn "uint8_t.*\[.*\].*;" --include="*.c" | grep -E "\[(5[1-9][2-9]|[6-9][0-9]{2}|[0-9]{4,})\\]"

# 搜索 >1KB 的局部数组
grep -rn "char.*\[.*\].*;" --include="*.c" | grep -E "\[(10[2-9][4-9]|1[1-9][0-9]{2}|[2-9][0-9]{3}|[0-9]{5,})\\]"
```

### VLA (可变长数组)

```bash
grep -rn "\[.*[a-zA-Z].*\].*;" --include="*.c" | grep -v "static\|const\|extern"
```

VLA 在栈上动态分配 → 编译期不可预测栈使用 → 🔴 高风险。

### 递归调用

```bash
# 搜索递归
grep -rn "^[a-zA-Z_].*(" --include="*.c" | while read line; do
  func=$(echo "$line" | sed 's/(.*//')
  grep -rn "\b$func\b" --include="*.c" | grep -v "^$line" | head -3
done
```

递归深度不可控 → 🔴 栈溢出风险。

## 2. 任务栈审计

### 提取任务创建信息

```bash
# FreeRTOS 任务创建
grep -rn "xTaskCreate\|xTaskCreateStatic\|xTaskCreatePinnedToCore" --include="*.c"

# ThreadX 任务创建
grep -rn "tx_thread_create" --include="*.c"
```

提取每个任务的：
- 任务名
- 栈大小（字或字节）
- 优先级
- 核心绑定（如适用）

### 栈帧估算

对每个任务函数，估算栈帧：
- 局部变量总大小
- 调用链深度 × 每层栈帧
- ISR 也可能使用任务栈（取决于平台）

```bash
# 检查任务函数中的局部变量
grep -rn "void task_\|void vTask\|void app_main" --include="*.c" -A30 | \
  grep -E "int|char|float|uint|struct" | head -30
```

### 风险标记

| 条件 | 风险 |
|------|------|
| 栈 < configMINIMAL_STACK_SIZE | 🔴 必然溢出 |
| 栈 = 2048 / 4096 | 🟡 可能是默认值未评估 |
| 栈 > 8192 | 🟡 检查是否真的需要 |
| 估算栈帧 > 声明的 70% | 🟡 余量不足 |
| 估算栈帧 > 声明的 100% | 🔴 溢出 |

## 3. ISR 栈使用

### 共享栈风险

许多平台 ISR 使用 task 栈而非独立中断栈：
- ARM Cortex-M: MSP（主栈指针）用于 Handler 模式
- ESP32 XTensa: 中断使用被中断 task 的栈
- 高优先级 ISR 可能嵌套

### 检查

```bash
# ISR 函数中的局部变量
grep -rn "IRAM_ATTR\|ISR\|isr_handler\|IRQHandler" --include="*.c" -A15 | \
  grep -E "int|char|float|uint" | head -20
```

建议 ISR 中局部变量总量控制在 256B 以内。

## 4. 主栈 (MSP / boot_stack)

```bash
# 从链接脚本提取主栈配置
grep -rn "_estack\|__stack\|Stack_Size\|_Min_Stack_Size" *.ld startup_*.s 2>/dev/null
```

启动栈在初始化阶段使用，需容纳 .init_array 所有函数的栈帧之和。

## 5. 栈溢出检测建议

| 机制 | 适用平台 | 说明 |
|------|---------|------|
| configCHECK_FOR_STACK_OVERFLOW=2 | FreeRTOS | 栈尾 canary 检查 |
| MPU Region | ARM Cortex-M3+ | 硬件栈保护 |
| Stack Canary | 通用 | 编译器 -fstack-protector |
| Watermark | FreeRTOS | uxTaskGetStackHighWaterMark() |
| Static Analysis | 所有 | 本文的局部变量+调用链分析 |
