---
name: cinematic-poster-redesign
version: 2.0.0
description: |
  电影感角色海报的**稳定写法门禁**（本机实证重构版）。默认输出**两层提示词**——结构层（一采：机位/姿态/占幅/标题/签名位/留白）
  ＋细节层（二采 denoise 0.42：只改头发材质、光、字面、签名）——喂 krea2 turbo 两层工作流；也可合并为单段散文供通用 T2I。
  默认 **P2 强动态**（协调大动作＋头发同向大弧出框＋人体力学锚），P1 强对抗仅用户点名启用；
  服装零描写、不做大透视、cfg=1 不写否定句、细节层禁颗粒句、LoRA 默认不挂。
  **巨构只是可选装置**（题材需要尺度锚时才上），不是每张海报的必需件。
  Use when 用户要角色海报 / 主视觉 / 大字版式 / KV / 电影感海报，上传参考图要"做成海报"，
  或要求重构 / 升级海报 skill 时。
agent_created: true
---

# Cinematic Poster Redesign

## Overview

把用户的一句描述 / 标签表 / 上传图，变成一张**电影感角色海报**的提示词（巨构只是可选装置，不是默认）。默认交付**两层**：

- **结构层**（一采，denoise 1.0）——机位、姿态部位锚、占幅、标题位、签名位、留白（需要时加巨构）；
- **细节层**（二采，denoise 0.42）——头发材质、光、标题字面、签名材质。

只有一采时，按 `references/two-layer-templates.md` §6 合并成单段散文（≤4,000 字符）供通用 T2I。

**固定不变量（永远保留）：**

1. **一个主导英雄**，整身约占画高的 2/3–4/5（上限随姿势，见 `references/two-layer-templates.md` §2）。
2. **一个超大标题**：顶 1/8 带、横贯全幅、字缘干净、可被主体裁切；**没有小字**。
3. **图形线叠加在场**；准星**可选** —— 要圆就写分段弧，不要赌"一句画出整圆"。
4. **冷底 + 暖/对比点缀是默认之一，不是唯一解**；暖底、单色、双色都合法，随用户与母题。
5. **电影感、高对比、有气氛**。
6. 每个具名角色只出现一次 `Name FROM Franchise`。
7. **默认 P2 强动态**（协调大动作 ＋ 头发同向大弧出框 ＋ 人体力学锚）；P1 强对抗仅用户点名启用。

**自适应原则（核心规则）：** 具体处理**永远不是固定套餐** —— 线母题、点缀色、构图变体、情绪，都由三个驱动源现场决定，优先级：

1. **上传的参考图**（最高）—— 提取主色、线型、取景、情绪；
2. **用户关键词 / 标签**；
3. **由角色身份 / 原型推断**。

不要默认回到"十字线 + 准星 + 网格 + 指纹"。每张都要换。二次元与写实都能出，靠切换风格块。

## When to Use

- User uploads an image and asks to "make a poster like this", "redesign as a movie poster", or "大字海报".
- User gives a one-line description or a tag list ("a lone swordsman", "hatsune_miku ... vocaloid") and wants a cinematic poster prompt.
- User explicitly references the reference posters' aesthetic (large title, lines, no small text).
- 用户要**巨构海报 / 主视觉 / KV / 角色海报 / 电影感海报**，或说"要动态""要张力""要能出成品"。
- 用户要**改这张海报 skill**（重构、升级、并把资料库理论回灌）。

Do **not** use for: general illustration prompts, logo design, or non-poster layouts.

---

## 0. 默认路径 · 硬规则（先读，违反即废稿）

> 全部来自本机实证（资料库 12/13 号，2026-11-16）。每条后面标来源与等级；冲突时以理论库为准。

1. **默认 P2 强动态**：协调大动作 ＋ 头发同向跟随大弧线 ＋ 出框。**P1 强对抗（辅形反向 / 冲突拉扯）非用户点名不开启。**（用户定调）
2. **人体力学前提**：动态姿势必须先是一个真实身体做得出的动作。**力学锚五条必带**：髋带肩随 / 脊柱一条连续弧 / 头平衡在胸上 / 四肢随同一动作弧 / 动作有发力来源。（12 §2-0，B）
3. **动态写"失衡"，不写"承重"**：整体离地 ＋ 影子分离可落地；**迈步类局部离地 0/3**；动作区禁 `weight rests` / `knees softly bent` / `hips level` 这类稳定谓词。（12 §2-1/2，B）
4. **动作 / 表情走事件式**：`caught mid-laugh`、`sings into the microphone`、`leaps and spins off one strong push`。禁属性式（`dynamic pose`、`face is built around a grin`）。（12 §3/§8.1，B）
5. **服装零描写**：角色认得时，名字携带设计 —— 不写材质 / 剪裁 / 配件 / **服装动态**。例外只有长风衣 / 披风 / 飘带这类"本身为视觉点存在"的服饰；**头发属角色本体，可写甩动**。（2026-11-15 用户硬约束）
6. **不做大透视**：平视机位 ＋ 肢体平行画面。**邀请类开掌前伸是唯一例外**（掌心向上、胸高身侧、与持物手空间分离）。（12 §2-7 / §8.6，B）
7. **cfg=1 否定无效（数学级 A4）**：一切排除写成**正面目标态**。原 skill"否定句照写实测有效"**改判为无效且有害** —— 否定句会诱发标题脏边。（总纲 v2 A4 ＋ 12 §4）
8. **细节层禁颗粒授权句**：不写 `fine grain` / `dust catching the light`；地面写 `smooth poured surface with a soft even sheen`，空气写 `the air stays clear`。（12 §8.2，B）
9. **LoRA 默认不挂**：bf16 两层零 LoRA 是画质最干净基线。`wlop ≥ 0.20` 在本栈确定性纯噪声；如用户点名要画师 / 光效 LoRA，唯一已验证安全档是 `wlop 0.10 + light 0.60`，且画质代价**挂起中**。（12 §8.7/§8.8，B/C）
10. **写角色前联网核实**：官方英文名 / 作品英文名 / 母题来源 / 年龄与形态。母题从官方设定挖（名字含义 / 象征物 / 代表色 / 概念句），不用二设。（A）

> 反过来：**不满足第 1–9 条任何一条，就不算按本 skill 出稿**；第 10 条是流程硬门。

> **体裁与装置**：巨构只是海报里的一种装置 —— 题材需要"尺度锚 / 母题结构"时才用；没有这个需求就留干净背景，**海报 ≠ 必须有巨构**。门禁管的是"写法稳不稳"，不是"元素够不够多"。

## 年龄与内容边界（硬性）

- **按官方设定呈现**：年龄、服装、造型都以官方资料为准，不凭印象改编。
- **未成年角色只按官方服装与公开场景呈现**，不添加任何暴露或亲密元素；群像中只要有一名角色按官方设定未成年，整张图都按这条执行。
- **不做暴露或亲密场景描写**：不写私密场景、不放大身体展示；服装只作为角色设计的一部分出现。
- 其余海报约束（单个大标题、无小字、线条叠加、纯英文、提示词预算）不变；**色调不在此列** —— 冷底 + 暖点缀只是默认之一（用户点名暖调 / 单色时整幅照办）。

## Visibility Rules (hard) — title, reticle and signature must survive generation

Three elements are the most fragile in generation: the **title**, the **reticle**, and the **signature**. Title and signature each get their **own slot**; the reticle is optional and only needs a spec when you use it.

- **Title in quotation marks.** The task line opens with `Create a … poster titled "TITLE", featuring CHARACTER as the only physical character, …`. Quotation marks mark the string as *literal text to be rendered*, and the title is locked in before any other element competes for attention. **标题位置写死在上 1/8 带**（见 `## Title Placement`）。
- **Reticle — 可选（不是必带）。** 需要时给四项：**尺寸**（`oversized`, `spanning most of the frame width`）· **对比**（`pale luminous white against the …`）· **位置**（`centered behind the figure's head and shoulders` / 锚在标题后）· **抗淡出**（`clearly visible and crisp`, `not fading into faint texture`）。⚠️ **闭合整圆常画不出**（C1/B2 对照）—— 要圆就写**分段弧 / 环身局部 / 被标题或人物遮断的弧**，别用一句"一整圈准星"赌它。
- **Signature with a quoted literal string.** `reading "Yelan"`, never `a signature of her name` — a model can only render the characters it is given. State its position, size, angle and that the letters stay legible.
- **不写权重语法。** Krea2 不解析 `(x:1.3)` 这类权重（机制级），写了不生效还可能被当成字面文字。要强调就换更强的谓词类型或更具体的部位锚。

## Signature Survival (hard) — the autograph is a standalone graphic element

The signature is **its own element on the poster plane** — not written on a prop. A quoted literal string (`reading "Kafka"`) tells the model *what* to draw, but the small free-floating cursive scribble is the single hardest thing for a diffusion model to render legibly. A standalone autograph therefore has to be **big, bold and deliberate** — the same anti-drop treatment the reticle gets.

**S0 — Standalone autograph (default).** Give the autograph **its own slot**（结构层里独立一句，紧跟标题句）and specify it like any other graphic element:
- **Size** — `spanning about a third of the frame width`. Never small.
- **Letterforms** — `bold looping script with heavy downstrokes, every letter individually legible`. Heavy strokes survive rasterisation; hairline cursive does not.
- **Contrast** — `warm amber on the dark background at full opacity`.
- **Space** — `clear empty space around it`, so the strokes have something to sit against.
- **Placement** — its own corner, separated from the title by dark space.

`A large hand-inked autograph reading "Kafka" set in bold looping script, spanning about a third of the frame in the lower right, heavy deliberate strokes, every letter individually legible, warm amber on the dark background at full opacity, clear empty space around it.`

**Fallbacks, in order, if the standalone autograph does not render:**
- **S1 — Entity-based.** Put the autograph on a **physical object inside the scene**: a signed lyric sheet, a calligraphic scroll, a ticket stub, a paper tag, a notebook cover, a vinyl sleeve. `a signed lyric sheet lying on the stage floor, its upper corner bearing a bold hand-inked autograph reading "Hatsune Miku" in legible block capitals, the paper catching the key light`. **✔ Verified rendering on Krea 2 (2026-11)** — but the user prefers the standalone form, so this is the fallback, not the default.
- **S2 — Block capitals.** `a hand-inked block-capital signature reading HATSUNE MIKU spanning a quarter of the frame in the lower right, letterforms clean and legible, high contrast against the dark background`.
- **S3 — Reserved slot + composite.** Describe a **clean empty high-contrast area** as the signature's home (`a clean empty corner in the lower right reserved for a signature`), deliver the poster without a signature, and add it in post (Photoshop / After Effects) or in a second masked inpaint pass. **This is the only 100% reliable route** — recommend it whenever the user says the signature or title did not appear.

**可靠性（本机实测，按此决定要不要报"必出"）：**

| 策略 | 命中率 | 用法 |
|---|---|---|
| S0 草书独立签名 | **2/5 seed** | 好看但不稳；用户接受挑 seed 时用 |
| **S2 方块大写** | 最稳 | 用户要"签名一定要有"时的默认 |
| **S3 预留空位 + 后期** | **唯一 100% 可控** | 交付说明里主动给这条退路 |

**细节层（二采）要"重画"签名，不要"保护"签名。** 0.42 下的 `保持不变 / left untouched / do not alter the signature` 一律无效，还会把它画回默认值。正确做法是给**三件**：材质 ＋ 笔画 ＋ 可读性 ——
`the autograph is matte gilded gold like gold leaf pressed flat onto the floor, softly brushed, its four letters heavy, separated and legible`。（12 §4，O 系列，B）

**关于负向输入。** 本机两层工作流两采都是 `ConditioningZeroOut`：cfg=1 时负向分支数学上不参与计算（总纲 v2 A4），**不要靠负向词排除文字**。若用户给过 `text, signature, watermark, letters…` 这类负向词，直接说明它在 cfg=1 下不生效，并改用正面写法。

**Never enumerate forbidden content inside the positive prompt.** Diffusion models do not execute negation — writing "no credit block, no small print, no Chinese, Japanese or other-script characters" feeds those concepts in and *invites* gibberish small print and CJK stray glyphs. State only what should be there, in positive form: `the only lettering in the picture is the large title and the signed sheet`. 旧 24 段制的第 23 段（禁止清单）因此**默认省略**。

Whichever strategy is used, say so in the delivery note, and tell the user what to do if it still does not appear (switch to S3).

## Colossal Structure (巨构) — 可选模块（题材需要尺度锚时才用）

**不是每张海报都要巨构。** 当题材需要一个"尺度锚 / 母题结构"时，加**一个**巨型构筑物给地点感与体量（建筑壳体 / 拱顶 / 机械 / 船体 / 桥 / 脚手架 / 钟表机构 / 塔 / 炼厂 / 管风琴 / 吊车）；没有这个需求就留干净背景 —— 留白本身就是版面的一部分。**巨构是选项，不是验收标准**；把它当每张必带件，会把画面塞满、挤掉人物。用的时候，它**待在底图背景里、从属于主体与图形层** —— 提供地点与尺度，不变成概念设定图。

Write **four** things about it:
1. **整体剪影** — what it is and how it reads at thumbnail size (`a colossal cathedral of blackened iron ribs`).
2. **材质与重复构件** — the material and the repeating structural members (arches / ribs / spokes / girders / cables / pipes / trusses / slats / balusters).
3. **裁切** — where the frame cuts it (`its legs continue out of the bottom of the picture`). Cropping is what makes it feel endless.
4. **人与结构的关系** — the subject embedded in it and scaled small: seated within, suspended under, leaning against, dwarfed beside.

**结构即母题系统。** The structure's repeating members *are* the line-motif set. The themed reticle is **integrated into the structure's geometry** — the clock face is the scope ring, the wheel spokes are the cross arms, the truss grid is the overlay — rather than pasted on top as a separate graphic. One idea, not two.

- **One colossal structure per poster（用它的时候）.** Two will fight for the same reading. Supporting parts (cables, lamps, railings, pipes, ladders) are fine.
- **可读金属结构 > 暗色螺旋结构。** 巨构要写成**能读懂的一条一条金属构件**（`wide ribs`, `smooth unbroken metal surface`, `polished brass`），并让标题压在它前面；暗色螺旋 / 纠缠管线读不出结构，也托不住标题。（v10 vs v11，B）
- **三面裁切**：巨构至少两面、最好三面被画框切断，才有"画外还有"的体量感。（13 §2，B）
- **做旧锈斑判 seed，不修文本。** 平滑句能修地面与服装，修不动黄铜先验的锈斑；两轮文本无效即停，挑 seed 或换巨构材质（非做旧黄铜）。（12 §8.5，C）
- The colossal structure lives in the **structure layer**（旧 24 段制的第 12 段）；人物前的留白与它的剪影裁切在**版面段**里一起交代。
- The subject still wins the frame through **sharpness, contrast, and colour** — never through size.

## Title Placement (标题融入背景 = 平面图形放进背景区域)
The oversized title is a **flat graphic element** belonging to the poster's graphic layer. "融入背景" in the Bourne sense means **placing it in the background region of the composition and letting the subject overlap or cut into it** — **not** painting it onto a wall.

**Rules:**
- **Default (Bourne frame):** a huge flat title — solid, hollow, outlined or artistic — occupying the **background region** (upper band, side margin, or the negative space around the figure), with the subject's silhouette **overlapping and cutting into it**. It reads as printed ink on top: **no perspective, no drop shadow, no scene lighting on the letterforms**.
- **标题进顶 1/8 带，并留"让位带"。** 标题写成"画面最上八分之一里的一整行大字、横贯全幅"，并在**字底与头顶之间留一条干净的空白带**（`a clear empty band of picture left between the base of the letters and the top of her hair`）。标题抬高 = 给人物让出空间：同一姿势下占幅可从 58% 抬到 68%。（v33 vs v34，B）
- **占幅上限由姿势决定，不由愿望决定。** 2:3 竖幅、双臂水平张开时身高上限约 65–68%（臂展≈身高）；要更大就换姿势（一手高举一手垂放）或让画框裁切，别在文案里硬写 80%。（12 §4，B）
- **字面用纯正向写干净**：`solid flat {color} with clean straight edges and a smooth unbroken surface`。**不要写"不要苍白 / 不要脏边"** —— 否定句在 cfg=1 下不生效，且实测会把脏边招出来。（A4 ＋ 12 §4）
- **融入 = 换区域，不换尺寸。** It keeps the **scale, weight and contrast** of a classic poster title. Moving it into the background region must never be paid for with a smaller, fainter, thinner title. Never substitute "faded / weathered / peeling / small" for scale: write `massive condensed capitals in solid vermilion spanning the full width of the frame with the outer letters cropped by the edges`.
- State its **size** explicitly — `spanning the full width of the frame`, `the outer letters cropped by the frame edges`.
- Keep the letterforms **solid, sharp-edged and high contrast** against what is behind them.
- The title and the reticle read as **one graphic system**: shared weight, shared palette, shared hard edges.
- **Diegetic variants** exist — sprayed on brick, etched into steel, gobo-projected on smoke, letters-as-architecture — but they pull the poster out of the Bourne frame. Use them **only when the user explicitly asks for that treatment**.

## The Bourne Frame (硬性总纲) — 一张底图 + 一层平面设计

谍影重重系列海报的语法**不是场景插画**，而是**照片 / 插画 + 一层硬边平面图形**的拼贴。所有自适应能力（主题化准星、主母题、巨构、标题融入、签名）都必须服从这条总纲 —— 它们是**框架内的变体**，不是另起炉灶。

1. **底图** — 一张高对比、戏剧光的人物照片或插画。**不是场景设计图**；冷调是常用底，不是硬性要求。
2. **图形层** — 一个**平的、硬边的、可读的**图形系统（标题 + 数据条 + 网格 + 可选准星），**压在底图上**。它是印刷 / 描线，**不接受场景透视、不接受场景光照、不投影**。
   - **图形层内部必须有明确层序**：**实心标题最上**（它是不透明的，遮住下面）→ **准星与数据条在中**（细线，压在标题之下）。写一句层序，模型才不会把两层压成糊。
3. **标题** — 巨大的平面排印，**放在背景区域（默认顶 1/8 带）并允许与主体交叠、被主体裁切**。
4. **准星（可选）** — 需要时用**小尺寸的平面图形**，**锚定在标题上、压在标题后面**（从字里探出来），或织进巨构几何。⚠️ **闭合整圆常画不出 → 写分段弧 / 被遮断的弧**（C1/B2）。它不是主体上的锁定框。
5. **色彩** — 冷底 + 唯一暖点缀是**默认之一**：暖底、单色、双色同样合法；用户点名或母题要求时照办，冷色可退为对比缘光。
6. **负空间** — 必须留出干净区域，图形层才不会糊成一团。
7. **一句话** — **一张照片上压一层平面设计**，而不是一张有文字的场景图。

### 变体优先级（默认取左列）

| 元素 | **默认（谍影框架内）** | 可选变体（会削弱框架，仅在用户明确要求时启用） |
|---|---|---|
| 准星（可选） | **小尺寸、压在标题后面**，从字里探出；主题化体现在**笔法与形态** | 压在主体上的锁定框（经典版式）／织进巨构几何／不用准星 |
| 标题 | **平面图形放进背景区域（顶 1/8 带）**，巨大、实心、与主体交叠 | 刷在墙面 / gobo 投影 / 显影在介质上 |
| 巨构 | **底图里的背景建筑**，提供地点感与尺度，**不主导** | 主导画面的建筑巨构 |
| 签名 | 平面角标 | 写在实物上 |

**判断标准**：如果某个元素因为"长在场景里"而失去了平面的硬边与可读性，它就偏离了谍影框架。

## Graphic-Layer Survival (hard) — 图形层怎么才活得下来

**实测结论（2026-11，五轮 + 三张成稿对照）：图形层与场景可以共存 —— 标题、签名、准星、线条叠加、数据条**能同时出现在一张图上并全部成功。**前提是写法。

| 写法 | 结果 |
|---|---|
| 连续散文，把图形元素写成画面里的东西（`a large circular reticle and web-seal motif is overlaid across her torso`、`a single oversized title`、`a single handwritten artistic signature`） | **✓ 全部出图** |
| 分段清单 + 制作术语（`graphic layer`、`flat printed letterforms`、`laid over the picture`） | ✗ 图形层整体消失 |

### 六条规则
1. **散文优先**（见 Step 5）：一条连续叙述段落，不拆成分段清单。
2. **不写制作术语**：不用 `graphic layer` / `flat printed letterforms` / `laid over the picture` / `as a design element` / `composited`。把每个图形元素写成**画面里的一个东西**。
3. **不写否定句（2026-11-16 改判）**：cfg=1 下负向分支不参与计算（总纲 v2 A4，数学级），且实测**否定句会把标题字缘招脏**（12 §4）。原先"`no hard frame` / `absolutely no credit block…` 照写无害且有效"来自旧栈，**不再适用**。要什么就正面写什么：`the edges feather into the background`、`the only lettering in the picture is the large title and the signed sheet`。
4. **图形元素数量放开**：标题 + 签名 + 准星 + 数据条 + 等高线，**同框共存无碍**（THORNS / KAFKA / TOF 三张成稿已验证）。
5. **实体化不再是必需**：曾以为图形元素必须变成实物才画得出（探照灯光字、黄铜靶环）—— 那是分段格式下的假象。散文格式里直接写 `a single oversized title` 就能出。
6. **蒙太奇已取消**（2026-11 实测后移除）：多块小画面会把背景切碎、压掉巨构与留白，且在不同题材里观感不一致 —— 从模板、校验表与基准稿中一并删除。

## Prompt Syntax Rules (KREA2) — HARD RULE

Every named character must appear in the final prompt **exactly once, at that character's first mention**, in this exact format:

`Character Name FROM Franchise Name`

- `Character Name` = the character's **official English name** as printed on the franchise's English artwork.
- `Franchise Name` = the franchise's **official English title** — written in English even when the user speaks Chinese (`原神` → `Genshin Impact`, `碧蓝档案` → `Blue Archive`).
- `FROM` is literal: uppercase, one space on each side. Never translate, abbreviate, or drop it.
- Write the token **once per character**. After the first mention, refer to them in plain prose ("she", "the swordswoman"). Repeating it over-weights the reference.
- For a **group**, each named character carries their own token at their own first mention.
- **Costume variants** (e.g. Blue Archive swimsuit / sportswear versions) still use the **base character name** in the token; describe the costume in prose.
- The token is **never** the poster title and **never** part of the handwritten signature — the signature carries the plain name in script only.
- Named characters must still be woven into flowing prose, never a tag list.

Full mapping tables and worked examples: `references/krea-syntax.md`.

## 两层架构（当前生产配方）

默认按**两层**交付（结构层 + 细节层）；只有一采、或要喂别的模型时，才按 `references/two-layer-templates.md` §6 合并成单段散文。

| 层 | 采样 | 只负责 | 绝不写 |
|---|---|---|---|
| **结构层**（node 4） | 一采 denoise **1.0** | 机位 / 姿态部位锚 / 占幅与头身比 / 标题 / 签名位 / 留白（**需要时**再加巨构） | **表面质感与光**、服装（材料类别名可留，如 `polished brass`，用来保住"可读金属结构"） |
| **细节层**（node 7） | 二采 denoise **0.42** | 头发质感 / 光与雾 / 标题字面 / 签名材质 | 新增对象、"保持不变"类指令、服装 |

- **参数**：1024×1536 → bislerp ×1.4 → 1432×2152；结构 7 步 / 细节 8 步 / cfg 1.0 / er_sde / simple；负向走 `ConditioningZeroOut`（不写负向提示）。
- **二采要重画，不要保护**：`保持不变 / left untouched / do not alter` 无效，还会把它画回默认值；要它是什么样，就写它现在是什么样（材质 ＋ 笔画 ＋ 可读性）。
- **结构层定型后，不要再往细节层塞对象**：0.42 动不到骨架（v18–v34 无一次多手 / 断肢），但新对象会扩大重绘面积，把结构一起带走。
- **材质写不出 / 写反了**（磨砂变亮面、宝石像冰、透明不透明、色散跑到脸上）→ 读资料库 `16_材质学_总纲v1`（T/P/O 三类写法 ＋ **§4.2 正反例** ＋ 五问自查），不要在现场编形容词。
- 完整槽位句、光效三件套、验收门、负结果：`references/two-layer-templates.md`。

## 动态与表情（P2 默认）

### 两条动态路径

| 路径 | 构成 | 何时用 |
|---|---|---|
| **P2 协调路径（默认）** | 本体自然协调的大动作（旋转 / 悬浮 / 张臂）＋ 头发做 loudest shape（同向跟随大弧线 ＋ 出框） | 要活力、开朗、自然、强动态感 |
| **P1 张力路径（点名启用）** | 四件套：对角主轴 ＋ 辅形反向 ＋ ≥2 边裁切 ＋ 单点接触 / 整体离地 | 用户明确要"张力 / 要劲 / 要对抗" |

> P2 用"同向跟随 ＋ 大弧 ＋ 出框"替代 P1 的"反向对抗"：动态不丢、冲突消失。速度感 P1 强，协调感 P2 强。（12 §8.4，B）
> ① 对角主轴是方向骨架，**② 辅形反向才是速度的承重件**；只写对角主轴、不写反向，读感是"摆姿势"。（12 §1，B）

### 动态谓词（全部 B 级）

0. **力学锚五条**（§0 第 2 条）—— 缺锚会把手势模板合并、持物吞掉。
1. 写"失衡"不写"承重"：动作区禁 `weight rests` / `knees softly bent` / `hips level`。
2. **整体离地可写，局部（迈步 / 后跟抬起 / 微屈）不可写**；影子分离是最硬判据。
3. **两腿形状类别必须不同**（一膝抬到髋高 vs 另一腿伸直 / 后甩），并写"两只靴子远离"。
4. **动作必须独立主句**：`Her right hand closes around…`；写成分词短语会被降级成修饰。
5. **持物写"握的动作"**（`closes around`），不写 `holds`。
6. **手必须在空处**：举到头侧 / 肩侧、与身体有间隙；横在腰前、垂身侧必糊。
7. **不做大透视**：平视机位 ＋ 肢体平行画面；邀请类开掌前伸是唯一例外（同时删掉 `nothing reaching toward the lens`）。
8. **姿势事件要与手部语义同向**：唱歌 ＋ 邀请 → `drifts weightless in the air as she sings`（悬浮漂移），不配爆发旋转；非爆发动作把力学锚写柔（`loose` / `soft` / `easy`）。（12 §8.10，B）

### 表情：预算 ＋ 模板 ＋ 事件

- **整身像**：脸约 30–80 px，部件级表情谓词（wink / 牙列 / 月牙眼）低于可渲染分辨率，不承重。写**一条人格短语** ＋ **一条事件句**（`caught mid-laugh`、`sings into the microphone held right at her lips`）—— 事件式 3/3 落地。（12 §8.1，B）
- **要确定的笑容**：把脸做大 —— 半身 / 胸像（脸 400–600 px），再上部位锚定谓词簇；半身必须用**正面切边闭合句**钉住腰线，不写 `half-body`（0/21）。（12 §3.3 / §8.3，B）
- **模板锁**：知名角色造型越准、表情越容易被模板默认值锁住（Miku 默认平静偶像脸）；同一句笑容在模板弱的角色上更容易成立。**seed 是表情的抽卡旋钮**（用户已定调允许挑 seed）。
- **不要用形容词堆表情**：整身像里加 `wide open grin` 之类只会挤占描写预算，不改变嘴部像素。

## Workflow

### Step 1 — Determine the visual style
**The style follows the character's origin, not the reference posters' medium.** The Bourne posters happen to be live-action, but a Miku poster is not a film still unless the user asks for one.

**Priority order:**
1. **The user states it** → use it, verbatim.
2. **The character's source medium** → infer from the IP:
   - **二次元 (anime)** — the character comes from an anime, illustrated, cel-shaded or gacha franchise: Genshin Impact, Honkai: Star Rail, Zenless Zone Zero, Arknights, Blue Archive, Alchemy Stars, NIKKE, Girls' Frontline, Vocaloid, VTubers, most anime game IP.
   - **写实 (realistic)** — the character comes from a live-action, photographic or photo-real origin, or the brief is photographic: a real person, a celebrity, a film character, a model, or any request framed as a photo shoot / film still / photojournalism.
   - **Mixed or genuinely unclear** → ask one quick question (二次元 vs 写实). Never guess silently when the two diverge this much.
3. **State the basis in the delivery note** — "二次元（按角色出身：二游 IP）" or "写实（按用户指定）".
- **The style is a hard rule and must be declared in three places across the deliverable:**
  1. **Named explicitly in the Chinese note** as 二次元 or 写实, together with its basis.
  2. **Declared as the medium in the opening sentence(s)** — `Create a cinematic anime key visual poster titled …` / `Create a photorealistic live-action film still poster titled …`.
  3. The **full** style block placed as the **last sentence of the structure layer**（单段回退时放全文最后）。细节层可再带一个**最短媒介短语**（`anime key-visual style` / `photorealistic live-action film still`）以免二采漂风格 —— 这条是**配方约定，未单测**。
- Never leave the style implicit, never write only the single word "anime", and never mix both styles in one prompt.

### Step 2 — Extract subject & infer role
- **Uploaded image:** analyze it for the hero subject (who/what, pose, expression, costume, key prop), setting, and mood. Use the hero as the central figure.
- **Text / tag list:** parse the subject and any role/theme tags (e.g., `vocaloid`, `soldier`, `mage`). Enrich sparse input with genre-appropriate detail; keep the user's own naming.
- Infer a **role / archetype** for the subject (musician, agent, mage, cyber, noir, etc.). This drives the adaptive decision.
- **角色认得 → 只写角色名，不写穿搭（默认）**
  - 写法：`Vill-V FROM Zenless Zone Zero, an adult woman and the leading lady of the film Violet Evergarden, caught in a half-turn …`
  - **不要描述服装、发型、眼色、配件位置** —— 模型认得这个角色时，它自己会调用正确的设计；你一写出来，它就只能照抄你写的。
  - **踩过的坑（2026-11）**：凭印象给薇尔莉特写了"黑色高领紧身衣 + 猩红滚边 + 红眼 + 黑手套 + 喉部红结"，出图是一个**完全不是她**的金发杀手；改写成照官方立绘逐条抄（白贝雷帽 + 蓬松浅金大卷发 + 深蓝裙 + 白色蕾丝内衬 + 白色围裙 + 白长手套 + 青蓝眼 + 帽后红蝴蝶结）才九成正确。**但最优解是根本别写。**
  - 仍要写的只有两样：**动作/表情/道具**（属于构图，不属于设计）与**版本限定**（同名同源角色用 `FROM` 锁死）。
  - **年龄按官方设定如实呈现**：未成年角色不写成成年形态，也不加任何暴露或亲密元素（例：镜音铃官方 14 岁 → 写 `a bright young virtual singer`）。
- **角色不认得 → 先走参考图注入，没有参考图才用可见特征锚点兜底**（冷门角色 / K2 识别漂移的角色；详见 `references/identity-edit.md`）
  - 这时必须**照参考图抄**：帽子 / 发型发色 / 领口 / 主色 / 滚边配色 / 裙摆或下装 / 手套长度 / 眼色 / 配件位置。
  - **自检：每个锚点都要能在官方立绘上指认。** 不确定的宁可不写。
- **作品内身份只用来定母题，不必展开成穿搭**：`the leading lady of the film Violet Evergarden` 足够点到紫罗兰 + 电影（**作品名用英文正名 Violet Evergarden / 紫罗兰永恒花园，不要写成 Eternal Violet Garden**），不必再描述她的裙子。
- **写角色前必须联网核实（硬性流程）** —— 任何角色的以下四项**都要搜一次官方/权威资料**，不能凭记忆：
  1. **角色名**（官方英文名 + 中文名）
  2. **所属作品**
  3. **作品内身份 / 母题来源**（她最重要的那部作品、剧情、符号）
  4. **年龄 / 是否存在未成年版本**
  - **反例（2026-11）**：把《紫罗兰永恒花园》记成 `Eternal Violet Garden`，母题只想到"紫罗兰 + 电影"；联网后才知道真正的母题是**自动手记人偶 / 代写书信**（打字机字轮、色带、羽毛笔、信纸、火漆印、投信口、祖母绿胸针、深红丝带）—— 这套母题同时解释了海报上的"手写签名"，母题质量差了一个量级。
- **母题来源的四个挖掘位（核实后按此顺序翻）** —— 官方资料里几乎总有现成的母题，比自己编的准得多：
  1. **姓氏 / 名字的字面含义**（例：镜音 = 「从镜反射的声音」「自己在镜中反映出来的异性别」→ 母题 = 镜面 + 声音；悟空 = 悟（觉悟）+ 空（虚空），「悟得此空，还须行得此空」→ 母题 = 觉悟与虚空）
  2. **象征物**（例：镜音铃 = 橘子；镜音连 = 香蕉；初音未来 = 葱）→ 当道具
  3. **象征色 / 代表色**（例：镜音铃 = 橘黄 #FFA500；镜音连 = 柠檬黄 #FFE211）→ 直接当海报点缀色
  4. **官方概念句 / 主题语**（例：镜音铃 "Proud and Pure"；镜音主题「错觉与现实交错的世界交叉点」）→ 可直接做标题
  ⚠️ 只用**官方设定**，不用二次设定。例：铃与连**官方没有血缘关系**，"镜音双子"是同人设定，不能当母题依据。
- **同名 / 同源角色必须用 `FROM` 锁死版本** —— 绝区零的 `Vill-V` 与《紫罗兰永恒花园》的**薇尔莉特·伊芙加登**同名同源，而后者首登场推定 **14 岁**。只写名字会被混到未成年版本；必须写 `Vill-V FROM Zenless Zone Zero`，并写明 `an adult woman`。
- **Resolve the KREA2 character token** for every named character: `Character Name FROM Franchise Name`, both in English. Use `references/krea-syntax.md` for the franchise-title map and character-name map.
- **Follow canon age** (see above): write each character at their canonical age and keep minor characters in their canonical presentation.
- **冷门 / 新角色：默认走参考图注入，不要死磕文字锚点（2026-11-16 新增）。** 走 `comfyui-krea2edit` ＋ `krea2_identity_edit_v1_2.safetensors`（VAE latent ＋ Qwen3-VL grounding 双通道，`ref_boost 2.0` 起）：外观锚点落地 **13/14**，文字锚点上限只有 8/14。构图仍由文本决定。（12 §8.11，B；参数与剂量见 `references/identity-edit.md`）
- **多源交叉 ＋ 最高清官方源终校**：搜 ≥3 源、只写 ≥2 源一致的锚点，最后用 wiki 高清立绘（BWIKI / fandom 官方素材）校正；**社区共识 ≠ 事实**（爱弥斯三处社区误读都是这么纠正的）。（12 §8.10，B）
- **小像素锚点两轮无效即停**：瞳色 / 星形瞳孔 / 胸口发光核心 / 爪甲这类，两轮不落地就判"先验 ＋ 像素预算"，登记复活条件（半身 / 胸像 / inpaint），**不要继续改文本**。（12 §8.9，B/C）

### Step 3 — Adaptive style decision (CORE)
**Anchor the Bourne Frame first** (`## The Bourne Frame`): decide the base image (photo or illustration, cold, high-contrast, dramatic light) and the flat graphic layer that sits on top of it. Only then choose variants inside that frame.
Apply `references/adaptive-guide.md` to choose, from the three drivers above:
- **Line motif set** (pick 2–3 from the menu, matched to the role/keywords/reference). A **reticle / crosshair is optional, not the anchor device**（2026-11-16 降级）. 需要时：**smaller than the title (roughly half the cap height)**, **sitting behind the letter strokes**, position relative to the title — **centre / upper right corner / lower right corner / the title's end**. Drawn as **flat printed line**, themed by its *gesture and form* (silk thread for a thread-user, plum branches for a plum-themed figure, sumi-e brush strokes for a scholar, camera focus brackets for a broadcaster, dragon scale for a wyrm), never as a physical object in the scene. **Never a plain geometric line crosshair.** ⚠️ **闭合整圆常画不出** → 写分段弧 / 被标题或人物遮断的弧，不要赌整圈（C1/B2）。See `references/adaptive-guide.md` §Themed Reticle (24 forms).
- **Dominant motif** — every poster has **one** dominant graphic motif the whole image is built on. Usually the themed reticle; sometimes an object (a bell, a moon, a spider, a wine glass, a mask). State it explicitly with its size and placement; nothing else may compete for the same reading. See `references/adaptive-guide.md` §Dominant Motif.
- **Colossal structure (巨构，可选)** — **只在题材需要尺度锚时**加一个巨型构筑物（vault, cathedral, machine, vessel, bridge, scaffold, clockwork, tower, refinery），放在**底图背景**里、从属于主体与图形层。不用的场合不要为了"海报感"硬塞。See `## Colossal Structure (巨构)` above.
- **Reticle placement & depth stack** — decide whether the themed reticle sits **on** the subject (classic Bourne overlay) or **behind the character as a background layer** (graphic layer of the depth stack). Then describe the poster as an explicit **layer stack, in order**: farthest background → background graphic layer → mid-ground particles → subject plane → near foreground. Every layer must differ in sharpness, opacity, and scale. See `references/adaptive-guide.md` §Depth Layer Stack.
- **Palette**：冷底 + 对比点缀是**默认之一**。用户点名暖调 / 单色 / 双色时照办；冷色可退成对比缘光。点缀色由关键词 / 参考图 / 母题驱动，没有线索时才用 amber。
  - **成组点缀色例外（双人 / 三人组）**：当官方代表色本身成组时，允许**每人各用一种官方色**，作为"一群人"的视觉表达；各自面积极小。
    - 双人例：镜音铃 #FFA500 橘 + 镜音连 #FFE211 柠檬黄。
    - 三人例：草帽一伙 —— 路飞草帽麦金 + 索隆头巾翠绿 + 山治领巾朱红。
- **Composition variant** (centered hero, right-weighted, vertical stack, split-color, or a **group/ensemble layout** when the subject is 2+ characters — side-by-side, back-to-back, staggered depth, V-formation, triangular; see `references/adaptive-guide.md` §Group).
- **Hero framing, stance & pose** — full-body / upper-body / head close-up, with varied angle and position. **P2 是默认**：协调大动作 ＋ 力学锚五条 ＋ 头发同向大弧出框；**不是默认站姿，也不是默认强对抗**。P1（对角＋反向＋裁切）只有用户点名时才开。姿势事件要与手部语义同向（见 `## 动态与表情`）。
- **Title placement** — a **flat graphic** placed in the **background region（默认顶 1/8 带，字底与头发之间留让位带）**, huge, with the subject overlapping and cutting into it. No perspective, no drop shadow, no scene lighting on the letterforms. Diegetic variants (painted on a wall, gobo projection) only on explicit request.
- **Mood nuance** (pursuit, mystery, energy, brooding, tension, impact, beauty/唯美…).
  - **情绪词必须翻译成可见事实，不要直接写进提示词**。用户说"热血"，不要写 `hot-blooded`，而要拆成**逆光 / 低机位仰拍 / 风把头发吹起 / 强对比 chiaroscuro / 张开的手臂 / 高饱和暖光**；说"唯美"→ 柔焦 + 飘散花瓣 + 浅景深。抽象情绪词模型接不住，**只有具体动作与光影能被画出来**。

If a reference image is supplied, its cues override the preset. If keywords imply a color/motif, they override the default. Otherwise fall back to the inferred archetype's preset.

### Step 4 — Derive the title text
Pick the poster's single title from the subject (character name, coined codename, or the user's phrase). This becomes the oversized title. Keep it short (1–3 words).
- **Length limit:** total title text — the large title, **plus the optional** small "THE"-style lead-in if used — must be **≤20 English characters** combined.
- The poster must contain **ONLY this English title** (plus the optional handwritten signature below). No other typeset text, and **no Chinese / Japanese / or any other-script characters** anywhere on the design. A small "THE"-style lead-in is the only permitted minor typeset text and is **optional** — omit it whenever a cleaner single-word title reads better; everything else must be large or absent.
- **Optional handwritten signature:** besides the title, a single **handwritten artistic signature / autograph of the character's name (or a user-specified name)** may appear in an appropriate spot (e.g., a lower corner or near the figure). Describe it as *handwritten script*, never typeset — this is the one allowed exception to the "no other text" rule. The signature text must be the character's name or the user's specified text — **never a random or invented scribble**. **Always spell the literal signature string into the prompt** (e.g. "a handwritten script autograph reading Yelan") — never leave it as "a signature of her name", or the generator has no string to render and produces an illegible squiggle. Keep it subtle and on-brand. **Standalone on the poster plane, its own slot — follow the Signature Survival strategies (S0 standalone by default).**
  - **For a group / ensemble:** the title is the **group name, codename, or one shared word** (still ≤20 chars, English only). Handwritten signatures may be **one per character** or a single group signature — never random text.
  - **多人签名必须逐个绑定站位，且列举顺序 = 画面从左到右的顺序。** 只写 `three signatures reading A, B and C` 时，模型会**按列举顺序从左往右平铺**，与人物完全对不上（实测《STRAW HATS》：人物是 左索隆/中路飞/右山治，签名却排成 路飞/索隆/山治）。
  - **正确写法（每个签名的绝对位置写死）**：`Three single handwritten artistic signatures sit along the lower edge, each written in ink directly beneath the figure it belongs to: a signature reading Zoro under the green-haired swordsman at the left, a signature reading Luffy under the laughing captain in the centre, and a signature reading Sanji under the smoking cook at the right.`
  - 另一条稳妥路线：**只给一个人签名**（通常是队长 / 主角），其余不出。
  - **Spell out every name literally.**
- **Placement default：顶 1/8 带 ＋ 让位带**（见 `## Title Placement`）；不要默认居中，也不要默认回到旧版的"右缘 / 下三分之一"。用户指定位置时照办。
- **Artistic treatment — 标题的高级感来自字体本身，不来自装饰。** ⛔ **2026-11 修正**：此前定的「母题纹理填充字面 + 版画工艺」是**过度设计**，参考成稿证明字面必须是干净的。
  **字体类别：六大族 30 式（见 `references/prompt-blueprint.md`《标题字体类别库》）** —— 每张换着来，交付时写明用了哪一式：
  ① 衬线类（Didone / 轮廓字 / 空心 / 碑刻体 / 极端 Bodoni / 窄体衬线）
  ② 无衬线类（超粗 / 超窄 / 几何圆体 / 冲击体 / 等宽 / 全大写紧字距）
  ③ 手写书法类（毛笔 / 狂草 / 铜版签名 / 马克笔 / 粉笔 / 日式笔意）
  ④ 展示装饰类（Art Deco / 哥特 / 镂空模板 / 霓虹管 / 立体挤出 / 像素 / 故障 / 泡泡字 / 石刻阴刻 / 剪纸）
  ⑤ 字面处理（上实下空 / 单色渐变，至多一项）
  ⚠️ 族群要与整体调性匹配：霓虹 / 像素 / 故障只适合科技与街头；哥特 / 碑刻只适合暗黑与史诗。
  **三条纪律**：
  - **字面必须干净**：不填纹理、不做错版偏移、不切斜角、不加金属压印 —— 参考成稿里一个字都没有，堆装饰反而掉高级感。
  - **母题放在标题周围，不塞进笔画里**。
  - **单色或一条渐变**即可；靠字体类别 + 尺寸 + 位置取胜。
  **仍有效的字面经验**（Record 21/22 保留的历史结论，已验证部分）：
  1. **字面**：**实心**（保证可读、不断线）或**半实半空**；细描边只在底图极暗且极干净时用。
  2. **母题纹理填充字面已废止** —— 参考成稿里没有一张这么干，堆装饰反而掉高级感；母题放标题周围。
  **可选的极轻处理（至多一次）**：单词一条渐变 —— `the strokes fading from cold silver at the top to burning gold at the base`。除此之外，字面上不叠任何东西。
  **选择依据**：底图亮 / 巨构复杂 → 用**实心**压住；底图暗且干净 → 空心更透气；巨型建筑在标题后 → 空心避免打架，但要加粗描边。
  ⚠️ **细描边在扩散模型上最容易断线，实心才是成功率更高的一档** —— 不要为了某一种好看把它固定住。

### Step 5 — Compose the prompt（默认两层；单层才用连续散文）

**默认**：按 `references/two-layer-templates.md` 写两层 —— 结构层（约 250 词，按槽位顺序）＋ 细节层（约 120 词，只改材质与光）。两层都必须是**连续散文**（2–3 段）、叙述语气，不写编号 / 列表 / 小标题。

**回退**：只有一采、或要喂别的模型时，按 `references/prompt-blueprint.md` 的 9 节拍合并成单段散文（≤4,000 字符，成稿区间 2,800–3,200）。

**散文优先仍是本 SKILL 最重要的实测结论（2026-11 五轮对照）**：同一套内容写成"24 段清单 + 制作术语"时，标题 / 签名 / 准星**全部消失**；写成连续散文后**全部出现**。模型读连续散文 = 在读一张海报的描述；读分段清单 = 在读一堆互不相干的指令，于是先保场景与人物。

- **禁止制作术语**：`graphic layer` / `flat printed letterforms` / `laid over the picture` / `as a design element`。把图形元素直接写成画面里的东西：`a large circular reticle and web-seal motif`、`a single oversized title`、`a single handwritten artistic signature`。
- **禁止否定句（2026-11-16 改判）**：cfg=1 下不生效，且实测招脏边。要排除什么就正面写目标态：`the only lettering in the picture is the large title and the signed sheet`。
- **细节层禁颗粒授权句**：`fine grain` / `dust catching the light` → `the air stays clear` / `smooth poured surface with a soft even sheen`。
- **禁止权重语法**：`(x:1.3)` 不被解析，写了无效。
- **长度**：两层各自控制规模（结构 ~250 词 / 细节 ~120 词）；单段 ≤4,000 字符（软下限 2,400）。
- **逐句自检**：删掉这句，画面会变吗？不会就删。

### Step 6 — Enforce hard constraints (verify before output)

**A. 形态与层**
- [ ] 默认**两层**交付（结构层 ＋ 细节层）；若用单段回退，已说明原因。
- [ ] 每层都是**连续散文**，无编号 / 列表 / 小标题 / 制作术语。
- [ ] 结构层**不写**材质 / 光 / 服装；细节层**不写**新对象 / "保持不变" / 服装。

**B. 动态（P2 默认）**
- [ ] P2 协调路径（大动作 ＋ 头发同向大弧 ＋ 出框）；P1 只有用户点名才用。
- [ ] **力学锚五条**在场：髋带肩随 / 脊柱一条连续弧 / 头平衡在胸上 / 四肢同弧 / 动作有发力来源。
- [ ] **失衡不承重**：整体离地 ＋ 影子分离；无 `weight rests` / `knees softly bent` / `hips level`；无迈步类局部离地。
- [ ] **两腿异类**，且写了"两只靴子远离"。
- [ ] 动作是**独立主句**；持物用 `closes around`；手在空处；邀请手与持物手空间分离。
- [ ] **不做大透视**（平视 ＋ 肢体平行画面）；用了邀请例外时，已删掉 `nothing reaching toward the lens`。
- [ ] 姿势事件与手部语义同向（唱歌 ＋ 邀请 → 悬浮漂移，不是爆发旋转）。

**C. 表情**
- [ ] 整身像：一条人格短语 ＋ **一条事件句**（`caught mid-laugh` / `sings into the microphone…`）；不写属性式部件簇。
- [ ] 要确定的笑容 → 已改成半身 / 胸像 ＋ 正面切边闭合句（**不写 `half-body`**）。

**D. 版面**
- [ ] 一个主导英雄，占幅符合该姿势上限（张臂 2:3 ≤65–68%；收拢可到 4/5）。
- [ ] 一个超大标题：**顶 1/8 带 ＋ 让位带**，≤20 字符纯英文，字面纯正向（`clean straight edges and a smooth unbroken surface`）。
- [ ] 标题是**平面图形**：无透视、无投影、无场景光；位置写死。
- [ ] 准星若用：尺寸 / 对比 / 位置 / 抗淡出四项齐全，且写成**分段弧**，不是裸几何十字线。
- [ ] 巨构（**只在需要时**）：一个、可读金属结构、≥2 面（最好 3 面）裁切、从属不主导；**没有就不硬加**。
- [ ] 签名：已命名 S0/S1/S2/S3 策略；字面用引号字符串；细节层用**重画三件**（材质 ＋ 笔画 ＋ 可读）；群像逐个绑定绝对位置。

**E. 文字与语法**
- [ ] 每个具名角色只出现一次 `Name FROM Franchise`（官方英文名、大写 FROM、首次提及）。
- [ ] 热门角色**不写穿搭**；冷门角色走参考图注入或**大像素锚点**，每个锚点都可在官方立绘上指认。
- [ ] 年龄按官方设定；未成年角色未加任何暴露或亲密元素；全文无 `teen / teenage / schoolgirl / high-school / pupil`。
- [ ] **无否定句、无权重语法 `(x:1.3)`、无画质标签**（8k / masterpiece / trending…）。
- [ ] 风格块：结构层末尾完整一次；细节层至多一个短媒介短语（未单测）；单段回退时放最后，之后不再写别的。

**F. 画质与交付**
- [ ] 细节层**无颗粒授权句**；光效写成"源 ＋ 对象 ＋ 结果"。
- [ ] 交付时报：**seed / 工作流 / 栈（LoRA ＋ 强度）/ 尺寸 / 两层提示词全文**；结论标 A/B/C。
- [ ] 同一方向两轮文本升级无效 → 已停手，并登记负结果 ＋ 复活条件（不继续调参）。
- [ ] 单段回退时：≤4,000 字符（≥2,400）。

### Step 7 — Deliver
默认输出**两个可复制的 ```text``` 块**（结构层 / 细节层），各自是连续散文（2–3 段，块内无编号 / 标题 / 列表符号）。单段回退时只输出一个块。

然后一段简短中文说明（2–4 行）：风格判断与依据、驱动源（角色 / 关键词 / 参考图）、走了哪条动态路径（P2 默认 / P1 点名）、巨构类型（**用的时候才写**）、签名策略（S0–S3）、以及关键参数（两层工作流 / 细节层 denoise / `ref_boost`）。若有"必出"要素（签名 / 标题），直接给出 S3 退路。

## Resources

- `references/style-brief.md` — the visual DNA extracted from the reference posters (invariants + the line-motif MENU)。
- `references/adaptive-guide.md` — the role/keyword/reference → treatment mapping that makes each prompt differ。
- `references/two-layer-templates.md` — **两层施工模板**（结构层槽位句 / 细节层模板 / 光效三件套 / 验收门 / 负结果 / 合并回单段的写法）。
- `references/identity-edit.md` — **角色外观通道**：热门只写名字 / 冷门走参考图注入（参数与 `ref_boost`）/ 文字锚点分级 / 多源交叉与源权威级。
- `references/prompt-blueprint.md` — 单段散文的 9 节拍装配顺序 ＋ 标题字体 30 式；旧 24 段制仅作回退参考。
- `references/examples.md` — sample prompts (one anime, one realistic) demonstrating tone, length, and constraint compliance。⚠️ 其中的 `fine grain` 与否定句写法已按 2026-11-16 改判，**不要照抄**。
- `references/krea-syntax.md` — the `Name FROM Franchise` character-token rule, franchise-title map, character-name map, and worked examples。
- `references/render-feedback.md` — **实拍反馈档案**：每条记录"提示词写了什么 → 实际出来什么 → 根因 → 改法"。出图后必须回写一条；通用结论回写进 `prompt-blueprint.md` / `two-layer-templates.md` 的对应段。

## 理论出处（资料库，按需只读一节）

- 主文档：`01_理论/自研核心/00_Krea2提示词理论_总纲v2.md`（公理 A1–A5、七槽、11 字段、§15 景别、§22 谓词层）
- 动态 / 表情 / 张力：`12_张力与动态写法_总纲v2_海报线回灌.md`（本文档 §0、§动态与表情 的依据）
- 海报框架 / skill 施工图：`13_巨构海报_稳定写法框架.md`（§7 是改本 skill 前必读）
- 材质：`16_材质学_总纲v1.md`
- 编译流程：`06_提示词编译流程_字段表与检查清单.md`
- ⚠️ `15_候选理论_待验证_2026-11-18.md` 是 **C 级候选池**（位置即权重 / 版面预算 / 服装融合），**不进本 skill 的规则，也不得当验收依据**。
