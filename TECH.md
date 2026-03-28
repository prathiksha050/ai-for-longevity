# TECH.md — AI for Longevity
## Technical Specification — HackMarch 2.0
## Read this BEFORE writing any code

---

## Stack

| Layer | Technology | Why |
|-------|-----------|-----|
| Frontend Framework | React 18 + Vite | Fast dev server, JSX |
| Styling | Tailwind CSS v3 | Utility-first, zero CSS files |
| Animation | Framer Motion v11 | Page transitions, card animations |
| 3D (Hero only) | React Three Fiber + Drei | Floating body visualization |
| HTTP | Native `fetch` in api.js | No extra library needed |
| PDF Export | jsPDF | Client-side PDF generation |
| Icons | Lucide React | Clean icon set |
| AI Backend | n8n Cloud | 4-agent visual workflow |
| AI Model | Google Gemini Flash | Free tier, fast |
| Hosting | Vercel | Free, auto-deploys from GitHub |
| Database | None needed | n8n returns data directly |

---

## Folder Structure

```
ai-for-longevity/
├── DESIGN.md                          ← Member 1 owns
├── TECH.md                            ← Everyone reads
├── TASKS.md                           ← Everyone reads
├── TEAM_GUIDE.md                      ← Everyone reads
├── .env                               ← NOT committed (you create locally)
├── .env.example                       ← IS committed
├── .gitignore
├── index.html                         ← FROZEN after setup
├── package.json                       ← FROZEN after setup
├── vite.config.js                     ← FROZEN after setup
├── tailwind.config.js                 ← FROZEN after setup
├── postcss.config.js                  ← FROZEN after setup
├── public/
│   ├── frames/                        ← Member 1 — hero animation frames
│   │   └── hero_001.png → hero_060.png
│   └── step-visuals/                  ← Member 1 — form step images
│       └── step_01.png → step_10.png
├── src/
│   ├── main.jsx                       ← FROZEN (Team Lead sets up once)
│   ├── App.jsx                        ← FROZEN (Team Lead sets up once)
│   ├── index.css                      ← FROZEN (contains .glass class)
│   ├── context/
│   │   └── AppContext.jsx             ← FROZEN (Team Lead sets up once)
│   ├── components/
│   │   ├── Hero/                      ← Member 1 owns entirely
│   │   │   ├── Hero.jsx
│   │   │   ├── FramePlayer.jsx
│   │   │   ├── Loader.jsx
│   │   │   └── ScrollLock.jsx
│   │   ├── Form/                      ← Member 2 owns entirely
│   │   │   ├── FormFlow.jsx
│   │   │   ├── InputWindow.jsx
│   │   │   ├── NavArrows.jsx
│   │   │   └── formSteps.js
│   │   └── Dashboard/                 ← Member 3 owns entirely
│   │       ├── Dashboard.jsx
│   │       ├── MetricCards.jsx
│   │       ├── AIPredictions.jsx
│   │       ├── WhatIfSection.jsx
│   │       └── ActionBar.jsx
│   └── services/                      ← Member 4 owns entirely
│       ├── api.js
│       └── pdfExport.js
└── n8n/
    └── prompts/
        └── all-agent-prompts.md       ← Member 4 owns
```

**Nobody touches:** `App.jsx`, `main.jsx`, `index.css`, `AppContext.jsx`
These are frozen after Team Lead setup.

---

## App State (AppContext) — Read by all, edited by nobody

```javascript
// Import in any component like this:
import { useApp } from '../../context/AppContext';
const { phase, setPhase, formData, updateField, result, setResult,
        whatIfResult, setWhatIfResult, error, setError, resetAll } = useApp();

// phase values:
// 'hero'      → Hero.jsx renders
// 'form'      → FormFlow.jsx renders
// 'loading'   → Loader.jsx renders
// 'dashboard' → Dashboard.jsx renders
```

### formData shape (10 fields — the exact keys n8n expects)
```javascript
{
  sex:           '',   // 'male' | 'female' | 'other'
  height:        '',   // number, cm e.g. 170
  weight:        '',   // number, kg e.g. 70
  age:           '',   // number, years e.g. 28
  sleep_hours:   '',   // number, hrs/night e.g. 6
  steps:         '',   // number, daily steps e.g. 5000
  diet:          '',   // 'poor' | 'average' | 'good' | 'excellent'
  bp:            '',   // 'normal' | 'elevated' | 'high' | 'very_high'
  health_issues: [],   // string[] e.g. ['diabetes', 'anxiety/depression']
  habits:        [],   // string[] e.g. ['smoking', 'alcohol']
}
```

### result shape (what n8n sends back)
```javascript
{
  bmi:                    number,   // e.g. 24.98
  bmr:                    number,   // e.g. 1451 kcal
  tdee:                   number,   // e.g. 1995 kcal
  ideal_weight:           number,   // e.g. 59.9 kg
  sleep_debt:             number,   // e.g. 14 hrs/week
  biological_age:         number,   // e.g. 40
  bmi_category:           string,   // 'Underweight'|'Normal'|'Overweight'|'Obese'
  cardio_risk:            string,   // 'low' | 'moderate' | 'high'
  lifestyle_score:        number,   // 0–100
  life_expectancy_impact: number,   // estimated years e.g. 69
  what_if_options:        array,    // [{id, label, field, value, expected_improvement}]
  issues:                 array,    // [string, string, string] — 3 health issues
  top_recommendation:     string,   // one action sentence
  textual_summary:        string,   // 150-200 word paragraph
  status:                 string,   // 'success' | 'error'
}
```

---

## API Endpoints (n8n calls — not REST routes)

### services/api.js (Member 4 owns)
- `sendToN8n(formData)` → sends all 10 fields + optional what_if_scenario, returns result object
- `runWhatIf(formData, option)` → modifies one field, adds what_if_scenario, calls sendToN8n

### services/pdfExport.js (Member 4 owns)
- `downloadPDF(result, formData)` → uses jsPDF to generate and download health report

---

## n8n Webhook URLs

| Mode | URL |
|------|-----|
| Test | Copy from inside n8n → open webhook node → click Test URL |
| Production | `https://sagar172006.app.n8n.cloud/webhook/analyze-health` |

**Rule:** `.env` always has the Production URL. Test URL is used only inside n8n's own test panel.

---

## Environment Variables

### .env (create locally — NEVER commit)
```
VITE_N8N_WEBHOOK_URL=https://sagar172006.app.n8n.cloud/webhook/analyze-health
```

### .env.example (committed to repo)
```
VITE_N8N_WEBHOOK_URL=your_n8n_webhook_url_here
```

Access in code: `import.meta.env.VITE_N8N_WEBHOOK_URL`
The `VITE_` prefix is required — Vite only exposes env vars with this prefix to the browser.

---

## n8n Workflow Architecture

```
MAIN-Orchestrator (webhook trigger)
  │
  ├──► Agent1-Refiner          (validates inputs, calculates BMI)
  │         │
  ├──► Agent2-BioAnalyzer      (calculates biological age, BMR, TDEE, lifestyle score)
  │         │
  ├──► Agent3-LifestyleStrategist  (3 issues + 3 what-if options)
  │         │
  ├──► Agent4-LongevityStrategist  (life expectancy + textual summary)
  │         │
  └──► Code Node (merges all outputs)
           │
        Respond to Webhook
```

Each sub-workflow is triggered via Execute Workflow nodes in the orchestrator.
All 5 workflows must have Active toggle ON for production.

---

## Page / Phase Routing

| Phase | Component | Trigger |
|-------|-----------|---------|
| `hero` | `Hero.jsx` | Default on load |
| `form` | `FormFlow.jsx` | CTA button in Hero |
| `loading` | `Loader.jsx` | Submit on last form step |
| `dashboard` | `Dashboard.jsx` | n8n response arrives |

No React Router — App.jsx uses conditional rendering based on `phase` from context.

---

## Installation & Setup

### Team Lead runs once:
```bash
npm create vite@latest ai-for-longevity -- --template react
cd ai-for-longevity
npm install framer-motion lucide-react jspdf @react-three/fiber @react-three/drei three
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p
```

Then copy all source files from the zip into the project. Push to GitHub. Done.

### Every other team member:
```bash
git clone https://github.com/YOUR_ORG/ai-for-longevity.git
cd ai-for-longevity
npm install
cp .env.example .env
# Edit .env — paste the real webhook URL
npm run dev
# Opens at http://localhost:5173
```

---

## Git Workflow (4 commands — nothing else)

```bash
# Start of every session:
git pull origin main
git checkout feat/your-branch-name

# Every 60-90 minutes while working:
git add .
git commit -m "describe what you just built"
git push origin feat/your-branch-name
```

| Member | Branch |
|--------|--------|
| Member 1 | `feat/hero-animations` |
| Member 2 | `feat/form-flow` |
| Member 3 | `feat/dashboard-output` |
| Member 4 | `feat/n8n-api` |

---

## Deployment (Vercel)

### First deploy:
1. Push all branches merged to `main`
2. Go to vercel.com → Add New Project → Import GitHub repo
3. Framework: **Vite** | Build: `npm run build` | Output: `dist`
4. Add env var: `VITE_N8N_WEBHOOK_URL` = production webhook URL
5. Deploy

Every push to `main` auto-redeploys.

---

## CORS — Critical

n8n must allow your Vercel domain to call it. On EVERY Webhook node in n8n:
- Open the node → Options → Response Headers
- Add: Name = `Access-Control-Allow-Origin`, Value = `*`

Without this: browser blocks the request with a CORS error.

---

## Common Errors & Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| CORS error in browser | CORS header missing on n8n webhook | Add `Access-Control-Allow-Origin: *` |
| n8n returns 404 | Workflow not Active | Toggle Active switch in n8n |
| `VITE_N8N_WEBHOOK_URL is not set` | .env missing or wrong key name | Create .env, add correct key |
| Dashboard shows undefined values | result fields null | Check n8n Code merge node |
| Blank screen after build | JSX syntax error | Run `npm run build` locally first |
| Cannot read property of null | result not loaded yet | Add `if (!result) return null` guard |
| Gemini returns 429 | Rate limit hit | Wait 60s, swap to another API key |

---

## Backup IDE Options (if Kiro/Antigravity fail)

Use these in order of preference:

### 1. Cursor (already installed)
- Open folder in Cursor
- Paste the member prompt from TEAM_GUIDE.md into Cursor chat
- Works exactly the same — Cursor uses Claude internally

### 2. VS Code + GitHub Copilot Pro
- Open VS Code, open Copilot Chat
- Paste your member prompt + task
- Copilot reads the full file context automatically

### 3. Google AI Studio (web, zero install)
- Go to aistudio.google.com → Gemini 2.0 Flash (free)
- Paste: full file content + member prompt + what you want
- Copy the output back manually

### 4. Claude.ai (web)
- Paste full file content + member prompt + specific task
- Claude outputs the complete corrected file

**Golden rule for all backup options:** Always paste the FULL current file, not just the broken part.
