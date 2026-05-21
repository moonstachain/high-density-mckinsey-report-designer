# high-density-mckinsey-report-designer

> Design / audit / refactor **strategic insight reports** for HIGH DECISION DENSITY using McKinsey Pyramid + SCQA + MECE + Action Title.
> 让每一页报告都达到 dashboard 级密度的 **"可读 dashboard"**。

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-c9a96a?style=flat-square)](https://claude.com/claude-code) [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square)](LICENSE) [![N=1 Verified](https://img.shields.io/badge/N=1-Verified-7fb88a?style=flat-square)](#n1-已实测案例)

## 第一性原理 · 5 句话

1. **战略洞察报告 ≠ 战略数据描述** — 前者必带 governing thought + so-what + action;后者只是排版
2. **论断 ≠ 总结** — 论断在篇首,总结在篇末。把论断后置 = 浪费读者前 80% 时间
3. **MECE > 全面** — "全面"是无穷尽;"MECE"是穷尽且互斥,才能覆盖战略解空间
4. **Action Title > Topic Title** — 信息量差 10×("用户资产盘点" vs "信任银行已建好但客户经理还没上岗")
5. **报告原子单元 = Governing Thought × N 证据 × So-What × Action** — 任何一页缺其一 = 在水

## 触发条件

| 场景 | 行为 |
|---|---|
| "写一份麦肯锡式战略洞察报告" | 启动 9 章 Pyramid + SCQA 摘要 |
| "审计这份报告信息密度" | 跑 12 维 rubric(报告版) |
| "重构报告让它不水" | 8 反模式扫描 + 6 模块移植 |
| "Pyramid Principle 怎么落地" | Governing Thought + 三层 pyramid 实操 |
| "标题要 Action Title" | 18 个对位改写示例 |
| "报告 docx/md/HTML 三态怎么对齐" | 跨载体适配方案 |

## 与父子 skill 边界

```
屏幕展示 / 持续看 / 数据驱动
  → high-info-density-dashboard-designer (父 skill · 12 维 + 6 模块 + 8 反模式)

文档输出 / 一次性读 / 论证驱动  ⭐
  → high-density-mckinsey-report-designer (本 skill · Pyramid + 12 维 · 报告版)

数据交付 / 顶层聚合
  → yuanli-strategic-data-workbook (25 sheet xlsx)

数据交付 / 顶+底双层
  → yuanli-dual-layer-data-workbook (顶 25 + 底 21 sheet xlsx)
```

**同一战略洞察的 4 种交付姿态。**

## 5 大麦肯锡支柱

1. **Governing Thought** — 一句话总论点(唯一性 + 可证伪性 + 行动性)
2. **SCQA 摘要** — Situation → Complication → Question → Answer
3. **MECE Issue Tree** — 议题树(M 互斥 + E 穷尽,自检 ⓂⒺ)
4. **Action Title** — 每章标题是完整论断,不是主题
5. **Pyramid 三层** — Headline → Pillars → Evidence

## 12 维 rubric · 报告适配版

D1 时间密度 / D2 判定密度 / D3 不确定性显式 / D4 多源交叉 / **D5 共识/分歧** / D6 frozen×dynamic / D7 状态机化 / D8 高维降维 / D9 行动建议 / D10 元信息层 / D11 历史轨迹 / D12 个人意义

- ≥ 90/120 → **咨询级高密度战略洞察**
- 60-89 → 及格内部稿
- 30-59 → 精美但无判断的 PPT 翻译稿
- < 30 → 数据陈列文档

## 9 章标准结构

P0 封面 → P1 SCQA 执行摘要 → P2-P5 主体 4 章(MECE)→ P6 战略主张 → P7 RACI 行动 → P8 决策清单 → 附录 A/B/C/D

## 8 反模式(报告版)

❌ 现状描述癖 / ❌ 数据堆砌癖 / ❌ 总分总僵化 / ❌ 标题主题化 / ❌ 假装客观 / ❌ 假设隐性 / ❌ 数据约束藏起来 / ❌ 无版本演化

## 6 重构模块(可单独移植)

A. Governing Thought / B. SCQA 一页摘要 / C. MECE Issue Tree 视觉化 / D. Action Title 每章 / E. 假设跟踪表 / F. 报告自身演化

## N=1 已实测案例

| 报告 | 评分 | 载体 |
|---|---|---|
| 玉佛禅寺 v3.0 战略洞察 | **105/120** | md + docx + HTML cockpit |

Action Title 18 处 · SCQA 1 页 · MECE 议题树 1 张 · 附录 D 30 假设 · 演化表 v1→v2→v3

## 安装

```bash
git clone https://github.com/moonstachain/high-density-mckinsey-report-designer ~/.claude/skills/high-density-mckinsey-report-designer
```

Skill 入口在 [`SKILL.md`](SKILL.md)。

## 关联

- [`high-info-density-dashboard-designer`](https://github.com/moonstachain/high-info-density-dashboard-designer) — 父 skill(屏幕 dashboard 版)
- [`yuanli-strategic-data-workbook`](https://github.com/moonstachain/yuanli-strategic-data-workbook) — 顶层 xlsx
- [`yuanli-dual-layer-data-workbook`](https://github.com/moonstachain/yuanli-dual-layer-data-workbook) — 双层 xlsx
- `[[green-book-architect]]` — 长篇绿皮书(>50KB,不是战略洞察)
- `[[wechat-writer]]` — 短篇公众号(<5000字,不上 Pyramid)

## License

MIT
