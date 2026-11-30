# 两层提示词模板（结构层 / 细节层）

> 来源：资料库 `01_理论/自研核心/13_巨构海报_稳定写法框架.md` §1–§5（2026-11-16，B 级）
> ＋ `12_张力与动态写法_总纲v2` §4 / §8.4（B 级）。
> 适用栈：krea2 turbo（bf16 / fp8）＋ Qwen3-VL-4B ＋ cfg 1.0 ＋ 两层工作流 `k2_twolayer_bf16`。
> **换栈 / 换精度 / 换 LoRA 栈须重测**（总纲 v2 §17）。
> 用法：§1 定参数 → §2 写结构层 → §3 写细节层 → §4 验收门 → §5 负结果清单。
> 理论原文只读资料库；本文件是可直接抄的施工模板。

---

## 1. 架构与参数（现行生产配方）

| 项 | 值 |
|---|---|
| 工作流 | `k2_twolayer_bf16`（UNET bf16 ＋ CLIP bf16 ＋ qwen_image_vae，**零 LoRA**） |
| 结构层 node 4 | 一采：7 步 / cfg 1.0 / er_sde / simple / denoise 1.0 / 1024×1536 |
| 放大 node 60 | bislerp ×1.4 → 1432×2152 |
| 细节层 node 7 | 二采：8 步 / cfg 1.0 / er_sde / simple / **denoise 0.42** |
| 负向 | `ConditioningZeroOut`（cfg=1 数学消掉；**不写负向提示**） |
| 分工 | 结构层管机位 / 姿态 / 占幅 / 巨构 / 标题位 / 签名位 / 留白；细节层只改头发质感、光、字面、签名材质 |

**两条硬纪律**

1. **二采要重画，不要保护。** `保持不变 / left untouched / do not alter` 这类指令在 0.42 下无效，
   还会把这部分画回默认值。要它变成什么样，就写它现在是什么样（材质＋笔画＋可读性）。
2. **结构层定型后不要再往细节层塞对象。** 细节层只做"同一批东西的质感与光"，
   新对象会让 0.42 的重绘面积扩散，连带把结构改掉。

---

## 2. 结构层模板（一采，按槽组装）

> 每槽一句或数句**独立主句**、可指认；占位符 `{…}` 按题材替换，**谓词类型不动**
> （总纲 v2 §13 替换协议）。顺序按此写，不要打乱。

```text
[任务+机位]
A cinematic anime key-visual poster built around one dominant hero figure caught in mid-air above a {ground}, seen from a level camera at her chest height, her limbs kept parallel to the picture plane apart from that inviting hand.

[力学锚 + P2 协调大动作]（默认必带）
She is caught inside one easy flowing movement: she {leaps and spins} in the air off one strong push, her whole body turning with the spin, her shoulders open and her chest lifted, the movement relaxed and coordinated from head to toe.
Her pose obeys her own body mechanics: her hips lead the turn and her shoulders follow a beat behind, her spine carries one smooth continuous curve from her tailbone to her neck, her head balances over her chest, and every limb follows the same arc of the spin the way a dancer's limbs follow a turn, so the whole figure reads as one body caught mid-movement, not a set of posed parts.

[整体离地 + 影子分离]（动态承重件）
She hangs in the air with both boots clear of the ground, and only a small dark shadow pools on the floor far below her.

[两腿异类分离锚]
Her legs are thrown wide apart in the air as she spins, one knee driven up high in front of her hip with the boot hanging under it, the other leg stretched down and away to the side fully straight, the two boots far from each other, the lower boot near the side edge of the frame.

[持物手：写"握"的动作]（可选）
Her right hand closes around a small vocal microphone held right at her lips as she sings.

[邀请手 / 自由手]（可选，与持物手空间分离）
Her left hand reaches out toward the viewer in an open invitation, the palm turned up and the fingers open and clearly apart, the hand held at her chest height beside her body, well clear of her face.

[头发：P2 同向跟随大弧线 + 出框]（动态辅形，默认）
Her two extremely long twin tails swing with her in one wide sweeping arc, stretching into long bands that cross the frame and run out past the side edges, the loudest and widest shapes in the picture while her body stays compact and easy in the middle of them.

[身份 + 事件式表情]（表情走事件，不写属性部件簇）
{Hatsune Miku FROM Vocaloid}, a bright young virtual singer caught mid-laugh, her face turned to the lens with a wide open smile.

[比例锚 + 占幅]
Her head measures about one seventh of her total height. Her body fills about four fifths of the picture height, from the lowest boot up to her hair.

[标题：顶 1/8 + 让位带]
One oversized title, {HATSUNE MIKU}, sits in the top eighth of the picture: a single line of very large solid {teal} letters spanning the full width, with a clear empty band of picture left between the base of the letters and the top of her hair.

[巨构（可选）：可读金属结构 + 三面裁切]
Behind her spread the wide ribs of a colossal {gramophone horn} in clean polished {brass}, every rib a smooth unbroken metal surface, closing off the upper half of the picture behind the title.

[签名：落空区 + 单一声明]
In the lower right corner a four-letter autograph reads {Miku}, set in gilded script, its letters large and separated, standing on bare floor away from her boots and her hair.

[地面母题 + 留白]
Concentric ripple rings lie flat on the floor beneath her shadow, and the hall stays dark and empty behind her.
```

### 槽位纪律（缺一条就是没按框架）

- **力学锚与离地句默认必带**：缺锚 → 手势模板合并、持物被吞；缺离地 → 站桩化。
- **两腿必须异类**（抬膝 vs 伸直）；同类 → 并拢僵硬。
- **邀请手与持物手必须空间分离**（一上一下 / 一前一侧）。两手语义相近又无锚定时，
  持物手会被合并掉（12 §8.6，v40b 实测）。
- **头发是 P2 的唯一动态辅形**；服装本体禁写对抗（2026-11-15 硬约束）。
- **巨构是可选槽**：没有尺度需求就整槽删掉，留白照样成立；删了不要留悬空指代（"behind her" 之类要一并改）。
- **表情用事件**（`caught mid-laugh` / `sings`），不写"脸围绕 grin 构建"式属性簇。
- **年龄短语照本 skill 的「年龄与内容边界」改写**：理论模板原文写 `a cheerful teenage girl`，
  但本 skill 禁 `teen / teenage` 这类 minor-coded 词 —— 未成年官方角色改用
  `a bright young virtual singer` 级的说法，且绝不加暴露或亲密元素。
- **不写表面质感与光**（反射、镜面、雾、打光方向都归细节层）。材料**类别名**可以留一个
  （`polished brass` / `carved limestone`），否则"可读金属结构"这一条立不住；
  但**不要**在结构层写 finish 与光源。出现打光句 = 越界。
- **身份槽必须写成 KREA2 token**：`{Name FROM Franchise}`。模板里的 `{Hatsune Miku}` 只是占位简写，
  **不是叫你省略 `FROM`**（见 `krea-syntax.md`）。
- **占位符全篇一致**：`{ground}` / `floor` / 材质名 / 颜色名在结构层与细节层必须是同一个词，
  否则二采会把它当成新对象。不用邀请手时，机位句里的 `apart from that inviting hand` **一并删掉**
  （一维一值，别留悬空指代）。

### 占幅的几何上限

- 2:3 竖幅、**双臂水平张开**时臂展 ≈ 身高，身高上限约 **65–68%**；想更大必须换姿势
  （一手高举一手垂放）或让画框裁切（12 §4，B）。
- 收拢的姿势（空中旋转、屈膝）可以做到约占画高 **4/5**（13 §2 模板即此档）。
- `占幅` 写可数的比例句（`about four fifths of the picture height`），不写 `full-body`。

---

## 3. 细节层模板（二采，只改材质与光）

> 二采 denoise 0.42 动不到骨架（v18–v34 无一次多手 / 断肢）；它只应该改变表面。

```text
[头发质感]
Her twin tails read as smooth matte {teal} hair with a hard highlight running along each swept curve, the strands separating and stretched by the swing.

[道具材质]（可选）
The microphone is a small dark metal body with a fine mesh head catching a highlight.

[巨构材质 + 平滑正向]
The horn's polished {brass} ribs are smooth mirror-clean metal catching one hard cold highlight along every turn, their inner lips glowing faintly.

[标题字面：纯正向]
The title letters are solid flat {teal} with clean straight edges and a smooth unbroken surface.

[签名：重画三件 = 材质 + 笔画 + 可读]
The autograph is matte gilded gold like gold leaf pressed flat onto the floor, softly brushed, its four letters heavy, separated and legible.

[打光三件套 ×2 光源 + 光池]（默认带）
One hard cold-white key light strikes her from the upper left, raking across her face, her raised left arm and the front of her body, casting one long soft-edged shadow of her whole figure onto the floor at the lower right.
The glowing inner lip of the horn throws a warm golden bounce onto her back, the edges of her tails and her trailing boot, so her lit side reads cool white and her shadow side carries a warm gold edge.
A narrow pool of light falls on the concrete around her shadow, its center bright and its edges fading into the dark hall, and the ripple rings catch pale highlights where the pool crosses them.

[平滑目标态：替代颗粒句]（默认必带）
The air stays clear, the concrete floor is a smooth poured surface with a soft even sheen.
```

### 细节层禁忌

1. **不新增对象**（只改已有对象的材质与光）。
2. **不写"保持不变 / 不要苍白"类保护与否定句**（cfg=1 无效；二采还会把它画回默认）。
3. **禁颗粒授权句**：`fine grain` / `dust catching the light` 是主动加噪指令，
   动态海报的重绘面积会把副作用放大到服装与发尾（12 §8.2，同 seed 单变量，B）。
   要雾感用 `a thin even haze`（不带 dust 语义，C 级未单测）。
4. **不写服装**。

> **风格块位置（配方约定，未单测）**：完整风格块放**结构层末尾**；细节层可再带一个最短媒介短语
> （`anime key-visual style` / `photorealistic live-action film still`），防止二采把媒介感洗掉。
> 这一条没有做过单变量对照，改动时先跑同 seed 有/无短语各一张。

### 光效三件套（可直接复用，12 §8.4，2 seed 复现，B）

写法 = **光源 + 作用对象 + 结果**，两个光源 + 一个光池：

- 左上冷白主光（打在脸 / 抬起的臂 / 身体正面，人物长投影落右下）；
- 巨构内唇暖金反弹（打在背光侧与发缘，形成冷亮面 + 暖金边）；
- 地面光池（中心亮、边缘暗，与地面母题交叉处有 pale highlights）。

光效句与平滑句兼容，不会重新引入颗粒。

---

## 4. 验收门（硬门限 + 抽卡项）

| 类 | 判据 | 来源 |
|---|---|---|
| 硬·动态 | 离地 + 影子分离；两腿异类；协调旋转读感（非诡异摆拍）；力学锚落地 | 12 §2 / §8.4 |
| 硬·结构 | 持麦手型正常无第三只手；邀请手五指可数无熔指；无多手 / 断肢 | 12 §8.6 |
| 硬·版面 | 标题顶带可读、字缘干净；签名落空区可读；人物占幅符合该姿势上限 | 总纲 §22 / 12 §4 |
| 硬·画质 | 服装 / 地面噪点轻；无颗粒授权句残留 | 12 §8.2 |
| 软·抽卡 | 笑容档位（嘴角上扬 / 露齿 / 开口）；签名字形；巨构表面锈斑程度 | 挑 seed |

**停手规则**：同一方向**两轮文本升级无效** → 判 seed / 先验，登记负结果，**停手**（门禁 §4）。
seed 噪声（多余碎字水印 / 金属锈斑）→ 挑 seed 或后期，不调文本。

---

## 5. 负结果与挂起项（别再试 / 暂不动）

| 项 | 状态 | 复活条件 |
|---|---|---|
| 迈步类局部离地 | 死（0/3） | 空间条件通道可达 |
| `holds` 写持物 | 死（0/3） | 用 `closes around` |
| 服装 vs 身体对抗句 | 死 + 违规 | 长风衣 / 披风 / 飘带例外 |
| 属性式表情部件簇（整身像） | 死（6/6） | 脸 ≥400px 或改事件式 |
| 颗粒授权句（动态海报） | 死 | 改平滑目标态 |
| wlop ≥ 0.20（bf16 两层栈） | 死（确定性纯噪声） | 换 fp8 或换训练步数版本 |
| LoRA 链画质代价 | 挂起（用户指令不实验不修改） | 用户重启 LoRA 线，先做有/无配对 |
| 巨构做旧锈斑文本修复 | 停（两轮无效） | 换巨构类型单测 |
| 草书签名字形 | 2/5 seed 命中 | 改 S2 方块大写 / S3 后期排字 |
| 闭合圆准星（单句画出整圆） | 画不出 | 改分段弧 / 环身在标题后 |

---

## 6. 合并成单段散文（通用 T2I 的回退形态）

当工作流只有一采（或要喂别的模型）时，把两层合并成 2–3 段连续散文：

1. 按结构层槽位顺序写前两段（机位 → 动作与力学锚 → 离地 / 两腿 → 手 → 头发 → 身份与表情 → 占幅 → 标题 → 巨构 → 签名 → 地面留白）；
2. 细节层的光与材质并成最后一段（头发质感 → 巨构材质 → 标题字面 → 签名材质 → 打光三件套 → 平滑目标态）；
3. 删掉重复的机位句与身份句；**不写否定句、不写制作术语、不加画质标签**；
4. 总长 ≤ 4,000 字符（软下限 2,400；本机成稿区间 2,800–3,200）。

---

## 7. 出处

| 本文件内容 | 理论出处 | 等级 |
|---|---|---|
| 两层参数 / 分工 / 二采重画 | 13 §1 / 12 §4 | B |
| 结构层槽位与纪律 | 13 §2 | B |
| 细节层模板 / 光效三件套 | 13 §3 / 12 §8.4 | B |
| 验收门 / 停手规则 | 13 §4 / 12 §8 | B |
| 负结果与挂起 | 13 §5 / 12 §5 / §8.7 / §8.8 | B（挂起项为 C 级观察） |
| 占幅几何上限 | 12 §4 | B |
