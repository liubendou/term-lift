# 领域参考卡：AI 生图 / 摄影 / 视频

> 适用：Midjourney / Flux / Imagen / Runway / Sora 等视觉生成提示词升维。默认输出**英文锚点 Prompt** + 中文对照表。

## 术语映射表

| 控制维度 | 常见白话 | 高杠杆锚点词（中+英） | Anti-Slop / 易混雷区 |
| --- | --- | --- | --- |
| 景别机位 | 更有代入感 / 显大 | 平视纪实（Eye-level Candid）、低角度仰拍（Low Angle）、过肩镜头（Over-the-shoulder） | 别只写“好构图”；交代主体在画面中的位置与遮挡关系 |
| 镜头景深 | 有电影感 / 背景虚 | 35mm / 50mm 定焦、浅景深（Shallow DoF）、自然暗角（Natural Vignette） | 勿盲堆 `Anamorphic 2.39:1`；竖图或纪实日常用 35mm 更真实 |
| 光线物理 | 氛围强 / 立体 | 实用光源（Practical Lighting）、逆光轮廓（Backlit Rim Light）、曝光自然衰减（Natural Falloff） | **重雷区**：无脑叠 `Volumetric Mist + God Rays` 易变 CG 雾气图 |
| 色彩材质 | 别太假 / 别像 AI | 低饱和自然色（Muted Natural Palette）、克制胶片颗粒（Subtle Film Grain）、高光微溢（Subtle Halation） | **重雷区**：`Teal & Orange + Neon Reflections` 是最俗雨夜套路 |
| 动态瞬时 | 有故事感 / 不摆拍 | 抓拍瞬间（Unposed Candid）、轻微动态模糊（Slight Motion Blur）、微弱快门拖影 | 慎写 `Dynamic / Epic Action`；写清身体朝向与环境物理反馈 |
| 视频运镜 | 镜头稳 / 高级感 | 缓慢推镜（Slow Dolly-in）、手持微晃（Subtle Handheld）、固定长镜头（Locked-off Shot） | 一条视频别塞 3 种互斥运镜，否则画面会眩晕撕裂 |
| 反塑料约束 | 去掉 AI 网红味 | 真实皮肤纹理（Natural Skin Texture）、生活杂物细节（Lived-in Details）、无棚拍补光（No Studio Fill） | 禁堆 `8k / photorealistic / masterpiece` 等失效魔法词 |

## 精炼 Before / After 示例（真实纪实感雨夜）

**Before**：“画一个很有电影感的雨夜东京街头，氛围感强一点，别太假。”

**术语对照（6 词）**
- 电影感 / 不像摆拍 → `平视抓拍（Eye-level Candid）` + `35mm 镜头`
- 氛围靠物理不靠滤镜 → `实用光源（Practical Lighting）` + `曝光自然衰减（Natural Falloff）`
- 去掉 AI 塑料感 → `克制色彩（Muted Color Palette）` + `细微胶片颗粒（Subtle Film Grain）`

**After（英文直出，可直接复制）**
> **Eye-level candid** photograph of a rainy side street in Tokyo at night, shot on a **35mm lens** with `[moderate shallow depth of field, 可换]`. Lit strictly by **practical lighting** from vending machines, wet shop awnings, and passing headlights with **natural exposure falloff** into dark alleys. Damp pavement, scattered signage, **lived-in details**. **Muted color palette**, **subtle film grain**, **unposed** pedestrian `[partially obscured by a clear umbrella, 可换]`. No studio fill, no heavy neon saturation.

**可选变体**
- **A. 港片迷离感**：替换色彩与动态为 `Slow Shutter Motion Blur + Subtle Halation + 暖绿钨丝灯偏色`。
- **B. 冷峻纪实黑白**：替换色彩为 `High-contrast Monochrome + Chiaroscuro 明暗对比 + 粗颗粒（Tri-X 400 look）`。

> 反套路备注：本例刻意避开了 `Teal and Orange + Volumetric Mist + Hyper-saturated Wet Neon` 三件套，保留真实暗部与自然光源衰减，才能贴合“别太假”的硬意图。
