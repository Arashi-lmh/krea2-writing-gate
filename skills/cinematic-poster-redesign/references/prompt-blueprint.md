# Prompt Blueprint — 单段回退格式（9 节拍）

> **默认交付已改为两层**（结构层 / 细节层），见 `two-layer-templates.md`。
> 本文件是**只有一采、或要喂别的模型时**的单段回退写法：一条连续英文段落（或 2–3 段），叙述文体，
> 写成"这张海报是什么样"的描述，而不是"请你画这些元素"的指令清单。

**格式铁律**：一条连续英文段落（或 2–3 段），叙述文体，**不写编号 / 列表 / 小标题**。

> 这一条是本 SKILL 最重要的实测结论。2026-11 五轮对照：把同一套内容改写成"24 段分段 + 制作术语"后，标题 / 蒙太奇 / 签名 / 准星**全部消失**；改回连续散文后**全部出现**。原因：模型读连续散文 = 在读一张海报的描述；读分段清单 = 在读一堆互不相干的指令，于是先保场景与人物。
> 详见 `render-feedback.md` Record 04。

**硬性禁止**：不要用 `graphic layer` / `flat printed letterforms` / `laid over the picture` / `as a design element` 这类**制作术语**。把图形元素直接写成**画面里的东西**：`a large reticle and web-seal motif`、`a single oversized title`、`a single handwritten artistic signature`。

**2026-11-16 改判（覆盖下文旧写法）**：
- **不写否定句**（cfg=1 下不生效且招脏边）—— 下文出现的 `absolutely no credit block…` 一类**整串删掉**，改成正面句 `the only lettering in the picture is the large title and the signed sheet`。
- **不写权重语法**（Krea2 不解析）。
- **动态默认 P2**（协调大动作 ＋ 头发同向大弧出框 ＋ 力学锚），不再写"redesigned for tension/impact"。
- **标题进顶 1/8 带 ＋ 让位带**；**签名在细节层重画三件**（材质/笔画/可读）。

---

## 段落顺序与写法（融进同一段散文，按此顺序落笔）

### 1. 任务 + 角色 + 归属 + 姿态 + 占比
用一句话交代画面主体、动作、占比，把 KREA2 token 塞进自然语序里：

```text
A cinematic anime key-visual poster built around one dominant hero figure captured in a full-body dynamic stance that fills roughly two-thirds of the frame, Kafka FROM Honkai: Star Rail, an adult woman and the elegant spider-themed Stellaron Hunter, caught in a slow mid-turn as gossamer cobwebs drift from her coat…
```

> 注意：**没有一句写她的衣服、发型、眼色** —— 名字自带设计。只有"成年指认"和动作/道具是必须写的。

- **风格词写在第一句**：`cinematic anime key-visual poster` / `cinematic photorealistic film-still poster`（按角色出身决定，见 SKILL Step 1）。
- **token**：`Name FROM Franchise`，全大写 FROM，只此一次。
- **年龄按官方设定**：只在角色存在同名/同源版本时写 `an adult woman` / `a man in his thirties` 区分版本；未成年角色按官方年龄如实呈现。
- **不要描述穿搭**（模型认得角色时，名字自带设计；你一写，它只能照抄你写的）。只写动作、表情、手持道具。
- 姿态要**具体且动态**（mid-turn / caught mid-motion / rising / recoiling），不要"站立"。

### 2. 巨构（从属地位）
在主体描述之后紧接一句，给体量与裁切，**但不要抢主体**：

```text
Behind her rises a colossal tiered fountain of carved limestone, its wide basins cropping out of both sides of the frame, the falling water running to the bottom edge, dwarfing the figure and giving the location its scale.
```

- 一句即可：是什么 + 什么材质 + 重复构件 + 被哪条边裁切 + 与人的尺度关系。
- **巨构（可选）**：题材需要尺度锚时，一图一个，从属、不主导；不需要就留干净背景。

### 3. 构图 + 准星（主题化）
```text
The composition is right-weighted with the heroine shifted off-center while a large circular reticle and web-seal motif is overlaid across her torso and behind her, its thin radial tick marks and curling silk ring suggesting a spun surveillance.
```

- 准星 = **一个图形化的东西**（reticle + seal/ring/lattice motif），**主题形态**取自角色（蛛丝 / 梅枝 / 水墨 / 幕布 / 镜框 / 龙鳞 / 波形…，见 `adaptive-guide.md` §Themed Reticle 24 类）—— **可选，不是必带**。
- 位置：**压在主体躯干上并延伸到身后**（经典锁定目标），这是成稿里被验证过的写法；也可以锚在标题后、织进巨构几何。
- 永远不是裸的几何十字线。⚠️ **闭合整圆常画不出** → 写分段弧 / 被人物或标题遮断的弧。

### 4. 大标题
```text
The poster carries a single oversized title, KAFKA, set in a hollow-outline artistic letterform across the top eighth of the frame, the word formed by clean negative-space strokes that stay the largest, clearly legible element, with a clear empty band of picture left between the base of the letters and the top of her hair; the only lettering in the picture is this large title and the signed sheet.
```

- **一个标题**，≤20 字符，纯英文。
- **标题的高级感来自字体本身，不来自装饰。**
- **字体类别：见文末《标题字体类别库（30 式）》** —— 六大族 30 式，每张换着来，交付时写明用了哪一式。
- **三条纪律**：
  - **字面必须干净**：不填纹理、不做错版偏移、不切斜角、不加金属压印。
  - **母题放在标题周围，不塞进笔画里**。
  - **单色或一条渐变**即可；靠字体类别 + 尺寸 + 位置取胜。
- 禁止素白实心块与纯细描边。
- **位置默认顶 1/8 带**（字底与头发之间留让位带）；其他位置（右上 / 右缘 / 左上 / 下三分之一）只在用户指定或构图确实需要时用。
- **`no small lead-in text` 这类否定句删掉** —— 改成"只有这一个标题"的正面句。
- ⛔ **旧串 `absolutely no credit block, no small print, no dense tagline…` 已废止**（2026-11-16 改判：cfg=1 否定无效且招脏边）。

### 4. 手写签名（独立元素，不写实物上）
```text
a single handwritten artistic signature reading Kafka arcs through the lower-left corner as the sole allowed exception.
```

- 独立于画面、写在角落，**不写在任何实物上**。
- 群像：**必须逐个绑定绝对位置，且列举顺序 = 画面从左到右的顺序**。只写 "three signatures reading A, B and C" 时模型会按列举顺序平铺、与人物对不上（实测《STRAW HATS》）。
  - 正确：`Three single handwritten artistic signatures sit along the lower edge, each written in ink directly beneath the figure it belongs to: a signature reading Zoro under the swordsman at the left, a signature reading Luffy under the captain in the centre, and a signature reading Sanji under the cook at the right.`
  - 或**只给一个人签名**（队长/主角），其余不出 —— 最稳。

### 4. 线条叠加（2–3 个）
```text
Across the frame run graphic line overlays chosen for her spider motif: delicate cobweb lattices threading through the corners, fine spider-silk filaments curving like hair-thin circuit lines, and narrow vertical strips of glowing data-like code tracing the left edge for a dossier aesthetic, all rendered in thin white and violet.
```

- `Across the frame run graphic line overlays chosen for [主题]` —— 这个句式是模板的一部分，保留。
- 从 `adaptive-guide.md` §Supporting Motif Menu（60+）里取 2–3 个。
- 尾部写 `all rendered in thin white and [点缀色]`。

### 4. 色彩与光
```text
The color grading is built on a cool steel-blue and desaturated teal base washing over the scene, shattered by a violet accent glowing from the webs and catching the title, the whole image carrying high-contrast chiaroscuro lighting, one side of Kafka's face lit by the web-glow while the other falls into deep shadow, the atmosphere moody, elegant, and tense.
```

- **冷底 + 对比点缀是默认之一**：暖底 / 单色 / 双色同样合法，随用户点名或母题；冷色可退成对比缘光。
- 点缀色要**有来源**（webs / vines / energy gun / lamps），并说明它**也吃到标题上**。
- 光线必须**点名照亮哪个部位**（`one side of her face lit by…while the other falls into deep shadow`）。

### 4. 情绪
```text
The mood is one of clandestine power, pursuit, and fragile identity, a gritty cinematic espionage tone charged with mystery, electric tension, and quiet dread.
```

### 4. 媒介收束（**只放一个风格块，之后立刻结束**）
- *Anime:* `Anime key-visual style, clean cel-shaded lineart, controlled vivid palette, illustrated semi-realistic proportions, crisp vector edges, Japanese animation aesthetic.`
- *Realistic:* `Photorealistic live-action film still, 35mm cinematic grain, shallow depth of field, practical dramatic lighting, hyper-detailed skin and fabric texture.`

**之后不得再写任何内容** —— 尤其不要加 `8k / ultra-detailed / masterpiece / trending on artstation` 这类通用画质标签（用户明确要求去掉）。

---

## 词库（取用，勿超载）

**冷底色**：steel blue, teal, cyan, navy, charcoal, slate, gunmetal, deep azure
**暖/对比点缀**：amber, golden-yellow, orange ember, brass, vermilion, coral, magenta, violet, moss-green
**主题化准星形态**（24 类全表见 `adaptive-guide.md` §Themed Reticle）：
woven silk thread / blossoming plum branch / sumi-e brushstroke / camera focus brackets / dragon eye with slit pupil / scope ring with range ticks / audio waveform cross / rune-etched ring / blueprint linework / spider silk strands / hexagonal cell grid / ice fracture / flame tongues / forked bolt / breaking wave crest / arterial line / clock escapement / fleur-de-lis filigree / ruled page lines / curtain folds / speedometer sweep / mortar-and-pestle cross / feather barb / PCB trace
**主母题**（一图一个）：铃 / 满月 / 蜘蛛 / 面具 / 酒杯 / 琴 / 钟 / 翼
**辅助母题库**（取 2–3）：结构类（等高线 / 蓝图网格 / 城市平面 / 枕木 / 电线 / 窗格 / 星图 / 星座连线 / 潮汐表 / 条码 / 胶片齿孔 / 接触印相框 / 心电图 / 地震波 / DNA 双螺旋）｜肌理类（指纹 / 雷达弧 / 点阵扫描 / 钢笔排线 / 半调网点 / 错版套印 / 撕纸边 / 裂纹漆面 / 锈斑 / 翘墙纸 / 胶带残胶 / 喷漆滴痕 / 油膜）｜动态类（风线 / 雨斜线 / 雪流 / 落灰 / 尘埃 / 花粉 / 火星 / 余烬 / 浪沫 / 涟漪 / 速度拖影 / 运动模糊）｜有机类（叶脉 / 年轮 / 羽枝 / 蝶翅脉络 / 鱼鳞 / 骨髓 / 血管网 / 花瓣轨迹 / 根系）｜工业类（铁丝网 / 刺铁丝 / 别针 / 缝合线 / 线轴 / 风筝线 / 钓线 / 蛛网 / 焊缝 / 铆钉线 / 线缆盘）｜衰败类（裂玻璃 / 烧焦边 / 破票 / 水渍 / 火漆印 / 霉斑 / 虫蛀孔 / 烛台 / 弹壳）
**光线**：chiaroscuro, rim light, single-source spotlight, volumetric haze, low-key, high-contrast, bounce fill, one side lit while the other falls into deep shadow
**情绪**：clandestine power, pursuit, fragile identity, espionage, mystery, electric tension, quiet dread, betrayal, surveillance

---

## 最终装配规则
- **这是单段回退形态**：默认交付走 `two-layer-templates.md` 的两层；只有一采 / 换模型时用本文件。
- **一条连续散文**（或 2–3 段），按上面 1→10 的顺序落笔，段落之间用句号自然衔接。
- 总字符 **≤4,000**（含空格），软下限 ~2,400。成稿实测区间 2,800–3,200。
- 逐句自检：**删掉这句，画面会变吗？不会就删。**
- 不用编号、不用小标题、不用列表符号。
- 不写否定句、不写权重语法、不加画质标签。

---

## 标题字体类别库（30 式 · 六大族）

**用法**：每次选一族里的一式，**在交付说明里写明**。字面保持干净，装饰只能来自**字体本身的形态**，不能来自叠在字上的图案。
⚠️ **族群要与整体调性匹配**：霓虹 / 像素 / 故障只适合科技与街头题材；哥特 / 碑刻只适合暗黑与史诗题材。

### ① 衬线类（高雅 / 时装 / 杂志 / 复古）
| # | 形式 | 英文写法 |
|---|---|---|
| 1 | **Didone 高对比衬线** | `set in a high-contrast Didone serif with hairline serifs and rounded terminals` |
| 2 | **粗衬线 + 细内描边（轮廓字）** | `set in a heavy serif with a hairline outline traced inside every stroke` |
| 3 | **空心衬线** | `set in a hollow serif, the strokes drawn as open outlines only` |
| 4 | **Trajan 式古典碑刻体** | `set in a classical Roman inscriptional serif, the strokes of even weight with square serifs` |
| 5 | **极端 Bodoni（发丝衬线对撞粗竖画）** | `set in an extreme Bodoni, hairline-thin serifs against thick verticals` |
| 6 | **窄体衬线** | `set in a narrow condensed serif, the letters tall and tightly spaced` |

### ② 无衬线类（极简 / 力量 / 现代 / 科技）
| # | 形式 | 英文写法 |
|---|---|---|
| 7 | **超粗无衬线（heavy grotesque）** | `set in an ultra-heavy grotesque sans, the strokes extremely thick` |
| 8 | **超窄体无衬线** | `set in an ultra-condensed sans, the letters tall and very narrow` |
| 9 | **几何圆体无衬线** | `set in a geometric sans with perfect circles for its round letters, even and monoline` |
| 10 | **冲击体 / 窄粗 display** | `set in a heavy condensed display face with flat blunt terminals` |
| 11 | **等宽打字机体** | `set in a monospaced typewriter face, every character the same width` |
| 12 | **全大写紧字距** | `set in all capitals with tight letter spacing` |

### ③ 手写 / 书法类（狂放 / 东方 / 手作 / 精致）
| # | 形式 | 英文写法 |
|---|---|---|
| 13 | **毛笔手写体（带飞白）** | `set in a loaded brush lettering, the strokes dry-brushed and frayed at the ends` |
| 14 | **狂草连笔** | `set in a wild running cursive hand, the strokes sweeping into one another` |
| 15 | **铜版钢笔签名体** | `set in a fine copperplate script, thin hairlines against thick downstrokes` |
| 16 | **马克笔手写体** | `set in a thick marker script, the strokes wide and wet` |
| 17 | **粉笔 / 炭笔板书** | `set in chalk lettering, the strokes dusty and broken` |
| 18 | **日式笔意** | `set in a Japanese brush-calligraphy hand, the strokes angular and deliberate` |

### ④ 展示 / 装饰体（海报感 / 复古 / 潮流）
| # | 形式 | 英文写法 |
|---|---|---|
| 19 | **Art Deco 装饰体** | `set in a 1920s art-deco display face, geometric fans and stepped lines` |
| 20 | **哥特黑体（尖角密实）** | `set in a blackletter, the strokes dense and the terminals sharply pointed` |
| 21 | **镂空模板字（工业）** | `set in a stencil display face, cut through with industrial gaps` |
| 22 | **霓虹管字** | `set in a neon tube face, the letters glowing as bent glass with a halo` |
| 23 | **立体挤出 / 深倒角** | `set in letters extruded in deep bevel, the sides falling into shadow` |
| 24 | **像素 8-bit 字** | `set in a pixelated eight-bit face, the letters built from square blocks` |
| 25 | **故障错位字** | `set in a glitching typeface, the strokes split and offset in horizontal bands` |
| 26 | **泡泡涂鸦字** | `set in a rounded bubble-letter display face with fat outlines` |
| 27 | **石刻阴刻** | `set in letters incised into stone, the grooves holding shadow` |
| 28 | **剪纸撕边字** | `set in a hand-cut paper letterform, the edges torn and fibrous` |

### ⑤ 字面处理（至多同时用一项，仍属"干净"范畴）
| # | 处理 | 英文写法 |
|---|---|---|
| 29 | **上实下空 / 半实半空** | `the upper halves solid and the lower halves hollow, the division cutting straight across` |
| 30 | **单词一条渐变** | `the strokes fading from one colour at the top to another at the base` |

### 选型速查（按底图定）
| 底图 | 推荐式 |
|---|---|
| 暗且干净 | ①3 空心衬线 / ②8 超窄无衬线 / ④21 镂空模板字 |
| 亮或复杂（巨构压在后面） | ①1 Didone / ②7 超粗无衬线 / ②10 冲击体 |
| 东方 / 手绘 / 古典 | ③13 毛笔 / ③14 狂草 / ③18 日式笔意 / ④27 石刻阴刻 |
| 科技 / 数据 / 街头 | ②11 等宽 / ④22 霓虹 / ④25 故障字 |
| 时装 / 优雅 / 女性角色 | ①1 Didone / ①5 极端 Bodoni / ②9 几何圆体 / ③15 铜版签名体 |
| 复古 / 机械 / 帝国 | ④19 Art Deco / ④20 哥特 / ④23 立体挤出 / ④28 剪纸 |
