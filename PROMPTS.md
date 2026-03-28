# PROMPTS.md — AI for Longevity
## Page-by-Page AI Prompts
## Paste the FULL prompt (prefix + task) into Cursor / Copilot / Claude / AI Studio

---

## HOW TO USE THIS FILE

1. Find your member section below
2. Every prompt starts with a **PREFIX** — paste this at the top of EVERY request
3. Then paste the specific **TASK PROMPT** for what you're building
4. The AI will generate the full file — paste it directly into the correct location
5. Run `npm run dev` and check it works before moving to the next task

---

## ═══════════════════════════════════════
## MEMBER 1 — Hero Section + Loader
## ═══════════════════════════════════════

### PREFIX (paste before every Member 1 request)
```
I am Member 1 on "AI for Longevity" — a React + Vite + Tailwind + Framer Motion app.
I ONLY edit files in src/components/Hero/ and public/.
Do NOT touch Form/, Dashboard/, services/, App.jsx, AppContext.jsx.
State: import { useApp } from '../../context/AppContext'
Available context values: phase, setPhase, resetAll
Colors: primary=#6366F1, primaryLight=#818CF8, bg=#0F0F1A, heroBg=#F8F9FF,
        surface=#1A1A2E, textPrimary=#F1F5F9, textDark=#1E293B, textMuted=#94A3B8
Glass card: className="glass rounded-2xl p-6" (.glass defined in index.css)
Font: Inter. Body line-height must be 1.6.
No 1px solid borders for layout — use background color shifts only.
```

---

### PROMPT M1-A — Hero.jsx
```
[paste PREFIX above first]

Build src/components/Hero/Hero.jsx — the landing screen of the app.

LAYOUT:
- Full viewport height, background #F8F9FF
- No navbar
- Two-column layout side by side (50% / 50%)

LEFT COLUMN:
- Top-left: "GoodAI" text logo in #6366F1, font-bold text-xl
- Center content (vertically centered):
  - H1: "Predict the future. Own your health." — text-6xl font-bold text-[#1E293B] leading-tight tracking-[-0.02em]
  - Subtitle: "Your AI-powered longevity analysis. Know your biological age, your risks, and exactly what to change." — text-lg text-[#94A3B8] mt-4 leading-relaxed max-w-md
  - CTA button: "Start My Health Analysis →" — bg-[#6366F1] text-white px-8 py-4 rounded-xl font-semibold mt-8
    On click: setPhase('form')
    Framer Motion: whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.97 }}

RIGHT COLUMN:
- Import and render <FramePlayer /> component
- Center it vertically and horizontally

ANIMATIONS:
- Entire left column: initial={{ opacity: 0, x: -40 }} animate={{ opacity: 1, x: 0 }} transition={{ duration: 0.7 }}
- Right column: initial={{ opacity: 0, x: 40 }} animate={{ opacity: 1, x: 0 }} transition={{ duration: 0.7, delay: 0.2 }}
- Wrap in AnimatePresence for exit={{ opacity: 0, y: -40 }}

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M1-B — FramePlayer.jsx
```
[paste PREFIX above first]

Build src/components/Hero/FramePlayer.jsx — an animated frame player for the hero.

BEHAVIOR:
- Load image frames from public/frames/ named hero_001.png, hero_002.png, ... hero_060.png
- Set const TOTAL_FRAMES = 60 at the top of the file (easy to change)
- Display one frame at a time, cycling through them
- Play at 24fps using setInterval (interval = 1000/24 ≈ 41ms)
- Loop: after last frame, go back to frame 1
- Preload all images on mount for smooth playback

FALLBACK:
- If the frames directory is empty or images fail to load, show a simple animated placeholder:
  A centered circle div with indigo color (#6366F1), width/height 300px, border-radius 50%,
  box-shadow: 0 0 80px rgba(99,102,241,0.4)
  Animate it with Framer Motion: animate={{ scale: [1, 1.05, 1] }} transition={{ duration: 3, repeat: Infinity }}

DISPLAY:
- Image: width 100%, max-width 500px, object-fit contain
- No border, no background

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M1-C — Loader.jsx
```
[paste PREFIX above first]

Build src/components/Hero/Loader.jsx — the loading screen shown while n8n processes data.

LAYOUT:
- Full viewport, background #0F0F1A
- Everything centered (flexbox, items-center, justify-center, flex-col)

ELEMENTS (top to bottom):
1. Rotating ring:
   - div: width 80px, height 80px, border-radius 50%
   - border: 3px solid transparent, border-top: 3px solid #6366F1
   - Framer Motion: animate={{ rotate: 360 }} transition={{ duration: 1.5, repeat: Infinity, ease: 'linear' }}

2. Main text (mt-8):
   - "Analyzing your health profile..." — text-xl font-semibold text-[#F1F5F9]

3. Agent labels (mt-6, flex-col gap-2, text-center):
   - "Refining your data..." — text-sm text-[#94A3B8]
   - "Calculating biological age..." — text-sm text-[#94A3B8]
   - "Building lifestyle strategy..." — text-sm text-[#94A3B8]
   - "Projecting your longevity..." — text-sm text-[#94A3B8]
   - Each label: initial={{ opacity: 0, y: 10 }} animate={{ opacity: 1, y: 0 }}
   - Stagger: transition={{ delay: 0.8 * index + 1 }} (so they appear one at a time)

No close button. No user interaction. Pure visual.

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M1-D — ScrollLock.jsx
```
[paste PREFIX above first]

Build src/components/Hero/ScrollLock.jsx — a utility component that prevents page scroll.

BEHAVIOR:
- On mount: add overflow-hidden to document.body
- On unmount: remove overflow-hidden from document.body
- Use useEffect with a cleanup function
- Renders nothing (return null)

Usage: <ScrollLock /> — just drop it anywhere in FormFlow or Loader.

Output the complete file. No placeholders. No TODOs.
```

---

## ═══════════════════════════════════════
## MEMBER 2 — Input Form
## ═══════════════════════════════════════

### PREFIX (paste before every Member 2 request)
```
I am Member 2 on "AI for Longevity" — a React + Vite + Tailwind + Framer Motion app.
I ONLY edit files in src/components/Form/.
Do NOT touch Hero/, Dashboard/, services/, App.jsx, AppContext.jsx.
State: import { useApp } from '../../context/AppContext'
Available: phase, setPhase, formData, updateField, resetAll
formSteps.js is already complete — import FORM_STEPS from it, do not change it.
Colors: primary=#6366F1, bg=#0F0F1A, surface=#1A1A2E, surfaceLight=#252540,
        textPrimary=#F1F5F9, textMuted=#94A3B8, textFaint=#64748B
Glass card: className="glass rounded-2xl p-6" (.glass defined in index.css)
No 1px solid borders for layout.
```

---

### PROMPT M2-A — FormFlow.jsx
```
[paste PREFIX above first]

Build src/components/Form/FormFlow.jsx — the container that manages the 10-step form.

BEHAVIOR:
- Import FORM_STEPS from ./formSteps
- Track currentStep in local useState (start at 0)
- Track direction (1 = forward, -1 = back) for animation
- Render <InputWindow step={FORM_STEPS[currentStep]} direction={direction} />
- Render <NavArrows /> with onNext, onBack, isFirst, isLast props

ON NEXT:
- If currentStep < 9: increment currentStep, direction = 1
- If currentStep === 9 (last step): trigger submission
  - Call setPhase('loading')
  - Do NOT call the API here — Member 4 wires the API. Just call setPhase('loading') for now.
  - Leave a clear comment: // TODO Member 4: wire sendToN8n here

ON BACK:
- If currentStep > 0: decrement currentStep, direction = -1
- If currentStep === 0: call resetAll() to return to Hero

LAYOUT:
- Full viewport, bg-[#0F0F1A]
- X button fixed top-left: onClick={resetAll}, text-[#94A3B8], text-2xl
- Main content: flex items-center justify-center min-h-screen

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M2-B — InputWindow.jsx
```
[paste PREFIX above first]

Build src/components/Form/InputWindow.jsx — renders one step of the 10-step form.

PROPS: { step, direction }
step has: { step, title, subtitle, field, type, options, optionLabels, placeholder, unit, min, max, defaultValue, leftLabel }

LAYOUT — two columns:
LEFT (33%, min-h-screen, bg-[#0F0F1A], flex flex-col items-center justify-center):
- Large step number: "0{step.step}" — text-8xl font-bold text-[#6366F1]/20 (ghost)
- Step label below: step.leftLabel — text-sm text-[#94A3B8] uppercase tracking-widest mt-2
- Below label: render <img> if public/step-visuals/step_0N.png exists, otherwise nothing

RIGHT (67%, flex items-center justify-center, p-12):
- Glassmorphism card: className="glass rounded-2xl p-10 w-full max-w-xl"
- Inside card:
  - Title: step.title — text-2xl font-semibold text-[#F1F5F9] mb-2
  - Subtitle: step.subtitle — text-sm text-[#94A3B8] mb-8 leading-relaxed
  - Input control (switch on step.type — see below)

INPUT CONTROLS:

type === 'select':
- Render step.options as pill buttons in a flex-wrap gap-3
- Each pill: px-5 py-3 rounded-xl text-sm font-medium cursor-pointer
- Unselected: bg-[#252540] text-[#94A3B8]
- Selected: bg-[#6366F1] text-white
- On click: updateField(step.field, option)
- If step.optionLabels exists: show optionLabels[index] as the pill text instead of option value

type === 'number':
- Large number input: text-5xl font-bold text-[#F1F5F9] text-center
- bg-transparent border-b-2 border-[#6366F1]/40 focus:border-[#6366F1] outline-none w-40
- Unit label to the right: text-lg text-[#94A3B8]
- onChange: updateField(step.field, Number(e.target.value))

type === 'slider':
- Current value displayed large: text-5xl font-bold text-[#F1F5F9] text-center mb-4
- Range input: min={step.min} max={step.max} step={step.step} defaultValue={step.defaultValue}
- Style the range input with Tailwind: accent-[#6366F1] w-full cursor-pointer
- Unit label below value
- onChange: updateField(step.field, Number(e.target.value))

type === 'multiselect':
- Checkbox pill grid (flex-wrap gap-3)
- Each pill: same style as select pills but toggles in/out of an array
- "none" option: when selected, deselects all others. When any other selected, deselects "none"
- Use local state to track selected array, call updateField(step.field, selectedArray) on each change

ANIMATION (Framer Motion):
- Wrap the right card in AnimatePresence + motion.div
- Use variants matching DESIGN.md zoom+parallax spec
- key={step.step} so it remounts on step change
- Pass direction as custom prop

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M2-C — NavArrows.jsx
```
[paste PREFIX above first]

Build src/components/Form/NavArrows.jsx — navigation arrows + progress dots.

PROPS: { onNext, onBack, isFirst, isLast, currentStep, totalSteps, canProceed }

LAYOUT:
- Fixed top-right: right-8 top-8 (position fixed)
- Flex column, items-end, gap-3

ELEMENTS:
1. Arrow row (flex gap-3):
   - Back arrow button: "←" — show as disabled (opacity-30) if isFirst
   - Next/Generate button:
     - Text: isLast ? "Generate My Report →" : "Next →"
     - Style: bg-[#6366F1] text-white px-5 py-2 rounded-xl text-sm font-semibold
     - Disabled style if !canProceed: opacity-50 cursor-not-allowed
     - Framer Motion: whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.97 }} (only when enabled)

2. Progress dots below arrows:
   - Flex row, gap-2
   - One dot per step (totalSteps dots total)
   - Active dot (index === currentStep): bg-[#6366F1] w-6 h-2 rounded-full
   - Inactive dot: bg-[#2E2E4A] w-2 h-2 rounded-full
   - Animate active dot width with Framer Motion layout

Output the complete file. No placeholders. No TODOs.
```

---

## ═══════════════════════════════════════
## MEMBER 3 — Dashboard
## ═══════════════════════════════════════

### PREFIX (paste before every Member 3 request)
```
I am Member 3 on "AI for Longevity" — a React + Vite + Tailwind + Framer Motion app.
I ONLY edit files in src/components/Dashboard/.
Do NOT touch Hero/, Form/, services/, App.jsx, AppContext.jsx.
State: import { useApp } from '../../context/AppContext'
Available: result, formData, whatIfResult, setWhatIfResult, resetAll
PDF: import { downloadPDF } from '../../services/pdfExport'
API for What-If: import { sendToN8n } from '../../services/api'
Result keys: bmi, bmr, tdee, ideal_weight, sleep_debt, bmi_category,
  biological_age, cardio_risk, lifestyle_score, life_expectancy_impact,
  what_if_options, issues, top_recommendation, textual_summary
Colors: primary=#6366F1, bg=#0F0F1A, surface=#1A1A2E, surfaceLight=#252540,
  textPrimary=#F1F5F9, textMuted=#94A3B8, success=#22C55E, warning=#F59E0B, danger=#EF4444
Glass card: className="glass rounded-2xl p-6"
No 1px solid borders.
```

---

### PROMPT M3-A — Dashboard.jsx
```
[paste PREFIX above first]

Build src/components/Dashboard/Dashboard.jsx — the main results screen.

BEHAVIOR:
- Read result from useApp()
- If !result: render a centered spinner (indigo rotating ring) with "Loading..." text
- Otherwise render all sections

LAYOUT:
- bg-[#0F0F1A] min-h-screen py-12
- Inner: max-w-6xl mx-auto px-6
- Flex column, gap-12 between sections

SECTIONS in order:
1. Header row:
   - Left: h1 "Your Longevity Report" — text-3xl font-bold text-[#F1F5F9]
   - Right: "top_recommendation" from result — small indigo pill with lightbulb icon
   - Framer Motion: initial={{ opacity: 0, y: -20 }} animate={{ opacity: 1, y: 0 }}

2. <MetricCards result={result} />

3. <AIPredictions result={result} />

4. Issues section:
   - h2 "Key Health Issues" — text-xl font-semibold text-[#F1F5F9] mb-4
   - Map result.issues (array of 3 strings) as glassmorphism list items
   - Each: glass rounded-xl p-4 flex items-start gap-3
   - Icon: orange warning triangle (Lucide AlertTriangle, text-[#F59E0B])
   - Text: text-sm text-[#94A3B8] leading-relaxed

5. <WhatIfSection whatIfOptions={result.what_if_options} />

6. Summary card:
   - h2 "Full Analysis" — text-xl font-semibold text-[#F1F5F9] mb-4
   - glass rounded-2xl p-8
   - result.textual_summary — text-base text-[#94A3B8] leading-[1.8]

7. <ActionBar />

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M3-B — MetricCards.jsx
```
[paste PREFIX above first]

Build src/components/Dashboard/MetricCards.jsx — 5 metric cards in a grid.

PROPS: { result }

METRICS to display (5 cards):
1. BMI — value: result.bmi, unit: "", subtitle: result.bmi_category
2. BMR — value: result.bmr, unit: "kcal/day", subtitle: "Basal Metabolic Rate"
3. TDEE — value: result.tdee, unit: "kcal/day", subtitle: "Total Daily Energy"
4. Ideal Weight — value: result.ideal_weight, unit: "kg", subtitle: "Devine Formula"
5. Sleep Debt — value: result.sleep_debt, unit: "hrs/week", subtitle: "Weekly deficit"

LAYOUT:
- Section title: "Health Metrics" — text-xl font-semibold text-[#F1F5F9] mb-4
- Grid: grid grid-cols-2 md:grid-cols-5 gap-4

EACH CARD:
- className="glass rounded-2xl p-6"
- Label: ALL-CAPS, text-xs font-semibold text-[#94A3B8] tracking-widest mb-2
- Value: text-4xl font-bold text-[#F1F5F9]
- Unit: text-sm text-[#64748B] ml-1
- Subtitle: text-xs text-[#94A3B8] mt-1
- Framer Motion: initial={{ opacity: 0, y: 20 }} animate={{ opacity: 1, y: 0 }} transition={{ delay: index * 0.08 }}
- whileHover={{ y: -4, transition: { duration: 0.2 } }}

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M3-C — ActionBar.jsx
```
[paste PREFIX above first]

Build src/components/Dashboard/ActionBar.jsx — two action buttons at the bottom of the dashboard.

BEHAVIOR:
- Read resetAll from useApp()
- Read result, formData from useApp()

LAYOUT:
- Flex row, justify-center, gap-4, pt-4

BUTTON 1 — "Start New Session":
- Secondary style: border border-[#2E2E4A] text-[#94A3B8] px-8 py-3 rounded-xl font-semibold
- hover: border-[#6366F1] text-white transition-all
- onClick: resetAll()
- Framer Motion: whileHover={{ scale: 1.02 }} whileTap={{ scale: 0.97 }}

BUTTON 2 — "Download PDF":
- Primary style: bg-[#6366F1] text-white px-8 py-3 rounded-xl font-semibold
- hover: bg-[#4F46E5]
- onClick: downloadPDF(result, formData)
- Include Lucide Download icon to the left of text
- Framer Motion: whileHover={{ scale: 1.05 }} whileTap={{ scale: 0.97 }}

Output the complete file. No placeholders. No TODOs.
```

---

## ═══════════════════════════════════════
## MEMBER 4 — API + n8n + Deployment
## ═══════════════════════════════════════

### PREFIX (paste before every Member 4 request)
```
I am Member 4 on "AI for Longevity" — a React + Vite app.
I ONLY edit files in src/services/ and n8n/.
Do NOT touch Hero/, Form/, Dashboard/, App.jsx, AppContext.jsx.
The n8n webhook URL comes from import.meta.env.VITE_N8N_WEBHOOK_URL.
The 10 input fields: sex, height, weight, age, sleep_hours, steps,
  diet, bp, health_issues, habits.
n8n also accepts an optional what_if_scenario object.
```

---

### PROMPT M4-A — api.js (if you need to rewrite or fix)
```
[paste PREFIX above first]

Build src/services/api.js — the ONLY file that calls n8n. All other files import from here.

EXPORTS:
1. async function sendToN8n(formData):
   - Read URL from import.meta.env.VITE_N8N_WEBHOOK_URL
   - Throw clear error if URL is not set
   - Build payload with all 10 fields, casting numbers:
     sex, diet, bp, health_issues, habits as-is
     height, weight, age, sleep_hours, steps → Number()
     what_if_scenario: formData.what_if_scenario || null
   - POST to webhook URL with Content-Type: application/json
   - If response.ok is false: throw Error with status code
   - Parse JSON, check data.status === 'error', throw if so
   - Return data

No axios. Native fetch only.

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M4-B — pdfExport.js (if you need to rewrite or fix)
```
[paste PREFIX above first]

Build src/services/pdfExport.js — generates a PDF health report using jsPDF.

EXPORT:
function downloadPDF(result, formData)

PDF CONTENT (single page, portrait A4):
- Title: "AI for Longevity — Health Report" — large, indigo color
- Date generated: current date
- Section 1 — Your Profile: age, sex, height, weight
- Section 2 — Key Metrics: bmi, bmr, tdee, ideal_weight, sleep_debt
- Section 3 — AI Analysis: biological_age, cardio_risk, lifestyle_score, life_expectancy_impact
- Section 4 — Top Recommendation: result.top_recommendation
- Section 5 — Full Summary: result.textual_summary (may wrap across lines)

STYLE:
- Dark theme is hard in jsPDF — use white background with dark text instead
- Headers in bold, values in normal weight
- Use setFontSize for hierarchy (16, 12, 10)

TRIGGER:
- doc.save('longevity-report.pdf') — auto-downloads

Import: import { jsPDF } from 'jspdf'

Output the complete file. No placeholders. No TODOs.
```

---

### PROMPT M4-C — Wire API into FormFlow (coordinate with Member 2)
```
I am Member 4. I need to add the API call into FormFlow.jsx.
The file currently has a comment: // TODO Member 4: wire sendToN8n here

Show me ONLY the section of FormFlow.jsx that handles the final step submission.
I need to replace the TODO comment with:

import { sendToN8n } from '../../services/api';
// In the onNext handler, when currentStep === 9:
try {
  setPhase('loading');
  const data = await sendToN8n(formData);
  setResult(data);
  setPhase('dashboard');
} catch (err) {
  setError(err.message);
  setPhase('hero');
}

Show me the complete updated onNext function only.
```

---

## ═══════════════════════════════════════
## EMERGENCY PROMPTS
## (if a file breaks and you need to regenerate)
## ═══════════════════════════════════════

### EMERGENCY — Regenerate AppContext.jsx
```
Generate src/context/AppContext.jsx for "AI for Longevity".

It must export:
- AppProvider component that wraps children
- useApp() hook that returns: { phase, setPhase, formData, updateField, result, setResult,
  whatIfResult, setWhatIfResult, error, setError, resetAll }

phase: string, starts as 'hero', values: 'hero'|'form'|'loading'|'dashboard'
formData: object with keys sex, height, weight, age, sleep_hours, steps, diet, bp, health_issues[], habits[]
updateField(key, value): updates one formData key
result: null or the n8n response object
whatIfResult: null or a second n8n response for what-if comparison
resetAll(): resets everything back to phase='hero' and clears all state

Use React createContext + useState. No external libraries.
Output the complete file.
```

### EMERGENCY — Regenerate App.jsx
```
Generate src/App.jsx for "AI for Longevity".

Import AppProvider from ./context/AppContext.
Import Hero from ./components/Hero/Hero.
Import FormFlow from ./components/Form/FormFlow.
Import Loader from ./components/Hero/Loader.
Import Dashboard from ./components/Dashboard/Dashboard.
Import useApp from ./context/AppContext.

AppInner reads phase from useApp() and conditionally renders:
- phase === 'hero' → <Hero />
- phase === 'form' → <FormFlow />
- phase === 'loading' → <Loader />
- phase === 'dashboard' → <Dashboard />

App wraps AppInner in AppProvider. Default export App.
Output the complete file.
```
