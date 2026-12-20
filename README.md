# term-lift

[English](README.en.md) · 简体中文

> 把模糊的白话意图，升维成**高杠杆专业术语（Anchor Terms）**与精准可执行的 AI 提示词——顺手教会你认识这些词。

---

## 为什么需要 `term-lift`？

用 AI 做事，大多数人卡的不是“不会写长提示词”，而是**不知道那个能精准锚定 AI 输出空间的行业术语**。

写 100 字“高级感、别太假、看着干净、代码写得稳一点”，AI 往往只能用统计均值去猜；换成 5–7 个真正有控制力的锚点词（如 `Practical Lighting`、`Pure Functions`、`Dependency Injection`），输出空间会立刻收敛。

`term-lift` 是一个轻量的 Agent Skill（主文件 `SKILL.md` ≤ 100 行，参考卡按需加载）：
- **不替你越权干活**：只在你问“怎么专业描述 / 帮我换成专业提示词 / 查领域术语”时触发，不截胡写代码、修 Bug 或翻译任务。
- **不堆砌空洞黑话**：内置删除测试与反 AI 套路（Anti-Slop）护栏，区分**你的硬意图**与**默认补全项 `[可换]`**。
- **不限于预置词库**：内置通用术语升维 4 步法，冷门领域（如装修验收、法务、生信）不加载参考卡也能现场升维。

---

## Before / After 对比

### 案例 1：电影感雨夜街头（防 AI 套路）

- **Before**：「画一个很有电影感的雨夜东京街头，氛围感强一点，别太假。」
- **问题**：常见“升维”会无脑堆砌 `Teal and Orange + Volumetric Mist + Wet Asphalt`，反而产出 AI 味最重的霓虹塑料片。
- **术语对照**：

| 白话意图 | 高杠杆锚点词 | 一句话作用 |
| --- | --- | --- |
| 电影感 / 不像摆拍 | `Candid Documentary Street Photography` | 抑制影楼布光与模特摆拍感 |
| 真实胶片质感 | `35mm Film Grain` + `Halation` | 还原高光溢散与自然噪点，减少数码锐化感 |
| 湿润光学反射 | `Specular Highlights on Wet Pavement` | 用物理反光替代模糊的“氛围感” |
| 自然色彩 | `Natural Mixed Practical Lighting` | 保留冷暖混合的真实光源（路灯/店招） |
| 构图克制 | `Shallow Depth of Field` `[可换]` | 突出主体并柔化背景杂讯 |

- **After**：
  > `Candid documentary street photography of a rainy Tokyo alley at night, shot on 35mm film. Natural mixed practical lighting from convenience store signs and streetlamps, subtle halation and natural film grain, specular highlights on wet pavement, unposed solitary pedestrian, shallow depth of field [optional], muted realistic color palette, no heavy teal-and-orange grading.`

### 案例 2：软件工程重构（告别空词）

- **Before**：「这段代码太乱了，帮我重构得优雅一点，好改又好测。」
- **问题**：“优雅”“高内聚低耦合”“最佳实践”几乎不提供可执行约束，AI 只会换个变量名。
- **术语对照**：

| 白话意图 | 高杠杆锚点词 | 一句话作用 |
| --- | --- | --- |
| 好测、无隐藏副作用 | `纯函数（Pure Functions）` | 剥离 I/O 与全局状态，便于单测 |
| 好改、好替换依赖 | `依赖注入（Dependency Injection）` | 外部传入接口/实例，解耦具体实现 |
| 逻辑清晰不嵌套 | `守卫子句（Guard Clause）` | 提前返回异常分支，压平缩进层级 |
| 不改原有行为 | `特性测试（Characterization Test）` | 重构前锁定现有输入输出契约 |
| 边界清晰 | `关注点分离（Separation of Concerns）` `[可换]` | 按业务职责拆分模块边界 |

- **After**：
  > 「请在保持外部行为不变的前提下重构以下模块：先补充覆盖核心路径的**特性测试（Characterization Test）**；将核心计算抽离为**纯函数（Pure Functions）**，把外部 I/O 改为通过参数或接口进行**依赖注入（Dependency Injection）**；使用**守卫子句（Guard Clause）**消除多层嵌套，并按职责做**关注点分离（Separation of Concerns）** `[可换：若文件极小则仅做函数级拆分]`。」

---

## 四档低摩擦工作流

| 档位 | 触发场景 | 输出方式 |
| --- | --- | --- |
| **Mode A：直出升维（默认）** | 能推断大类领域与目标（覆盖多数场景） | **零追问**，直接输出：术语对照表 + 升级后 Prompt + 1–2 个可选变体 |
| **微快答降级** | 只问单个词/短表达（如“显得不挤咋说”） | 紧凑返回 2–3 个高杠杆词 + 一句直接改写 |
| **Mode B：快问澄清（严格限流）** | 仅限跨领域完全歧义，或目标工具未知导致语法不兼容 | 最多 **1 轮、≤ 2 个选择题**，选定后立即进入 Mode A |
| **Mode C：术语速查 / 对照学习** | “这行常用哪些词 / A 词和 B 词区别” | 输出按控制维度分组的迷你词表（维度 / 白话 / 专业词 / 雷区） |

---

## 反黑话与反 AI 套路 4 条铁律

1. **删除测试**：每个入选术语都必须满足“删掉它，AI 输出会明显跑偏”；否则剔除。
2. **空洞黑名单**：禁用无信息增量的词（如“赋能 / 抓手 / 史诗级 / 极致 / 优雅 / 高内聚低耦合 / 最佳实践”）。
3. **硬意图 vs `[可换]` 默认项**：严禁擅自锁定用户没提到的行业、配色、框架或技术栈；所有默认补全项必须标 `[可换]`。
4. **工具语言对齐 & Anti-Slop**：生图/视频 Prompt 默认给英文锚点，中文协作/代码默认中文 + 括号英文；主动规避过拟合套路与相互冲突的修饰词。

---

## 安装

将仓库克隆到对应 Agent 的 Skills 目录即可生效：

### Antigravity（全局）

```bash
git clone https://github.com/liubendou/term-lift.git ~/.gemini/config/skills/term-lift
```

> 项目级安装也可放入当前仓库的 `.agents/skills/term-lift`。

### Claude Code

```bash
git clone https://github.com/liubendou/term-lift.git ~/.claude/skills/term-lift
```

### 通用克隆

```bash
git clone https://github.com/liubendou/term-lift.git
# 然后将 term-lift/ 复制或软链接到你的 Agent Skills 目录
```

---

## 目录结构与领域参考卡

```text
term-lift/
├── SKILL.md                  # 主技能定义（≤100 行，渐进加载入口）
├── references/               # 高频领域参考卡（单卡 ≤80 行，每次最多按需读 1 张）
│   ├── ui-frontend.md        # UI / 前端视觉与交互
│   ├── visual-media.md       # AI 生图 / 摄影 / 视频（含 Anti-Slop 雷区）
│   ├── software-arch.md      # 软件工程 / 架构 / 重构 / 排错
│   └── data-research.md      # 数据分析 / 实验设计 / 统计与可视化
├── evals/
│   └── test-cases.md         # 5 条标准验收测试集（含防误触负样本）
├── CONTRIBUTING.md           # 新增领域卡指南与 PR 检查清单
├── README.md
├── README.en.md
└── LICENSE
```

**冷门领域零硬编码泛化**：当用户需求不在上述 4 张参考卡范围内时，`term-lift` 不会强行套用无关卡片，而是直接走 `SKILL.md` 内置的**通用术语升维 4 步法**：`定位领域 → 拆解正交控制维度 → 筛选通过删除测试的锚点词 → 组装 Prompt 并附对照表`。

---

## 验收与评测

评测用例定义在 [evals/test-cases.md](evals/test-cases.md)，覆盖 4 个正例（UI 落地页、AI 雨夜防套路、软件重构、冷门领域“装修防水验收”零卡泛化）与防误触负样本（直接写网页、修 Bug、翻译等任务不应被 `term-lift` 截胡）。

## 参与贡献

欢迎提交新的领域参考卡或改进现有词条的 Anti-Slop 雷区说明，详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## License

[MIT License](LICENSE)
