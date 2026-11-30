# 模板 01 · 文生图（观察式长描述）

适用：**Qwen-Image-2.1**（官方改写器口径）；Krea 2 / MiniMax 也可借用其"位置锚定 + 光线成句"的部分。
体量：**约 20 句 / 400–500 词**。短需求也要写到这个体量——短需求意味着你替用户发明了大部分画面。

---

## 骨架（照这个顺序填）

```text
[1] 开场句（约 20 词）
    The image is a ⟨vertical|wide|square|tall⟩ ⟨style⟩ ⟨photograph|poster|illustration|scene|
    portrait|infographic|close-up|graphic|page|card|sheet|logo⟩ of ⟨subject⟩, ⟨background and palette⟩.

[2] 背景与承载面（紧跟开场句，不要放最后）
    Behind ⟨subject⟩, ⟨surface / wall / sky / ground⟩ in ⟨modifier + color⟩ …

[3] 上带
    Across the top, ⟨headline / header bar / sky / ceiling⟩ …

[4] 中部左 → 中 → 右（每区 1–2 句，句首要带位置短语）
    On the left side of the frame, …
    In the centre, …
    On the right, …

[5] 下带
    Across the lower third, ⟨footer / foreground / ground plane⟩ …

[6] 画面文字（有字才写；每条：位置 + 外观 + "字面量"）
    ⟨位置⟩, ⟨字重/颜色/大小写⟩ ⟨元素类型⟩ reads "⟨逐字内容⟩".

[7] 光线单独一句
    The lighting is ⟨source⟩, ⟨direction⟩, ⟨quality⟩ …

[8] 收尾总览（只写一句，不要追加第二个总结）
    The overall composition ⟨is|uses|feels⟩ …
```

**位置短语要求**：全文 8–14 个（约 10 个），**必须覆盖四角 / 边缘 / 中心**，不能全挤在中间。
**约 1/3 的句子要以位置短语开头**。

---

## 占位符填空版（直接复制改）

```text
The image is a [vertical|wide|square] [photorealistic|minimalist|flat-vector|cinematic|watercolour|isometric|editorial|hand-drawn|3D-rendered|retro] [photograph|poster|illustration|scene|portrait|infographic|close-up|graphic|page|card|sheet|logo] of [主体], [背景与整体色调].
Behind [主体], [承载面/环境] in [修饰词+颜色] with [材质细节: brushed metal / coarse linen / frosted glass / weathered wood / paper fibre].
Across the top, [上带内容] .
On the left side of the frame, [左侧元素] , [材质与颜色].
In the centre, [中心主体] , [姿态/状态] , [与周围物体的空间关系].
On the right, [右侧元素] , [细节].
Across the lower third, [下带/前景] .
[位置], a [字重/颜色/大小写] [元素类型] reads "[逐字文字]".
The lighting is [光源], [方向], [质感], leaving [阴影与高光描述].
The overall composition [is|uses|feels] [平衡与对称], [色调], [风格], [氛围].
```

---

## 写的时候必须遵守（否则会被模型忽略或退化）

| 规则 | 反例 → 正例 |
|---|---|
| 观察不指挥 | ~~Create a~~ → `The image is a …`；~~make sure the text is sharp~~ → 直接描述清晰的字体 |
| 无质量词 | ~~masterpiece, 8K, highly detailed, award-winning~~ → 删掉 |
| 颜色带修饰 | ~~red~~ → `deep crimson`；~~blue~~ → `muted slate blue` |
| 材质具体 | ~~metal~~ → `brushed metal`；~~glass~~ → `frosted glass` |
| 枚举不概括 | ~~several items~~ → `three ceramic cups`；~~various decorations~~ → 逐个点名 |
| 年龄不写数字 | ~~a 28-year-old woman~~ → `a woman in her late twenties` |
| 物体写类别 | ~~iPhone~~ → `a silver smartphone`（用户点名品牌除外） |
| 不确定要对冲 | `appears to be`, `likely`, `a notebook or a tablet` |
| 物理自洽 | 阴影背离光源；反射与前方物体一致；相邻物体比例一致 |
| 比例不进正文 | 比例只写在 `wh_ratio` 字段里 |
| 一段到底 | 除非画面真是分区块叠出来的（面板/卡片/幻灯片），才逐区一段 |

> ⚠️ **`cfg = 1` 时负面提示词完全无效**（官方路径 cfg 就是 1）。
> 所有"不要 XX"都必须**改写进正向提示词**——官方模板自己就是这么做的，末尾用
> `Absolutely no text, no typography, … pure imagery only.` 压制乱入文字。

---

## 文字渲染专项（这是 Qwen-Image-2.1 的强项，要写足）

- 每处文字：**位置 + 外观（字重/颜色/大小写/相对字号） + `"逐字内容"`**。
- 文字保持**原语言**：中文、日文、韩文、俄文、阿拉伯文都写原文，不要转写。
- 换行写成 `a second line`，**不要在引号里塞真实换行**。
- 不该被读的字（远处招牌、玻璃后的标签、密集正文）要写 `blurred` / `indistinct` / `too small to read`，**不要编造字母**。
- 图表/表格里的**坐标轴、刻度标签、图例项、系列名、单元格数值全是文字**，要逐条写出来。

---

## 透明背景素材（RGBA 专用，官方包裹句）

ComfyUI 官方模板给出的**唯一权威包裹句**（前后固定，中间塞你的描述）：

```text
This is an RGBA format image with transparency. [你的主体描述，按上面的骨架写]. The image has an alpha channel and a transparent background.
```

- **保存必须选 PNG**，否则 alpha 通道会丢。
- `cfg = 1` 时 **`negative_prompt` 不生效**（官方路径 cfg 就是 1）；只有真的要写负面提示词才调高 cfg。
- 步数：官方 pipeline 用 euler 约 **40–50 步**（ComfyUI 模板默认 25 起步；更高级采样器需要步数更少）。
- 原生 2K 出图 = 比例 `1:1` + 4 百万像素（2048×2048）；**尺寸尽量取 32 的倍数**。

---

## 常用画幅对照（写进字段，不写进正文）

| 用途 | 比例 | 官方尺寸 |
|---|---|---|
| 方形/头像/图标/专辑封面 | 1:1 | 2048×2048 |
| 横向默认 | 3:2 | 2528×1696 |
| 竖向默认 | 2:3 | 1696×2528 |
| 宽银幕/演示/视频封面 | 16:9 | 2752×1536 |
| 手机屏/竖版海报 | 9:16 | 1536×2752 |
| 平板/相册横版 | 4:3 | 2400×1792 |
| 竖版相册 | 3:4 | 1792×2400 |
