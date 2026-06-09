# FreeRTOS 配置参考

## 核心配置 (FreeRTOSConfig.h / sdkconfig)

### configTOTAL_HEAP_SIZE

| 场景 | 建议值 |
|------|--------|
| 8MB PSRAM + 纯静态分配 | 0 (无需 heap) |
| 标准 ESP32 (无 PSRAM) | 70-80% 自由 DRAM |
| ESP32 + PSRAM | 100-200KB 足矣，其余放 PSRAM heap |
| 极端内存受限 | 静态分配所有内核对象，heap = 0 |

计算：自由 DRAM = DRAM 总大小 - .data - .bss
示例：DRAM 328KB - .data 15KB - .bss 50KB = 263KB → configTOTAL_HEAP_SIZE ≈ 200KB

### configMAX_PRIORITIES

- 每级优先级消耗约 40B 内存 (list item)
- 过高 → 浪费 RAM，过低 → 限制扩展
- 建议：实际最大优先级 + 3

### configMINIMAL_STACK_SIZE

| 架构 | 建议值 (字) |
|------|------------|
| ESP32 (XTensa) | 768 |
| ESP32-C3 (RISC-V) | 768 |
| ESP32-S3 (XTensa) | 768 |

- idle task 和定时器 task 使用此栈大小
- 过小 → idle task 栈溢出（系统崩溃）

### configCHECK_FOR_STACK_OVERFLOW

| 值 | 检查方法 | 开销 |
|----|---------|------|
| 0 | 不检查 | 无 |
| 1 | 方法1: 检查栈指针是否在有效范围 | 低 |
| 2 | 方法2: 检查栈尾标记是否被覆盖 | 中 |

- 开发期：设为 2。生产期：设为 0 或 1

### configUSE_TRACE_FACILITY

- 启用后增加 ~4KB 代码和运行时数据
- 仅调试/性能分析时需要
- 生产环境：建议关闭

### configUSE_MUTEX_PRIORITY_INHERITANCE

- **必须启用**：防止优先级反转
- 代价：每次 mutex 操作增加 ~10 指令

### configASSERT

```c
#define configASSERT(x) if (!(x)) { \
    ets_printf("Assert failed: %s %d\n", __FILE__, __LINE__); \
    abort(); \
}
```

- 开发期：启用，定位 API 误用
- 生产期：可注释掉以减小代码体积

### configSUPPORT_STATIC_ALLOCATION

| 值 | 含义 |
|----|------|
| 0 | 仅动态分配 |
| 1 | 支持静态分配（用户提供内存） |

- OTA 场景建议启用（堆碎片化可能导致 xTaskCreate 失败）
- 安全关键系统：必须静态分配

## ESP-IDF 专用配置

### CONFIG_FREERTOS_UNICORE

| 单核 | 行为 |
|------|------|
| 是 | task 只在一个核上运行 |
| 否 | task 可绑定到特定核 (pinnedToCore) |

- ESP32-C3/C6/H2 是单核，强制设为 Y

### CONFIG_FREERTOS_HZ

| 值 | tick 周期 | 用途 |
|----|----------|------|
| 100 | 10ms | 低功耗/省电 |
| 1000 | 1ms | 高精度实时 |
| 100-500 | 2-10ms | 平衡 |

### CONFIG_FREERTOS_MAX_TASK_NAME_LEN

- 过小 → 任务名截断（调试困难），过大 → 每任务多 len 字节

## 内存开销速查表

### 内核对象大小

| 对象 | 大小 | 说明 |
|------|------|------|
| Task | ~200B + 栈 | TCB + 栈空间 |
| Semaphore (Binary) | ~64B | 轻量级同步 |
| Semaphore (Counting) | ~72B | 资源计数 |
| Mutex | ~72B | 含优先级继承 |
| Recursive Mutex | ~84B | 可重入互斥量 |
| Queue (N 个 item) | ~76B + N*elem_size | 支持消息和信号量 |
| Event Group | ~48B + 4B | 最多 24 个事件位 |
| Software Timer | ~56B | 定时器回调 |
| Stream Buffer | ~88B + buf | 流式数据传输 |
| Message Buffer | ~88B + buf | 消息传输 |
| Task Notification | 0 | 任务自带，无需额外开销 |

### 任务栈大小参考

| 任务类型 | 典型栈需求 (字) | 说明 |
|---------|----------------|------|
| Idle Task | 768 | configMINIMAL_STACK_SIZE |
| Timer Task | 1024 | 调度和管理定时器 |
| Main Task (app_main) | 3072-4096 | 启动阶段 |
| Wi-Fi / BT Task | 3072-4608 | 协议栈 |
| Application Task | 768-2048 | 简单业务逻辑 |
| Heavy Compute Task | 2048-4096 | 含较大局部数组 |

## 场景化配置推荐

### 低功耗 IoT 传感器

| 参数 | 值 | 理由 |
|------|----|------|
| configTICK_RATE_HZ | 100 | 减少唤醒次数 |
| configUSE_IDLE_HOOK | 1 | 进入/退出 sleep |
| configUSE_TICKLESS_IDLE | 1 | 自动停止 tick |
| configSUPPORT_STATIC_ALLOCATION | 1 | 避免堆操作 |
| configTOTAL_HEAP_SIZE | 最小必要 | RAM 极度受限 |

### 高实时性音频/电机控制

| 参数 | 值 | 理由 |
|------|----|------|
| configTICK_RATE_HZ | 1000 | 1ms 精确控制 |
| configUSE_PREEMPTION | 1 | 抢占式调度 |
| configUSE_MUTEX_PRIORITY_INHERITANCE | 1 | 防止反转 |
| configCHECK_FOR_STACK_OVERFLOW | 2 | 安全关键 |
| configMINIMAL_STACK_SIZE | 1024 | 充足栈空间 |

### OTA 升级设备

| 参数 | 值 | 理由 |
|------|----|------|
| configSUPPORT_STATIC_ALLOCATION | 1 | OTA 可能堆碎片化 |
| configTOTAL_HEAP_SIZE | 含 OTA 缓存余量 | OTA 需要额外内存 |
| configUSE_TRACE_FACILITY | 0 | 节省空间 |
