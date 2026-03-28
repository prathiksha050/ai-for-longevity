# TEAM_GUIDE.md — AI for Longevity
## Read this before touching any file. Keep it open while working.

---

## Who Owns What (The Law)

| Member | Branch | Folders | Never Touch |
|--------|--------|---------|-------------|
| Member 1 | `feat/hero-animations` | `Hero/`, `public/frames/`, `public/step-visuals/` | Form/, Dashboard/, services/ |
| Member 2 | `feat/form-flow` | `Form/` | Hero/, Dashboard/, services/ |
| Member 3 | `feat/dashboard-output` | `Dashboard/` | Hero/, Form/, services/ |
| Member 4 | `feat/n8n-api` | `services/`, `n8n/` | Hero/, Form/, Dashboard/ |

**FROZEN (nobody touches):** `App.jsx` · `main.jsx` · `index.css` · `AppContext.jsx`

---

## Git — 4 Commands You Need (Nothing Else)

```bash
# Start of every session:
git pull origin main
git checkout feat/your-branch-name

# While working (every 60-90 minutes):
git add .
git commit -m "describe what you just built"
git push origin feat/your-branch-name
```

---

## Setup Commands (Team Lead runs ONCE)

```bash
npm create vite@latest ai-for-longevity -- --template react
cd ai-for-longevity
npm install framer-motion lucide-react jspdf @react-three/fiber @react-three/drei three
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Copy all source files from the zip into the project. Push to GitHub. Others clone and run `npm install`.

---

## Copilot / AI Prompt Prefix (paste before every request)

### Member 1
```
I am Member 1 on "AI for Longevity". I ONLY edit files in src/components/Hero/ and public/frames/.
Stack: React + Vite + Tailwind + Framer Motion + React Three Fiber.
Do NOT touch Form/, Dashboard/, services/, App.jsx, or AppContext.jsx.
Design rules: see DESIGN.md. State: import useApp from ../../context/AppContext.
Colors: primary #6366F1, bg #0F0F1A, hero bg #F8F9FF. Use .glass class for glassmorphism cards.
```

### Member 2
```
I am Member 2 on "AI for Longevity". I ONLY edit files in src/components/Form/.
Stack: React + Vite + Tailwind + Framer Motion.
Do NOT touch Hero/, Dashboard/, services/, App.jsx, or AppContext.jsx.
Form has 10 steps defined in formSteps.js — do not change formSteps.js.
State: import useApp from ../../context/AppContext.
When the final step is submitted, call setPhase('loading').
```

### Member 3
```
I am Member 3 on "AI for Longevity". I ONLY edit files in src/components/Dashboard/.
Stack: React + Vite + Tailwind + Framer Motion + jsPDF.
Do NOT touch Hero/, Form/, services/, App.jsx, or AppContext.jsx.
Result keys: bmi, bmr, tdee, ideal_weight, sleep_debt, bmi_category,
biological_age, cardio_risk, lifestyle_score, life_expectancy_impact,
what_if_options, issues, top_recommendation, textual_summary.
State: import useApp from ../../context/AppContext.
PDF: import { downloadPDF } from ../../services/pdfExport.
```

### Member 4
```
I am Member 4 on "AI for Longevity". I ONLY edit files in src/services/ and n8n/.
Stack: React + Vite + native fetch API.
Do NOT touch Hero/, Form/, Dashboard/, App.jsx, or AppContext.jsx.
The n8n webhook URL is in import.meta.env.VITE_N8N_WEBHOOK_URL.
The 10 input fields: sex, height, weight, age, sleep_hours, steps,
diet, bp, health_issues, habits. See services/api.js for request shape.
```

---

## The 10 Input Fields — Every Member Must Know These

| Field | Type | Values |
|-------|------|--------|
| `sex` | string | `'male'` · `'female'` · `'other'` |
| `height` | number | cm, e.g. `170` |
| `weight` | number | kg, e.g. `70` |
| `age` | number | years, e.g. `28` |
| `sleep_hours` | number | hrs/night, e.g. `6` |
| `steps` | number | daily steps, e.g. `5000` |
| `diet` | string | `'poor'` · `'average'` · `'good'` · `'excellent'` |
| `bp` | string | `'normal'` · `'elevated'` · `'high'` · `'very_high'` |
| `health_issues` | string[] | `['diabetes']` · `['none']` etc. |
| `habits` | string[] | `['smoking','alcohol']` · `['none']` etc. |

---

## The n8n Response — Every Member Must Know These Keys

| Field | Type | Example |
|-------|------|---------|
| `bmi` | number | `24.98` |
| `bmr` | number | `1451` |
| `tdee` | number | `1995` |
| `ideal_weight` | number | `59.9` |
| `sleep_debt` | number | `14` (hrs/week) |
| `bmi_category` | string | `'Normal'` |
| `biological_age` | number | `40` |
| `cardio_risk` | string | `'low'` / `'moderate'` / `'high'` |
| `lifestyle_score` | number | `42` (0–100) |
| `life_expectancy_impact` | number | `69` (years) |
| `what_if_options` | array | `[{id, label, field, value, expected_improvement}]` |
| `issues` | array | 3 health issue strings |
| `top_recommendation` | string | one action sentence |
| `textual_summary` | string | 150-200 word paragraph |
| `status` | string | `'success'` / `'error'` |
