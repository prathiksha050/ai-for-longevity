# MASTER_GUIDE.md — AI for Longevity
## Your Complete 2-Hour Deployment Playbook
## Read this first. Do exactly what it says. In order.

---

## PHASE 0 — Before You Start (5 minutes)

### Answer these questions first:
- [ ] Do you have the GitHub account ready? (any one member's account)
- [ ] Is n8n open at sagar172006.app.n8n.cloud?
- [ ] Do all 5 n8n workflows exist and have Active = ON?
- [ ] Do you have the Gemini API key added as a credential in n8n?
- [ ] Does everyone have Node.js installed? (`node -v` in terminal — need v18+)

If any answer is NO — fix it before proceeding.

---

## PHASE 1 — Create GitHub Repo (10 minutes)
**Who does this: Team Lead (Member 4)**

### Step 1 — Create repo on GitHub
1. Go to github.com → New repository
2. Name: `ai-for-longevity`
3. Public
4. Do NOT initialize with README
5. Click Create repository

### Step 2 — Create blank structure using AI
1. Open Cursor (or any IDE with AI)
2. Create a new empty folder called `ai-for-longevity`
3. Open it in Cursor
4. Open Cursor Chat
5. Paste the ENTIRE content of `REPO_INIT_PROMPT.md`
6. Let the AI create all blank files
7. Verify the folder structure matches the one in TECH.md

### Step 3 — Copy in pre-built source files
Copy these files from the zip you already have into their correct locations:
```
From zip → To project
longevity/src/main.jsx          → src/main.jsx
longevity/src/App.jsx           → src/App.jsx
longevity/src/index.css         → src/index.css
longevity/src/context/AppContext.jsx → src/context/AppContext.jsx
longevity/src/services/api.js   → src/services/api.js
longevity/src/services/pdfExport.js → src/services/pdfExport.js
longevity/src/components/Form/formSteps.js → src/components/Form/formSteps.js
longevity/src/components/Dashboard/AIPredictions.jsx → src/components/Dashboard/AIPredictions.jsx
longevity/src/components/Dashboard/WhatIfSection.jsx → src/components/Dashboard/WhatIfSection.jsx
longevity/package.json          → package.json
longevity/vite.config.js        → vite.config.js
longevity/tailwind.config.js    → tailwind.config.js
longevity/postcss.config.js     → postcss.config.js
longevity/index.html            → index.html
longevity/.env.example          → .env.example
longevity/.gitignore            → .gitignore
```

Also copy all 5 docs you just generated:
```
DESIGN.md → DESIGN.md
TECH.md → TECH.md
TASKS.md → TASKS.md
TEAM_GUIDE.md → TEAM_GUIDE.md
PROMPTS.md → PROMPTS.md
REPO_INIT_PROMPT.md → REPO_INIT_PROMPT.md
```

### Step 4 — Create .env locally (do NOT commit)
```bash
echo "VITE_N8N_WEBHOOK_URL=https://sagar172006.app.n8n.cloud/webhook/analyze-health" > .env
```

### Step 5 — Install and verify
```bash
npm install
npm run dev
```
You should see the Vite dev server at http://localhost:5173 with no errors.
(It will show a blank screen or partial UI — that's fine at this stage.)

### Step 6 — Push to GitHub
```bash
git init
git add .
git commit -m "initial: blank structure + source files"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ai-for-longevity.git
git push -u origin main
```

### Step 7 — Create branches
```bash
git checkout -b feat/hero-animations && git push origin feat/hero-animations && git checkout main
git checkout -b feat/form-flow && git push origin feat/form-flow && git checkout main
git checkout -b feat/dashboard-output && git push origin feat/dashboard-output && git checkout main
git checkout -b feat/n8n-api && git push origin feat/n8n-api && git checkout main
```

### Step 8 — Share repo link with all members
Everyone else now runs:
```bash
git clone https://github.com/YOUR_USERNAME/ai-for-longevity.git
cd ai-for-longevity
npm install
cp .env.example .env
# Edit .env → paste the real webhook URL
npm run dev
```

---

## PHASE 2 — Parallel Build (45 minutes)
**All 4 members work at the same time**

### Everyone: checkout your branch first
```bash
git checkout feat/your-branch-name
```

### Then: open PROMPTS.md and use the prompts for your section

**Member 1 builds:**
- Hero.jsx (PROMPT M1-A)
- FramePlayer.jsx (PROMPT M1-B)
- Loader.jsx (PROMPT M1-C)
- ScrollLock.jsx (PROMPT M1-D)

**Member 2 builds:**
- FormFlow.jsx (PROMPT M2-A)
- InputWindow.jsx (PROMPT M2-B)
- NavArrows.jsx (PROMPT M2-C)

**Member 3 builds:**
- Dashboard.jsx (PROMPT M3-A)
- MetricCards.jsx (PROMPT M3-B)
- ActionBar.jsx (PROMPT M3-C)
- AIPredictions.jsx and WhatIfSection.jsx are already in the zip — use them

**Member 4 does:**
- Verify n8n is active (TASKS.md T4.1)
- Verify .env is correct (T4.2)
- Verify api.js works (T4.3)
- Test with webhook.site (T4.6)

### Commit rule: push every 30 minutes
```bash
git add .
git commit -m "what you just finished"
git push origin feat/your-branch-name
```

---

## PHASE 3 — Integration (20 minutes)
**Member 4 leads. Others available to fix issues.**

### Step 1 — Member 4 wires API into FormFlow
Use PROMPT M4-C from PROMPTS.md.
Coordinate with Member 2 to update FormFlow.jsx on the `feat/form-flow` branch.

### Step 2 — Everyone pushes final code
```bash
git add .
git commit -m "final: ready for merge"
git push origin feat/your-branch-name
```

### Step 3 — Team Lead merges all branches to main
```bash
git checkout main
git pull origin main
git merge feat/hero-animations
git merge feat/form-flow
git merge feat/dashboard-output
git merge feat/n8n-api
git push origin main
```

If there are merge conflicts: the conflicting file's owner resolves it.

### Step 4 — Full local integration test
```bash
npm run dev
```
Test the complete flow:
- [ ] Hero renders, CTA button works
- [ ] Form shows step 1, Next/Back work, all 10 steps accessible
- [ ] After step 10: Loader shows
- [ ] n8n response arrives, Dashboard renders with real data
- [ ] All 5 metric cards show real values
- [ ] What-If buttons work and show comparison
- [ ] PDF download triggers

---

## PHASE 4 — Deploy to Vercel (15 minutes)
**Member 4 does this**

### Step 1 — Import project
1. Go to vercel.com, log in
2. Click "Add New Project"
3. Import your GitHub repo `ai-for-longevity`
4. Framework Preset: **Vite** (Vercel usually auto-detects)
5. Build Command: `npm run build`
6. Output Directory: `dist`

### Step 2 — Add environment variable
- Name: `VITE_N8N_WEBHOOK_URL`
- Value: `https://sagar172006.app.n8n.cloud/webhook/analyze-health`
- Environment: Production (and Preview)

### Step 3 — Deploy
Click Deploy. Wait ~2 minutes.

### Step 4 — Test the live URL
Copy the Vercel URL (e.g. `ai-for-longevity.vercel.app`)
Open it in an incognito window (no cached state).
Run the full form → loader → dashboard flow on the LIVE URL.

### Step 5 — Share the URL with the team for final checks

---

## PHASE 5 — Pre-Demo Checklist (15 minutes)

- [ ] All 5 n8n workflows are Active (check n8n dashboard — green badge)
- [ ] CORS header set on MAIN-Orchestrator webhook node
- [ ] Vercel URL loads Hero correctly
- [ ] Full form → result flow works on live URL
- [ ] What-If section shows comparison correctly
- [ ] PDF downloads without error
- [ ] App works on mobile screen size
- [ ] Test one more time with fresh data

---

## IF SOMETHING BREAKS

### n8n not responding
1. Check n8n → all 5 workflows have green Active badge
2. Check CORS header on webhook node
3. Open browser DevTools → Network tab → find the failed POST request → read the error

### Vercel build fails
1. Run `npm run build` locally first
2. Fix any errors (usually JSX syntax or missing imports)
3. Push fix and redeploy

### Merge conflict
1. The person who owns that file makes the decision
2. Accept their version, discard the conflicting one
3. Recommit and push

### AI generated wrong code
1. Open PROMPTS.md → find the prompt for that file
2. Add to the top: "The previous version had an error: [describe error]"
3. Paste the broken file content
4. Ask AI to fix it
5. Replace the file

### Out of Gemini API credits
1. Go to n8n → Credentials
2. Delete GeminiFlash-Main
3. Create new credential with a different team member's API key
4. Each AI Agent node auto-picks up the new credential

---

## BACKUP IDE GUIDE
### If your primary IDE fails mid-build

**Cursor** (fastest alternative):
1. `File → Open Folder` → open the project folder
2. Cursor Chat → paste your member prefix from TEAM_GUIDE.md
3. Paste the task prompt from PROMPTS.md
4. Works identically to any other AI IDE

**Claude.ai** (web — no install):
1. Go to claude.ai
2. Paste: full file content + your member prefix + task prompt
3. Claude generates the complete file
4. Copy-paste into your editor
5. Save and run

**Google AI Studio** (web — free, no login wall):
1. Go to aistudio.google.com
2. Select Gemini 2.0 Flash
3. Same approach as Claude.ai
4. Handles large file sizes well

**Golden rule:** Always include the FULL current file when asking for fixes. Never paste just the broken snippet.
