# TCM Rebel — Video Layout Template
> Talking-head format · 1920×1080px · References tcm-rebel-style.md

---

## Design Decision: Face-Cam Shape

**Recommendation: Ink-Brush Circle**

Use a circle with a hand-painted, slightly rough edge — not a perfect geometric circle, but the organic ink-brush variant that appears on every section-divider slide in the PPT templates.

**Why circle over rounded rectangle:**
- The circular photo frame is the single most iconic motif in the TCM template system. Using it for the face cam directly connects the presenter to the established visual language.
- Circles create a "portal" quality — the presenter becomes a face, not a frame, which keeps visual weight on the content side where it belongs.
- Rounded rectangles read as "modern app UI," which the style guide explicitly prohibits.
- The ink-brush edge softens the hard division between cam and content, making the composite feel editorial rather than assembled.

**Framing note for camera operator:** Frame tight — face from chin to approximately 2 inches above crown, with collar/upper shoulders visible at the bottom of frame. The circle is NOT a headshot crop; it should show enough body to read as a speaker, not a floating head.

---

## Global Canvas Specification

```
Canvas size:        1920 × 1080 px
Aspect ratio:       16:9
Color space:        sRGB
Frame rate:         30fps (animation timing in frames and seconds both given)

Face-cam zone:      x: 0–640    y: 0–1080   (left 33.3%)
Divider:            x: 640      (invisible — ink-brush edge of circle crosses it)
Content zone:       x: 640–1920  y: 0–1080   (right 66.7%)
Content safe area:  x: 720–1880  y: 80–960   (40px inner padding + safe margins)
```

### Persistent Structural Elements (all layouts)

```
FACE-CAM CIRCLE
  center:           x=320, y=500
  diameter:         512px
  border-style:     ink-brush painted edge (organic, ±8px variation)
  border-color:     #885C30 at 60% opacity, 6px average weight
  mask:             circular clip on live camera feed

CAM BACKGROUND (visible outside circle, within left third)
  fill:             #F5F0E3 parchment texture
  damask overlay:   #E8DCC8 at 15% opacity
  left ornament:    corner filigree at (0, 0), 120×120px, #DEC1A9

CONTENT BACKGROUND
  fill:             #F5F0E3 parchment texture (continuous — same texture as cam bg)
  damask overlay:   #E8DCC8 at 15% opacity
  right ornament:   corner filigree at (1800, 0), 120×120px, #DEC1A9 (mirrored)

BOTTOM DRESSING
  zen stones left:  x=30–140,  y=940–1080  (watercolor illustration, ~110×140px)
  reed grass left:  x=80–220,  y=900–1080  (watercolor, semi-transparent)
  zen stones right: x=1780–1890, y=940–1080
  reed grass right: x=1680–1820, y=900–1080
  Note: these sit BELOW all text/content layers, z-index: base
```

---

## Layout A — INTRO

**Use when:** First 0–8 seconds. Establishes the show, presenter, and episode.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ [filigree]                                              [filigree]          │
│                                                                             │
│                      ╔══════════════════════════════╗                      │
│                      ║  TCM REBEL                   ║  ← channel brand     │
│         ○○○          ║  养生叛逆者                   ║     x:720–1880       │
│        ○   ○         ║                              ║     y:160–290        │
│       ○ CAM ○        ║──────────────────────────────║                      │
│        ○   ○         ║  [Episode Title in English]  ║  ← ep title          │
│         ○○○          ║  第 [N] 集                   ║     y:310–460        │
│                      ║  [SUBTITLE / TOPIC]          ║                      │
│                      ╚══════════════════════════════╝                      │
│                                                                             │
│ ████████████████████████████████████████████████████████████████████████  │
│  [Presenter Name]              [Channel tagline / episode number]           │
│ ████████████████████████████████████████████████████████████████████████  │
│                [zen stones + reeds]       [zen stones + reeds]              │
└────────────────────────────────────────────────────────────────────────────┘
```

### Layer Specifications

**Channel Brand Panel**
```
position:           x=720, y=140
size:               1100 × 340px
background:         none (transparent — sits on parchment)
top rule:           1px solid #B8B0A0, full width, y=140
bottom rule:        1px solid #B8B0A0, full width, y=480

CHANNEL NAME (English)
  text:             "TCM REBEL"
  font:             Source Han Serif CN · 700
  size:             72px
  color:            #885C30
  position:         x=720, y=160 (left-aligned)
  tracking:         0.05em

CHANNEL NAME (Chinese)
  text:             "养生叛逆者"  (or your chosen Chinese name)
  font:             Source Han Sans CN · 300
  size:             18px
  color:            #7C7C78
  letter-spacing:   0.2em
  position:         x=720, y=248 (below English, left-aligned)

EPISODE TITLE (English)
  font:             Source Han Serif CN · 400
  size:             38px
  color:            #3D2A14  (deep brown — darkened Heritage Brown)
  position:         x=720, y=310
  max-width:        1100px

EPISODE NUMBER BADGE
  text:             "第 N 集" or "EP. N"
  shape:            filled circle, diameter=44px
  fill:             #885C30
  text color:       #FFFDF5
  font:             Source Han Sans CN · 700, 16px
  position:         x=1836, y=310 (right-aligned to panel)

TOPIC SUBTITLE
  font:             Source Han Sans CN · 300
  size:             16px
  color:            #7C7C78
  letter-spacing:   0.15em
  transform:        UPPERCASE
  position:         x=720, y=420
```

**Lower Third Bar (intro only)**
```
position:           x=0, y=968
size:               1920 × 72px
fill:               #885C30
opacity:            95%

PRESENTER NAME
  text:             [Your Name]
  font:             Source Han Serif CN · 400
  size:             26px
  color:            #FFFDF5
  position:         x=80, y=988 (left, vertically centered in bar)

EPISODE DESCRIPTOR
  text:             "EPISODE [N] · TCM REBEL"
  font:             Source Han Sans CN · 300
  size:             13px
  color:            #FFFDF5 at 70% opacity
  letter-spacing:   0.15em
  transform:        UPPERCASE
  position:         x=80, y=1018 (below name, within bar)

RIGHT ACCENT
  element:          lotus or yin-yang icon, white silhouette
  size:             36×36px
  position:         x=1840, y=986 (right-aligned, centered in bar)
```

### Intro Animation Sequence

```
TIME        FRAME  EVENT
0:00.000    f0     Black frame (pre-roll)
0:00.333    f10    Parchment background fades in · duration: 20f · ease-in
0:00.667    f20    Corner ornaments slide in from corners
                   · left ornament:  translateX(-120px → 0) · 15f · ease-out
                   · right ornament: translateX(+120px → 0) · 15f · ease-out
0:01.000    f30    Face-cam circle iris-opens
                   · scale: 0 → 1.0 · origin: center(320,500)
                   · duration: 20f · ease-out (slight overshoot to 1.03, settle 1.0)
0:01.667    f50    Channel name fades + slides in from right
                   · opacity: 0 → 1 · translateX: +40px → 0 · 15f · ease-out
0:02.000    f60    Episode title appears · same motion, 15f delay after channel name
0:02.667    f80    Lower third bar slides up from bottom
                   · translateY: +72px → 0 · 18f · ease-out
0:02.900    f87    Presenter name fades in within bar · 10f · ease-in
0:03.200    f96    Episode descriptor fades in · 8f · ease-in
0:03.500    f105   HOLD — presenter begins speaking
            ···    (hold all elements for remainder of intro duration)
0:07.000    f210   Lower third EXIT
                   · translateY: 0 → +72px · 15f · ease-in
0:07.500    f225   Channel panel fades out · 20f · ease-in
                   · Transition into Layout B (main content)
```

---

## Layout B — MAIN CONTENT

**Use when:** The bulk of the video. Face cam anchors left; content callouts appear and dismiss on the right as talking points are covered.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ [filigree, 50% opacity]                        [filigree, 50% opacity]     │
│                                                                             │
│                       ┌─────────────────────────────────────────────┐      │
│                       │ SECTION LABEL  (ALL CAPS, thin, #7C7C78)    │      │
│         ○○○           ├─────────────────────────────────────────────┤      │
│        ○   ○          │                                             │      │
│       ○ CAM ○         │  [ACTIVE CALLOUT BOX — appears on cue]      │      │
│        ○   ○          │                                             │      │
│         ○○○           │  ●  Point one text here                     │      │
│                       │  ●  Point two text here                     │      │
│  [name ribbon]        │  ●  Point three text here                   │      │
│                       └─────────────────────────────────────────────┘      │
│                                                                             │
│ [stones]  [reeds]                                       [reeds]  [stones]  │
└────────────────────────────────────────────────────────────────────────────┘
```

### Layer Specifications

**Section Label Strip**
```
position:           x=720, y=88
size:               1120 × 2px (thin rule)
fill:               #B8B0A0

LABEL TEXT
  position:         x=720, y=72
  font:             Source Han Sans CN · 300
  size:             13px
  color:            #7C7C78
  letter-spacing:   0.18em
  transform:        UPPERCASE
  text:             "[SECTION NAME]  ·  TCM REBEL"
```

**Persistent Name Ribbon (replaces lower third after intro)**
```
position:           x=30, y=690
size:               200 × 52px
fill:               #885C30
border-radius:      0 4px 4px 0  (left edge flush, right slightly rounded)

NAME TEXT
  text:             [First Name only, or short handle]
  font:             Source Han Serif CN · 400
  size:             18px
  color:            #FFFDF5
  position:         x=48, y=704 (left-padded within ribbon)
```

**Active Callout Box**
```
position:           x=720, y=180
size:               1100 × auto (min 120px, grows with content)
background:         #F5F0E3 at 0% (transparent — inherits parchment)
left-border:        4px solid #885C30
padding:            20px 24px

CALLOUT HEADING
  font:             Source Han Sans CN · 600
  size:             22px
  color:            #3D2A14
  margin-bottom:    8px

CALLOUT BODY
  font:             Source Han Sans CN · 400
  size:             17px
  line-height:      1.65
  color:            #7C7C78
```

**Bullet Point List Items**
```
Each item:
  badge:            filled circle · diameter 32px · fill #885C30
  badge text:       number 1–6 · font Source Han Serif CN · 700 · 16px · #FFFDF5
  text:             Source Han Sans CN · 400 · 18px · #3D2A14
  sub-text:         Source Han Sans CN · 300 · 14px · #7C7C78 · line-height 1.5
  item gap:         44px between items
  first item top:   y=280 (below callout box)
  active item:      badge fill → #BC3828 (Terracotta Red)
  x position:       badge x=720, text x=772
```

**Keyword/Concept Badges (floating, appear on cue)**
```
shape:              filled circle · diameter 96px · fill #885C30
icon:               white silhouette, 40px, centered
optional label:     ALL CAPS · Source Han Sans CN · 300 · 11px · #FFFDF5 · below icon
positions (up to 3 simultaneously):
  position A:       x=1640, y=200
  position B:       x=1760, y=340
  position C:       x=1640, y=480
```

### Callout Animation (per bullet point reveal)

```
CALLOUT BOX IN
  opacity:          0 → 1 · 8f · ease-in
  translateX:       +30px → 0 · 12f · ease-out
  (stagger each line: +3f delay per line)

BULLET ITEM IN (as presenter covers each point)
  opacity:          0 → 1 · 8f · ease-in
  translateY:       +12px → 0 · 10f · ease-out
  badge scale:      0.6 → 1.0 · 8f · ease-out (simultaneous)
  trigger:          manual cue or voice-detection threshold

BULLET ITEM ACTIVE STATE (current point being spoken)
  badge fill:       #885C30 → #BC3828 · 6f · ease-in-out
  text color:       #7C7C78 → #3D2A14 · 6f

CALLOUT BOX OUT (when moving to new section)
  opacity:          1 → 0 · 10f · ease-in
  translateX:       0 → -20px · 10f · ease-in

KEYWORD BADGE IN
  scale:            0 → 1.05 → 1.0 · 18f · spring ease (slight bounce)
  opacity:          0 → 1 · 8f

KEYWORD BADGE OUT
  scale:            1.0 → 0.8 · 8f · ease-in
  opacity:          1 → 0 · 8f
```

---

## Layout C — KEY TAKEAWAY

**Use when:** Landing a critical insight, prescription, or memorable principle. This is a "pause and absorb" moment — content is reduced to ONE idea, given maximum visual weight.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ [filigree, 40% opacity]                        [filigree, 40% opacity]     │
│                                                                             │
│                              KEY TAKEAWAY                                   │
│                           ────────────────                                  │
│         ○○○                                                                 │
│        ○   ○                                                                │
│       ○ CAM ○       ╔═════════════════════════════════════════╗            │
│        ○   ○        ║                                         ║            │
│         ○○○         ║    [Large principle / herb / concept]   ║            │
│                     ║         in Heritage Brown badge          ║            │
│                     ╚═════════════════════════════════════════╝            │
│                              [supporting quote or source]                   │
│ [stones]  [reeds]                                       [reeds]  [stones]  │
└────────────────────────────────────────────────────────────────────────────┘
```

### Layer Specifications

**Section Label**
```
text:               "KEY TAKEAWAY" (or "重点" · KEY TAKEAWAY)
font:               Source Han Sans CN · 300
size:               13px
color:              #7C7C78
letter-spacing:     0.25em
transform:          UPPERCASE
position:           x=1270 (centered in content zone), y=88
text-align:         center

UNDERLINE RULE
  width:            120px
  height:           1px
  color:            #885C30
  position:         x=1210, y=108 (centered under label)
```

**Primary Takeaway Panel**
```
position:           x=740, y=280
size:               1080 × 380px
background:         #885C30
border-radius:      0px (sharp corners — no UI softness)
ink-brush edge:     optional — rough painted edge effect on all 4 sides, ±4px variation

TAKEAWAY HEADING (English)
  font:             Source Han Serif CN · 700
  size:             52px
  color:            #FFFDF5
  position:         x=800, y=330 (left-padded 60px within panel)
  max-width:        960px
  line-height:      1.3

TAKEAWAY SUBTEXT (Chinese or English secondary)
  font:             Source Han Sans CN · 300
  size:             20px
  color:            #FFFDF5 at 75% opacity
  letter-spacing:   0.08em
  position:         x=800, y=430 (below heading)

ACCENT RULE (Terracotta)
  width:            60px
  height:           3px
  color:            #BC3828
  position:         x=800, y=318 (above heading, left-aligned)
```

**Supporting Quote / Source**
```
position:           x=800, y=690
font:               Source Han Sans CN · 300 · italic
size:               15px
color:              #7C7C78
text:               "— [Classical text / study source / lineage name]"
```

**Decorative: Large Background Icon (faint)**
```
element:            yin-yang or lotus, silhouette
size:               280×280px
color:              #885C30 at 8% opacity
position:           x=1660, y=600 (bottom-right of content zone, behind text)
```

### Key Takeaway Animation

```
0:00        Content zone clears (outgoing callouts fade out · 12f)
0:00.400    Section label fades in · 10f
0:00.600    Terracotta accent rule WIPES left to right · 14f · linear
0:00.866    Panel slides up from below
            · translateY: +40px → 0 · 18f · ease-out
            · opacity: 0 → 1 · 12f · ease-in
0:01.200    Takeaway heading fades in · 14f · ease-in
0:01.500    Subtext fades in · 10f · ease-in
0:01.900    HOLD — presenter delivers the takeaway

EXIT (on presenter cue)
            Panel fades + slides down · translateY 0 → -20px · 15f · ease-in
            opacity 1 → 0 · 12f
            Transition to Layout B or D
```

---

## Layout D — SECTION TRANSITION

**Use when:** Moving between major topics (every 3–8 minutes). The face cam stays put — it is the visual anchor. The content panel clears entirely and shows only the chapter marker. Calming, unhurried.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ [filigree, full opacity]                       [filigree, full opacity]     │
│                                                                             │
│                                                                             │
│         ○○○                        第二章                                   │
│        ○   ○                                                                │
│       ○ CAM ○                  CHAPTER TWO                                 │
│        ○   ○                                                                │
│         ○○○                    [Section topic name]                         │
│                                                                             │
│                              ──────────────────                             │
│                                                                             │
│ [stones]  [reeds]                                       [reeds]  [stones]  │
└────────────────────────────────────────────────────────────────────────────┘
```

### Layer Specifications

**Chapter Number (Chinese)**
```
text:               第[N]章  (第一章, 第二章, etc.)
font:               Source Han Serif CN · 700
size:               80px
color:              #885C30
position:           x=1270, y=380 (centered in content zone horizontally)
text-align:         center
```

**Chapter Label (English)**
```
text:               "CHAPTER [N]"
font:               Source Han Sans CN · 300
size:               16px
color:              #7C7C78
letter-spacing:     0.3em
transform:          UPPERCASE
position:           x=1270, y=480 (centered, below Chinese)
text-align:         center
```

**Section Topic Name**
```
text:               [Topic name in English]
font:               Source Han Serif CN · 400
size:               32px
color:              #3D2A14
position:           x=1270, y=540 (centered, below chapter label)
text-align:         center
```

**Decorative Horizontal Rule**
```
width:              240px
height:             1px
color:              #B8B0A0
position:           x=1150, y=608 (centered under text block)

CENTER DOT
  shape:            circle · diameter 6px · fill #885C30
  position:         x=1267, y=605 (centered on rule)
```

### Section Transition Animation

```
INCOMING (from Layout B)
0:00        All content callouts fade out · 15f · ease-in
0:00.500    Content zone cross-dissolves to clean parchment · 20f
0:01.000    Chinese chapter number scales in
            · scale: 0.85 → 1.0 · 20f · ease-out
            · opacity: 0 → 1 · 15f · ease-in
0:01.500    Decorative rule wipes from center outward
            · both halves: width 0 → 120px · 16f · linear
0:01.600    Center dot pops in · scale 0 → 1.1 → 1.0 · 10f · ease-out
0:01.800    English label fades in · 12f · ease-in
0:02.100    Section topic name fades in · 12f · ease-in
0:02.500    HOLD 1.5–2.0 seconds (presenter announces section aloud)

OUTGOING (to Layout B, new section)
            Chapter text fades out · 15f · ease-in
            Rule collapses from center · 12f · ease-in
            First callout of new section slides in · Layout B animation
```

---

## Layout E — FULL-SCREEN GRAPHIC MOMENT (optional)

**Use when:** Showing a diagram, herb illustration, meridian map, or concept graphic that needs maximum space. Face cam minimizes to a small pip.

```
┌────────────────────────────────────────────────────────────────────────────┐
│                                                                             │
│                                                                             │
│                    [FULL-WIDTH INFOGRAPHIC / DIAGRAM]                       │
│                                                                             │
│                                                                             │
│                                                                             │
│                          ○ ○                                                │
│                         ○CAM○  ← pip: 200px circle, bottom-left            │
│                          ○ ○                                                │
│                                                                             │
└────────────────────────────────────────────────────────────────────────────┘
```

**Pip Camera Spec**
```
circle diameter:    200px
position:           x=60, y=820 (bottom-left, above stones)
border:             ink-brush edge · #885C30 · 4px average
drop-shadow:        none (maintain flat aesthetic)
```

**Animation in/out**
```
IN:   face cam circle scales from 512px → 200px · duration 20f · ease-in-out
      simultaneously translates from (320,500) → (160,820)
      full graphic fades in · 20f · ease-in

OUT:  reverse — pip scales back to full · 20f · ease-out
```

---

## Composite Layer Order (Z-Index Stack)

```
Layer   Z    Name                    Notes
─────────────────────────────────────────────────────────────────────
1       100  Parchment texture       Base. Full canvas.
2       200  Damask pattern          15% opacity on top of texture.
3       300  Zen stones              Bottom corners. Below all content.
4       400  Reed grass              Bottom corners. Below all content.
5       500  Corner filigree L       Top-left corner decoration.
6       600  Corner filigree R       Top-right corner, mirrored.
7       700  Content elements        Callouts, diagrams, text — all layout-specific.
8       800  Face-cam video          Circle-masked live feed. Above content.
9       900  Face-cam ink border     Painted ring on top of cam video.
10      950  Name ribbon             On top of face-cam (Layout B only).
11     1000  Lower third bar         Intro/outro only. Topmost layer.
```

---

## Timing Cheat Sheet

```
ANIMATION             DURATION   EASING          NOTES
──────────────────────────────────────────────────────────────────────
Background fade-in    20f 0.67s  ease-in         Intro only
Corner ornaments in   15f 0.50s  ease-out        Slide from corner
Face cam iris open    20f 0.67s  ease-out+bounce Scale from center
Panel slide in        18f 0.60s  ease-out        translateY or X
Panel fade out        12f 0.40s  ease-in         No translate
Text line in          10f 0.33s  ease-in         Per line, +3f stagger
Badge pop in          12f 0.40s  spring          Scale overshoot 1.05
Badge color change     6f 0.20s  ease-in-out     Active state shift
Terracotta wipe       14f 0.47s  linear          Left to right
Rule wipe out/in      16f 0.53s  linear          From center
Lower third slide     18f 0.60s  ease-out        translateY from bottom
Lower third exit      15f 0.50s  ease-in
Chapter title in      20f 0.67s  ease-out        Scale + opacity
Section crossfade     20f 0.67s  linear          Content zone only
Pip cam resize        20f 0.67s  ease-in-out     Scale + translate
```

---

## HyperFrames YAML Config

```yaml
# tcm-rebel-layout-config.yaml
# Reference: tcm-rebel-style.md

canvas:
  width: 1920
  height: 1080
  fps: 30

zones:
  cam:
    x: 0
    width: 640
    circle_center: [320, 500]
    circle_diameter: 512
    circle_border_color: "#885C30"
    circle_border_opacity: 0.60
    circle_border_style: "ink-brush"
  content:
    x: 640
    width: 1280
    safe_left: 720
    safe_right: 1880
    safe_top: 80
    safe_bottom: 960

layouts:
  intro:
    id: "A"
    show_lower_third: true
    lower_third_duration_s: 7.0
    lower_third_exit_s: 7.0
    show_channel_panel: true
    channel_panel_exit_s: 7.5

  main_content:
    id: "B"
    show_lower_third: false
    show_name_ribbon: true
    show_section_label: true
    callout_style: "left-border"
    bullet_style: "numbered-circle"
    active_badge_color: "#BC3828"

  key_takeaway:
    id: "C"
    panel_fill: "#885C30"
    accent_rule_color: "#BC3828"
    heading_size_px: 52
    show_background_icon: true
    background_icon_opacity: 0.08

  section_transition:
    id: "D"
    show_chapter_chinese: true
    chapter_font_size_px: 80
    show_decorative_rule: true
    rule_width_px: 240

  graphic_moment:
    id: "E"
    pip_diameter: 200
    pip_position: [60, 820]
    full_bleed_content: true

decorative:
  corner_filigree_color: "#DEC1A9"
  corner_filigree_size: 120
  zen_stones: true
  reed_grass: true
  background_damask_opacity: 0.15
  name_ribbon_fill: "#885C30"
```

---

*Layout template v1 · TCM Rebel talking-head format · References tcm-rebel-style.md*
