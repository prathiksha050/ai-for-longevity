# REPO_INIT_PROMPT.md
## Give this prompt to your AI (Cursor / Copilot / Claude) to create blank repo structure
## IMPORTANT: This creates EMPTY files only. Do NOT write any code inside them.

---

## THE PROMPT (copy everything below this line)

---

Create the following blank folder and file structure for a React + Vite project called "ai-for-longevity". 

Rules:
- Create EVERY folder and file listed below
- All .jsx and .js files should contain only a single comment: `// placeholder`
- All .md files should contain only the title as a single line: `# filename`
- All config files (.json, .js config) should be completely empty
- Do NOT write any actual code, components, or logic
- Just create the structure so team members can fill each file one by one

Structure to create:

ai-for-longevity/
├── .env.example
├── .gitignore
├── index.html
├── package.json
├── vite.config.js
├── tailwind.config.js
├── postcss.config.js
├── DESIGN.md
├── TECH.md
├── TASKS.md
├── TEAM_GUIDE.md
├── PROMPTS.md
├── public/
│   ├── frames/
│   │   └── .gitkeep
│   └── step-visuals/
│       └── .gitkeep
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── index.css
│   ├── context/
│   │   └── AppContext.jsx
│   ├── components/
│   │   ├── Hero/
│   │   │   ├── Hero.jsx
│   │   │   ├── FramePlayer.jsx
│   │   │   ├── Loader.jsx
│   │   │   └── ScrollLock.jsx
│   │   ├── Form/
│   │   │   ├── FormFlow.jsx
│   │   │   ├── InputWindow.jsx
│   │   │   ├── NavArrows.jsx
│   │   │   └── formSteps.js
│   │   └── Dashboard/
│   │       ├── Dashboard.jsx
│   │       ├── MetricCards.jsx
│   │       ├── AIPredictions.jsx
│   │       ├── WhatIfSection.jsx
│   │       └── ActionBar.jsx
│   └── services/
│       ├── api.js
│       └── pdfExport.js
└── n8n/
    └── prompts/
        └── all-agent-prompts.md

After creating the structure, also create these 4 branches in git:
- feat/hero-animations
- feat/form-flow
- feat/dashboard-output
- feat/n8n-api

And create a README.md in the root with this content:
# AI for Longevity — HackMarch 2.0
## Setup: npm install → cp .env.example .env → npm run dev
## See TEAM_GUIDE.md before touching any file.

---
## END OF PROMPT
