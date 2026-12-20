# 数据分析与研究表达参考卡（data-research）

> **分工声明**：长篇学术论文全流程（选题、文献综述、撰写、审稿、返修）请交由专用论文技能（如 `academic-paper`、`deep-research`）；本卡专注将日常白话需求转译为**统计检验、实验设计、数据分析与可视化**的高杠杆术语。  
> **语言对齐**：中文报告与协作默认用「中文术语（English Term）」；英文论文润色或 Python/R 建模提示词可直接使用英文锚点词。

## 术语映射表

| 控制维度 | 常见白话 | 高杠杆锚点词（中+英） | 套路/易混雷区 |
| --- | --- | --- | --- |
| 统计检验 | 看看这两组差别是不是蒙的 | 显著性水平（Significance Level, α）、双尾/单尾检验（Two-/One-Tailed Test）、多重检验校正（FDR / Bonferroni Correction）、非参数检验（Mann-Whitney U / Wilcoxon） | 忌把 `p < 0.05` 当作“差异很大”或“假设为真”；非正态/小样本别硬套 t 检验 |
| 效应量与不确定性 | 别光说有用，说清有多大、稳不稳 | 效应量（Effect Size: Cohen's d / Odds Ratio）、95% 置信区间（95% CI）、统计功效（Statistical Power, 1−β）、Bootstrap 重采样（Bootstrap Resampling） | 忌只报 p 值不报效应量与 CI；样本量极大时微不足道的差异也会“显著” |
| 因果与偏差控制 | 别把凑巧当因果 | 混杂因素（Confounder）、辛普森悖论（Simpson's Paradox）、幸存者偏差（Survivorship Bias）、双重差分（DID）、倾向得分匹配（PSM） | 忌把相关（Correlation）表述为因果（Causation）；忌事后删异常值（HARKing / p-hacking） |
| 实验设计 | 怎么测才公平、不作弊 | 随机对照试验（RCT / A/B Test）、分层抽样（Stratified Sampling）、防数据泄露切分（GroupKFold / Time-Series Split）、样本量预估（Power Analysis / MDE） | 时序数据严禁随机打乱 K 折（未来泄露）；同一用户/实体必须绑定在同一折 |
| 特征与指标 | 选啥指标才不自欺欺人 | 北极星指标与护栏指标（North Star & Guardrail Metrics）、精确率/召回率（Precision / Recall）、PR-AUC vs ROC-AUC、校准误差（Calibration / Brier Score） | 类别极度不平衡时忌只报准确率（Accuracy）；优化主指标必须配护栏指标防刷量 |
| 可视化表达 | 画得直观、别误导人 | 分面小多图（Small Multiples / Faceting）、误差棒/置信带（Error Bars / Confidence Band）、雨云图/箱线图（Raincloud / Boxplot）、色盲友好色板（Colorblind-Safe Palette, Viridis） | 忌截断柱状图 Y 轴制造夸张落差；忌用双 Y 轴强行暗示不存在的相关性 |
| 严谨表述 | 结论别说太满 | 效力威胁（Threats to Validity）、敏感性分析（Sensitivity Analysis）、消融实验（Ablation Study）、基线对照（Baseline Comparison） | 忌用“证明/彻底解决”；稳健表述为“在当前设定下观测到与……一致的提升” |

## 空词禁用替换速查

- `显著提升 / 效果更好` → `报告效应量 + 95% CI + 检验方法与校正口径`
- `科学分析一下` → `检查分布与缺失 → 控混杂分层 → 做对应检验与敏感性分析`
- `图画得好看/高级` → `明确主结论标题 + Small Multiples 分面 + 误差带 + 色盲友好色板`
- `排除偶然性` → `固定随机种子 + 报告统计功效/样本量 + 多重检验校正`

## 精炼示例（Before / After）

- **Before**：“帮我分析这批 A/B 测试数据，看看新版是不是显著更好，别得出假结论，再出张直观的图。”
- **术语对照**：
  - 显著更好 → `效应量（Effect Size）` + `95% 置信区间（95% CI）` + `多重检验校正（FDR）`
  - 别出假结论 → `护栏指标（Guardrail Metrics）` + `分层检查/辛普森悖论（Simpson's Paradox）`
  - 直观的图 → `置信带/误差棒（Error Bars）` + `分面小多图（Small Multiples）`
- **After**：“请按以下口径分析这批 A/B 测试数据：1) 先做样本比例失衡（SRM）与缺失检查，并按关键渠道/新老用户分层排查 **辛普森悖论（Simpson's Paradox）**；2) 除主转化指标外同步核对 **护栏指标（Guardrail Metrics）** `[可换：如留存、耗时或退单率]`；3) 对各组差异报告 **效应量（Effect Size）**、**95% 置信区间（95% CI）** 与经 **多重检验校正（FDR）** 的检验结果（非正态或重尾指标改用非参数检验）；4) 可视化使用 **分面小多图（Small Multiples）** 配 **误差棒（Error Bars）**，标题直述核心发现且不截断柱状图基线；最后单列 **效力威胁（Threats to Validity）**。”
