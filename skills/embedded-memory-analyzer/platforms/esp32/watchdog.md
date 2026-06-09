# ESP32 看门狗与系统稳定性

## ESP32 看门狗架构

ESP32 有两个独立看门狗：

| 看门狗 | 触发对象 | 配置宏 | 典型超时 |
|--------|---------|--------|---------|
| TWDT (Task WDT) | 空闲任务不运行 | CONFIG_ESP_TASK_WDT_TIMEOUT_S | 5s |
| IWDT (Interrupt WDT) | ISR 执行超时 | CONFIG_ESP_INT_WDT_TIMEOUT_MS | 300ms |

## TWDT (Task 看门狗) 分析

### 配置检查

```bash
grep -E "CONFIG_ESP_TASK_WDT" sdkconfig
```

### 触发风险检测

搜索以下可能导致 TWDT 超时的代码模式：

1. **长循环无 yield** 🔴：循环中无 `vTaskDelay()` 或 `taskYIELD()`
2. **阻塞 I/O** 🟡：长时间等待外设（SPI/I2C/UART）
3. **复杂计算** 🟡：耗时计算未拆分
4. **关键任务未喂狗** 🟡：未调用 `esp_task_wdt_reset()`

```bash
# 检查是否有 esp_task_wdt 相关调用
grep -rn "esp_task_wdt" main/ components/ --include="*.c"
grep -rn "vTaskDelay\|vTaskDelayUntil" main/ components/ --include="*.c" | wc -l
```

## IWDT (中断看门狗) 分析

### 配置检查

```bash
grep -E "CONFIG_ESP_INT_WDT" sdkconfig
```

### ISR 执行时间风险 🔴

- ISR 中调用 `printf`/`ESP_LOGI` → 隐式锁等待 → 可能触发 IWDT 🔴
- ISR 中循环/等待路径 → 分析最坏执行时间
- ISR 中的 SPI/I2C 通信 → 🟡

```bash
# 检查 ISR 中的 printf/ESP_LOGI（可能死锁）
grep -rn "IRAM_ATTR" main/ components/ --include="*.c" -A5 | grep -E "printf|ESP_LOG"
```

## 任务饿死分析

### 优先级跨度

- 检查最高与最低优先级任务的跨度
- 被高优先级任务长期抢占的低优先级任务 → 🟡
- 同优先级任务是否使用时间片轮转（`configUSE_TIME_SLICING`）

### 优先级继承

- `configUSE_MUTEX_PRIORITY_INHERITANCE` 必须启用 → 否则低优先级持有 mutex 时被中优先级饿死 🔴

## Panic / Guru Meditation 处理

```bash
# 检查 panic 处理器配置
grep -E "CONFIG_ESP_SYSTEM_PANIC" sdkconfig
```

- `CONFIG_ESP_SYSTEM_PANIC_PRINT_BACKTRACE` 建议启用 → 🟢
- 建议保留足够堆栈空间用于 panic dump 输出
- 检查是否有自定义 panic 处理器（`esp_set_appstore`/`esp_panic_handler`）
