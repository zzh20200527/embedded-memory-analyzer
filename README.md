<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/embeddedc/embeddedc-original.svg" width="80" alt="Embedded Memory Analyzer">
</p>

<h1 align="center">Embedded Memory Analyzer — 嵌入式内存与资源分析</h1>

<p align="center">
  <strong>多平台嵌入式固件内存布局、资源使用和代码质量静态分析工具</strong>
  <br>
  支持 ESP32 / STM32 等芯片平台 · 分析 map 文件、RTOS 配置、链接脚本、分区表 · 提供结构化优化建议
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-3.0.0-blue" alt="Version 3.0.0">
  <img src="https://img.shields.io/badge/platform-ESP32%20%7C%20STM32-green" alt="Platforms">
  <img src="https://img.shields.io/badge/readonly-true-lightgrey" alt="Read-only">
</p>

**Embedded Memory Analyzer** 是一个 AI 驱动的嵌入式固件静态分析 skill，作为 [Codex](https://codex.bu.co) 插件运行。它分析项目的 map 文件、链接脚本、RTOS 配置、分区表和源码结构，输出结构化内存优化和代码质量建议。

本工具 **只读**，不修改任何目标代码。

---

## 功能特性

- **全链路分析** — 12 个分析阶段覆盖内存映射、链接脚本、代码架构、RTOS 配置、堆碎片、栈安全、启动初始化、运行时安全和性能优化
- **多平台支持** — 通用分析引擎 + 平台适配层，已支持 ESP32（完整）和 STM32（就绪），可灵活扩展
- **数据驱动** — 每条建议均引用 map 文件、源码或配置数据作为证据
- **多种分析模式** — 快速健康检查、全量深度分析、构建差异对比、组件级内存归因、修复验证
- **中文报告** — 关键术语保留英文（如 `IRAM_ATTR`、`CONFIG_FREERTOS_*`）

## 支持平台

| 平台 | 状态 | 平台模块 |
|------|------|----------|
| **ESP32** (ESP-IDF) | ✅ 完整支持 | 9 个适配文件：discovery、map-parsing、linker-review、freertos-config、storage-layout、power-sleep、cache-dma、kconfig-features、watchdog |
| **STM32** (Cortex-M) | 🟡 平台定义就绪 | 2 个基础文件：platform、discovery |
| 其他平台 | 可扩展 | 参照 `platforms/_template/` 添加 |

## 架构概览

```
skills/embedded-memory-analyzer/
├── SKILL.md              # 入口：4-Wave / 12-Phase 编排器
├── common/               # 平台无关的分析引擎（10 个模块）
├── platforms/            # 平台适配层
│   ├── _template/        # 新平台模板
│   ├── esp32/            # ESP32 适配（9 个模块，完整）
│   └── stm32/            # STM32 适配（平台定义就绪）
├── references/           # 补充参考文档（作为上下文加载）
└── prompts/              # 按模式区分的分析模板
    ├── quick-check.md    # 5 分钟快速健康检查
    ├── deep-dive.md      # 全量 12 阶段分析
    ├── diff-review.md    # 构建增量对比
    ├── component-breakdown.md  # 组件级内存归因
    └── fix-verify.md     # 修复建议验证
```

## 分析工作流（4-Wave / 12-Phase）

```
Wave 0: SETUP（顺序执行）
  P0 平台检测 → P1 项目发现

Wave 1: FOUNDATION（并行，无依赖）
  P2 Map 文件解析  ·  P3 链接脚本审查  ·  P4 代码架构与死代码
  P5 RTOS 配置    ·  P6 存储布局与 Flash 磨损

Wave 2: DEEP ANALYSIS（依赖 Wave 1）
  P7 内存属性    ·  P8 堆碎片    ·  P9 启动初始化审计

Wave 3: CROSS-CUTTING（依赖 Wave 1+2）
  P10 运行时安全  ·  P11 性能与功耗  ·  P12 C++ 特性审计（按需启用）
```

## 分析模式

| 模式 | 适用场景 |
|------|----------|
| **快速检查** (quick-check) | 日常健康扫描，5-8 轮对话完成 |
| **深度分析** (deep-dive) | 全量 12 阶段分析 |
| **差异对比** (diff-review) | 比较两次构建的内存变化 |
| **组件归因** (component-breakdown) | 按组件归因内存使用 |
| **修复验证** (fix-verify) | 验证之前建议的执行效果 |

## 核心原则

- **只读分析** — 只提建议，绝不修改目标项目代码
- **数据驱动** — 每条建议须有 map 文件、源码或配置数据支撑
- **优先级排序** — 🔴 高 → 🟡 中 → 🟢 低
- **中文报告** — 关键术语保留英文
- **平台无关** — 通用分析引擎 + 平台适配层，支持多芯片扩展

## 平台扩展

添加新平台支持：

1. 复制 `platforms/_template/platform.md` 到 `platforms/<name>/platform.md`
2. 填写芯片标识、内存区域、段映射、属性宏、能力矩阵、工具链前缀
3. 设置 `inherits_from`（如 GD32 → STM32）
4. 创建与通用引擎行为不同的阶段适配文件
5. 在 `SKILL.md` P0 表中添加检测逻辑
6. 添加参考文档到 `references/platforms/<name>/`

## 许可证

MIT
