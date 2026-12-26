# Vercel Portfolio Builder — AI Agent Skill

A portable **AI Agent Skill** (`SKILL.md` + ready-to-use templates and deployment checklist) that lets you say:

> **"Create my portfolio in Vercel"**

and guides your AI coding agent through building, branding, deploying, and verifying a fast, recruiter-ready portfolio website—complete with an online `/resume` page and downloadable PDF—in about an hour, with **zero framework bloat**.

---

## Features

- **Zero-dependency static architecture** — Pure HTML, CSS, JS, SVG, and `vercel.json` for instant deploys, lightning-fast load times, and free Vercel Hobby hosting.
- **3-Pass Iterative Workflow (Structure → Brand → Positioning)** — Get a working live URL first, then layer on your custom Brand Guide (colors, fonts, contrast rules) and fine-tune role positioning across every page and PDF.
- **No Recruiter Login Walls** — Explicitly checks and sets Vercel Deployment Protection to `preview`-only so hiring managers can view your live portfolio publicly.
- **3-Surface Resume Sync** — Keeps your portfolio homepage (`/`), web resume (`/resume`), and downloadable PDF resume (`/assets/...pdf`) aligned.
- **Live Browser QA** — Verifies desktop/mobile layout, assets, theme toggle, clean URLs, and PDF downloads after every production deploy.

---

## Repository Structure

```text
vercel-portfolio-skill/
├── SKILL.md                             # Main skill instructions for Antigravity / compatible AI agents
├── README.md                            # Setup, installation, and usage documentation
├── LICENSE                              # MIT License
├── .gitignore                           # Prevents committing personal resumes, secrets, or OS artifacts
├── templates/
│   ├── vercel.json                      # Static Vercel config (cleanUrls, caching, security headers)
│   └── portfolio-brief.example.md       # Fill-in-the-blank career brief for one-shot portfolio builds
└── references/
    └── vercel-deployment-checklist.md   # Production public-access, custom domain, and QA checklist
```

---

## Compatibility

Works with any `SKILL.md`-compatible AI coding agent:

| Platform / Agent | Deployment Method | Live Browser Verification |
| :--- | :--- | :--- |
| **Antigravity** | Official **Vercel Plugin** (MCP) or Vercel CLI | Built-in `browser` subagent |
| **Claude Code** | Vercel MCP or `vercel --prod` CLI | Playwright / Chrome MCP (or manual) |
| **Cursor / Windsurf** | Vercel MCP or `vercel --prod` CLI | Playwright / Chrome MCP (or manual) |
| **OpenAI Codex CLI** | Vercel MCP or `vercel --prod` CLI | Playwright / Chrome MCP (or manual) |
| **Gemini CLI** | Vercel MCP or `vercel --prod` CLI | Playwright / Chrome MCP (or manual) |
| **ChatGPT / Claude.ai / Gemini Web** | Generates all files (upload to Vercel via GitHub or CLI) | Manual preview in browser |

---

## Using with Web Chat AIs (ChatGPT, Claude.ai, Gemini Web)

Don't use a coding agent yet? You can still use this skill in any web-based AI chat:
1. Download or copy [SKILL.md](./SKILL.md) and fill out [templates/portfolio-brief.example.md](./templates/portfolio-brief.example.md).
2. Upload both files (plus your resume PDF) into a **ChatGPT Project**, **Claude Project**, or **Gemini Gem**, and ask it to generate the static portfolio files (`index.html`, `resume.html`, `styles.css`, `script.js`, `favicon.svg`, and `vercel.json`).
3. Save the files into a folder and deploy to Vercel by connecting a GitHub repo at [vercel.com/new](https://vercel.com/new) or running `vercel --prod`.
4. Check [references/vercel-deployment-checklist.md](./references/vercel-deployment-checklist.md) to make sure production is publicly accessible without a Vercel login wall.

---

## Installation

Clone the repository into your AI agent's skills directory:

- **Antigravity (global):**
  ```bash
  git clone https://github.com/VanessaJaralve/vercel-portfolio-skill.git \
    ~/.gemini/config/skills/vercel-portfolio-builder
  ```
- **Antigravity / Multi-agent workspace (project-level):**
  ```bash
  git clone https://github.com/VanessaJaralve/vercel-portfolio-skill.git \
    .agents/skills/vercel-portfolio-builder
  ```
- **Claude Code (global):**
  ```bash
  git clone https://github.com/VanessaJaralve/vercel-portfolio-skill.git \
    ~/.claude/skills/vercel-portfolio-builder
  ```
- **Cursor (project-level):**
  ```bash
  git clone https://github.com/VanessaJaralve/vercel-portfolio-skill.git \
    .cursor/skills/vercel-portfolio-builder
  ```
- **OpenAI Codex (global):**
  ```bash
  git clone https://github.com/VanessaJaralve/vercel-portfolio-skill.git \
    ~/.codex/skills/vercel-portfolio-builder
  ```

---

## Prerequisites

Choose **one** way for your agent to deploy to Vercel:
1. **Vercel Plugin / MCP (Recommended in Antigravity):** Install the official Vercel plugin from the Marketplace, sign in to your Vercel account, and approve team/workspace access when prompted.
2. **Vercel CLI (Any terminal/agent):**
   ```bash
   npm i -g vercel
   vercel login
   ```

---

## Usage

### 1. Build Your Portfolio (Pass 1 — Structure & Live URL)
Open your AI agent in the folder with your resume (or copy [templates/portfolio-brief.example.md](./templates/portfolio-brief.example.md) and fill it in), then say:

> **"Create my portfolio in Vercel using my resume in this folder and this flagship case study: [paste key metrics & outcomes]."**

### 2. Apply Your Brand Guide (Pass 2 — Visual Identity)
Once your live site is up, restyle it in one message:

> **"Update my Vercel portfolio using my brand guide [attach PDF / share Google Drive link / paste hex colors & fonts], redeploy to production, and verify it live."**

### 3. Refine Copy & Positioning (Pass 3 — Polish)
Spot a title or keyword you want to adjust?

> **"Replace all references to [Old Role/Term] with [Target Role/Term] across my portfolio, `/resume`, and downloadable PDF resume, then redeploy and verify live."**

### 4. Ongoing Updates
- **Add a new case study:** *"Add a new case study to my Vercel portfolio for [Project Name] with these results: [...], then redeploy."*
- **Connect a custom domain:** *"Connect `yourdomain.com` to my Vercel portfolio project and give me the exact DNS records."*
- **Roll back a deploy:** *"Roll back my Vercel portfolio production deployment to the previous working version."*

---

## Tips for Best Results

- **Lead with real metrics:** Share 3–4 concrete numbers (delivery rate, users impacted, efficiency gained, client satisfaction) so your hero section stands out immediately.
- **Keep it static:** Plain HTML/CSS/JS + SVG deploys cleanly in seconds and requires zero maintenance.
- **Verify public access:** Always confirm your `.vercel.app` URL opens in an incognito window without a Vercel login prompt (see [references/vercel-deployment-checklist.md](./references/vercel-deployment-checklist.md)).

## License
[MIT](./LICENSE)
