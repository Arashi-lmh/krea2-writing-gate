# Style Brief — "Bourne-style" Cinematic Poster

Extracted from the eight reference posters (The Bourne franchise). Use these traits as the backbone of every generated prompt.

> ⚠️ **2026-11-16 起以资料库 12/13 号为准**：本文件是**参考海报的视觉 DNA**，不是硬约束清单。
> 与 12/13 冲突时以理论为准 —— 特别是：动态默认 P2（不是强对抗）、色调不固定（冷底只是默认之一）、
> 准星可选、标题进顶 1/8 带、签名要重画不要保护、细节层禁颗粒句。

## 1. Composition
- **Dominant hero figure** occupying ~2/3 of the frame, usually centered or shifted slightly off-center (right-weighted is common).
- **Hero framing & stance are flexible** — full-body, upper-body, or head/face close-up; stance, angle (low/high/eye-level), position vary per generation. **Default is P2**：coordinated large motion ＋ hair following in one wide arc ＋ cropping past the frame edges ＋ the five body-mechanics anchors. **强对抗（P1）只在用户点名时启用**；不写 "redesigned for tension/impact" 这类抽象词。
- **Circular reticle / scope / radar motif** — **optional**. When used, overlay it on the torso or behind the title; a closed circle often fails to render, so write segmented arcs.
- **蒙太奇碎片已取消**（2026-11 实测后移除）：多块小画面会切碎背景、压掉巨构与留白，观感在不同题材间不一致。
- **Vertical or split structure**: some posters stack tagline (top) → hero (middle) → title (bottom); others use a left-cool / right-warm split.
- **Colossal structure (巨构)**: one monumental built element dwarfs the hero and crops the frame edges — architecture, machine, vessel, bridge, scaffold, clockwork, tower. Its repeating members (arches, ribs, spokes, girders, cables) form the graphic line system, so the environment and the graphic overlay are one idea rather than two.

## 1.1 Depth Layer Stack (层次感 — 硬性)
Describe the poster as an explicit **depth stack**, named **in order**, so the image reads with real depth. State each layer's content and how it recedes (contrast, opacity, sharpness, scale). A **themed reticle placed behind the character** is a valid — and often stronger — choice for the graphic layer, because the graphic becomes part of the world instead of a sticker on the face.

Canonical stack (rename freely, keep the logic):

- **Layer 1 — farthest**: sky, sea, haze, far terrain or city. Lowest contrast, lowest opacity, softest edges, almost no detail.
- **Layer 2 — background graphic**: the themed reticle / scope ring, plus any large-scale line motifs (branches, contour lines, blueprint grid). Sits **behind the subject**, oversized, low-contrast, partly occluded by the figure, fading into the base color.
- **Layer 3 — mid-ground**: distant figures, architecture, drifting particles, spray.
- **Layer 4 — subject plane**: the hero or ensemble. Sharpest, highest contrast, most saturated, ~2/3 of the frame.
- **Layer 5 — foreground**: near-camera material — out-of-focus spray, drifting petals or paper, a blurred shoulder edge, lens flare, rain on the lens.

Rules:
- **No two layers may share the same sharpness, opacity, or scale** — that is exactly what kills the depth.
- The reticle may also sit **on** the subject (classic Bourne overlay); even then, still name the layer stack so the rest of the frame reads as depth.
- Name the layers **in prose, in order** ("far behind… then… behind her… in the mid-ground… finally in the near foreground") so the generator receives ordering cues. **Never** emit a numbered list or bullets into the image prompt.

## 2. Typography (CRITICAL — "big only")
- **One oversized bold sans-serif title** is the focal point (e.g., BOURNE, JASON BOURNE, IDENTITY, SUPREMACY). Heavy weight, tight or wide tracking.
- A tiny lead-in word (e.g., "THE") in a contrasting accent color is the *only* acceptable small text and is **optional** — a single-word title with no lead-in is equally valid.
- **Length cap:** total title text (large title + small lead-in) must be **≤20 English characters** combined.
- **English only:** the poster carries **only this English title**. No Chinese, Japanese, or any other-script characters may appear anywhere on the design.
- **Forbidden**: credit blocks, billing lists, paragraphs of legal text, dense taglines, any secondary small-print, and any non-English text.
- Title position is **flexible** — not required to be centered. Place it wherever best balances the composition (center-right, lower third, upper area, side margin, or stacked). **Randomize per generation; do not default to center** unless the user asks.
- **Optional handwritten signature:** one handwritten artistic autograph of the **character's name (or user-specified text)** may be placed in an appropriate spot (corner, near figure) as the sole exception to the no-other-text rule. Render as script, not typeset; keep subtle; **never random/invented text**. **Spell the literal text into the prompt** (e.g. "an autograph reading Ganyu") so the generator renders the actual name — "a signature of her name" alone leaves it to chance and usually yields an illegible squiggle.
- **Title treatment is artistic, not fixed to solid** — render as solid filled, hollow/outline, solid-plus-hollow mix, or a stylized artistic letterform. Choose per composition/style; the title must stay the single largest element and remain clearly legible.

## 3. Lines & Graphic Overlays (a MENU, not a fixed set)
Pick the subset that fits the subject and mood — never force all of them into every prompt. Aim for 2–3 per poster and **rotate the combination across generations** so output stays fresh. **The circular reticle / scope ring may anchor the poster — but it must be redrawn in a subject-associated material and form** (woven silk thread, plum branches, sumi-e brushstrokes, camera focus brackets, dragon scale, rune etching…), **never a bare geometric line crosshair.** Keep the dashed ring and radial tick marks so it still reads as a scope. The motifs listed below are examples only — design motifs specifically tied to the character or theme; they need not come from this list.

- **Thin white crosshairs** — one horizontal + one vertical line through the center, evoking a targeting reticle / viewfinder. Strong for action, pursuit, surveillance.
- **Circular reticle rings** with radial tick marks (dial / scope aesthetic). Good for "identified target" or magical-seal reads.
- **Faint blueprint / grid pattern** across the background. Good for tech, dossier, architectural subjects.
- **Fingerprint, radar arcs, or dotted scan lines** for the dossier/surveillance feel. Use for mystery / identity themes.
- **Vertical strips of data-like code / runes** on an edge. Good for cyber, digital, or arcane subjects.
- **Any character-relevant motif is allowed** — the list above is illustrative, NOT a closed set. Invent motifs that tie to the subject (a fire user → flame licks; an ice user → frost shards; a floral character → petal trails; a lightning user → forked bolts). As long as it fits the overall aesthetic, it is valid — prefer meaningfully character-linked motifs over generic ones.
- **The motif library is large — see `adaptive-guide.md` §Themed Reticle (24 reticle forms), §Dominant Motif, and §Supporting Motif Menu (60+ motifs across structure / texture / motion / organic / industrial / decay).** Rotate aggressively so consecutive posters never reuse a set.

- **Character-motif examples** (illustrative, not exhaustive): Hatsune Miku → sound-wave / EQ ripples; Raiden Shogun → forked lightning arcs; Kafka → cobweb / spider-silk threads; Furina → water-ripple rings. Derive equivalent thematic motifs for any character.

Selection guidance: match the motif to the hero and the overall aesthetic (a musician → EQ/waveform lines; a mage → arcane runes + seal ring) — but **any motif that is aesthetically coherent with the subject is acceptable**. Vary across runs.

## 4. Color Grading
- **冷底 + 暖/对比点缀是默认之一，不是唯一解**：暖底 / 单色 / 双色同样合法，随用户点名与母题；冷色可退为对比缘光。
- 常用组合：steel blue / teal / cyan / navy / charcoal 作底 + amber / golden-yellow / orange 作小面积点缀（标题或单一光源）。
- Signature **blue↔orange complementary split** on several references; monochromatic cold-blue on others.
- **High-contrast dramatic lighting**: one side lit, the other in deep shadow (chiaroscuro).

## 5. Mood & Atmosphere
- Espionage, surveillance, identity, tension, mystery, high stakes.
- Gritty, cinematic, film-still quality; early-2000s action-thriller marketing tone.

## 6. Style-Switch Notes
- **Realistic (写实):** photorealistic, live-action film still, 35mm grain, shallow depth of field, practical lighting.
- **Anime (二次元):** cel-shaded illustration, clean confident lineart, controlled but vivid palette, illustrated key visual (KV) polish, semi-realistic or stylized proportions.
