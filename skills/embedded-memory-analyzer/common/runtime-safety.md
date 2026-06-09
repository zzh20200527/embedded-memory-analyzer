# 运行时安全与稳定性 (通用)

> 合并原 P9 并发安全 + 原 P16 看门狗通用部分。平台特定 WDT 类型由 `platforms/<name>/watchdog.md` 处理。

---

## 一、并发安全

### 1. 共享数据保护 🔴

**规则**：≥2 task/ISR 访问的全局变量（至少一个写者），必须通过 mutex/critical section/atomic 保护。

```bash
# 提取全局变量
<toolchain>-nm <elf_file> | grep -E ' [DdBb] ' | awk '{print $3}' > global_vars.txt
# 对每个变量搜索源码中的访问点
# 如果 ≥2 个不同上下文中访问 → 检查保护机制
```

未保护的共享变量 → 🔴 嵌入式并发 bug 第一高发区。

### 2. Critical Section 配对

```bash
grep -rn "portENTER_CRITICAL\|taskENTER_CRITICAL\|taskEXIT_CRITICAL\|portEXIT_CRITICAL" --include="*.c"
```

每个 ENTER 必须有配对 EXIT。不配对 → 中断永久关闭 → 🔴。

### 3. ISR API 合规 🔴

| ISR 中允许 | ISR 中禁止 |
|-----------|-----------|
| `xSemaphoreGiveFromISR` | `xSemaphoreTake` |
| `xQueueSendFromISR` / `xQueueReceiveFromISR` | `xQueueSend` / `xQueueReceive` (非 FromISR) |
| `vTaskNotifyGiveFromISR` | `vTaskDelay` |
| `portYIELD_FROM_ISR` | `pvPortMalloc` / `vPortFree` |
| `portENTER_CRITICAL_ISR` | `printf` / `ESP_LOGI` (死锁) |

```bash
grep -rn "ISR\|isr\|_irq\|_handler\|IRQHandler" --include="*.c" -A20 | \
  grep -E "xSemaphoreTake[^F]|xQueueSend[^F]|xQueueReceive[^F]|vTaskDelay|pvPortMalloc|printf"
```

### 4. portYIELD_FROM_ISR 缺失 🔴

```c
// ✅ 正确模式
BaseType_t woken = pdFALSE;
xQueueSendFromISR(queue, &data, &woken);
portYIELD_FROM_ISR(woken);  // ← 必须
```

缺失 → 高优先级任务得不到调度。

### 5. 死锁风险 🔴

**规则**：不同 task 按不同顺序获取同一组 mutex → 死锁。

```bash
grep -rn "xSemaphoreTake\|xMutexTake" --include="*.c"
```

对每对 mutex (A, B)：
- Task1: lock(A) → lock(B)，Task2: lock(B) → lock(A) → 🔴

### 6. 优先级反转 🟡

有 mutex 但未启用优先级继承 (`configUSE_MUTEX_PRIORITY_INHERITANCE` = 0) → 🟡

### 7. 任务通知替代 🟢

二元信号量/单消费者队列 → 改用 TaskNotify（更快，零固定开销）。

```bash
grep -rn "xSemaphoreCreateBinary\|vSemaphoreCreateBinary" --include="*.c"
```

---

## 二、内存泄漏检测

### create/delete 配对

| 创建 API | 销毁 API | 风险 |
|---------|---------|------|
| xSemaphoreCreate* | vSemaphoreDelete | 不配对 🟡 |
| xQueueCreate* | vQueueDelete | 不配对 🟡 |
| xTaskCreate* | vTaskDelete | 不配对 🟡 |
| pvPortMalloc | vPortFree | 不配对 🟡 |
| xEventGroupCreate | vEventGroupDelete | 不配对 🟡 |
| xTimerCreate | xTimerDelete | 不配对 🟡 |
| xStreamBufferCreate* | vStreamBufferDelete | 不配对 🟡 |

```bash
# 创建/销毁计数对比
grep -rnc "xSemaphoreCreate\|xQueueCreate\|xTaskCreate\|pvPortMalloc" --include="*.c"
grep -rnc "vSemaphoreDelete\|vQueueDelete\|vTaskDelete\|vPortFree" --include="*.c"
```

---

## 三、双核 SMP 分析

> 仅当 `platform.md` 中 "双核" 能力 = Yes 时执行（ESP32/S3、STM32H7、STM32WB 等）。

1. **核心绑定合理性**：CPU0 运行协议栈+中断，CPU1 运行业务逻辑
2. **自旋锁争用**：`spinlock_t` 临界区大小 → 长时间持有影响另一核实时性
3. **跨核数据共享**：建议用 atomic 操作替代临界区
4. **ISR 核心分配**：高频 ISR 绑定到 CPU1，避免干扰 CPU0 定时中断
5. **Cache 一致性**：双核访问同一 DRAM 变量 → cache line bouncing → 建议 cache line 对齐 (32B)

---

## 四、看门狗审计（通用部分）

> 平台特定 WDT 检查见 `platforms/<name>/watchdog.md`

### 通用检查项

**任务饿死风险**：
- 被高优先级任务长期抢占的低优先级任务 → 🟡
- 同优先级是否使用时间片轮转（`configUSE_TIME_SLICING`）

**长路径检测**：
- 无 `vTaskDelay()` 或 `taskYIELD()` 的长循环 → 🟡
- 阻塞 I/O 等待（SPI/I2C/UART）→ 🟡
- ISR 中耗时操作（复杂计算、外设轮询）→ 🔴

**ISR 死锁风险**：
- ISR 中 `printf`/`ESP_LOGI` → 内部 mutex → 🔴 死锁
- ISR 中 SPI/I2C 阻塞通信 → 🟡

```bash
grep -rn "IRAM_ATTR\|__attribute__.*interrupt" --include="*.c" -A15 | \
  grep -E "printf|ESP_LOG|spi_device|i2c_master"
```

**Panic/HardFault 处理**：
- 检查是否定义了 panic handler / HardFault_Handler
- 建议保留足够栈空间用于 crash dump
