\---

name: Calm Core Design Skill

description: |

&#x20; 一套完整的“宁静核心 (Calm Core)”设计美学规范，用于生成温暖、克制、具有纸张感和呼吸感的数字界面、互动论文、海报、数据看板等。

&#x20; 包含色彩系统、字体排版、阴影质感、动效交互以及严格的反模式清单，帮助 AI 产出有辨识度、非“AI 味”的设计。

version: 1.0

author: Customized for Calm Core Aesthetic

tags: \[design, calm-core, ui, aesthetic, warm, minimal]

\---



\# Calm Core Skill ｜ 宁静核心设计规范 v1.0



> \*\*适用场景\*\*：互动论文、数字海报、知识型网页、数据可视化、品牌书册、任何需要“温暖、可信、专注”气质的界面设计。  

> \*\*核心精神\*\*：不炫耀，不打扰，像一本装帧精良的旧书，像一张写满笔记的优质纸张。



\---



\## 一、核心理念（必读）



\- \*\*设计目标\*\*：让用户感到安全、平静、被尊重。降低认知负荷，延长阅读时间。

\- \*\*情绪关键词\*\*：温暖｜克制｜精确｜纸张感｜呼吸感｜信任

\- \*\*拒绝一切“AI 感”套路\*\*：无毛玻璃、无紫粉蓝渐变、无巨型圆角、无夸张动态。



\---



\## 二、色彩系统（严格遵循）



\### 主背景（画布）

\- 日常背景：`#F5F5F0`（米白，带极轻微暖灰）

\- 深色模式（如需要）：`#2B2A27`（深炭色，但建议少用）



\### 卡片 / 区块

\- 普通卡片：`#FFFFFF` 或 `#FAF9F6`

\- 强调卡片：`#F0EDE8`（极浅灰，仅用于轻微区分）



\### 文字颜色

\- 正文：`#1C1C1A`（深炭棕，非纯黑）

\- 辅助文字：`#5A5A56`（中灰色）

\- 纯白文字（仅用于深色背景）：`#F5F5F0`



\### 品牌强调色（唯一高亮）

\- 主色：`#CC785C`（陶土橙/赤陶色）

\- 辅助点缀：`#D4C9B8`（哑光驼色，用于分割线、次要标签）

\- 禁止使用任何蓝、紫、粉、翠绿作为强调色。



\### 色值速查表

| 用途 | 色值 |

|------|------|

| 背景画布 | `#F5F5F0` |

| 卡片白 | `#FFFFFF` |

| 主文字 | `#1C1C1A` |

| 强调色 | `#CC785C` |

| 分割线 | `#E5E0D8` |

| 阴影色 | `rgba(0,0,0,0.04)` |



\---



\## 三、字体系统（核心特征：纤细、锐利、有温度）



\### 字体族选择（按优先级）

1\. \*\*英文 / 数字\*\*：优先使用 `Space Grotesk`（Light 300 或 Regular 400）—— 几何感强、笔画末端锐利。  

&#x20;  CDN：`@import url('https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500\&display=swap');`

2\. \*\*中文\*\*：使用 `思源宋体`（Source Han Serif SC）ExtraLight 或 Light 用于标题/品牌；正文使用 `思源黑体`（Source Han Sans SC）ExtraLight 或 Light。  

&#x20;  CDN（中文网字计划）：  

&#x20;  `<link href="https://cdn.jsdelivr.net/npm/cn-fontsource-source-han-sans-sc-vf/font.css" rel="stylesheet">`  

&#x20;  `<link href="https://cdn.jsdelivr.net/npm/cn-fontsource-source-han-serif-sc-vf/font.css" rel="stylesheet">`

3\. \*\*备选系统字体\*\*：`"PingFang SC", "Microsoft YaHei", system-ui, sans-serif`



\### 字重与字号（排版节奏）

| 层级 | 字号 | 字重 | 备注 |

|------|------|------|------|

| 超巨型数字（排名/页码） | 48–72px | 300（Light） | 使用无衬线，颜色陶土色 |

| 主标题（H1） | 32–40px | 300–400 | 中文用宋体细，英文用 Space Grotesk Light |

| 次标题（H2） | 24–28px | 400 | 同上 |

| 正文 | 16–18px | 300–400 | 中文用黑体细，英文用 Space Grotesk Regular |

| 小标签/脚注 | 12–14px | 300 | 字距 +0.05em |



\### 字母间距（Tracking）

\- 标题：`letter-spacing: 0.04em`

\- 正文：`letter-spacing: 0.02em`

\- 全大写英文：`letter-spacing: 0.08em`



\---



\## 四、排版与留白（呼吸感）



\- \*\*行高\*\*：正文 `1.8`，标题 `1.4`。

\- \*\*段落间距\*\*：至少 `1.5rem`。

\- \*\*页面边距\*\*：左右留白 ≥ 10%（桌面端），移动端 ≥ 5%。

\- \*\*卡片内边距\*\*：`2rem` 起，绝不让文字贴边。

\- \*\*避免文字居中\*\*（除短标题外），优先左对齐，建立稳定的阅读基线。



\---



\## 五、阴影与质感（纸张堆叠）



\- \*\*卡片阴影\*\*：使用多层柔和阴影，模拟 2–3 张纸的厚度。

&#x20; ```css

&#x20; box-shadow: 

&#x20;   0 1px 2px rgba(0,0,0,0.03),

&#x20;   0 4px 8px rgba(0,0,0,0.03),

&#x20;   0 10px 20px rgba(0,0,0,0.02);六、动效与交互（极简、克制）

过渡时间：0.25s ease 或 0.3s cubic-bezier(0.165, 0.84, 0.44, 1)



点击反馈：轻微缩放 transform: scale(0.98)，持续时间 0.15s。



悬停：仅改变阴影或颜色透明度，禁止位移、旋转、抖动。



加载/进度：使用纯色圆环或极淡的进度条，不加花哨动画。



七、反模式清单（绝对禁止）

❌ 纯黑 #000000 或纯白 #FFFFFF 作为大面积背景

❌ 高饱和渐变（紫→粉、蓝→紫等）

❌ Inter / Roboto / system-ui 作为主要字体（太普通）

❌ 大圆角（> 20px）或完全圆形按钮

❌ Emoji 作为图标（改用 SVG 线条图标）

❌ 毛玻璃效果（backdrop-filter）

❌ 彩色阴影或霓虹光效

❌ 非必要的装饰性元素（线条、几何碎片）

❌ 对比度 < 4.5:1 的文本

❌ 任何形式的“科技感”闪烁粒子或网格背景



八、典型页面布局（供参考）

互动论文 / 长文阅读页

顶部：极简导航（仅 logo 和必要链接），使用细字重。



主内容区：宽度 720px（桌面），居中，背景为米白画布。



标题区：大号衬线标题 + 作者 / 日期（小号无衬线）。



正文：段落间有宽行距，图片或图表为棕褐色调或低饱和度。



引用块：左侧细竖线（陶土色），斜体衬线字。



脚注：极小字体，置于页面底部。



数据看板（极简版）

背景米白，卡片为纯白，带纸张阴影。



图表使用陶土色 + 深灰，禁用彩色渐变。



标题使用衬线细体，数值使用无衬线极细。

九、音频生成与背景音乐创作提示词

当需要为 Calm Core 风格的项目创作或选择背景音乐时，遵循以下听觉美学：



音乐风格定位：接近 lofi / downtempo / ambient，但更克制、更有“工程感”——参考 Anthropic 官方 Claude FM 频道的选曲逻辑。



核心听觉特征：



无歌词或仅含极少量 vocal chop（不干扰阅读/思考）



无强烈的副歌或旋律高潮（保持平稳的能量曲线）



节奏稳定，BPM 70–90（适中的慢速）



音色温暖：钢琴、原声吉他、柔和的合成器 pad、黑胶底噪



结构简洁：2–4 个核心乐句循环，逐渐叠加细微变化



AI 音乐生成提示词模板（适用于 Suno / Udio / Soundraw 等）：



text

\[曲风标签] lo-fi, downtempo, ambient, chillhop, instrumental

\[情绪关键词] calm, warm, focused, minimal, thoughtful, cozy

\[乐器偏好] soft piano, warm synth pads, light acoustic guitar, vinyl crackle

\[结构要求] no vocals, no strong drop, smooth loop, 70-90 BPM, gentle dynamic variation

\[场景描述] background music for reading, coding, writing, or studying

中文版：



text

轻缓的 lofi 器乐，无歌词，钢琴与温暖合成器为主，节奏 75 BPM 左右，平稳循环，适合专注阅读或写作的背景音乐，带有黑胶底噪的怀旧感。

音频反馈的视觉转化（音乐可视化）：



若需要将音频能量可视化，使用极简波形或柔和的柱状图。



颜色：使用陶土色 #CC785C 和米白 #F5F5F0 作为波形/柱状的主色。



动效：波形随低频缓慢呼吸，避免闪烁或跳跃幅度过大的动画。



3\. 推荐参考曲目与歌单

官方参考：Anthropic 官方 YouTube 频道 - Claude FM（2026 年 5 月推出，音乐人精选策划）。



风格参考艺术家：Nils Frahm（新古典钢琴）、Ludovico Einaudi（极简钢琴）、Tycho（氛围电子）、DJ Okawari（爵士器乐 hip-hop）。



平台搜索关键词："Calm Core" music aesthetic、"thinking and building" playlist、"Claude FM" style。

十、插图与图形规范
本模块定义 Calm Core 风格的插图、图标、装饰图形的创作规范。

1. 核心风格定义
Calm Core 插图是一种 “手绘涂鸦风”与“极简图标风”融合的设计语言，可概括为 “有温度的极简主义”——用随性的画风传递清晰直观的信息。

2. 四大核心特征
① 粗犷不规则的手绘线条
核心要求：不使用规整平滑的矢量线条。

线条特征：边缘略微抖动、粗细不均，仿佛用马克笔或毛笔随手勾勒。

目的：弱化数码感，增添生动、随意和手工温度。

技术实现：若使用 AI 生图工具，提示词中包含 "hand-drawn style"、"rough sketch"、"wobbly outline"；若使用矢量工具，可对标准路径应用 "粗糙化" 或 "抖动" 滤镜。

② 极致简练的图形概括
核心要求：高度去细节化，只保留物体的核心轮廓和识别特征。

示例：

锁眼 → 一个圆圈 + 一个椭圆切口

声波 → 3–4 根曲线

花苞/植物 → 几个圆点 + 一根曲线

原则：留白极多，视觉干净利落。每个图形不超过 5–8 个笔画。

③ 低饱和与点缀色运用
主色：黑白高对比度（黑色线条 + 白色/米白背景）。

点缀色：仅使用低饱和度的 红褐色/陶土色 #CC785C 作为色块背景。

用法：色块作为图形的衬底（如方形、圆形色块），起到衬托作用，增加色彩层次，不显杂乱。

禁止：其他任何彩色（蓝、紫、粉、绿等）用于插图。

④ 功能化与场景化
定位：这些图形是功能性图标，而非纯装饰。

特征：造型直白易懂，适合用作 APP 引导页插图、新手指南、UI 图标、情境说明图。

场景示例：

空状态页面（无数据 / 暂无内容）

功能介绍 / 新手指南

交互反馈（成功 / 等待 / 提示）



3. 插图使用原则
场景	插图尺寸	线条粗细	点缀色
大图 / 引导页	200–400px	较粗（2–4px）	可有陶土色色块背景
中等图标 / 功能说明	64–128px	中等（1.5–2.5px）	可有可无
小图标 / UI 控件	24–48px	较细（1–1.5px）	不建议加色块，保持黑白
4. AI 插画生成提示词模板
当需要生成 Calm Core 风格插图时，使用以下提示词模板：

英文版：

text
A hand-drawn, rough sketch style illustration in black ink on warm off-white paper. 
Minimalist line art with wobbly, uneven strokes, generous negative space. 
[描述主体，如：a person sitting at a desk with a laptop, surrounded by floating music notes]
No shading, no complex details, no color except a small terracotta (#CC785C) square as background accent. 
Style: warm minimalism, functional icon, casual sketch, analog feel, clean composition.
中文版：

text
一幅手绘涂鸦风格的极简插图，黑色线条绘制在米白色背景上。线条边缘略微抖动、粗细不均，留白充足，构图干净。
画面主体为：[描述主体，如：一个人坐在桌前用笔记本电脑，周围飘浮着音乐符号]。
无阴影、无复杂细节，无色彩，仅使用陶土色（#CC785C）小色块作为背景衬托。
风格：有温度的极简主义，功能型图标，随性手绘感。
5. 反模式（插图专用）
❌ 过于平滑、完美的矢量线条（像 AI 生成的统一轮廓）
❌ 复杂细节、阴影、渐变、3D 效果
❌ 彩色线条（线条必须为黑色或极深炭色）
❌ 多色点缀（仅允许陶土色一种点缀色）
❌ 写实风格、拟物风格
❌ 带表情/情绪的五官细节（保持匿名、通用的人物轮廓）
❌ 用于纯装饰（必须具有功能意义）







