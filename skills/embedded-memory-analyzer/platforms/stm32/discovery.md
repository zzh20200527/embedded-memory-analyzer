# STM32 项目发现规则

## 项目识别

STM32 项目可存在于多种构建环境下，按优先级检测：

### 1. STM32CubeIDE (.ioc + Makefile/CMake)
- 存在 `.ioc` 或 `.project` 文件
- 构建产物在 `Debug/` 或 `Release/` 目录

### 2. Keil MDK (.uvprojx)
- 存在 `*.uvprojx` 文件
- 构建产物在 `Objects/` 或 `Listings/` 目录

### 3. PlatformIO (platformio.ini)
- 存在 `platformio.ini`，其中 `platform = ststm32`
- 构建产物在 `.pio/build/<env>/` 下

### 4. Makefile (手动)
- 存在 `Makefile`，使用 `arm-none-eabi-gcc`
- 搜索 `PREFIX = arm-none-eabi-`

### 5. CMake (手动)
- 存在 `CMakeLists.txt`，设置 `CMAKE_TOOLCHAIN_FILE` 指向 ARM 工具链

## 收集清单

1. 项目根目录路径
2. 构建目录中的文件：
   - `*.map`（选最大的）
   - `*.elf`
   - 链接脚本 `*.ld`（排除工具链内置路径）
3. FreeRTOS 配置文件：`FreeRTOSConfig.h`
4. 启动文件：`startup_*.s`（含初始栈大小）
5. 链接脚本（`.ld` 文件）
6. 源码概览：`Src/`、`Core/`、`Drivers/`、`Middlewares/` 下的 `.c` 和 `.h`
7. 检查 `.cpp` 文件（C++ 项目识别）

## 芯片型号检测

从以下位置提取芯片型号：

```bash
# 从 Makefile/CMakeLists.txt
grep -E "MCU|DEVICE|STM32" Makefile CMakeLists.txt 2>/dev/null | head -5

# 从链接脚本
grep -E "STM32F|STM32H|STM32L|STM32G|STM32WB" *.ld 2>/dev/null

# 从 .ioc 文件 (JSON-like)
grep -i "Mcu\.Name\|Mcu\.Family" *.ioc 2>/dev/null

# 启动文件命名规则
ls startup_stm32*.s 2>/dev/null
```

## 初始栈和堆大小

从链接脚本或启动文件中提取栈/堆配置：

```bash
# 链接脚本中的堆栈定义
grep -E "_Min_Heap_Size|_Min_Stack_Size|__heap_size__|__stack_size__" *.ld 2>/dev/null

# 启动文件中的栈定义
grep -E "Stack_Size|Heap_Size" startup_*.s 2>/dev/null
```

## 工具链验证

```bash
which arm-none-eabi-size 2>/dev/null || \
echo "WARNING: ARM toolchain not found in PATH"
```
