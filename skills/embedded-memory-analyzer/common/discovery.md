# 通用项目发现与上下文收集

## 职责

扫描目标目录，定位嵌入式项目根目录和构建产物。本模块只做平台无关的通用收集，平台特定的识别规则由 `platforms/<name>/discovery.md` 提供。

## 通用收集步骤

### 1. 项目根目录检测

从当前目录向上遍历，直到找到项目根目录。

通用标志（满足越多越确定）：
- 存在 `Makefile` / `CMakeLists.txt` / `meson.build` / `Makefile.*`
- 存在源码目录：`main/`、`src/`、`Core/`、`Source/` 等
- 存在头文件目录：`include/`、`Inc/`、`Include/`

平台标志：由平台 `discovery.md` 提供（如 ESP32 需 `sdkconfig`，STM32 需 `.ioc`）

### 2. 构建产物发现

扫描以下目录，收集构建产物：

```
build/     ← ESP-IDF / Zephyr / CMake
Debug/     ← CubeIDE / IAR / generic
Release/   ← CubeIDE / generic
Objects/   ← Keil MDK
Listings/  ← Keil MDK
.pio/      ← PlatformIO
_build/    ← some CMake projects
out/       ← generic
```

收集优先顺序：
1. `*.map`（选最大的，可能有多个 target）
2. `*.elf` / `*.out`（用于 `nm`/`objdump`/`size`）
3. 编译时生成的配置头文件（`sdkconfig.h`、`autoconf.h`）

### 3. 源码概览

统计：
- `.c` / `.h` 文件总数和总行数
- `.cpp` / `.hpp` 文件是否存在（C++ 项目识别）
- 按目录划分的模块结构

```bash
# 源码统计
find . -name "*.c" -o -name "*.h" | wc -l
find . -name "*.c" -exec wc -l {} + | tail -1
find . -name "*.cpp" | head -5  # C++ 检测
```

### 4. 链接脚本发现

```bash
find . -name "*.ld" -o -name "*.sct" | grep -v "build/" | grep -v "Debug/" | head -10
```

### 5. RTOS 配置发现

```bash
# FreeRTOS
find . -name "FreeRTOSConfig.h" | head -3

# ThreadX
find . -name "tx_user.h" | head -3

# Zephyr
find . -name "prj.conf" -o -name "Kconfig" | head -3
```

### 6. 编译选项收集

```bash
# Makefile
grep -E "^CFLAGS|^CXXFLAGS|^LDFLAGS" Makefile 2>/dev/null | head -10

# CMake
grep -E "target_compile_options|target_link_options|set\(.*FLAGS" CMakeLists.txt 2>/dev/null

# compile_commands.json (如存在)
python3 -c "import json; [print(c['command'][:200]) for c in json.load(open('compile_commands.json'))[:1]]" 2>/dev/null
```
