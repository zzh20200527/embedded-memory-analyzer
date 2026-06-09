# Diff Review — 增量对比与回归检测

对比两次构建之间的内存增量变化，检测回归。

## 前提条件
- 存有上一次构建的 last-summary.json（在 .claude/embedded-memory-analyzer/ 或 .codex-plugin/ 下）
- 当前构建的 build/*.map 文件

## 执行步骤
1. 加载历史摘要
2. 解析当前 map 文件
3. 计算各段增量（Flash / IRAM / DRAM / RTC）
4. 新增 Top-10 符号、膨胀最快 Top-10 符号、消失的 Top-10 符号
5. 尝试关联到 .git 提交（如有 git log）

## 诊断命令
  # 双 map 对比
  diff <(awk '/\.text[^a-zA-Z]/,/\./' build_old/*.map | sort -k2 -r) \
       <(awk '/\.text[^a-zA-Z]/,/\./' build_new/*.map | sort -k2 -r)

  # 符号级增量
  xtensa-esp32-elf-nm --size-sort --radix=d build_old/*.elf > /tmp/old.txt
  xtensa-esp32-elf-nm --size-sort --radix=d build_new/*.elf > /tmp/new.txt
  diff /tmp/old.txt /tmp/new.txt

## 输出
- 增量总览表（段级）
- 符号级变化表
- 每个变化的可能原因分析
- 回归标记：符号膨胀 >50% 或新增 >10KB 标记为 🔴
