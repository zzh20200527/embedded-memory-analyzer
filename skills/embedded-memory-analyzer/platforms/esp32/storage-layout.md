# ESP32 Flash 分区与存储布局

## partitions.csv 格式

ESP-IDF 使用 CSV 格式定义分区表。位于项目根目录或 `build/` 下。

```
# Name,   Type, SubType, Offset,  Size, Flags
nvs,      data, nvs,     0x9000,  0x4000,
otadata,  data, ota,     0xd000,  0x2000,
phy_init, data, phy,     0xf000,  0x1000,
factory,  app,  factory, 0x10000, 1M,
ota_0,    app,  ota_0,   ,        1M,
ota_1,    app,  ota_1,   ,        1M,
nvs_key,  data, nvs_keys, ,       0x1000,
```

## 字段说明

| 字段 | 说明 |
|------|------|
| Name | 分区名 |
| Type | app / data 或数字 0/1 |
| SubType | factory / ota_0 / ota_1 / nvs / phy / spiffs / fat 等 |
| Offset | 起始偏移（可为空，由工具链自动计算） |
| Size | 大小（0xNNN / 1M / 64K 等人类可读格式） |
| Flags | 可选标志（encrypted / readonly） |

## 解析规则

- `#` 开头的行为注释
- 空 Offset → 紧接着上一个分区的末尾
- 分区必须对齐到 4KB (0x1000)
- 偏移量不能重叠

## 关键检查项

### 1. App 分区余量

```
当前固件大小 / App 分区大小
```

| 余量 | 风险 |
|------|------|
| <10% | 🔴 增长空间不足 |
| 10-30% | 🟡 需关注 |
| >30% | 🟢 健康 |

### 2. OTA 兼容 🔴

- 必须有 `ota_0` 和 `ota_1` 两个分区
- 固件大小必须 ≤ App 分区大小的 50%（否则 OTA 无法完成）
- `otadata` 分区用于记录当前启动分区

### 3. NVS 分区

- 最小 0x3000 (12KB，3 个 sector) 以支持磨损均衡
- 搜索 `nvs_open()` 调用统计 namespace 数量
- 每个 namespace 需要一个 sector 用于索引

### 4. 分区一致性

交叉验证 `partitions.csv`、链接脚本中的 FLASH 大小、sdkconfig 中的 `CONFIG_ESPTOOLPY_FLASHSIZE` 三者是否一致。

```bash
# 分区表总大小不应超过 Flash 物理大小
# 从 sdkconfig 获取
grep "CONFIG_ESPTOOLPY_FLASHSIZE" sdkconfig
# 分区表各分区 offset+size 求和
awk -F',' '!/^#/ && NF>=5 {print $4, $5}' partitions.csv
```

### 5. 子类型清单

| SubType | 说明 |
|---------|------|
| factory | 出厂固件（无 OTA） |
| ota_0 / ota_1 | OTA 双分区 |
| nvs | 非易失性存储 |
| nvs_keys | NVS 加密密钥 |
| phy_init | PHY 校准数据 |
| spiffs | SPIFFS 文件系统 |
| fat | FAT 文件系统 |
| littlefs | LittleFS 文件系统 |
| coredump | 核心转存储预留 |
