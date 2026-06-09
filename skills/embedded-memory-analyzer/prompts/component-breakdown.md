# Component Breakdown — 组件级内存明细

对一个 ESP-IDF 项目的固件进行组件级内存归属分析。

## 执行步骤
1. Phase 1: 项目发现
2. Phase 2: 解析 map 文件符号表，提取每个符号的路径字段
3. Phase 12 第 4 节：按 build/ 路径中的组件目录名汇总

## 组件归因方法
从 map 文件中每个符号的对象文件路径提取组件名：
  build/main/./wifi/sta.c.o       -> wifi
  build/main/./mbedtls/ssl.c.o    -> mbedtls
  build/main/./main/app_main.c.o  -> main

  awk '/\.text[^a-zA-Z]/,/\./' build/*.map | \
    grep -E 'build/[^/]+' | \
    sed 's/.*build\/\([^/]*\).*/\1/' | \
    sort | uniq -c | sort -rn | head -20

## 输出
- 组件内存分布表 (.text / .rodata / .data / .bss / 合计 / 占比)
- 标记 ESP-IDF 内置 / 用户项目 / 第三方库
- 标记占用最大但可通过 Kconfig 裁剪的组件 -> 🟡
- 标记用户项目中可优化的自研组件 -> 🟡
- 若发现 components/ 下的 .a 文件，列出归档库大小
- 如有第三方库 (arduino-esp32 / esp-adf)，给出已知内存参考值
