# Fix Verify — 修改验证

用户已根据上一份报告实施了修复，需要验证修复是否有效。

## 前提条件
- 有上一次分析的 last-summary.json
- 有修改后的 build/*.map

## 执行步骤
1. 读取 last-summary.json 中的 previous_findings 列表
2. 对每条 previous_finding，逐一验证：
   - 如果是"某个函数太大"：检查该函数当前大小是否减小
   - 如果是"ISR 缺少 IRAM_ATTR"：检查该函数现在是否有 IRAM_ATTR
   - 如果是"config 配置不当"：检查 sdkconfig 是否已修改
3. 输出验证结果表：
   | 原始问题 | 状态 | 当前值 | 变化 |
   |----------|------|--------|------|
   | xxx 函数 125KB | 已修复 | 85KB | -32% |
   | xxx 缺 const | 未修复 | 同上 | 0% |

## 诊断命令示例
  # 验证特定函数大小变化
  grep "function_name" build/*.map
  xtensa-esp32-elf-nm --size-sort --radix=d build/*.elf | grep function_name

  # 验证 config 变更
  grep "CONFIG_xxx" sdkconfig

## 输出
- 验证结果表（通过/未通过/部分通过）
- 如果修复有效，总结节省的资源量
- 如果修复无效，给出备选方案建议
