# ESP32 Kconfig 特征 → 内存映射分析

## 特征映射表

交叉分析 `sdkconfig` 中启用的功能与实际 map 文件的符号。

| 配置项 | 关联符号特征 | 典型内存占用 |
|--------|------------|-------------|
| CONFIG_BT_ENABLED | Ble/BT 相关符号 | ~100-700KB Flash, ~30-70KB DRAM |
| CONFIG_WIFI_ENABLED | wifi 相关符号 | ~500KB+ Flash, ~30KB DRAM |
| CONFIG_MBEDTLS_ENABLED | mbedtls 符号 | ~50-200KB Flash, ~20-60KB DRAM |
| CONFIG_SPI_FLASH_ENABLE | spi_flash 符号 | ~20KB Flash, ~2KB DRAM |
| CONFIG_ESP_HTTP_CLIENT_ENABLE | http 客户端 | ~50-100KB Flash |
| CONFIG_ESP_TLS_ENABLED | TLS 符号 | ~30-80KB Flash |
| CONFIG_LWIP_ENABLED | lwIP 符号 | ~100KB Flash, ~20KB DRAM |
| CONFIG_FATFS_VFS_ENABLE | FATFS 符号 | ~20KB Flash, ~1KB DRAM |
| CONFIG_SPIFFS_VFS_ENABLE | SPIFFS 符号 | ~15KB Flash, ~2KB DRAM |
| CONFIG_CONSOLE_UART_ENABLE | console/uart 符号 | ~10KB Flash |
| CONFIG_ULP_COPROC_ENABLED | ULP 符号 | ~5KB Flash, ~1KB RTC |

## 交叉验证规则

1. **配置启用但无对应符号** → 该特性可能依赖运行时加载，或实际未使用
2. **配置禁用但存在符号** → 代码未用 `#ifdef` 隔离，浪费 Flash
3. **配置启用且符号占比大** → 子选项过多，建议裁剪

## 组件级内存归属分析

从 map 文件每个符号的 `build/` 路径字段提取组件名，按组件汇总：

```bash
awk '/\.text[^a-zA-Z]/,/\./' build/*.map | \
  grep -E 'build/[^/]+' | \
  sed 's/.*build\/\([^/]*\).*/\1/' | \
  sort | uniq -c | sort -rn | head -20
```

输出格式：

| 组件 | .text | .rodata | .data | .bss | 总计 | 占比 | 类型 |
|------|-------|---------|-------|------|------|------|------|
| wifi | 421KB | 17KB | 1KB | 12KB | 451KB | 32% | ESP-IDF |
| mbedtls | 78KB | 56KB | 2KB | 8KB | 144KB | 10% | ESP-IDF |
| main | 52KB | 8KB | 4KB | 18KB | 82KB | 6% | 用户 |

组件类型标注：ESP-IDF 内置 / 用户项目 / 第三方库 / 闭源

### 优化建议

- 标记占用最大但可通过 Kconfig 裁剪的组件 → 🟡
- 标记用户项目中可优化的自研组件 → 🟡
- 检查 `components/` 下的 .a 归档文件 → 第三方闭源库

## 第三方/闭源组件检测

- 扫描 `build/` 目录下的 `.a` 文件
- 从 linker script 检测 `KEEP()` 保留的符号来源
- 对已知闭源组件（ESP32 BT controller 等），标注参考内存范围
- 检查 `COMPONENT_REQUIRES` 链过长 → 🟡 不必要的依赖
