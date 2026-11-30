# 模板 04 · 图像生成（Krea 2）

适用：**Krea 2**（Medium / Large）。核心思路与 Qwen 完全相反：**提示词要短，控制交给参数。**

---

## 一、先决定两件事

**① 选变体（共 3 个）**

| 你要什么 | 选谁 |
|---|---|
| 插画 / 动漫 / 绘画 / 表现性艺术风格，且要**稳定一致** | **Krea 2 Medium** |
| **照片级写实**、raw 质感（动态模糊、颗粒、低动态范围）、最丰富的质感 | **Krea 2 Large**（更慢更贵，是 Medium 的 2 倍体量） |
| **快速低成本试方向** | **Krea 2 Turbo**（8 步蒸馏） |
| 拿不准 | 先用 **Medium** |

> 官方建议路径：**日常 Medium → 要最丰富质感/写实上 Large → 快速探索用 Turbo**。
>
> **开源权重**：官方开源了 `Krea 2 RAW`（未蒸馏基础版，**用于微调、后训练、训 LoRA**）与 `Krea 2 Turbo`（8 步蒸馏）。
> 推荐工作流：**在 RAW 上训 LoRA，再把 LoRA 用在 Turbo 上**做快速出图。
> 权重 `huggingface.co/krea/Krea-2-Raw`｜代码 `github.com/krea-ai/krea-2`。
> 许可双轨：社区许可（研究/个人/非商业 + 营收阈值以下商用，免费）／商业许可（超出阈值，联系 `opensource@krea.ai`）。

**② 决定 `creativity`（这是 Krea 2 的命门）**

| 我给的提示词 | `creativity` 该设 | 理由 |
|---|---|---|
| 逐项写死、像分镜脚本 | **`raw`** | 完全不做扩展，只渲染我写的——**否则模型会覆盖我的设定** |
| 要素清楚但容留细节 | `low` | 只补明显空缺 |
| 常规 | `medium`（默认） | 合理演绎 |
| 一句话 / 很开放 | **`high`** | 让模型在风格、情绪、美学上自由发挥，给你惊喜 |

> ⚠️ **最常见的坑**：把 Qwen 风格的 400 词长描述直接丢给默认 `medium` → 模型跟你抢方向盘。
> 对策：要么把 `creativity` 降到 `raw`，要么把提示词压到中短。

---

## 二、基础模板（文生图）—— 官方示例的公共骨架

官方 `docs/prompting.md` 里的 **20 条示例提示词**几乎都是同一套骨架，**照这个写就对了**：

```text
[媒介/风格词] of [主体 + 具体外貌细节] , [姿态/动作/交互] , [服装或材质细节] ,
[背景/环境（常是一个纯色或强对比背景）] , [光线] ,
[构图/镜头（medium close-up / high-angle / extreme low-angle / macro）] ,
[质感与氛围（film grain / painterly brushstrokes / high contrast）]
```

**官方原话（务必记住）**：
> 推荐使用**自然语言**提示词。Turbo 模型可出**最高 2K**。**长而详细的提示词效果最好**，
> 但模型**不需要多少提示词工程**也能生成高质量图像。**文字渲染时，把要渲染的词用引号包起来。**

**官方示例里反复出现的要素**：
| 要素 | 官方写法 |
|---|---|
| 背景 | 常写成**明确的纯色或强对比色**：`solid vibrant blue background` / `solid striking crimson red` / `pitch-black background` |
| 光线 | **几乎必写**：`soft directional studio lighting` / `hard direct lighting` / `cinematic shafts of light` / `golden hour sunlight` |
| 构图 | **明确**：`high-angle wide perspective` / `extreme low-angle close-up` / `tightly framed medium shot` / `dynamic tilted framing` |
| 质感 | **收尾**：`smooth vinyl texture` / `grainy paper texture` / `distinct film grain texture` / `visible brushstrokes` |
| 风格词 | 一个就够（`high-fashion editorial portrait` / `1990s vintage anime style cel animation`） |

**短的也成立**——官方最短一条只有 8 个词：
> `immense rocket launch exhaust as seen from extremely close up`

**完整官方示例（可直接当模板改写）**：
```text
3D rendered matte black designer toy figure, stylized round anthropomorphic shape, backward black baseball cap, oversized gold-rimmed aviator sunglasses, white traditional line-art tattoos of tiger and bird on torso, black studded belt with gold buckle, smooth vinyl texture, studio lighting, solid vibrant blue background, high contrast minimal composition
```
```text
high-fashion editorial portrait of a young East Asian woman, short choppy platinum blonde bob with heavy bangs, looking over her bare shoulder to the right, lips playfully pursed, wearing a structured black top with architectural protruding bust detail and thin straps, delicate gold hoop earrings, arm bent with hand resting on hip, warm skin tones, solid striking crimson red background, soft directional studio lighting, cinematic color palette, medium close-up shot
```

> 全部 20 条官方示例见 `03_外部资料\官方文档\Krea2\06_github-docs-prompting.md`。
> 官方示例的题材跨度很大（3D 设计师玩具 / 复古拼贴 / 动漫特写 / 极简平涂插画 / 微距摄影 / 高定编辑大片 / 复古赛璐璐动画 / 超现实镀铬 / 黑白水墨…）——
> **写的时候可以直接挑一条题材最接近的，替换主体即可**，这比空想结构可靠得多。

### 想要更长的提示词 → 用官方扩写规范

Krea 官方提供了 `expansion.txt`（**明确建议：把它当作你自选 LLM 的 system prompt**）。
文件已归档：`03_外部资料\官方文档\Krea2\07_github-docs-expansion-system-prompt.md`。它的 **9 条硬规则**：

| # | 规则 | 要点 |
|---|---|---|
| 1 | **保真第一** | 保留原有主体/动作/颜色/空间关系；不新增用户没暗示的物体、道具、角色、动物 |
| 2 | 实用的 T2I 结构 | 主体与自己的属性动作归在一起；姿态/交互/空间布局用**落地的措辞** |
| 3 | **风格规划留在内部** | 风格/媒介/取景/光线的取舍在思考里完成，**不把规划标签写进正文** |
| 4 | 文字渲染 | 把**确切文字**写清，**用引号包起来** |
| 5 | **避免过度指定** | 输入没支撑时，不凭空发明很具体的服装/颜色/材质/场景细节 |
| 6 | 结构 | 思考块之后写**一个连贯段落**；不要 bullet、JSON、markdown |
| 7 | 尊重既有细节 | 用户已很详细时**轻度润色定稿**，别大改，保留其措辞与方向 |
| 8 | 尊重人的形象 | 以尊严方式描绘人物；默认衣物遮蔽隐私部位 |
| 9 | **保留用户指定的媒介** | `photo of` / `illustration of` / `painting of` / `sketch of` / `3D render of` 必须遵守，**不为省事改媒介** |

**思考顺序**：主体与情绪是什么 → 列 2–3 个风格/媒介/光线备选并选最贴合的 → 什么构图与落地细节对模型有帮助。

---

## 三、风格迁移模板（Krea 2 最强的地方）

**核心原则：风格由参考图控制，提示词只写"画什么"。**

```text
提示词：<只写主体与场景，不写任何风格词>
参数：image_style_references = [{ image: <参考图>, strength: 0.6 }]
```

**三步**：
1. **提供参考图**：`POST /assets` 上传拿 URL ／ 直接给外部 URL ／ 给 data URI
2. **放进** `image_style_references` 数组（网页端**最多 4 张**）
3. **逐张调强度**：`strength` 范围 **-2 ~ 2**，**≈0.6 是起点**

**`strength` 分档速查**：

| 强度 | 效果 |
|---|---|
| **0.3 – 0.5** | 轻微影响（只借一点味道） |
| **0.6** | **官方起点** |
| **0.8 – 1.0** | 参考风格**主导**输出 |
| **负值** | **排斥**该风格（Krea 的"负向控制"手段） |

- **每次挪 0.1** 找感觉（一次只动一个变量）。
- **多张参考的强度是相加的**：先把总和控制在 **≈1.0**，再按需上调。

---

## 三·补、⚠️ Krea 2 没有权重语法，也没有 negative prompt 字段

这是它与 Qwen / MiniMax / SD 系最大的写法差异。**想做负向控制只有三条路**：

| 目的 | 手段 |
|---|---|
| 排除某种风格/元素 | **风格参考图的负 `strength`**（如 `-0.5`） |
| 系统性避开一类特征 | **情绪板的 Avoids**（情绪板会自动产出 Avoids 项） |
| 让模型严格照字面执行、不乱加 | **`creativity: raw`**（完全不扩写） |

> 所以**不要**写 `negative prompt:`、`(word:1.3)` 这类权重语法——**官方不支持**。

**官方示例（注意提示词有多短）**：
| 风格参考 | 提示词 |
|---|---|
| 卡通奔跑过草地 | `a cat jumping sideways` |
| 8-bit 像素网格 | `a polar bear` |
| Krea 1 风格草图 | `a cowboy` |
| 芝麻街木偶 | `a scene from the live-action Muppets movie featuring a grey cat muppet and his dog friend` |

> ⚠️ **不要在提示词里同时写风格词**——会和参考图的风格指令互相打架。

---

## 四、情绪板模板（整块项目统一调性）

```text
参数：moodboards = [{ id: "<uuid>", strength: 0.35 }]   ← 每请求最多 1 个
提示词：<主体与场景>
```

**四步**：
1. **先在 Krea 网页端创建情绪板**（⚠️ API 不能创建，只能按 ID 引用）
2. 拿 ID：API playground 会列出你的情绪板；或从分享链接 `https://www.krea.ai/moodboards?share=<uuid>` 取 `?share=` 后的 UUID
3. 传参：`moodboards: [{ id: "<uuid>", strength: 0.35 }]`
4. **`strength` 范围 -0.5 ~ 1.5，官方建议从 ≈0.35 起调**，想让情绪板主导就往上调

**特性**：
- 一块情绪板可含**几十张图**（**不受 4 张限制**），模型理解的是整体方向（色调、质感、光线、情绪、构图）。
- 自动产出 **Taste Profile / Keywords / Avoids**；**Avoids 就是它的负向控制手段**。
- 定位是"**定宽泛方向**"，**不是紧密复刻**——要精确复刻某个风格请用风格参考（Sref）。
- 与风格参考**同用不加价**（按情绪板价格算）。

**官方示例（提示词可以极短）**：
| 情绪板 | 提示词 |
|---|---|
| flying whale | `a flying whale with small fish swimming around her in the air` |
| samurai mask | `a samurai mask` |
| chrome jaguar teeth | `extreme close-up of a jaguar's mouth with chromed teeth, side view` |
| house of ramen | `a house made of ramen` |

---

## 四·补、官方推荐的探索工作流（Exploration）

**先发散，再收敛**——顺序与"精确控制"路线相反：

1. **先用简短、模糊的提示词**跑一批，**要的是多样性**（这时别急着写细）
2. 挑中方向后，**加风格描述去收敛**（官方例子：加"复古丝印版画插画，橙棕色调"）
3. 滑杆**先全部保持 0**，确认方向后**一次只改一个**

> 别一上来就写 400 词的长描述——那会掐死 Krea 2 最擅长的多样性。

---

## 五、生成滑杆（不改提示词就能改味道）

三个数值控制，**-100 ~ 100，0 为中性**，**所有变体都有**：

| 滑杆 | 负向 | 正向 |
|---|---|---|
| `intensity` | 平淡、灰暗 | 强烈风格化 |
| `complexity` | 极简、干净、留白 | 繁复、密集、混乱 |
| `movement` | 静态 | 强烈的姿态与镜头动势 |

**官方配方**：

| 想要 | 怎么调 |
|---|---|
| 干净设计 / 图标 / 编辑插画 | `complexity` **−60** 左右，`movement` ≈ 0 |
| 电影感 / 时尚 / 角色创作 | `intensity` **+60**，`movement` **+30** |
| 表现力强的世界与场景 | `intensity` + `complexity` 都推正，`movement` 增动能 |
| 快速探索 | 打开 **Random 模式**，每次生成随机变滑杆，找到方向再固定 |

> **分工**：提示词定**内容**，滑杆调**味道**。
> **纪律**：提示词不变，**一次只动一个滑杆**，才能把视觉变化归因到具体控制项。
> **滑杆与 `creativity` 相互独立**：`creativity` 决定"多字面地"读提示词；滑杆决定输出的**视觉性格**。两者可叠加（先情绪板定方向，再滑杆微调表达强度）。

---

## 六、参数速查

| 字段 | 取值 |
|---|---|
| `aspect_ratio` | `1:1`、`4:3`、`3:2`、`16:9`、**`2.35:1`**、`4:5`、`2:3`、`9:16` |
| `resolution` | 目前**仅 `1K`** |
| `seed` | **同 seed + 同 prompt 可复现**（务必记录） |
| `creativity` | `raw` / `low` / `medium` / `high` |
| `image_style_references` | 数组，逐张带 `strength`（-2~2） |
| `moodboards` | 数组，**最多 1 个** |
| `styles` | 训练好的风格（LoRA） |
| 端点 | `POST /generate/image/krea/krea-2/medium` 或 `/large` |

---

## 七、场景 → 配置推荐

| 场景 | 推荐配置 |
|---|---|
| 照片级写实人像/产品 | **Large** + `creativity: medium/low` + `resolution: 1K` |
| 插画 / 动漫 / 绘画 | **Medium** + `creativity: medium` |
| 精确复刻某风格 | 风格参考图 `strength ≈ 0.6` + 提示词**只写主体** + `creativity: raw/low` |
| 一句话要惊艳 | `creativity: high` + 短提示词 |
| 整个项目统一调性 | 一个情绪板 + 常规提示词 |
| 复现满意的图 | **同 seed + 同 prompt** |
| 已有逐项写死的提示词 | `creativity: raw` |
| 宽银幕电影感 | `aspect_ratio: 2.35:1`（**Krea 2 独有**） |

---

## 八、交付前自检

- [ ] `creativity` 档位与提示词详尽程度**匹配**（写死 → `raw`/`low`；开放 → `high`）
- [ ] 骨架齐全：**主体细节 → 姿态动作 → 服装材质 → 背景（宜用纯色/强对比）→ 光线 → 构图 → 质感收尾**
- [ ] **光线写了**（官方示例几乎必写）
- [ ] **构图词明确**（不用"好看的角度"这种空话）
- [ ] 用了风格参考图时，提示词里**没有**风格词
- [ ] 风格参考的 `strength` 从 **≈0.6** 起调，没有无脑拉满（**最多 4 张**参考）
- [ ] 情绪板**没超过 1 个**
- [ ] 要渲染的文字**用引号包起来了**
- [ ] 需要复现时**记录了 seed**
- [ ] 风格词只留**一个**（堆多个会互相稀释）
- [ ] 若提示词很短，确认是**故意**的（配合 `creativity: high`），而不是信息缺失
