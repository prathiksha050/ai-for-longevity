# DESIGN.md — AI for Longevity
## Owner: Member 1 | Branch: feat/hero-animations
## DO NOT EDIT unless you are Member 1

---

## 1. Creative North Star — "The Clinical Ethereal"

Balance cold laboratory precision with the warm hope of extended life.
This is NOT a SaaS template. It breaks that mold via:
- High-contrast theme transition: bright clinical white Hero → deep midnight app
- **Intentional asymmetry** — information floats in "organized weightlessness"
- **No 1px solid borders — EVER.** Boundaries are tonal shifts only.

The user journey: "I am mortal and curious" (Hero) → "I am armed with data" (Dashboard)

---

## 2. Color Architecture

### Core Palette

| Token | Hex | Tailwind Usage | Role |
|-------|-----|----------------|------|
| Primary | `#6366F1` | `bg-[#6366F1]` | Buttons, active states, key accents |
| Primary Light | `#818CF8` | `text-[#818CF8]` | Hover gradients |
| Primary Dark | `#4F46E5` | `hover:bg-[#4F46E5]` | Button press states |
| Dark BG | `#0F0F1A` | `bg-[#0F0F1A]` | Main app background |
| Surface | `#1A1A2E` | `bg-[#1A1A2E]` | Cards, panels |
| Surface Light | `#252540` | `bg-[#252540]` | Input fields |
| Hero BG | `#F8F9FF` | `bg-[#F8F9FF]` | Hero section ONLY |
| Text Primary | `#F1F5F9` | `text-[#F1F5F9]` | Main text on dark |
| Text Dark | `#1E293B` | `text-[#1E293B]` | Text on Hero |
| Text Muted | `#94A3B8` | `text-[#94A3B8]` | Subtitles, captions |
| Text Faint | `#64748B` | `text-[#64748B]` | Placeholders |
| Border | `#2E2E4A` | `border-[#2E2E4A]` | Card borders only — never layout |
| Success | `#22C55E` | `text-[#22C55E]` | Good health indicators |
| Warning | `#F59E0B` | `text-[#F59E0B]` | Moderate risk |
| Danger | `#EF4444` | `text-[#EF4444]` | High risk only |

### The "No-Line" Rule
**1px solid borders for sectioning are strictly prohibited.**
Boundaries must be defined through:
- Background color shifts (surface tier stacking)
- Glassmorphism ghost borders (`rgba(255,255,255,0.10)`)

### Glassmorphism Spec — use the `.glass` CSS class
```css
background: rgba(255, 255, 255, 0.05);
backdrop-filter: blur(12px);
-webkit-backdrop-filter: blur(12px);
border: 1px solid rgba(255, 255, 255, 0.10);
border-radius: 16px;
```
Tailwind shorthand: `glass rounded-2xl p-6`

### Surface Layer Hierarchy (stack these to create depth)
```
Page background   →  #0F0F1A
Cards / panels    →  #1A1A2E
Input fields      →  #252540
Active / glass    →  use .glass utility
```

---

## 3. Typography — Editorial Authority

Font: **Inter** (loaded via Google Fonts in index.html)

| Element | Size | Weight | Color | Notes |
|---------|------|--------|-------|-------|
| Hero H1 | `text-6xl` / 56px | 700 | `#1E293B` | Letter-spacing: -0.02em |
| Hero H2 | `text-4xl` / 32px | 600 | `#1E293B` | |
| Section Title | `text-2xl` / 24px | 600 | `#F1F5F9` | Place asymmetrically |
| Card Title | `text-xl` / 18px | 600 | `#F1F5F9` | |
| Metric Value | `text-5xl` / 48px | 700 | varies | Biological age, big numbers |
| Body | `text-base` / 16px | 400 | `#94A3B8` | **line-height: 1.6 — MANDATORY** |
| Label | `text-xs` / 12px | 600 | `#94A3B8` | ALL-CAPS for scientific data labels |
| Input Text | `text-xl` / 20px | 400 | `#F1F5F9` | |

---

## 4. Components

### Primary Button
```
bg-[#6366F1] text-white px-8 py-4 rounded-xl font-semibold
hover:bg-[#4F46E5]
whileHover: { scale: 1.05 }
whileTap: { scale: 0.97 }
```

### Secondary Button
```
border border-[#2E2E4A] text-[#94A3B8] px-8 py-3 rounded-xl
hover:border-[#6366F1] hover:text-white
```

### Input Fields
```
background: #252540 (Surface Light)
No border in default state
focus: ghost border rgba(99,102,241,0.4) + 4px blur glow
Labels: Inter 600, 50% opacity, sit above the field
```

### Risk Badge (Pill)
```
rounded-full px-3 py-1 text-sm font-semibold capitalize
low:      bg-[#22C55E]/10 text-[#22C55E]
moderate: bg-[#F59E0B]/10 text-[#F59E0B]
high:     bg-[#EF4444]/10 text-[#EF4444]
```

### What-If Button — Unselected
```
border border-[#2E2E4A] text-[#94A3B8] text-left text-sm px-5 py-3 rounded-xl
hover: border-[#6366F1]/50 text-[#F1F5F9]
whileHover={{ x: 4 }}
```

### What-If Button — Selected
```
border border-[#6366F1] bg-[#6366F1]/15 text-[#818CF8]
```

---

## 5. Animation Specs (Framer Motion)

### Hero Exit
```javascript
exit={{ opacity: 0, y: -40 }}
transition={{ duration: 0.6 }}
```

### Input Window Enter/Exit (zoom + parallax)
```javascript
variants = {
  enter: (dir) => ({ x: dir > 0 ? 300 : -300, opacity: 0, scale: 0.92 }),
  center: { x: 0, opacity: 1, scale: 1,
            transition: { duration: 0.35, ease: [0.32, 0.72, 0, 1] } },
  exit: (dir) => ({
    x: dir < 0 ? 300 : -300, opacity: 0, scale: 0.92,
    transition: dir < 0
      ? { duration: 0.4, ease: [0.34, 1.56, 0.64, 1] }
      : { duration: 0.3, ease: [0.32, 0.72, 0, 1] }
  })
}
```

### Dashboard Card Stagger
```javascript
initial={{ opacity: 0, y: 20 }}
animate={{ opacity: 1, y: 0 }}
transition={{ delay: index * 0.08 }}
```

### Card Hover Float
```javascript
whileHover={{ y: -4, transition: { duration: 0.2 } }}
```

### Lifestyle Score Bar
```javascript
initial={{ width: 0 }}
animate={{ width: `${score}%` }}
transition={{ duration: 1, delay: 0.5 }}
```

### Loader Revolving Ring
```javascript
animate={{ rotate: 360 }}
transition={{ duration: 4, repeat: Infinity, ease: 'linear' }}
```

---

## 6. Page Layout Summary

| Section | Theme | Layout |
|---------|-------|--------|
| Hero | Light `#F8F9FF` | 50/50 split — text left, animation right |
| Input Flow | Dark `#0F0F1A` | 33/67 split — step indicator left, input card right |
| Loader | Dark overlay | Full screen centered, revolving silhouette |
| Dashboard | Dark `#0F0F1A` | Single column, `max-w-6xl` centered, 6 stacked rows |

---

## 7. Do's and Don'ts

### Do
- Use `spacing-16` and `spacing-24` to let data breathe
- Offset text blocks from data visualizations (editorial asymmetry)
- Gradient `#6366F1` → `#818CF8` at 135° for primary actions
- Ambient shadows: 24–40px blur, 6% primary tint opacity

### Don't
- Never use 1px solid lines for layout sectioning
- Never use pure black — always `#0F0F1A`
- Never put a navbar on the Hero
- Never stack two glassmorphism cards directly against each other
