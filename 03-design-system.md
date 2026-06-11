---
# Méridien Design System
# Source: Figma file s1u8nNKbnqgCSuAIJGhsP7, page "☢️ Design System" (node 0:1)
# Extracted: 2026-05-25
# Sections in Figma: Typography (243:2417), Color (276:851), Components (243:2416),
#   Gaps and Sizes (280:1478), Portfolio Folder Structure (1027:10148)
#
# All px values are from Figma metadata. rem = px / 16.
# Responsive columns: Desktop | Tablet | Landscape | Mobile

# ─── BREAKPOINTS ──────────────────────────────────────────────────────────────
# From Figma "Gaps and Sizes" section
breakpoints:
  desktop:
    min: 1110
    max: 1728
  tablet:
    min: 820
    max: 1109
  landscape:
    min: 600
    max: 819
  mobile:
    min: 320
    max: 599

# ─── TYPOGRAPHY ───────────────────────────────────────────────────────────────
# Source: Figma section 243:2417
# fontFamily tokens:
#   main    → Struve (Regular 400, Medium 500, Bold 700, Slanted/Italic)
#   accent  → Ayer Poster Cursive (Black Italic 900)
#   caption → Martina Plantijn (Regular 400, Italic 400, Light)
#   mono    → Space Mono (Regular 400, Bold 700)
#   cond    → Druk Condensed (Super 800+) — ONLY for large display numbers

typography:
  # ── Body ──────────────────────────────────────
  body-ext-lg:
    token: body-ext-lg
    family: Struve
    weight: 400
    # fontSize px: Desktop 34 | Tablet 34 | Landscape 34 | Mobile 24
    fontSize:    { desktop: 34,  tablet: 34,  landscape: 34,  mobile: 24  }
    lineHeight:  { desktop: 40,  tablet: 40,  landscape: 40,  mobile: 30  }
    # rem (desktop): 2.125/2.5
    usage: >
      Largest body text. Used for lead paragraphs, section intros,
      editorial statements. Never headings.

  body-lg:
    token: body-lg
    family: Struve
    weight: 400
    fontSize:    { desktop: 30,  tablet: 30,  landscape: 30,  mobile: 20  }
    lineHeight:  { desktop: 36,  tablet: 36,  landscape: 36,  mobile: 26  }
    # rem (desktop): 1.875/2.25
    usage: Secondary body text, project descriptions.

  body-md:
    token: body-md
    family: Struve
    weight: 400
    fontSize:    { desktop: 24,  tablet: 24,  landscape: 24,  mobile: 20  }
    lineHeight:  { desktop: 32,  tablet: 32,  landscape: 32,  mobile: 26  }
    paragraphSpacing: { desktop: 26, tablet: 26, landscape: 26, mobile: 16 }
    # rem (desktop): 1.5/2
    usage: Standard body copy, about text, portfolio descriptions.

  body-sm:
    token: body-sm
    family: Struve
    weight: 400
    fontSize:    { desktop: 18,  tablet: 18,  landscape: 18,  mobile: 18  }
    lineHeight:  { desktop: 28,  tablet: 28,  landscape: 28,  mobile: 28  }
    # rem (desktop): 1.125/1.75
    usage: Captions, footnotes, supporting text, list items.

  # ── Headings ──────────────────────────────────
  h1-hero:
    token: h1-hero
    family: Ayer Poster Cursive
    weight: 900  # black italic
    style: italic
    # 207px desktop — the maximum display scale
    fontSize:    { desktop: 207, tablet: 153, landscape: 110, mobile: 110 }
    lineHeight:  { desktop: 157, tablet: 117, landscape: 84,  mobile: 84  }
    # rem (desktop): 12.9375/9.8125
    usage: >
      Hero titles only: cover pages, page-intro headline.
      ONLY Ayer Poster Cursive. Never for section headings.
      Example: "Méridien explained", "The Saudi Engineering Landscape"

  h1-article:
    token: h1-article
    family: Struve
    weight: 700  # bold
    fontSize:    { desktop: 40,  tablet: 40,  landscape: 40,  mobile: 40  }
    lineHeight:  { desktop: 46,  tablet: 46,  landscape: 46,  mobile: 46  }
    # rem (desktop): 2.5/2.875
    usage: >
      Article/section headings, document titles, proposal section heads.
      Struve Bold. NOT Ayer Poster.
      Example: "Ramesses' Odyssey", "A profession without a public record."

  h2-main:
    token: h2-main
    family: Struve
    weight: 400  # regular
    fontSize:    { desktop: 30,  tablet: 30,  landscape: 30,  mobile: 30  }
    lineHeight:  { desktop: 36,  tablet: 36,  landscape: 36,  mobile: 36  }
    # rem (desktop): 1.875/2.25
    usage: Sub-section headings, "Recent works", secondary titles.

  h3-card:
    token: h3-card
    family: Struve
    weight: 500  # medium
    fontSize:    { desktop: 30,  tablet: 30,  landscape: 30,  mobile: 24  }
    lineHeight:  { desktop: 34,  tablet: 34,  landscape: 34,  mobile: 28  }
    # rem (desktop): 1.875/2.125
    usage: >
      Project card titles, list item names.
      Example: "What affects daily traffic the most?"

  h3-touch:
    token: h3-touch
    family: Ayer Poster Cursive
    weight: 900  # black italic
    style: italic
    # Same display scale as h1-hero — for CTA/touch sections
    fontSize:    { desktop: 207, tablet: 153, landscape: 110, mobile: 110 }
    lineHeight:  { desktop: 157, tablet: 117, landscape: 84,  mobile: 84  }
    usage: >
      Large CTA headlines only: "Have a project?", "Méridien, let's talk!"
      "Get in touch" sections (Page - Get in Touch, 537:7097).
      Same size as h1-hero but used mid-page for calls-to-action.

  # ── Special ───────────────────────────────────
  card-caption:
    token: card-caption
    family: Martina Plantijn
    weight: 400
    style: italic
    fontSize:    { desktop: 24,  tablet: 24,  landscape: 24,  mobile: 20  }
    lineHeight:  { desktop: 26,  tablet: 26,  landscape: 26,  mobile: 22  }
    # rem (desktop): 1.5/1.625
    usage: >
      Project card captions, outcome statements, pull quotes.
      Always italic Martina Plantijn.
      Example: "Dubai Traffic Data Analysis"

  serif-text:
    token: serif-text
    family: Martina Plantijn
    weight: 300  # light
    fontSize:    { desktop: 24,  tablet: 24,  landscape: 24,  mobile: 20  }
    lineHeight:  { desktop: 32,  tablet: 32,  landscape: 32,  mobile: 26  }
    usage: Long-form serif body text, academic/editorial contexts.

  article-info:
    token: article-info
    family: Space Mono
    weight: 400
    fontSize:    { desktop: 14,  tablet: 14,  landscape: 14,  mobile: 14  }
    lineHeight:  { desktop: 17,  tablet: 17,  landscape: 17,  mobile: 17  }
    # rem: 0.875/1.0625
    usage: >
      All labels, tags, metadata, section numbers, dates, captions,
      monospaced annotations, nav items text, footer meta.
      UPPERCASE with letter-spacing: 0.06–0.08em.

  cond:
    token: cond
    family: Druk Condensed
    weight: 800  # super
    fontSize:    { desktop: 207, tablet: 153, landscape: 110, mobile: 110 }
    lineHeight:  { desktop: 157, tablet: 117, landscape: 84,  mobile: 84  }
    # rem (desktop): 12.9375/9.8125
    usage: >
      ONLY for large display numbers and percentages.
      Examples: "147%", "XX%", "1.2M+", "178°", "2030"
      Used in summary-block stats, data highlights.
      NEVER for body text or headings.

# ─── COLORS ───────────────────────────────────────────────────────────────────
# Source: Figma section 276:851

colors:
  # ── Raw palette ───────────────────────────────
  palette:
    green:
      50:  '#F0FDF0'
      100: '#DCFCDE'
      200: '#B8F7BF'
      300: '#86EF8E'
      400: '#61E26B'  # ★ ACTION — main brand accent
      500: '#33C51F'
      600: '#1EA321'
      700: '#15801E'
      800: '#0D651D'
      900: '#14531B'
      950: '#052E0A'

    pink:
      50:  '#FFF1F3'
      100: '#FFE4E7'
      200: '#FDCED6'
      300: '#FBA6B5'
      400: '#F87C94'  # ★ accent
      500: '#F14288'
      600: '#DE2053'
      700: '#BB1545'
      800: '#9D1440'
      900: '#86153D'
      950: '#4B061D'

    red:
      400: '#E88383'
      500: '#D34848'  # ★ bg/section — summary-block, about section backgrounds
      600: '#C33F3F'

    neutral:
      50:  '#FAFAFA'  # text-hero
      100: '#F5F5F5'  # text-primary
      200: '#E6E6E6'  # text-secondary
      300: '#D6D6D6'
      400: '#A5A5A5'
      500: '#767676'  # text-muted
      600: '#575757'
      700: '#434343'
      800: '#292929'
      900: '#1A1A1A'
      950: '#000000'  # action-text, bg/project

    dark:
      900: '#313A49'  # bg-secondary
      950: '#1E232D'  # ★ bg-default — main site background

    beige:
      50:  '#F9F7F3'
      100: '#F1ECE3'
      200: '#E3D7C5'
      300: '#D1BBA0'
      400: '#BC9B79'  # ★ primary beige accent
      500: '#A27354'
      700: '#875D47'
      800: '#6E4C3E'
      900: '#5A4034'
      950: '#30201A'

  # ── Semantic tokens (CSS custom properties) ───
  semantic:
    action-bg:       '#61E26B'   # green-400 — buttons, covers, end-cards
    action-text:     '#000000'   # text ON green backgrounds
    bg-default:      '#1E232D'   # dark-950 — main page background
    bg-secondary:    '#313A49'   # dark-900
    bg-section:      '#D34848'   # red-500 — summary-block, accent sections
    bg-project:      '#000000'   # footer, full-black project pages
    text-hero:       '#FAFAFA'   # primary text on dark
    text-primary:    '#F5F5F5'
    text-secondary:  '#E6E6E6'
    text-muted:      '#767676'   # labels, meta
    on-action:       '#000000'   # text on action-bg (green)
    on-section:      '#FAFAFA'   # text on bg-section (red)
    separator:       'color-mix(in srgb, #F5F5F5 10%, transparent)'

# ─── SPACING / GAPS ───────────────────────────────────────────────────────────
# Source: Figma "Gaps and Sizes" (280:1478). Values in px.

gaps:
  none:  { desktop: 0,   tablet: 0,   landscape: 0,   mobile: 0   }
  x025:  { desktop: 8,   tablet: 6,   landscape: 6,   mobile: 5   }
  x05:   { desktop: 16,  tablet: 12,  landscape: 12,  mobile: 10  }
  x075:  { desktop: 24,  tablet: 18,  landscape: 18,  mobile: 15  }
  x1:    { desktop: 32,  tablet: 24,  landscape: 24,  mobile: 20  }
  x2:    { desktop: 64,  tablet: 48,  landscape: 48,  mobile: 40  }
  x3:    { desktop: 96,  tablet: 72,  landscape: 72,  mobile: 60  }
  x4:    { desktop: 128, tablet: 96,  landscape: 96,  mobile: 80  }
  x5:    { desktop: 160, tablet: 120, landscape: 120, mobile: 100 }
  x6:    { desktop: 192, tablet: 144, landscape: 144, mobile: 120 }

layout:
  container-max-width: '108.0625rem'  # 1729px — from production CSS
  container-padding:   '2rem'         # 32px each side
  section-padding-main:   '9rem 10rem'
  section-padding-narrow: '6rem 7rem'

# ─── FONTS (CSS @font-face) ───────────────────────────────────────────────────
# All files in /fonts/ directory as .woff2

fonts:
  - { family: 'Ayer Poster Cursive', weight: 900, style: italic,  file: 'AyerPosterCursive-BlackItalic-Web.woff2' }
  - { family: 'Ayer Poster Cursive', weight: 700, style: italic,  file: 'AyerPosterWeb-BoldItalic.woff2'          }
  - { family: 'Ayer Poster Cursive', weight: 600, style: italic,  file: 'AyerPosterWeb-SemiboldItalic.woff2'      }
  - { family: 'Druk',                weight: 700, style: normal,  file: 'DrukCondCy-Super.woff2'                  }
  - { family: 'Struve',              weight: 400, style: normal,  file: 'Struve-Regular.woff2'                    }
  - { family: 'Struve',              weight: 500, style: normal,  file: 'Struve-Medium.woff2'                     }
  - { family: 'Struve',              weight: 700, style: normal,  file: 'Struve-Bold.woff2'                       }
  - { family: 'Struve',              weight: 400, style: italic,  file: 'Struve-Slanted.woff2'                    }
  - { family: 'Martina Plantijn',    weight: 400, style: normal,  file: 'martina-plantijn-regular.woff2'          }
  - { family: 'Martina Plantijn',    weight: 400, style: italic,  file: 'martina-plantijn-italic.woff2'           }
  - { family: 'Space Mono',          weight: 400, style: normal,  file: 'SpaceMono-Regular.woff2'                 }
  - { family: 'Space Mono',          weight: 700, style: normal,  file: 'SpaceMono-Bold.woff2'                    }

---

# Méridien Design System

Source: Figma file `s1u8nNKbnqgCSuAIJGhsP7`, page "☢️ Design System".
Extracted from Figma metadata and screenshots. All measurements are pixel-exact from
the Figma nodes. Do not invent or extrapolate beyond what is documented here.

---

## Logo (`logo-meridien`, node 1297:15393)

Two sizes: **Big** (436:828, 100×80px) and **Small** (1297:15394, 80×80px).

The logo mark has two elements side by side:
1. **M** — Ayer Poster Cursive Black Italic (`font-weight: 900`, `font-style: italic`). NOT Space Mono, NOT Struve. The M uses the same typeface as hero headlines — high-contrast serif italic.
2. **Globe icon** — circle with meridian grid: one inner vertical ellipse (longitude) + three horizontal lines (latitudes). SVG, same color as M.

There is NO wordmark "Méridien" text label next to the logo in the nav or footer. Logo = M + globe only.

**IMPORTANT**: The logo is a single SVG with two path elements — custom M letterform + globe. NOT a text element, NOT separate components. The SVG uses `fill="var(--fill-0, #61E26B)"` for both paths, making it themeable via CSS.

**Exact SVG (from Figma, use verbatim):**
```html
<svg preserveAspectRatio="none" height="100%" overflow="visible" viewBox="0 0 95.3526 61.5493" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path d="M11.6027 37.9537L9.78978 18.8818L9.35468 11.3401L4.2785 48.9763L5.43876 57.5333L5.36625 57.9684H0L0.0725169 57.5333L2.03047 48.9763L7.17917 10.2523L6.96162 4.01586L7.03414 3.58076H14.866L16.2438 18.3742L16.7514 25.916L19.2895 18.3742L24.8008 3.58076H32.8501L32.7776 4.01586L31.1097 10.3973L25.5259 52.022V57.5333L25.4534 57.9684H16.8964L16.9689 57.5333L18.3468 52.022L23.7855 11.4126L21.1749 18.9543L14.0683 37.9537H11.6027Z" fill="var(--fill-0, #61E26B)"/>
  <path d="M54.9541 42.7398C56.7504 53.3007 60.8445 60.6877 65.6152 60.6877C70.3859 60.6877 74.48 53.3007 76.2763 42.7398H54.9541ZM93.369 21.8006H79.6253C79.9814 24.7779 80.16 27.7748 80.16 30.7745C80.16 33.7742 79.9814 36.7712 79.6253 39.7485H93.369C95.1502 33.9061 95.1502 27.6429 93.369 21.8006ZM92.2683 18.8092C90.4891 14.6365 87.8077 10.9362 84.4277 7.99024C81.0478 5.04427 77.0588 2.93027 72.7643 1.80928C76.2571 6.83377 78.4693 12.6786 79.1983 18.8092H92.2683ZM53.9793 30.7745C53.9759 33.7742 54.1544 36.7715 54.5137 39.7485H76.7167C77.0759 36.7715 77.2545 33.7742 77.251 30.7745C77.2545 27.7748 77.0759 24.7776 76.7167 21.8006H54.5137C54.1544 24.7776 53.9759 27.7748 53.9793 30.7745ZM72.7643 59.7398C77.0588 58.6186 81.0478 56.5047 84.4277 53.5588C87.8077 50.613 90.4891 46.9127 92.2683 42.7398H79.1983C78.4693 48.8705 76.2571 54.7153 72.7643 59.7398ZM51.0704 30.7745C51.0704 27.7748 51.2489 24.7779 51.605 21.8006H37.8614C36.0803 27.6429 36.0803 33.9061 37.8614 39.7485H51.605C51.2489 36.7712 51.0704 33.7742 51.0704 30.7745ZM38.9621 42.7398C40.7411 46.9127 43.4227 50.613 46.8026 53.5588C50.1825 56.5047 54.1716 58.6186 58.4661 59.7398C54.9732 54.7153 52.7611 48.8705 52.0321 42.7398H38.9621ZM58.4661 1.80928C54.1717 2.93042 50.1826 5.04445 46.8027 7.99042C43.4229 10.9364 40.7412 14.6366 38.9621 18.8092H52.0321C52.7611 12.6786 54.9732 6.83377 58.4661 1.80928ZM76.2763 18.8092C74.48 8.24989 70.3859 0.861326 65.6152 0.861326C60.8445 0.861326 56.7504 8.24989 54.9541 18.8092H76.2763Z" fill="var(--fill-0, #61E26B)"/>
</svg>
```

**CSS:**
```css
.logo { display: block; --fill-0: #61e26b; } /* green on dark */
.logo--on-green { --fill-0: #000000; }        /* black on green bg */
.logo svg { height: 36px; width: auto; }      /* 36px tall in nav */
```

**Color rules:**
- Dark background → `.logo` (default, `--fill-0: #61E26B`)
- Green / light background → `.logo.logo--on-green` (`--fill-0: #000000`)

---

## Navigation (`nav-menu`, node 436:877)

Three states: `Desktop`, `mobile-close`, `mobile-open`.

**Desktop:**
- Full-width bar, ~100px tall, background `bg-default`
- Left: Logo mark (M + globe) in green + optional "Méridien" Space Mono label
- Right: Pill-shaped nav buttons — dark rounded rects (`border-radius: 50px`)
  with Struve text
- Also: `theme-swicher-button` (dark/light mode toggle), `menu-button`

**Mobile closed:** Logo left, burger (≡) button right (both in pill shape)

**Mobile open:** Dark slide-in drawer:
- Logo + × close button at top
- Vertical list of pill buttons

**Pill button style:**
- Background: dark (~`bg-secondary` #313A49)
- Border-radius: 50px
- Padding: ~12px 24px
- Text: Space Mono or Struve, `text-primary`

---

## Footer (`block_footer`, node 537:5609)

Background: `bg-project` (#000000) — full black.

**Desktop layout (3 columns):**

| Left (1/3) | Centre (1/3) | Right (1/6) |
|------------|--------------|-------------|
| Logo mark (green) | "If you have questions…" contact text | "Back to top ↑" |
| © copyright + "All rights reserved" | Longer about + legal/license text | About |
| About paragraph | | Privacy Policy |
| | | Terms of Use |

- Section label: `article-info` Space Mono, `text-muted`
- Body: `body-sm` Struve, `text-secondary`
- Links: `text-secondary`, underline on hover
- Logo: green on black

---

## Components

### `article-cover` (node 284:210)

Full-bleed, full-viewport image. No text overlay. Photography only.
- Fills 100vw × 100svh
- B&W or moody editorial photography
- Text comes from `block-brief` below it

Variants: `screen=desktop`, `screen=mobile`

---

### `block-brief` (node 235:2229)

Project header block. Follows `article-cover` at top of project pages.
- Category tag: `article-info` Space Mono UPPERCASE
- Project title: `h1-article` Struve Bold 40px
- Background: `bg-default`

Sub-component `brief_info` (235:1784): metadata rows (client, year, type…)
- `rows=1` through `rows=5`
- Font: `article-info` Space Mono 14px, `text-muted`

---

### `block-project-card` (node 325:890)

Project card with full-bleed image and minimal bottom text.
- Image fills card entirely
- Bottom overlay (dark gradient): Project Title (`h3-card` Struve Medium 30px)
  + Project Caption (`card-caption` Martina Plantijn Italic 24px)
- Options: 1 or 2 cards, caption on/off, 5/6 column width
- Responsive: desktop | tablet/landscape | mobile

---

### `block-media` (node 276:452)

1–4 images in a row, enforced aspect ratios.

Aspect ratios: `16:9` | `3:2` | `4:3` | `5:4` | `1:1` | `4:5` | `3:4` | `2:3` | `9:16` | `free`

Count: `pic=1` | `pic=2` | `pic=3` | `pic=4`

Optional `reading-num=on` — number badge on each image.

---

### `block-media-with-text` (node 246:2834)

Split layout: media + text.
- `grid=half` — 50/50
- `grid=2/3` — image takes 2/3, text takes 1/3
- `grid=mobile`, `grid=landscape` — stacked

---

### `block-text` (node 276:651)

Pure text block, 1–3 columns.
- `text-column=1/2/3`
- Body: `body-md` Struve Regular 24/32px

---

### `summary-block` (node 669:7398)

Project summary. Key states: `stat=on` / `stat=off`.

**With stats (`stat=on`) — used for data/numbers:**
- Background: `bg-section` (#D34848 red)
- Text: `on-section` (#FAFAFA)
- **Text area:** 3-column `body-sm` Struve prose
- **Stats row:** 4 items, each:
  - Number/% in `cond` (Druk Condensed Super) at display scale (207px desktop)
  - Label in `article-info` Space Mono below
- **Bottom:** Credits + Acknowledgements in `article-info`, `text-muted`

---

### `Page - Get in Touch` (node 537:7097) — End card

The "Méridien, let's talk!" section. Used as the closing section of proposals
and project pages.

**Layout:**
```
[Nav bar: logo left | "About  Work  Get in touch" right]
──────────────────────────────────────────────────────
[h3-touch headline: left ~60%]   [body-md copy: right ~40%]
"Méridien,                        "We help turn research,
let's talk!"                       data, and layered ideas…"

                                   "Have a project in mind?…"

                                   Get in touch: info@mrdn.world
──────────────────────────────────────────────────────
[logo mark]                        [entity legal info]
```

- Background: `action-bg` (#61E26B)
- All text: `action-text` (#000000)
- Headline: `h3-touch` — Ayer Poster Cursive Black Italic, 207px desktop
- Body: `body-md` Struve Regular
- Contact: `article-info` Space Mono, underlined link
- Footer bar: logo + "datum (Neuzo Twin Tech Ltd) · License No. CL 10516…"

---

### `block-about-table` / `about-table-line` (nodes 587:8158, 588:8634)

Horizontal table for team/capabilities/data listing.
- Each row (`about-table-line`): label left + value right
- Separator between rows: `--sep`
- Label: `article-info` Space Mono; Value: `body-sm` or `body-md` Struve

---

### `block-research-graph` (node 580:6344)

Process diagram showing Méridien methodology:

```
Idea → Research → Concept → Knowledge Design → Product
```

Visual nodes:
- **Triangle** = Idea (input)
- **Rectangle with icon grid** = Research / Knowledge Design (work stages)
- **Circle** = Concept / Product (output)

Connected with lines/arrows. Pink/coral (#D34848) fills for key nodes.

Contains capability icons:
Information Design · Editorial Storytelling · Data Visualization · AI/LLM Models ·
Geospatial Analysis · Interactive Design · 3D/360 Environments · XR Engineering

---

### `block-team-map` (node 594:9781)

Team geography: "Our team geography extends across 178 meridians."
- World map vector (dark green)
- City markers with coordinates and labels
- Large "178°" stat in `cond` Druk
- Team icon grid (person icons)

---

### `block-quote` (node 1917:12397)

Pull quote in **Ayer Poster Cursive Black Italic** at ~4.5rem (72px), NOT Struve. Small `article-info` commentary label above, Space Mono attribution below.

```css
/* block-quote */
font-family: var(--ff-accent);
font-weight: 900;
font-style: italic;
font-size: 4.5rem;   /* ~72px */
line-height: 1.05;
```

---

### `button-action` (node 189:1768)

CTA button. States: default / hover / active / disabled.
- Shape: pill (border-radius 50px)
- Default: `action-bg` background, `action-text` text
- Hover: slightly darker green
- Text: `article-info` or `body-sm`

---

## Page Templates

### `Page - Project` (287:623)

```
nav-menu
article-cover
block-brief
block-media
block-text
block-media-with-text
[gallery: block-media × 2]
summary-block            ← red bg, stats
block-page-attraction
block_footer             ← black bg
```

### `Page - Main` (325:2453)

Homepage with `block-page-intro` + project card grid.

### `Page - About` (594:11065)

`block-about-table` + `block-team-map` + `block-research-graph`.

### `Page - Get in Touch` (537:7097)

Contact/end-card. Full green background. See component docs above.

### Section layout variations (for visual dynamics)

Use different grid structures between adjacent sections — never change background color to create variation ("zebra effect" is forbidden).

| Variation | When to use | Structure |
|-----------|-------------|-----------|
| **Tag-left** | Default (odd sections) | `grid-template-columns: 12rem 1fr` — tag left, content right, single-column body |
| **Full-width** | Next section (even sections) | `grid-template-columns: 1fr` — tag above heading, heading spans full width, body in 2 columns |

CSS for full-width section:
```css
.section--wide .section-row { grid-template-columns: 1fr; }
.section--wide .section-tag { margin-bottom: var(--gap-x1); padding-top: 0; }
.section--wide .body-cols { display: grid; grid-template-columns: 1fr 1fr; gap: var(--gap-x2); margin-top: var(--gap-x2); }
```

Do NOT use `bg-secondary` as a section background alternate — it creates unwanted "zebra" striping.

---

### `Page - Custom` (1312:16113)

Freeform layout for data editions and proposals.

### Proposal Cover (custom pattern)

Used for proposal/edition cover pages. Full-viewport, `action-bg` green background.

**Structure:**
1. Nav — transparent over cover, dark on scroll (JS toggle `nav--scrolled`)
2. Background — globe SVG from logo (paths only, viewBox trimmed to globe: `"36 -1 62 64"`), `opacity: 0.07`, centered absolute, `pointer-events: none`
3. Hero — `h1-hero` Ayer Poster Cursive, centered (`text-align: center`)
4. Subtitle — `card-caption` Martina Plantijn Italic (`color: rgba(0,0,0,0.45)`)
5. Meta — `article-info` Space Mono (`color: rgba(0,0,0,0.4)`)

**Logo on cover:** `.logo--on-green` (black) — controlled via JS on scroll

**Nav:** `justify-content: space-between` — logo left, `.nav-meta article-info` right. Meta color: `rgba(0,0,0,0.4)` on cover, `var(--text-muted)` when `.nav--scrolled`.

**No background decorative elements on cover** — clean green only.

```css
.cover { display: grid; grid-template-rows: 1fr auto; padding: var(--nav-h) var(--px) var(--gap-x4); text-align: center; }
.cover-hero { display: flex; align-items: center; justify-content: center; }
.cover-subtitle { font-family: var(--ff-caption); font-style: italic; font-size: 1.5rem; line-height: 1.625rem; color: rgba(0,0,0,0.5); max-width: 34rem; margin: 0 auto; }
```

---

## Image & Visual Style Reference

Source: Figma Page Builder (322:479) — all project covers and block-media images.

### Core visual DNA

Méridien images are always **dark, analytical, and subject-specific** — never generic corporate stock. The aesthetic is a researcher or documentary journalist, not a marketing team.

**Background:** Near-black or deep dark (#0a0a0a to #1e232d). Light backgrounds only for heritage/architecture photography.

**Two primary image modes:**

#### 1. Editorial B&W photography
- High-contrast black-and-white, near-black studio backgrounds
- Museum-quality subject lighting: dramatic single-source, heavy shadows
- Subjects: cultural artifacts, sculptures, architecture, people in their environment
- Examples: Ramesses II statue (1161:13505) — stark B&W, isolated subject on black

#### 2. Cinematic AI/3D render
- Deep black or space backgrounds, bioluminescent/glowing subjects
- Color palette: cold blue-silver + warm amber highlights + particle effects
- Very dark, very detailed, photorealistic but otherworldly
- Examples: Zain cover (1182:3079) — crystalline glowing tree in deep black space

#### 3. Documentary color photography (heritage/architecture)
- Rich warm tones: golden, sandy, terracotta, aged stone
- Texture-heavy: rough stone, carved wood, weathered surfaces
- No artificial retouching — raw documentary quality
- Examples: Built Traditions (1158:5110) — UAE traditional architecture

### Data + image layering pattern
Méridien often overlays **vector diagrams / data visualizations** on top of photographs:
- White line art over color photograph (pyramids + hieroglyph overlay)
- Colorful interactive charts over B&W photo (Ramesses statue + reign timeline)
- Dimension callouts over editorial images

### Image generation prompt template (GPT Image 2)

**Style block to include in every prompt:**
```
Dark background, near-black (#0a0a0a), cinematic editorial aesthetic,
high-contrast, analytical and documentary in feel.
Never bright or cheerful. No text overlays in the generated image.
Shot or rendered as if for a serious institutional publication.
Color palette: predominantly dark with controlled accent tones
(either B&W, or dark with single accent color).
No corporate stock photo aesthetic.
```

**For engineering/data/workforce subjects:**
```
Documentary photography style. High contrast. Dark moody tones.
Analytical framing — the eye of a data researcher, not a marketer.
Subject has gravitas and specificity.
```

---

## CSS Custom Properties

```css
:root {
  /* Font families */
  --ff-main:    Struve, sans-serif;
  --ff-accent:  'Ayer Poster Cursive', cursive;
  --ff-caption: 'Martina Plantijn', serif;
  --ff-mono:    'Space Mono', monospace;
  --ff-cond:    Druk, sans-serif;

  /* Semantic colors */
  --action-bg:      #61e26b;
  --action-text:    #000000;
  --bg-default:     #1e232d;
  --bg-secondary:   #313a49;
  --bg-section:     #d34848;
  --bg-project:     #000000;
  --text-hero:      #fafafa;
  --text-primary:   #f5f5f5;
  --text-secondary: #e6e6e6;
  --text-muted:     #767676;
  --sep: color-mix(in srgb, var(--text-primary) 10%, transparent);

  /* Font sizes — desktop (px → rem) */
  --fs-h1-hero:      12.9375rem;  /* 207px */
  --lh-h1-hero:       9.8125rem;  /* 157px */
  --fs-h1-article:    2.5rem;     /* 40px  */
  --lh-h1-article:    2.875rem;   /* 46px  */
  --fs-h2-main:       1.875rem;   /* 30px  */
  --lh-h2-main:       2.25rem;    /* 36px  */
  --fs-h3-card:       1.875rem;   /* 30px  */
  --lh-h3-card:       2.125rem;   /* 34px  */
  --fs-body-ext-lg:   2.125rem;   /* 34px  */
  --lh-body-ext-lg:   2.5rem;     /* 40px  */
  --fs-body-lg:       1.875rem;   /* 30px  */
  --lh-body-lg:       2.25rem;    /* 36px  */
  --fs-body-md:       1.5rem;     /* 24px  */
  --lh-body-md:       2rem;       /* 32px  */
  --fs-body-sm:       1.125rem;   /* 18px  */
  --lh-body-sm:       1.75rem;    /* 28px  */
  --fs-card-caption:  1.5rem;     /* 24px  */
  --lh-card-caption:  1.625rem;   /* 26px  */
  --fs-article-info:  0.875rem;   /* 14px  */
  --lh-article-info:  1.0625rem;  /* 17px  */

  /* Gaps — desktop values */
  --gap-base: 2rem;     /* 32px */
  --gap-x025: 0.5rem;   /* 8px  */
  --gap-x05:  1rem;     /* 16px */
  --gap-x075: 1.5rem;   /* 24px */
  --gap-x1:   2rem;     /* 32px */
  --gap-x2:   4rem;     /* 64px */
  --gap-x3:   6rem;     /* 96px */
  --gap-x4:   8rem;     /* 128px */
  --gap-x5:   10rem;    /* 160px */
  --gap-x6:   12rem;    /* 192px */
}
```

---

## Typography Rules

**NEVER put quotes around headings** — "Engineering Towards 2030" → Engineering Towards 2030

**NEVER alternate section backgrounds** (no "zebra" effect) — use different grid structures for visual variety, not `bg-secondary` on alternating sections

**Nav behaviour (proposal pattern):**
```javascript
// Transparent on cover → dark on scroll → red over red sections
nav.classList.toggle('nav--scrolled', pastCover && !isOverRed);
nav.classList.toggle('nav--red', isOverRed);
logo.classList.toggle('logo--on-green', !pastCover);  // black on green cover
logo.classList.toggle('logo--on-red', isOverRed);     // white on red sections
```
CSS: `.nav--red { background: var(--bg-section); border-bottom: 1px solid rgba(250,250,250,0.15); }`

**Portfolio-entry pattern (block-project-card):**
```
[full-width image — width:100%; height:auto; no crop]
[portfolio-below: grid 1fr 1.8fr gap-x2; margin-top gap-x2; margin-bottom gap-x3]
  [left: portfolio-title (h3-card bold) + portfolio-metas (Space Mono rows)]
  [right: body-md description]
```
Separator between entries: `.portfolio-entry + .portfolio-entry { border-top: 1px solid rgba(250,250,250,0.2); padding-top: var(--gap-x3); }`

**Scope phase numbers:** Druk Condensed, `9rem`, with dot — "1." "2."
Same style as `summary-block` stat numbers.

**Upsell card:**
```css
.upsell-card { background: var(--bg-secondary); border-radius: 1.5rem; padding: var(--gap-x2); margin-top: var(--gap-x3); }
```

**NEVER put quotes around headings** — "Engineering Towards 2030" → Engineering Towards 2030. Headings are not quoted phrases; remove all quotation marks.

**NEVER put a period at the end of a heading** (h1-hero, h1-article, h2-main, h3-card, h3-touch). Headings are titles, not sentences. Exclamation marks on CTA headings ("Méridien, let's talk!") are allowed.

**Use Ayer Poster Cursive only for:**
- `h1-hero` — cover page/hero titles
- `h3-touch` — large CTA headlines ("Méridien, let's talk!", "Have a project?")

**Use Struve for:**
- All section headings (h1-article Bold, h2-main Regular, h3-card Medium)
- All body copy (body-ext-lg, body-lg, body-md, body-sm) — Regular or Medium weight
- Never Ayer Poster for headings below hero scale

**Use Druk Condensed only for:**
- Large display numbers: stats, percentages, years, coordinates
- Examples: "147%", "1.2M+", "178°", "2030"
- Never for headings or body

**Use Space Mono for:**
- All labels, tags, metadata, section numbers, nav items — always UPPERCASE
- `article-info` size (14px/17px) in all monospaced contexts
- **Image captions** — use `article-info` (14px), NOT `card-caption`. `card-caption` (Martina Plantijn 24px) is for pull quotes and outcome statements only.

**Use Martina Plantijn for:**
- `card-caption` — italic, for captions, outcome statements
- `serif-text` — light, for long-form editorial prose

---

## Color Usage

| Context | Background | Text color |
|---------|-----------|------------|
| Default pages | `bg-default` #1E232D | `text-hero` #FAFAFA |
| Cover, end-card | `action-bg` #61E26B | `action-text` #000000 |
| Summary/stats blocks | `bg-section` #D34848 | `on-section` #FAFAFA |
| Footer, project pages | `bg-project` #000000 | `text-hero` #FAFAFA |
| Labels/meta | — | `text-muted` #767676 |
| Separators | `--sep` (10% white) | — |
| Action buttons | `action-bg` #61E26B | `action-text` #000000 |

---

## Component Node Reference

| Component | Node ID | Usage |
|-----------|---------|-------|
| `logo-meridien` | 1297:15393 | Logo mark (M + globe) |
| `nav-menu` | 436:877 | Navigation (Desktop / mobile) |
| `block_footer` | 537:5609 | Footer (black bg) |
| `article-cover` | 284:210 | Full-bleed cover image |
| `block-brief` | 235:2229 | Project header |
| `brief_info` | 235:1784 | Metadata rows |
| `block-project-card` | 325:890 | Project card |
| `block-media` | 276:452 | 1–4 image block |
| `block-media-with-text` | 246:2834 | Split media + text |
| `block-text` | 276:651 | 1–3 column text |
| `summary-block` | 669:7398 | Summary + stats (red bg) |
| `block-page-attraction` | 325:2313 | CTA / section teaser |
| `block-about-table` | 587:8158 | About table |
| `about-table-line` | 588:8634 | Table row |
| `block-research-graph` | 580:6344 | Process diagram |
| `block-team-map` | 594:9781 | Team geography map |
| `block-quote` | 1917:12397 | Pull quote |
| `button-action` | 189:1768 | CTA button |
| `media_frame` | 246:2456 | Media container |
| `reading-list_num` | 661:6513 | Image sequence number |
| `Page - Get in Touch` | 537:7097 | End card / contact |
| `Page - Project` | 287:623 | Full project page |
| `Page - Main` | 325:2453 | Homepage |
| `Page - About` | 594:11065 | About page |
| `Page - Custom` | 1312:16113 | Custom/proposal layout |
| `og-main` | 1853:8694 | OG image template |
