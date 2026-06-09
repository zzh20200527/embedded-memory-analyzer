# ESP32 FreeRTOS 配置分析

## ESP-IDF FreeRTOS 变体

ESP-IDF 使用定制版 FreeRTOS，配置宏有 `CONFIG_FREERTOS_*` 前缀（通过 Kconfig 生成），与标准 `FreeRTOSConfig.h` 中的 `config*` 宏同时存在。优先分析 `sdkconfig` 中的 `CONFIG_FREERTOS_*`。

## 配置审计表

| 配置项 (sdkconfig) | FreeRTOSConfig.h 对应 | 检查内容 | 建议值 |
|---------------------|----------------------|---------|--------|
| CONFIG_FREERTOS_TOTAL_HEAP_SIZE | configTOTAL_HEAP_SIZE | vs 自由 DRAM | 70-80% 自由 DRAM |
| CONFIG_FREERTOS_MAX_PRIORITIES | configMAX_PRIORITIES | vs 实际最大优先级 | 实际最大 + 3 |
| CONFIG_FREERTOS_MAX_TASK_NAME_LEN | configMAX_TASK_NAME_LEN | vs 实际最长名 | 实际最长 + 1 |
| CONFIG_FREERTOS_MINIMAL_STACK_SIZE | configMINIMAL_STACK_SIZE | 是否合理 | ≥ 768 |
| CONFIG_FREERTOS_CHECK_FOR_STACK_OVERFLOW | configCHECK_FOR_STACK_OVERFLOW | 当前值 | 建议设为 2 |
| N/A (需检查 FreeRTOSConfig.h) | configASSERT | 是否定义 | 强烈建议定义 |
| CONFIG_FREERTOS_MUTEX_PRIORITY_INHERITANCE | configUSE_MUTEX_PRIORITY_INHERITANCE | 是否启用 | 必须启用 |
| CONFIG_FREERTOS_TRACE_FACILITY | configUSE_TRACE_FACILITY | 是否启用 | 无需则关闭（省 ~4KB） |
| CONFIG_FREERTOS_IDLE_HOOK | configUSE_IDLE_HOOK | 是否启用 | 无需则关闭 |
| CONFIG_FREERTOS_TICK_HOOK | configUSE_TICK_HOOK | 是否启用 | 无需则关闭 |
| CONFIG_FREERTOS_SUPPORT_STATIC_ALLOCATION | configSUPPORT_STATIC_ALLOCATION | 是否启用 | OTA 场景建议启用 |
| CONFIG_FREERTOS_HZ | configTICK_RATE_HZ | Tick 周期 | 100=低功耗, 1000=高实时 |
| CONFIG_FREERTOS_USE_PREEMPTION | configUSE_PREEMPTION | 抢占式调度 | 实时系统应启用 |
| CONFIG_FREERTOS_USE_TICKLESS_IDLE | configUSE_TICKLESS_IDLE | Tickless 模式 | 低功耗设备建议启用 |
| CONFIG_ESP_MAIN_TASK_STACK_SIZE | N/A (ESP-IDF 独有) | app_main 栈 | ≥ 3072 |

## ESP-IDF 专用配置

### CONFIG_FREERTOS_UNICORE

| 值 | 行为 | 影响 |
|----|------|------|
| y | 单核运行 | ESP32-C3/C6/H2 强制设为 y |
| n | 双核 SMP | 仅 ESP32/S3，需 Phase 9 §6 双核分析 |

### CONFIG_FREERTOS_HZ 选择

| 值 | tick 周期 | 适用场景 |
|----|----------|---------|
| 100 | 10ms | 低功耗传感器 |
| 1000 | 1ms | 高精度实时控制 |
| 200-500 | 2-5ms | 通用平衡 |

### ESP-IDF v4.4 → v5.0+ 差异

| 配置项 | v4.4 | v5.0+ | v5.1+ |
|--------|------|-------|-------|
| FreeRTOS SMP | 单核 | 可选 SMP | 默认 SMP |
| configTICK_TYPE_WIDTH_IN_BITS | 16 | 32 | 32 |
| vTaskDelete 清理 | 手动 | 自动 | 自动 |
| esp_task_wdt | 单独配置 | 统一 TWDT | 统一 TWDT |
