# 领域参考卡：UI / 前端视觉与交互

> 适用：网页、App、后台、组件库、Landing Page 的术语升维。仅管表达转译；直接写代码交由前端开发类技能。

## 术语映射表

| 控制维度 | 常见白话 | 高杠杆锚点词（中+英） | 套路 / 易混雷区 |
| --- | --- | --- | --- |
| 布局结构 | 看着不挤、有呼吸感 | 留白（Whitespace）、8pt 网格（8pt Grid）、最大内容宽（Max-width Container） | 别只写“干净大气”，模型会默认居中堆圆角卡片 |
| 排版层次 | 重点一眼能看到 | 视觉层级（Visual Hierarchy）、字号比例尺（Type Scale）、行宽（Measure 60–75ch） | 禁写“文字好看”；明确字重/字号对比比换花哨字体更有效 |
| 色彩系统 | 高级、别花里胡哨 | 60-30-10 配色法则、中性灰阶（Neutral Scale）、单一强调色（Single Accent）、WCAG AA 对比度 | 别擅自替用户锁死紫色渐变或电光蓝，留 `[可换]` |
| 模块组织 | 信息多但有条理 | 便当盒网格（Bento Grid）、渐进式披露（Progressive Disclosure）、卡片分组（Surface Elevation） | Bento Grid 不适合长文/表单；数据密集页优先表格与对齐 |
| 交互反馈 | 用起来顺手、不呆板 | 状态覆盖（Empty/Loading/Error/Success）、骨架屏（Skeleton）、微交互（Micro-interaction） | 避免只说“动画炫酷”；指明缓动曲线与 150–250ms 时长 |
| 视觉焦点 | 首屏抓人、让人想点 | 首屏区（Hero Section）、单一主行动按钮（Single Primary CTA）、视觉动线（Z/F-pattern） | 一个首屏同时放 3 个高亮按钮会直接毁掉转化焦点 |
| 质地约束 | 别像廉价模板 | 1px 低透明描边（Hairline Border）、克制阴影、避免重渐变（No Heavy Gradients） | 慎堆 `Glassmorphism / Neumorphism`（易发脏且伤对比度） |

## 精炼 Before / After 示例

**Before**：“帮我做一个高级一点、看着干净、适合科技产品的落地页。”

**术语对照（6 词）**
- 看着干净 / 不挤 → `留白（Whitespace）` + `8pt 网格（8pt Grid）`
- 重点清楚 → `视觉层级（Visual Hierarchy）` + `字号比例尺（Type Scale）`
- 配色克制 → `60-30-10 配色法则`
- 转化聚焦 → `单一主行动按钮（Single Primary CTA）`

**After（可直接复制）**
> 设计一个面向 `[目标受众/产品类型，可换]` 的产品落地页。整体遵循 **8pt 网格**、充足**留白（Whitespace）**与 **60-30-10 配色法则**（浅中性底 + 深色正文 + `[单一强调色，可换]`，确保 WCAG AA 对比度）。通过**字号比例尺（Type Scale）**与字重差异建立清晰**视觉层级（Visual Hierarchy）**；首屏聚焦一句核心价值主张、界面预览与**单一主行动按钮（Primary CTA）**。避免重渐变、多余装饰阴影与拥挤的多栏卡片。

**可选变体**
- **A. 暗黑工具风**：追加 `Dark Surface + 1px 低透明描边（Hairline Border） + 等宽字体（Monospace）`。
- **B. 编辑排版风**：改用 `非对称网格（Asymmetric Grid） + 衬线标题（Serif Display） + 宽行距留白`。
