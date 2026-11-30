# KREA2 Character Token Syntax (硬性规则)

KREA2 识别角色，需要角色名以 `角色名 FROM 作品名` 的形式出现在提示词里。本文件规定该语法的写法、命名来源与常见映射。

---

## 一、语法规则（硬性）

每个**具名角色**在最终提示词中，必须**恰好出现一次**，且位置是**该角色的首次提及处**，格式为：

```
Character Name FROM Franchise Name
```

- **Character Name**：角色的**官方英文名**，以该作品英文版官方立绘 / 官方英文物料上印的名字为准。
- **Franchise Name**：作品的**官方英文标题**。**用户用中文说作品名时，也必须写成英文**（如 `原神` → `Genshin Impact`，`碧蓝档案` → `Blue Archive`）。
- **`FROM` 是字面量**：全大写，左右各一个空格。不翻译、不缩写、不省略、不换成 `from` / `From`。
- **每个角色只写一次**。首次提及之后一律用普通散文指代（she / the swordswoman / the half-adept）。重复 token 会让权重过载、参考对象糊掉。
- **群像**：每位具名角色各自在自己的首次提及处带上自己的 token。
- **服装变体**（如碧蓝档案的运动服版本）仍用**基础角色名**的 token，服装在正文里描述。例如 `Shiroko FROM Blue Archive`，正文写"穿黑色战术制服"。
- **token 不进标题、不进签名**。海报大字标题与手写签名是独立的排版元素，签名只写角色名的手写体。

### 正误对照

| 写法 | 对错 |
|---|---|
| `Ganyu FROM Genshin Impact, an adult qilin half-adept standing at the edge of a wide summer beach…` | ✅ |
| `a brown-haired girl from Genshin standing on the beach…` | ❌ 缺 token，且 `from` 未大写 |
| `甘雨 FROM 原神` | ❌ 角色名与作品名都要英文 |
| `Ganyu FROM Genshin Impact, Ganyu FROM Genshin Impact, Ganyu FROM Genshin Impact…` | ❌ 重复 |
| 标题写成 `GANYU FROM GENSHIN IMPACT` | ❌ token 不做标题 |

---

## 二、作品名映射（用户中文叫法 → KREA2 写入）

| 用户叫法 | 写入 |
|---|---|
| 原神 | `Genshin Impact` |
| 崩坏：星穹铁道 / 星铁 | `Honkai: Star Rail` |
| 绝区零 | `Zenless Zone Zero` |
| 崩坏3 | `Honkai Impact 3rd` |
| 明日方舟 | `Arknights` |
| 明日方舟：终末地 | `Arknights: Endfield` |
| 碧蓝档案 / 蔚蓝档案 | `Blue Archive` |
| 战双帕弥什 | `Punishing: Gray Raven` |
| 少女前线 | `Girls' Frontline` |
| 鸣潮 | `Wuthering Waves` |
| 交错四季 | `Higan: Eruthyll` |
| 蔚蓝航线 / 碧蓝航线 | `Azur Lane` |
| 胜利女神：妮姬 / NIKKE | `NIKKE` |
| 螺旋圆舞曲 | `Spiral Fantasy` |
| 恋与深空 | `Love and Deepspace` |
| 无限暖暖 | `Infinity Nikki` |
| Alchemy Stars | `Alchemy Stars` |
| 少女前线2 | `Girls' Frontline 2: Exilium` |
| 赛马娘 | `Uma Musume: Pretty Derby` |
| 炉石传说 | `Hearthstone` |
| 影之诗 | `Shadowverse` |
| 明日方舟 done | — |
| FGO /  Fate | `Fate/Grand Order` |

**规则**：写英文官方标题。不确定时用玩家 / 社区最通用的英文简称（KREA2 的训练标签也多为该形式）。

---

## 成年 / 未成年 标记速查（配合 SKILL 的「年龄与内容边界」使用）

| 作品 | 状态 | 处理 |
|---|---|---|
| 原神 Genshin Impact | 成年 | 直接写 `an adult woman` 等成年指认 |
| 崩坏：星穹铁道 | 成年 | 同上 |
| 绝区零 Zenless Zone Zero | 成年 | 同上 |
| 明日方舟 Arknights | 成年 | 同上 |
| Alchemy Stars | 成年 | 同上 |
| Zenless Zone Zero / NIKKE / 少前 / 鸣潮 | 逐角色按官方设定判断 | 不确定时按成年写 |
| **VOCALOID 一系**（初音未来、镜音铃/连、巡音流歌、MEIKO、KAITO、洛天依、乐正绫…） | **官方年龄多为 14–16 → 未成年规则** | 不做暴露或亲密描写；用户要求非默认服装时，同时去掉校园 / 学生语境 |
| **Blue Archive**（砂狼白子、阿津、小春、莲实、圣亚、弥香、渚、一花、阳奈、紫、桔梗、艾米、卡苏米…） | **未成年规则**（学园学生，玩家身份是老师） | 同上 |

**规则**：年龄按官方设定书写；标为「未成年规则」的作品只按官方服装与公开场景呈现。用户要求成年版本时，提示词必须同时清空校园 / 学生 / 制服 / 教室等语境。

---

## 三、角色名映射

### Genshin Impact
| 中文 | 写入 |
|---|---|
| 甘雨 | `Ganyu` |
| 刻晴 | `Keqing` |
| 申鹤 | `Shenhe` |
| 雷电将军 | `Raiden Shogun` |
| 夜兰 | `Yelan` |
| 胡桃 | `Hu Tao` |
| 神里绫华 | `Kamisato Ayaka` |
| 优菈 | `Eula` |
| 钟离 | `Zhongli` |
| 温迪 | `Venti` |
| 七七 | `Qiqi` |
| 纳西妲 | `Nahida` |
| 芙宁娜 | `Furina` |
| 八重神子 | `Yae Miko` |
| 宵宫 | `Yoimiya` |
| 珊瑚宫心海 | `Kokomi` |
| 白术 | `Baizhu` |
| 提纳尔 | `Tighnari` |
| 赛诺 | `Cyno` |
| 五郎 | `Gorou` |
| 九条裟罗 | `Kujou Sara` |
| 荒泷一斗 | `Arataki Itto` |
| 烟绯 | `Yanfei` |
| 甘雨 done | — |

### Vocaloid / 虚拟歌姬
| 中文 | 写入 |
|---|---|
| 初音未来 | `Hatsune Miku`（作品名同为 Hatsune Miku，也可写 `Hatsune Miku FROM Hatsune Miku`） |
| 镜音铃 | `Kagamine Rin` |
| 镜音连 | `Kagamine Len` |
| 巡音流歌 | `Megurine Luka` |
| 歌姬 CEVIO / 乐正绫 | `KAFU` / `Rin` |
| 重音T | `SeeU` |
| 音街ウラ | `VY1` |

**规则**：虚拟歌姬的"作品名"与角色名高度重合，写 `Character FROM Franchise` 时可只用角色名，或重复一次作品名；KREA2 认的是**角色名本身**。

### Blue Archive
| 中文 | 写入 |
|---|---|
| 砂狼白子 | `Sunaookami Shiroko` |
| 白子（恐怖 / 白子Terror）| `Shiroko`（变体服装在正文描述） |
| 便利屋 阿津（草津）| `Izuna` |
| 小春 | `Koharu` |
| 莲实 | `Hasumi` |
| 圣亚 | `Seia` |
| 弥香 | `Mika` |
| 渚 | `Nagisa` |
| 一花 | `Ichika` |
| 阳奈 | `Hina` |
| 紫 | `Shizuko` |
| 桔梗 | `Karin` |
| 莲华 | `Renge` |
| 艾米 | `Eimi` |
| 鬼怒川卡苏米 | `Kasumi` |
| 和泉沙耶香（优香）| `Hanako` |
| 早濑优香 done | — |
| 小鸟游优香 done | — |

**规则**：用英文官方名；名字含空格或标点时保持原样（`Raiden Shogun`、`Kujou Sara`）。角色是原作服装变体时，用**基础名**。

---

## 四、成组写法示例（群像）

```
A cinematic anime key-visual poster built around a dominant ensemble that fills
roughly two-thirds of the frame, three Liyue companions at the shoreline at
golden hour — Keqing FROM Genshin Impact, an electro swordmaster running through
the shallows…; Shenhe FROM Genshin Impact, a white-haired exorcist crouched at
the waterline…; and behind them Ganyu FROM Genshin Impact, a qilin half-adept
standing tall on the wet sand…
```

要点：
- 三位角色 **各带一次** 自己的 token。
- token 出现在**各自**首次提及处，不集中堆在开头。
- token 之后的句子仍是完整散文，不要写成标签清单（`Ganyu FROM Genshin Impact, long_hair, blue_eyes, horns`）。

---

## 五、自检清单

- [ ] 每个具名角色都有且只有一个 `Name FROM Franchise` token？
- [ ] `FROM` 全大写、两侧各一个空格？
- [ ] 角色名与作品名都是英文官方名？
- [ ] token 在该角色首次提及处？
- [ ] token 没被重复使用？
- [ ] token 没有混进标题或手写签名？
- [ ] 服装变体用了基础角色名？
