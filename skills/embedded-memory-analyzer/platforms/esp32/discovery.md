# ESP32 项目发现规则

## 项目识别

ESP-IDF 项目根目录必须同时包含以下标志：
1. 顶层 `CMakeLists.txt`（包含 `idf_build_process` 或 `project()` 调用）
2. `sdkconfig` 文件（Kconfig 生成的配置）
3. 可选：`partitions.csv`（默认在项目根目录或 `build/` 下）

搜索范围：从当前目录向上遍历，直到找到同时满足条件 1+2 的目录。

## 构建目录结构

```
<project_root>/
├── CMakeLists.txt           ← 必须
├── sdkconfig                ← 必须
├── partitions.csv           ← 可选（分区表）
├── main/                    ← 用户代码
│   ├── CMakeLists.txt
│   └── *.c, *.h
├── components/              ← 可选组件
│   └── <component>/
│       ├── CMakeLists.txt
│       └── *.c, *.h
└── build/                   ← 构建产物
    ├── <project>.map        ← map 文件（选最大的）
    ├── <project>.elf        ← ELF 文件
    ├── sdkconfig            ← 构建时配置副本
    └── config/
        └── sdkconfig.h      ← C 头文件形式的配置
```

## 收集清单

1. 项目根目录路径
2. 构建目录 `build/` 中的文件：
   - `*.map`（选最大的，可能有多个 target）
   - `sdkconfig`
   - `*.elf`（优先 `project.elf`）
   - `flash_args`（含烧录分区信息）
3. 链接脚本：`**/*.ld`（排除 `build/` 下的生成文件）
4. FreeRTOS 配置文件：`FreeRTOSConfig.h`（搜索 `main/`、`components/`）
5. 分区表：`partitions.csv`
6. 编译选项：各级 `CMakeLists.txt`（`main/` 和 `components/` 下）
7. 源码概览：`main/` 和 `components/` 下的 `*.c` 和 `*.h`
8. 检查 `*.cpp` 文件是否存在（C++ 项目识别）

## 关键配置提取

从 `sdkconfig` 中提取：

```bash
grep -E "^CONFIG_IDF_TARGET=|^CONFIG_ESPTOOLPY_FLASHSIZE|^CONFIG_SPIRAM=|^CONFIG_COMPILER_OPTIMIZATION|^CONFIG_COMPILER_LTO=" sdkconfig
grep -E "^CONFIG_FREERTOS_" sdkconfig | head -30
grep -E "^CONFIG_ESP_MAIN_TASK_STACK_SIZE=" sdkconfig
```

核心配置项：
- `CONFIG_IDF_TARGET` → 确定芯片子型号（esp32/s2/s3/c3/c6/h2/p4）
- `CONFIG_ESPTOOLPY_FLASHSIZE` → Flash 总大小
- `CONFIG_SPIRAM` → PSRAM 是否启用
- `CONFIG_COMPILER_OPTIMIZATION_*` → 优化级别
- `CONFIG_COMPILER_LTO` → LTO 状态
- `CONFIG_FREERTOS_*` → FreeRTOS 全套配置
- `CONFIG_ESP_MAIN_TASK_STACK_SIZE` → app_main 任务栈

## 工具链验证

```bash
# 检查工具链可用性
which xtensa-esp32-elf-size 2>/dev/null || \
which riscv32-esp-elf-size 2>/dev/null || \
echo "WARNING: ESP toolchain not found in PATH"
```
