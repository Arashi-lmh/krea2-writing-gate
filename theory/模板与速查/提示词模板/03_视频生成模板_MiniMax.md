# 模板 03 · 视频生成（MiniMax / Hailuo）

适用：**MiniMax Hailuo / H3**。视频提示词与图像提示词是两种语言——这里是完整写法。

---

## 一、先记住四条配比法则（官方）

| 法则 | 内容 |
|---|---|
| **四段公式** | `[Subject/Action] + [Environment] + [Camera Movement/Lens] + [Lighting/Mood]`（**顺序即优先级**） |
| **70/30** | **70% 权重给主体与核心动作**，30% 给镜头路径与环境 |
| **2+1** | 一次生成最多 **2 个主空间轴 + 1 个次级质感**；再加轴 → 畸变概率约 ×3 |
| **Subtractive Motion** | 一条 clip **只保留一个主运镜** |

**长度有两套口径，按任务选（不矛盾）**：

| 任务 | 长度 | 依据 |
|---|---|---|
| 单镜头、追求稳定 | **40–70 词** | 官方 Hailuo 模块化建议（细节量与模型聚焦的平衡点） |
| 多镜头分镜、要精确控制 | 结构化长提示词，**上限 7000 字符** | H3 V2 官方 API 规范（社区实战最长用到 6602 字符：逐秒分镜 + 画面文字 + 解剖锁定 + 焦段 + 音频线索表） |

**时长**：`duration` 4–15s，**4–6s 最稳**（再长会 temporal drift）。

**模型事实（H3，2026-07-31 发布）**：原生 **2560×1440 @ 24fps**；**音频与画面同一次生成**（环境音、拟音、对白落在你指定的那一帧，不是后期贴的）；
**Omni Reference 单请求最多 9 张参考图 + 3 段参考视频 + 3 段参考音频**。

---

## 二、基础模板（单镜头，最常用）

```text
[主体 + 正在做的具体动作，带工具/细节] , [环境与陈设] , [一个主运镜 + 镜头焦段] , [光线与氛围] .
```

**官方对照示例**：
- ❌ `Dynamic orbiting shot of a chef plating a dessert.`（运镜压过主体 → 厨师的手会变形）
- ✅ `A chef carefully plating a delicate chocolate dessert with tweezers, slow clockwise overhead orbit, shallow depth of field.`

| 槽位 | 可填内容 |
|---|---|
| 主体+动作 | 谁/什么 + **具体的**动作 + 工具/被操作物（越具体越能锚住几何形状） |
| 环境 | 地点 + 材质陈设；**主体优先时环境要简化**（`clean studio background`） |
| 运镜+焦段 | 一个主运镜（见模块库）+ `35mm` / `85mm` / `wide-angle 24mm` / `telephoto 100mm` |
| 光线氛围 | `soft warm cinematic lighting` / `cool studio lighting with blue accents` / `soft dramatic side-lighting` |

---

## 三、运镜模块库（直接粘）

| 模块 | 写法 |
|---|---|
| 环绕 | `Slow clockwise orbit` / `Counter-clockwise orbital move` |
| 跟拍 | `Side-profile tracking shot` / `Parallel follow cam` |
| 揭示 | `Slow pull-back reveal` / `Crane shot rising from ground level` |
| 推/拉 | `Slow steady push-in` / `Fast aggressive pull-out` |
| 转场·甩镜 | `Whip pan from left to right:`（**放句首**） |
| 转场·氛围 | `Soft focus fade-out with golden light leaks` |
| 拟真机位 | `Steadycam follow` / `Handheld subtle shake`（避免"诡异顺滑"） |

> **不要写数值**：~~`Zoom 20%`~~ → `Cinematic focal length shift` / `Dolly-in motion`。

**Legacy v1 的 15 个精确镜头指令**（要写死机位时用）：
`Truck` `Pan` `Push` `Pedestal` `Tilt` `Zoom` `Shake` `Tracking` `Static`
- 组合：`[Pan left,Pedestal up]`（**≤3 个**）；顺序：`…[Push in], then…[Pull out]`
- 用这套时必须把 `prompt_optimizer` 设为 **`false`**（否则会被改写）

---

## 三·补、社区验证过的完整骨架（274 条实测库提炼）

> 来源：[awesome-minimax-h3-prompts](https://github.com/xianyu110/awesome-minimax-h3-prompts)（274 条，MIT）。
> 与官方口径的差别：**从"描述一帧"升级为"导演时间、镜头与声音"**。

```text
时长 / 画幅 / 风格  →  SCENE（场景上下文）  →  按秒 SHOT BREAKDOWN（0-4s — …）  →
CAMERA（镜头运动）  →  LIGHTING & PALETTE（光线与色调）  →  AUDIO（声音）  →  AVOID（负向约束）
```

### 八条实操铁律（库作者读完全部 274 条后的总结）

| # | 规则 | 说明 |
|---|---|---|
| 1 | **一条提示词只做一件事** | 片段 4–15s，**一个清晰节拍胜过硬塞三个** |
| 2 | **镜头运动必须写明** | dolly in / pull back / tracking / handheld drift / drone descent——**不写就得到固定三脚架** |
| 3 | **把声音写出来** | H3 原生出同步音频：点名环境音、动作音，甚至一句对白 |
| 4 | **光线与色调先定** | **一句光线/色彩决定整片观感** |
| 5 | **给时间** | 慢动作 / 实时 / 延时，以及**节拍落在第几秒** |
| 6 | **参考图管身份，提示词管动作** | 最多 9 张参考图锁脸/服装/产品；提示词说"发生了什么" |
| 7 | **切成带时间码的分镜** | 最强的提示词读起来像**镜头表**：`0-4s — …`、`4-8s — …` |
| 8 | **明确写出你不要什么** | **几乎所有高质量提示词都以负向约束收尾**（不要多余肢体、不要画面文字、不要镜头抖动） |

### 进阶：10 段式长结构（最强的一档，社区称 maxescu 式）

两个关键创新：
- **`LOCATION MAP`**：用 **x% / y% 坐标**描述画面内位置，比方位词精确得多。
- **`POSITIVE LOCKS`**：**把禁止项写成"正向锁定"**（如"角色始终保持原设计"），而非负向词。

### 可直接借用的长分镜开头

```text
[FORMAT] Exactly 15 seconds, horizontal 16:9, photorealistic …… with native synchronized …… audio and music.
[OMNI REFERENCES] [Image1] = <角色/身份> ; [Image2] = <场景> ; [Image3] = <产品/道具>
0-4s — …   4-8s — …   8-12s — …   12-15s — …
LIGHTING & PALETTE: …
AUDIO: …
AVOID: no extra limbs, no on-screen text, no camera shake.
```

### 两条容易吃亏的细节

- **不要翻译提示词**：社区明确说明——**翻译后的提示词生成不出同一个片段**（库里 214 英文 / 13 中文 / 13 日文，都保持作者原语言）。
- **超长提示词确实有效**：该库最长 **6602 字符**（逐秒分镜 + 画面文字 + 解剖锁定 + 焦段 + 帧级音频线索表），H3 V2 上限为 7000 字符。

---

## 四、多镜头 / 带声音模板（H3-Context-IR 官方范式）

```text
integrated_multimodal_description: [Shot 1] <镜头类型+运动> <主体位置朝向> <外貌材质> <环境陈设> <光线色彩> <动作情绪>
[Shot 2] At 00:0X.XXX, <切点后的镜头与内容> …

overall_soundscape: <环境音 / 音效层>

non_diegetic_music: <画外配乐>
```

**规则**：
- 分镜用 `[Shot N]`；切点用时间码 `At 00:02.800,` 写明。
- **音频必须独立成段**，绝不混进画面描述（H3 原生出立体声）。
- Shot 内部顺序：镜头类型+运动 → 主体位置朝向 → 外貌材质 → 环境陈设 → 光线色彩 → 动作情绪。
- 想让官方帮你生成这种结构化提示词：`POST /v2/h3_context_ir`（**只返回提示词，不出视频**）。

---

## 五、I2V（图生视频）模板 —— 做系列/带货/口播必用

**主图是"地面真相"，提示词只写"往外发生什么"**：

```text
[从这张图出发发生的动作] , [一个主运镜] , [光线氛围] .
```

官方示例：`Pull focus to the people in the background and add more steam to the ramen bowl.`

**要点**：
- **不要**在 I2V 里重新描述整张图——主图已经给了。
- **主图必须信息充足**：官方明确指出信息贫乏的首帧会削弱 3D 几何推断，复杂运镜时主体会"解体/融化"。
- **主图机位要与运镜兼容**：要环绕就别用平铺俯视图，用 **3/4 视角**。
- 参考资源上限：**9 张参考图 + 3 段参考视频 + 3 段参考音频**（Omni Reference）；**图生视频与参考生视频互斥**。

### 跨片段一致性：手动关键帧 / Stitch 接龙

1. **立锚**：生成第一个 4 秒片，**记录 seed 与参考图哈希**
2. **抽尾帧**：导出该片**最后一帧**
3. **换轴**：用它当下一段首帧，引入下一个运动轴

---

## 六、多参考图指派模板

```text
Image 1: <这张图提供什么（人物身份/服装/场景）>
Image 2: <这张图提供什么>
Core story: <整体叙事>
Tone: <调性>
<剪辑/节奏要求>
```

参考视频或音频时用**自然语言描述关系**：
*"Reference the Hitchcock camera movement from Video 1, have the character in Image 2 sing…"*

---

## 七、参数清单（图像 vs 视频，别搞反）

| 项 | 图像 image-01 | 视频 H3 V2 |
|---|---|---|
| prompt 上限 | 1500 字符 | 7000 字符 |
| `prompt_optimizer` | **默认 `false`** | **默认 `true`**（H3-Max 用 `extra.prompt_expansion_mode`：`disabled`/`balanced`/`quality`） |
| 比例 | `aspect_ratio` 8 档，**优先于** width/height（512–2048，8 的倍数） | **t2v 的 `ratio` 必填且不能 `adaptive`；i2v 恒 `adaptive`** |
| `n` | 1–9（默认 1） | — |
| 时长 | — | 4–15s（4–6s 最稳） |
| 参考资源上限 | `subject_reference` 单张 | **Omni Reference：9 图 + 3 视频 + 3 音频** |
| 原生输出 | — | **2560×1440 @ 24fps，音频同次生成** |

**图像提示词建议顺序**：主体 → 服装 → 景别机位 → 场景地标 → 风格流派 → 质感 → 以 `photorealistic` 收口句尾。
**图生图锁主体**：`subject_reference`（**仅 `character`**、单张、建议**正脸单人照**、<10MB）。

---

## 八、交付前的视频专项自检

- [ ] 词数在 **40–70** 之间（不是 400 词！）
- [ ] **主体+动作占约 70% 篇幅**，运镜环境约 30%
- [ ] 只有 **一个主运镜**；最多 2 个空间轴 + 1 个质感
- [ ] 运镜用了**术语**而非数值（没有 `Zoom 20%`）
- [ ] 时长 4–6s；需要更长就**拆段接龙**
- [ ] 有声音需求时，`overall_soundscape` 与 `non_diegetic_music` **独立成段**
- [ ] 多镜头用 `[Shot N]` + 时间码
- [ ] I2V 只写"往外发生什么"，没有重述主图
- [ ] 主体优先时环境已简化
- [ ] 计划生成 **3 个变体**（官方 3 变体法则）
