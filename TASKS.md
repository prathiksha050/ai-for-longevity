# TASKS.md — AI for Longevity
## Work Division — HackMarch 2.0
## Goal: Deploy in 2 hours from repo creation

---

## Who Owns What (The Law)

| Member | Branch | Folders | Never Touch |
|--------|--------|---------|-------------|
| Member 1 | `feat/hero-animations` | `Hero/`, `public/frames/`, `public/step-visuals/` | Form/, Dashboard/, services/ |
| Member 2 | `feat/form-flow` | `Form/` | Hero/, Dashboard/, services/ |
| Member 3 | `feat/dashboard-output` | `Dashboard/` | Hero/, Form/, services/ |
| Member 4 | `feat/n8n-api` | `services/`, `n8n/`, Vercel deploy | Hero/, Form/, Dashboard/ |

**Nobody touches:** `App.jsx`, `main.jsx`, `index.css`, `AppContext.jsx`
These are frozen after Team Lead setup.

---

## 2-Hour Sprint Timeline

```
T+0:00  → Team Lead creates GitHub repo, pushes all source files
T+0:10  → All 4 members clone, run npm install, confirm dev server works
T+0:15  → Everyone creates their branch, begins work simultaneously
T+0:15  → Member 4: verify n8n Active, set .env, test webhook with webhook.site
T+0:20  → Members 1, 2, 3: start building in parallel
T+0:50  → Member 1 checkpoint: Hero renders, CTA works, Loader shows
T+0:50  → Member 2 checkpoint: all 10 steps render, Next/Back arrows work
T+0:55  → Member 3 checkpoint: Dashboard renders mock data correctly
T+1:00  → Member 4: first real n8n integration test with live data
T+1:10  → All members: push branches, Team Lead begins merging to main
T+1:20  → Member 4: trigger Vercel deploy, confirm env var set
T+1:30  → Full end-to-end test on live Vercel URL (all members on call)
T+1:45  → Fix any remaining issues, polish
T+2:00  → DEMO READY ✅
```

---

## Member 1 — Hero Section + Loader
**Branch:** `feat/hero-animations`
**Files:** `src/components/Hero/`

### Tasks (in order)

- [ ] **T1.1 — Hero.jsx**
  - Left 50%: "GoodAI" text logo top-left, H1 "Predict the future. Own your health.", subtitle, CTA button
  - Right 50%: FramePlayer component (or React Three Fiber sphere as fallback)
  - Background: `#F8F9FF`
  - CTA `onClick` → `setPhase('form')`
  - Framer Motion entrance: `initial={{ opacity: 0, y: 30 }} animate={{ opacity: 1, y: 0 }}`
  - Exit: `exit={{ opacity: 0, y: -40 }} transition={{ duration: 0.6 }}`

- [ ] **T1.2 — FramePlayer.jsx**
  - Loads frames from `public/frames/hero_001.png` → `hero_060.png`
  - Plays at ~24fps using `setInterval` or `requestAnimationFrame`
  - `const TOTAL_FRAMES = 60` — update if your actual frame count differs
  - Fallback: if `public/frames/` is empty, render a React Three Fiber sphere with indigo glow

- [ ] **T1.3 — Loader.jsx**
  - Full dark screen `bg-[#0F0F1A]`
  - Center: rotating indigo ring (Framer Motion `animate={{ rotate: 360 }} transition={{ duration: 4, repeat: Infinity, ease: 'linear' }}`)
  - Text below ring: "Analyzing your health profile..."
  - 4 labels appear with stagger delay (0.8s apart):
    - "Refining your data..."
    - "Calculating biological age..."
    - "Building your lifestyle strategy..."
    - "Projecting your longevity..."

- [ ] **T1.4 — ScrollLock.jsx**
  - Utility component that prevents page scroll while in form/loading phase
  - `useEffect` that adds/removes `overflow-hidden` to `document.body`

**Copilot prompt prefix for Member 1:**
```
I am Member 1 on "AI for Longevity". I ONLY edit files in src/components/Hero/ and public/frames/.
Stack: React + Vite + Tailwind + Framer Motion + React Three Fiber.
Do NOT touch Form/, Dashboard/, services/, App.jsx, or AppContext.jsx.
Design rules: see DESIGN.md. State: import useApp from ../../context/AppContext.
Colors: primary #6366F1, bg #0F0F1A, hero bg #F8F9FF.
```

---

## Member 2 — Input Form (10-step flow)
**Branch:** `feat/form-flow`
**Files:** `src/components/Form/`

### Tasks (in order)

- [ ] **T2.1 — FormFlow.jsx**
  - Reads `FORM_STEPS` from `formSteps.js` (already defined — don't change it)
  - Tracks `currentStep` (0-indexed) in local state
  - Renders `InputWindow` with the current step's config
  - On last step submit: call `setPhase('loading')`, then trigger API via context
  - X button top-left: calls `resetAll()` to return to hero

- [ ] **T2.2 — InputWindow.jsx**
  - Receives one step config object as prop
  - Left 33%: large step number (indigo glow), step `leftLabel`, optional image from `public/step-visuals/step_0N.png`
  - Right 67%: glassmorphism card with the question title, subtitle, and the input control
  - Input control switches on `step.type`:
    - `'select'` → indigo-styled radio pills
    - `'number'` → large number input with unit label
    - `'slider'` → custom range slider with live value display
    - `'multiselect'` → checkbox pill grid (includes "none" option that deselects others)
  - When user changes a value: call `updateField(step.field, value)` from context
  - Framer Motion: zoom + parallax slide between steps (see DESIGN.md animation spec)

- [ ] **T2.3 — NavArrows.jsx**
  - Back arrow + Next/Generate button positioned top-right
  - Progress dots below arrows: one dot per step, active dot = indigo
  - Next is disabled if the current field value is empty
  - On final step: button label becomes "Generate My Report"

**Copilot prompt prefix for Member 2:**
```
I am Member 2 on "AI for Longevity". I ONLY edit files in src/components/Form/.
Stack: React + Vite + Tailwind + Framer Motion.
Do NOT touch Hero/, Dashboard/, services/, App.jsx, or AppContext.jsx.
Form has 10 steps defined in formSteps.js — do not change formSteps.js.
State: import useApp from ../../context/AppContext.
When the final step is submitted, call setPhase('loading').
Colors: primary #6366F1, bg #0F0F1A, surface #1A1A2E, glass utility class available.
```

---

## Member 3 — Dashboard + What-If + PDF button
**Branch:** `feat/dashboard-output`
**Files:** `src/components/Dashboard/`

### Tasks (in order)

- [ ] **T3.1 — Dashboard.jsx**
  - Reads `result` from `useApp()`
  - If `!result` → show loading spinner (safety guard)
  - Layout: single column, `max-w-6xl mx-auto px-6 py-12`
  - Row 1: `MetricCards` (5 metric cards)
  - Row 2: `AIPredictions` (4 AI prediction cards)
  - Row 3: Issues list (3 bullet points from `result.issues`)
  - Row 4: `WhatIfSection`
  - Row 5: Text summary card (`result.textual_summary`)
  - Row 6: `ActionBar` (two buttons)

- [ ] **T3.2 — MetricCards.jsx**
  - 5 glassmorphism cards in a responsive grid: BMI, BMR, TDEE, Ideal Weight, Sleep Debt
  - Each shows: metric label (all-caps, muted), value (large bold), unit
  - Stagger entrance animation: `transition={{ delay: index * 0.08 }}`
  - `whileHover={{ y: -4 }}`

- [ ] **T3.3 — AIPredictions.jsx** ← already provided in zip, use as-is or enhance
  - 4 cards: Biological Age (large), Cardio Risk (pill badge), Lifestyle Score (bar), Life Expectancy

- [ ] **T3.4 — WhatIfSection.jsx** ← already provided in zip, use as-is or enhance
  - 3 vertical pill buttons (what_if_options from result)
  - Click → calls `sendToN8n` with modified data, shows before/after comparison panel

- [ ] **T3.5 — ActionBar.jsx**
  - Two buttons side by side:
    - "Start New Session" (secondary style) → calls `resetAll()`
    - "Download PDF" (primary style) → calls `downloadPDF(result, formData)` from services/pdfExport.js

**Copilot prompt prefix for Member 3:**
```
I am Member 3 on "AI for Longevity". I ONLY edit files in src/components/Dashboard/.
Stack: React + Vite + Tailwind + Framer Motion + jsPDF.
Do NOT touch Hero/, Form/, services/, App.jsx, or AppContext.jsx.
The result object I display has these keys:
bmi, bmr, tdee, ideal_weight, sleep_debt, bmi_category,
biological_age, cardio_risk, lifestyle_score, life_expectancy_impact,
what_if_options, issues, top_recommendation, textual_summary.
State: import useApp from ../../context/AppContext.
PDF export: import { downloadPDF } from ../../services/pdfExport.
Design rules: see DESIGN.md. Use .glass class for cards.
```

---

## Member 4 — API + n8n + Deployment
**Branch:** `feat/n8n-api`
**Files:** `src/services/`, `n8n/`, Vercel deploy

### Tasks (in order)

- [ ] **T4.1 — Verify n8n is ready**
  - Log into `sagar172006.app.n8n.cloud`
  - Confirm all 5 workflows exist: Agent1-Refiner, Agent2-BioAnalyzer, Agent3-LifestyleStrategist, Agent4-LongevityStrategist, MAIN-Orchestrator
  - Confirm all 5 have Active toggle ON
  - Confirm CORS header is set on MAIN-Orchestrator webhook node: `Access-Control-Allow-Origin: *`
  - Copy the production webhook URL

- [ ] **T4.2 — Set up .env**
  - Create `.env` file in root: `VITE_N8N_WEBHOOK_URL=<production url>`
  - Confirm `.env` is in `.gitignore`

- [ ] **T4.3 — services/api.js** ← already in zip, verify it works
  - `sendToN8n(formData)` — sends POST to `VITE_N8N_WEBHOOK_URL`
  - Throws readable error if response is not ok
  - Returns parsed JSON result object

- [ ] **T4.4 — Wire API into FormFlow**
  - In `FormFlow.jsx` (coordinate with Member 2), on final submit:
    ```javascript
    setPhase('loading');
    const data = await sendToN8n(formData);
    setResult(data);
    setPhase('dashboard');
    ```
  - On error: `setError(err.message)`, `setPhase('hero')`

- [ ] **T4.5 — services/pdfExport.js** ← already in zip, verify it works
  - `downloadPDF(result, formData)` — generates jsPDF report and triggers download

- [ ] **T4.6 — Webhook.site debug test**
  - Temporarily set `VITE_N8N_WEBHOOK_URL` to webhook.site URL
  - Run form → confirm all 10 fields arrive correctly
  - Switch back to real n8n URL

- [ ] **T4.7 — Full integration test**
  - Fill form with sample data, click Generate
  - Loader shows → n8n responds → Dashboard renders with real data
  - Confirm all fields present: bmi, biological_age, what_if_options, textual_summary

- [ ] **T4.8 — Vercel deployment**
  - Merge all branches to main
  - Import repo in Vercel, set Framework = Vite
  - Add `VITE_N8N_WEBHOOK_URL` env var in Vercel settings
  - Deploy → confirm live URL works end-to-end

**Copilot prompt prefix for Member 4:**
```
I am Member 4 on "AI for Longevity". I ONLY edit files in src/services/ and n8n/.
Stack: React + Vite + native fetch API.
Do NOT touch Hero/, Form/, Dashboard/, App.jsx, or AppContext.jsx.
The n8n webhook URL comes from import.meta.env.VITE_N8N_WEBHOOK_URL.
The 10 input fields are: sex, height, weight, age, sleep_hours, steps,
diet, bp, health_issues, habits. See services/api.js for the exact request shape.
For PDF: use jsPDF library, import from jspdf.
```

---

## 30-Minute Demo Checklist (Before Presenting)

- [ ] All 5 n8n workflows are Active (green badge visible in n8n)
- [ ] CORS header set on MAIN-Orchestrator webhook
- [ ] Vercel URL is live and loads the Hero
- [ ] Full form → loader → dashboard flow works end-to-end
- [ ] What-If button click shows comparison panel
- [ ] PDF download triggers correctly
- [ ] Test on mobile screen size (judges may check)
