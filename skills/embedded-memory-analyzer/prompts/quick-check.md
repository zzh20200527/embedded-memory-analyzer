# Quick Check — 5 分钟内存健康扫描

快速诊断一个 ESP-IDF 项目的内存风险，跳过深度分析，仅覆盖 🔴 项。

## 分析范围
1. Phase 1: 项目发现（仅定位根目录、sdkconfig）
2. Phase 2: Map 文件总量（Flash/RAM/IRAM 汇总）
3. Phase 6: FreeRTOS 关键配置（只查 3 个）
4. Phase 9: ISR API 违规（非 FromISR 调用）
5. Phase 10: 分区余量（App 分区 vs 固件大小）

## 诊断命令参考

### Flash/RAM 总量
  xtensa-esp32-elf-size -A build/*.elf
  xtensa-esp32-elf-size build/*.elf

### FreeRTOS 关键配置
  grep -E "configTOTAL_HEAP_SIZE|configMINIMAL_STACK_SIZE|configCHECK_FOR_STACK_OVERFLOW" **/FreeRTOSConfig.h

### ISR API 违规检查
  grep -r "IRAM_ATTR" main/ | grep -E "xSemaphoreGive[^F]|xSemaphoreTake|xQueueSend[^F]|xQueueReceive[^F]"

### 分区表
  cat partitions.csv
  xtensa-esp32-elf-size build/*.elf | grep Total | awk '{print "Firmware: " $2 " bytes"}'

## 输出格式
精简报告，仅包含发现的 🔴 问题 + 🟡 优化点。每个问题附文件:行引用。
如无 🔴 问题，输出一行："未发现高风险问题"。
