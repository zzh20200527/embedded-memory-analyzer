# FreeRTOS API 合规参考

## 上下文分类

在分析源码时，根据调用位置将 API 调用分为三类：

1. **Task 上下文**：在 task 函数内部调用，调度器已运行
2. **ISR 上下文**：在 IRAM_ATTR 中断处理函数中调用
3. **Startup 上下文**：在 app_main() 之前，由 C/C++ 构造函数调用

## API 使用规则

### Task 上下文可用 API
| API | 返回值 | 说明 |
|-----|--------|------|
| xTaskCreate / xTaskCreateStatic / xTaskCreatePinnedToCore | TaskHandle_t | 创建任务 |
| vTaskDelete | void | 删除任务 |
| vTaskDelay | void | 阻塞指定 tick |
| vTaskDelayUntil | void | 精确周期延迟 |
| xSemaphoreTake / xSemaphoreGive | BaseType_t | 信号量/互斥量 |
| xQueueSend / xQueueReceive | BaseType_t | 队列操作 |
| xEventGroupWaitBits / xEventGroupSetBits | EventBits_t | 事件组 |
| xTimerCreate / xTimerStart | TimerHandle_t | 软件定时器 |
| pvPortMalloc / vPortFree | void* | 动态内存分配 |
| printf / ESP_LOGI | int/void | 日志输出 |

### ISR 上下文仅限 *FromISR API
| API | 说明 |
|-----|------|
| xSemaphoreGiveFromISR | ISR 中释放信号量 |
| xQueueSendFromISR / xQueueSendToBackFromISR / xQueueSendToFrontFromISR | ISR 中发送队列 |
| xQueueReceiveFromISR | ISR 中接收队列 |
| xEventGroupSetBitsFromISR | ISR 中设置事件位 |
| vTaskNotifyGiveFromISR | ISR 中发送任务通知 |
| vTaskNotifyFromISR | ISR 中发送任务通知(带值) |
| portYIELD_FROM_ISR | ISR 退出时请求上下文切换 |
| portSET_INTERRUPT_MASK / portCLEAR_INTERRUPT_MASK | 中断屏蔽 |

**重要**：所有 ISR API 要求调用函数本身在 IRAM 中（IRAM_ATTR），否则 Flash cache miss 时不可执行。

### ISR 上下文禁止使用
| API | 后果 |
|-----|------|
| xSemaphoreTake | 运行时 assert 失败 |
| xQueueSend (非 FromISR) | 运行时 crash |
| vTaskDelay | assert 失败 |
| pvPortMalloc | 不安全，非线程安全 |
| printf / ESP_LOGI | 可能死锁 (mutex) |
| xTaskCreate | panic |

### Startup 上下文 (app_main 之前) API
| 阶段 | 可用操作 |
|------|---------|
| C init (init_array) | 一般不要调用任何 FreeRTOS API |
| ESP-IDF startup | 部分硬件初始化可用 |
| app_main 开始 | 此时调度器已运行，完全可用 |

**.init_array/ctors 中调用 FreeRTOS API → 🔴 未定义行为（调度器未启动）**

## 常见违规模式

### 模式 1：ISR 中调用非 FromISR API
```c
void IRAM_ATTR gpio_isr(void *arg) {
    // ❌ 错误
    xSemaphoreGive(sem);

    // ✅ 正确
    BaseType_t higher_prio_woken = pdFALSE;
    xSemaphoreGiveFromISR(sem, &higher_prio_woken);
    portYIELD_FROM_ISR(higher_prio_woken);
}
```

### 模式 2：constructor 中创建内核对象
```c
// ❌ 错误：在 app_main 之前运行
static SemaphoreHandle_t sem = xSemaphoreCreateBinary();

// ✅ 正确：在 app_main 中创建
static SemaphoreHandle_t sem;
void app_main(void) { sem = xSemaphoreCreateBinary(); }
```

### 模式 3：缺失 portYIELD_FROM_ISR
```c
void IRAM_ATTR isr(void *arg) {
    BaseType_t higher_prio_woken = pdFALSE;
    xQueueSendFromISR(queue, &data, &higher_prio_woken);
    portYIELD_FROM_ISR(higher_prio_woken);  // ← 必须
}
```

### 模式 4：ISR 中调用 printf/ESP_LOGI
```c
void IRAM_ATTR isr(void *arg) {
    // ❌ printf 内部用 mutex → 死锁
    printf("interrupt occurred\n");
    // ✅ ISR 日志使用 ets_printf (无锁)
    ets_printf("interrupt occurred\n");
}
```

## 临界区 API

### 单核 (ESP32 默认)
```c
taskENTER_CRITICAL();   // 关闭调度中断
// 临界区代码
taskEXIT_CRITICAL();    // 恢复中断
```

### 多核 (ESP32 双核 / ESP32-S3)
```c
taskENTER_CRITICAL(&spinlock);   // 自旋锁保护
taskEXIT_CRITICAL(&spinlock);
```

### ISR
```c
void IRAM_ATTR isr(void *arg) {
    portENTER_CRITICAL_ISR(&spinlock);
    // 临界区代码
    portEXIT_CRITICAL_ISR(&spinlock);
}
```

**portENTER_CRITICAL / portEXIT_CRITICAL 必须配对**，不配对会导致中断永久关闭。

## 内存泄漏检测

### create/delete 配对检查
| 创建 API | 销毁 API | 检查要点 |
|---------|---------|---------|
| xSemaphoreCreateBinary | vSemaphoreDelete | 每 create 应有对应 delete |
| xQueueCreate | vQueueDelete | 长期不用的队列应删除 |
| xTaskCreate | vTaskDelete | 单次任务应自行删除 |
| pvPortMalloc | vPortFree | malloc/free 应配对 |
| xEventGroupCreate | vEventGroupDelete | 事件组 |
| xTimerCreate | xTimerDelete | 软件定时器 |

## ESP-IDF 额外 API 注意事项

| ESP-IDF API | 可在 ISR 使用 | 说明 |
|------------|---------------|------|
| esp_timer_isr_dispatch | 是 | 定时器 ISR 派发 |
| esp_intr_alloc | 否 | 需在 task 中调用 |
| esp_event_post | 否 | 需在 task 中调用 |
| esp_now_send | 否 | Wi-Fi 函数需 task 上下文 |
| nvs_open / nvs_commit | 否 | NVS Flash 操作需 task 上下文 |
| spi_device_transmit | 否 | SPI 操作不可在 ISR |
| i2c_master_* | 否 | I2C 操作不可在 ISR |
| esp_ble_* | 否 | BLE 栈不在 IRAM |
