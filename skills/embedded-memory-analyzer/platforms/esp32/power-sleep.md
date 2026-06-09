# ESP32 功耗与睡眠分析

## 低功耗模式层级

| 模式 | 唤醒方式 | RTC 内存保留 | 典型功耗 |
|------|---------|-------------|---------|
| Active | N/A | N/A | 20-200mA |
| Modem-sleep | 定时器/GPIO | DRAM 保留 | 3-20mA |
| Light-sleep | 定时器/GPIO | DRAM 保留 | 0.8mA |
| Deep-sleep | 定时器/GPIO/触摸 | 仅 RTC | 5-10µA |
| Hibernation | 仅 GPIO | 无 | 2.5µA |

## RTC 内存分析

### RTC SLOW (0x50000000, 8KB)

- 深度睡眠期间唯一可保留数据的区域
- 统计 `.rtc.data` + `.rtc.bss` 使用量
- 使用率 >90% → 🟡 深度睡眠数据处理能力受限
- 使用率 >75% → 🟢 需关注增长

```bash
# 从 ELF 获取 RTC 段大小
xtensa-esp32-elf-size -A build/*.elf | grep -E '\.rtc\.(data|bss)'
```

### RTC FAST (0x400C0000, 8KB)

- 仅 ESP32/S2/S3 支持
- 存储 `.rtc.text` 唤醒代码
- 唤醒代码过大 → 影响唤醒延迟

```bash
xtensa-esp32-elf-size -A build/*.elf | grep -E '\.rtc\.text'
```

### RTC_DATA_ATTR / RTC_NOINIT_ATTR 审计

- `RTC_DATA_ATTR`: 深度睡眠保留，启动时重新初始化
- `RTC_NOINIT_ATTR`: 深度睡眠保留，热启动不清零（看门狗重启保留）
- 检查不必要使用 RTC_ATTR 的变量 → 🟢 可释放 RTC 空间
- 检查需要保留但未用 RTC_ATTR 的变量 → 🔴 深度睡眠数据丢失

## PSRAM 深度睡眠 🔴

- PSRAM 在深度睡眠期间**自动掉电**，所有数据丢失
- 标记 PSRAM 中存放的变量（`.ext_ram.bss`、`.ext_ram.data`）
- 需要睡眠保留的数据**必须**在 DRAM 或 RTC SLOW 中

```bash
# 检查 PSRAM 段中的变量
xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep -E 'ext_ram'
```

## Tickless 空闲优化

| 配置 | 值 | 建议 |
|------|----|------|
| CONFIG_FREERTOS_USE_TICKLESS_IDLE | y/n | 低功耗设备建议启用 |
| CONFIG_FREERTOS_HZ | 100-1000 | 降低 tick 率减少唤醒次数 |

- `CONFIG_FREERTOS_USE_TICKLESS_IDLE` 未启用 → 🟡 空闲时持续唤醒，增加功耗
- `CONFIG_FREERTOS_HZ` 过高 → 🟡 更多上下文切换，更多功耗
- 不必要的定时器任务 → 🟢 可合并为单一定时器

## 深度睡眠唤醒代码大小

```bash
# 统计唤醒代码大小
xtensa-esp32-elf-size -A build/*.elf | grep -E '\.rtc\.text'
```

- `.rtc.text` 段越大 → 唤醒时间越长
- 建议控制在 2KB 以内
