# TCM Rebel — Visual Style Guide
> Extracted from PPT template library · For use with HyperFrames graphic generation

---

## 1. Color Palette

### Primary Colors

| Role | Name | Hex | RGB | Usage |
|------|------|-----|-----|-------|
| Background | Parchment Cream | `#F5F0E3` | 245, 240, 227 | Primary slide/canvas background (textured) |
| Primary Accent | Heritage Brown | `#885C30` | 136, 92, 48 | All major shapes, icons, buttons, badges, infographic elements |
| Alert Accent | Terracotta Red | `#BC3828` | 188, 56, 40 | Active/highlighted list items, emphasis callouts |
| Decorative Warm | Dusty Rose Tan | `#DEC1A9` | 222, 193, 169 | Corner filigree ornaments, subtle border accents |
| Body Text | Warm Charcoal | `#7C7C78` | 124, 124, 120 | All body/paragraph text, captions |
| Overlay Text | Parchment White | `#FFFDF5` | 255, 253, 245 | Text displayed on dark brown backgrounds/badges |

### Background Texture Tones
The background is never flat — it reads as aged paper or plaster. These are the tonal range of the textured surface:

| Light end | `#F8F8E8` | Lightest highlight areas |
|-----------|-----------|--------------------------|
| Mid tone  | `#F0E8D8` | Majority of background   |
| Shadow    | `#E8E0D0` | Depth shadows in texture |

### Color Usage Rules
- **Never use Heritage Brown on a dark background** — it is always the dark element itself.
- **Terracotta Red** is strictly a highlight/active-state color — use sparingly (one element per screen max).
- **No pure black (#000000)** anywhere in the system. Darken using deep brown instead.
- **No cool grays or blues** — every neutral must lean warm (yellow/tan undertone).

---

## 2. Typography

### Font Stack

| Role | Font (Primary) | Font (Fallback) | Style |
|------|---------------|-----------------|-------|
| Display / Chapter Title (Chinese) | Source Han Serif CN · Heavy | Noto Serif CJK SC · Bold, STSong | Large, centered, no tracking |
| Display / Chapter Title (English) | Source Han Serif CN | Times New Roman | Below Chinese title, small, all-caps |
| Slide Title (Chinese) | Source Han Sans CN · Regular | Noto Sans CJK SC, SimHei | Centered, ~36–44pt equivalent |
| Slide Subtitle / Label | Any thin sans-serif | Helvetica Neue Light, Arial Narrow | ALL CAPS, wide tracking (~0.15em), ~11–13pt |
| Body / List Item (Chinese) | Source Han Sans CN · Regular | Noto Sans CJK SC | ~16–18pt, warm charcoal |
| Body / List Item (English) | Source Han Sans CN · Light | Arial, Helvetica | ~12–14pt, warm charcoal |
| Number Badges | Source Han Sans CN · Bold | Arial Bold | White on brown circle, ~16pt |
| Keyword Labels | Any condensed sans | Oswald, Arial Narrow | ALL CAPS, white on brown, small |

### Type Scale (relative to a 1920×1080 canvas)
```
Chapter title (Chinese):   64–72px  · Weight: 700
Chapter title (English):   14px     · Weight: 300 · letter-spacing: 0.2em · ALL CAPS
Slide title (Chinese):     40–48px  · Weight: 400
Slide subtitle label:      12–13px  · Weight: 300 · letter-spacing: 0.15em · ALL CAPS
Section heading:           22–26px  · Weight: 600
Body paragraph:            16–18px  · Weight: 400 · line-height: 1.6
Caption / sub-label:       12–14px  · Weight: 300 · color: #7C7C78
Badge number:              18–20px  · Weight: 700 · color: #FFFDF5
```

### Bilingual Title Pattern
Every title block follows this exact two-line structure:
```
[Chinese Title]          ← large serif, Heritage Brown or dark
[ENGLISH SUBTITLE]       ← small, all-caps, thin, #7C7C78 or lighter brown
```
Example: `目录 /` on one line, `DIRECTORY` below it in small caps.

---

## 3. Layout & Spacing Patterns

### Canvas
- **Format:** 16:9 widescreen (1920×1080px or 1280×720px)
- **Safe zone margins:** 80px top/bottom, 100px left/right (content never bleeds to edges except decorative elements)

### Slide Anatomy
```
┌──────────────────────────────────────────────────────┐
│ [corner ornament]              [corner ornament]      │  ← top 80px
│                                                       │
│              [Slide Title — Chinese]                  │  ← top 15% zone
│            [SLIDE SUBTITLE — ENGLISH]                 │
│                                                       │
│  [Left content block]    [Right content block]        │  ← middle 60%
│         — OR —                                        │
│     [Full-width centered infographic]                 │
│                                                       │
│ [zen stones + reeds]          [zen stones + reeds]    │  ← bottom 12%
└──────────────────────────────────────────────────────┘
```

### Common Layout Patterns

**1. Two-Column Content (most common)**
- Left 45%: image (circle-cropped with ink brush border) or infographic
- Right 50%: numbered list or text blocks with circular number badges
- 5% gutter between columns

**2. Centered Infographic**
- Title at top center
- Large geometric/organic shape in center (40–50% of canvas width)
- 4–6 labeled callouts radiating outward or arranged in a 2-column grid flanking the shape

**3. Section Divider (Chapter Title)**
- Full left half: circular ink-brush photo frame (herb/medicine imagery)
- Right half: chapter title + numbered list of upcoming topics
- Active item highlighted in Terracotta Red badge

**4. Icon Grid (4 columns)**
- 4 equal-width columns, vertically centered
- Each: icon badge (brown circle/gear/shape) + title in ALL CAPS + 2-line body text
- Items separated by visual whitespace only (no divider lines)

**5. Timeline / Step List**
- Horizontal baseline (thin gray line)
- Teardrop/balloon markers above the line, in Heritage Brown
- Label text centered below each marker in warm charcoal

### Numbered List Style
- Badge: filled circle in Heritage Brown, white number (1–6), ~28–32px diameter
- Text to the right of badge
- Active/highlighted badge: Terracotta Red fill
- Vertical rhythm: ~40px gap between items

---

## 4. Decorative Elements

### Corner Filigree Ornaments
- **Position:** Top-left and top-right corners only
- **Color:** Dusty Rose Tan (`#DEC1A9`) — NOT the primary brown
- **Style:** Traditional Chinese-style floral/medallion filigree pattern
- **Size:** ~120×120px at 1920-wide canvas; bleeds slightly into the corner
- **Usage rule:** Always present on content slides. Never on full-bleed photo slides.

### Stacked Zen Stones (Cairns)
- **Position:** Bottom-left and bottom-right, sitting on the "ground" of the slide
- **Color:** Cool stone gray with slight blue tint (`#A8A89C`) — the only cool neutral allowed
- **Style:** 3–4 smooth river stones stacked vertically, slight watercolor/painterly texture
- **Height:** ~15% of canvas height

### Reed / Bamboo Grass
- **Position:** Bottom corners, flanking the zen stones or in between
- **Color:** Muted gold-green watercolor, semi-transparent
- **Style:** Loose, painterly watercolor brush strokes of tall grass or bamboo shoots
- **Usage:** Always paired with stones; never appears alone

### Ink Brush Circle (Image Frame)
- **Style:** Organic, hand-painted circle in semi-transparent warm tan/brown ink
- **Usage:** Crops circular photo collages (herb photos, medicine bowls, etc.)
- **Effect:** Rough edge, not a perfect circle — hand-crafted feel

### Background Damask Pattern
- **What it is:** Very subtle, low-contrast medallion/floral repeat pattern
- **Color:** Slightly darker than background — `#E8DCC8` on `#F5F0E3` base
- **Opacity:** ~15–20% — just visible enough to imply texture without distracting

### Geometric Shape Vocabulary (Infographic Shapes)
All shapes use Heritage Brown as fill with white icons/text on top:

| Shape | Use Case |
|-------|----------|
| Filled circle | Numbered badges, timeline markers, icon containers |
| Hexagon | Feature blocks in 4-up grid layouts |
| 4-petal flower (interlocking circles) | 4-item process/relationship diagrams |
| Teardrop / location pin | Timeline labels, callout pointers |
| Organic leaf / feather | 6-item radial layouts (symmetrical left/right wings) |
| Tree with circles | Hierarchical mind-map (trunk + branch + circle nodes) |
| Gear + pin combo | Feature callout with location emphasis |
| Spiral / vortex | Cyclical process, 5-step continuous loops |
| Banner/ribbon tab | Section header banners (scalloped bottom edge) |

### Icon Style
- **Style:** Flat silhouette icons, white on dark brown fill
- **Categories seen:** person, clock, envelope, trophy, flag, speech bubble, compass, chart bar, brain, pump/oil rig, fire, syringe/needle
- **For TCM Rebel:** Replace generic icons with: herbs, mortar & pestle, acupuncture needles, meridian map, yin-yang, tea cup, ginger root, lotus flower, calligraphy brush

### Connector Lines
- **Style:** Thin dashed or solid lines in warm gray (`#B8B0A0`)
- **Usage:** Horizontal timeline baselines, cross connectors between paired shapes
- **Weight:** 1–2px

---

## 5. Mood & Tone

### Core Aesthetic
**Traditional Chinese Medicine meets modern editorial design.** The visual language communicates:
- **Scholarly authority** — serious, knowledgeable, not trendy
- **Natural & earthy** — organic shapes, herbalist palette, watercolor elements
- **Calm confidence** — generous whitespace, never cluttered
- **Cultural authenticity** — Chinese characters prominently featured alongside English

### What to Avoid
- Bright, saturated colors (no neon, no vivid blue/green/purple)
- Rounded-corner "app UI" aesthetics
- Drop shadows (the style is flat with texture, not skeuomorphic)
- Gradients with multiple hue shifts
- Thin hairlines or ultra-minimal Scandinavian minimalism
- Comic or playful illustration styles

### Emotional Register
The template reads like a high-end Chinese medicine clinic brochure or a respected academic journal on Traditional Chinese Medicine — grounded, trustworthy, and steeped in heritage.

---

## 6. HyperFrames Generation Notes

### Prompt Keywords for AI Generation
When generating graphics in this style, use combinations of:
- "Traditional Chinese Medicine aesthetic"
- "parchment paper texture background"
- "heritage brown #885C30 filled geometric shapes"
- "white silhouette icons on brown"
- "Chinese corner filigree ornament"
- "watercolor zen stones"
- "ink brush circle frame"
- "bilingual title Chinese serif + small caps English"
- "earthy neutral palette cream brown terracotta"
- "flat vector with textured background"

### Slide Template Quick-Reference

```yaml
background_color: "#F5F0E3"
background_texture: "aged-parchment"
primary_accent: "#885C30"
alert_accent: "#BC3828"
text_color: "#7C7C78"
text_on_dark: "#FFFDF5"
decorative_accent: "#DEC1A9"

title_font: "Source Han Serif CN"
title_weight: 700
title_size_px: 44
subtitle_font: "Source Han Sans CN"
subtitle_weight: 300
subtitle_style: "uppercase"
subtitle_tracking: "0.15em"
body_font: "Source Han Sans CN"
body_weight: 400
body_size_px: 17

corner_ornament: true
corner_ornament_position: ["top-left", "top-right"]
corner_ornament_color: "#DEC1A9"
bottom_elements: ["zen-stones-left", "zen-stones-right", "reed-grass"]
```

### Asset Checklist for TCM Rebel Channel
- [ ] Corner filigree SVG (top-left / mirrored for top-right)
- [ ] Zen stones illustration (left-facing / right-facing pair)
- [ ] Reed grass watercolor PNG (left / right)
- [ ] Parchment texture tile (seamless, ~800×800px)
- [ ] Background damask pattern tile (seamless, low opacity)
- [ ] Ink brush circle frame (irregular edge, ~600px diameter)
- [ ] Badge circle set (numbered 1–6, Heritage Brown)
- [ ] Icon set: TCM-specific silhouettes on brown circles
- [ ] Font license: Source Han Serif CN + Source Han Sans CN (Adobe Fonts / Google Noto)

---

*Style guide generated from PPT template analysis · TCM Rebel YouTube channel · HyperFrames v1*
