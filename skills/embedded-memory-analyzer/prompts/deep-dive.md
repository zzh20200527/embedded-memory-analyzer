# Deep Dive — 全量 19 阶段分析

对一个 ESP-IDF 项目执行完整的 19 阶段分析流程，输出 20 章报告。

## 执行顺序
- Phase 1 → Phase 2/4/5/7/8/10（并行）→ Phase 3/12（依赖 Phase 2）→ Phase 6/9/11/13/14/15/17（依赖 Phase 2/3）→ Phase 16/18（依赖 Phase 10）
- Phase 0 先行：检查 prompts/ 目录，看是否有场景模板匹配

## 重点关注
- 历史对比（如有 last-summary.json）
- 组件级归属分析（Phase 12 第 4 节）
- struct 对齐优化节省 RAM（Phase 13）
- Kconfig 特征 → 内存映射交叉验证
- 堆碎片化与长期稳定性（Phase 15）
- 双核 SMP 分析（Phase 9 第 6 节）
- Cache 性能（Phase 17）

## 输出要求
- 每章必须有数据支撑（map 行引用 / 源码行号 / 配置行号）
- 无数据可支撑的章节注明 "无足够数据"
- 末尾输出 20 章优化建议汇总表（按 🔴🟡🟢 分组）
