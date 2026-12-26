---
name: vercel-portfolio-builder
description: >-
  Build, brand, deploy, and update a fast, recruiter-ready personal portfolio,
  web resume (/resume), and downloadable PDF resume on Vercel as a zero-dependency
  static site. Supports direct deployment via the Vercel MCP server or Vercel CLI,
  public-access protection configuration, brand guide styling, and live browser
  verification. Trigger when the user says "Create my portfolio in Vercel",
  "Build my Vercel portfolio", "Update my Vercel portfolio", or asks to deploy
  or restyle a portfolio website on Vercel.
---

# Vercel Portfolio Builder

When the user asks to create, brand, deploy, or update a personal portfolio on **Vercel**, follow this repeatable 3-pass workflow (**Structure → Brand → Copy & Verification**).

---

## 1. Check Vercel Access & Gather Inputs

### A. Verify Deployment Method
Check which Vercel integration is available in the current environment:
1. **Vercel MCP Server (Preferred — zero local build setup):** Check for Vercel MCP tools (`list_projects`, `create_project`, `upload_file`, `create_deployment`, `update_project`).
   - If the user has not connected Vercel yet, guide them to install/connect the official Vercel plugin and approve team/workspace access.
2. **Vercel CLI (Fallback):** If MCP tools are unavailable, check `vercel --version` and guide `vercel login` + `vercel --prod`.

### B. Gather Real Career Data (No Placeholder Fluff)
Inspect the current workspace for resumes, LinkedIn exports, role guides, or project notes first. If anything key is missing, ask **one concise question** covering:
- **Target role & positioning** (e.g., *Enterprise & Cloud Project Manager*, *Frontend Engineer*, *Product Designer*)
- **Top 3–4 quantified proof points / metrics** (e.g., on-time delivery %, revenue/efficiency impact, scale)
- **Flagship case study** (problem, scope, actions, timeline, measurable outcomes + optional banner/screenshot)
- **Visual style or Brand Guide** (optional link/PDF/colors/fonts — or use a clean default and restyle in Pass 2)
- **Availability & contact links** (location/time zone overlap, email, LinkedIn, GitHub)

*(Users can also fill out [templates/portfolio-brief.example.md](./templates/portfolio-brief.example.md) for a one-shot build.)*

---

## 2. Build a Lightweight Static Portfolio (Pass 1: Structure)

Default to a **zero-dependency static site** unless the user specifically requests Next.js/React/Astro. Static sites deploy in seconds, load instantaneously for recruiters, never suffer dependency rot, and run comfortably on Vercel's free Hobby tier.

### Recommended File Structure
```text
portfolio/
├── index.html                        # Main portfolio page
├── resume.html                       # Clean web resume with print / Save-as-PDF CSS
├── styles.css                        # Responsive layout, CSS variables, light/dark themes
├── script.js                         # Theme toggle (localStorage) + subtle UI interactions
├── favicon.svg                       # Clean monogram SVG icon
├── vercel.json                       # Clean URLs, caching, and security headers
└── assets/
    ├── <flagship-case-study>.svg     # Crisp SVG visual or optimized webp/png banner
    └── <Full_Name>_Resume.pdf        # Downloadable PDF resume (synced with resume.html)
```

### Required Portfolio Sections
1. **Header & Navigation:** Wordmark/monogram, section links, **Resume** link (`/resume`), and optional Light/Dark toggle.
2. **Hero:** Clear positioning headline, 1–2 sentence value proposition, primary CTA (e.g., Contact / View Case Study), and secondary CTA (View / Download Resume).
3. **Proof Points / Metrics Strip:** 3–4 scannable quantified highlights.
4. **Flagship Case Study:** Role, scope, timeline, visual diagram/banner, execution highlights, and measurable outcomes.
5. **Approach / Core Capabilities:** How the user works (3–4 structured pillars) + tools/certifications.
6. **Experience Highlights:** Concise role timeline with impact bullets.
7. **Contact Band:** Availability (including preferred time zones) and direct links.

### Vercel Configuration
Copy [templates/vercel.json](./templates/vercel.json) into the project root so `/resume` works without `.html`, assets are cached, and standard security headers are enabled.

---

## 3. Deploy to Vercel Production & Ensure Public Access

1. **Create or link the Vercel project** (e.g., `<firstname-lastname>-portfolio`, framework `null` for static HTML).
2. **Upload files and deploy to `production`:**
   - **Via Vercel MCP:** Upload each file with `upload_file` and deploy with `create_deployment` (`target: "production"`).
   - **Via Vercel CLI:** Run `vercel --prod` from the portfolio directory.
3. **CRITICAL — Check Deployment Protection:**
   - New Vercel projects may enable SSO / Vercel Authentication across all deployments by default.
   - Ensure SSO/Authentication protection is set to **`preview`-only** (not `all` or `production`), and password protection is disabled, so recruiters and hiring managers can open the live `.vercel.app` URL without hitting a Vercel login screen.
   - See [references/vercel-deployment-checklist.md](./references/vercel-deployment-checklist.md) for full checks.

---

## 4. Verify Live in the Browser

After the deployment reaches `READY`, verify the live production URL using your agent's browser tool (e.g., Antigravity `browser` subagent, Playwright MCP, or Chrome DevTools MCP):
- Confirm the homepage loads publicly (`HTTP 200`, no Vercel login wall).
- Check both **desktop** (e.g., `1280×800`) and **mobile** layouts for overflow, contrast, or clipped text.
- Verify all SVGs/images render cleanly and the light/dark toggle works.
- Open `/resume` and test the direct PDF download link (`/assets/<Full_Name>_Resume.pdf`).

---

## 5. Iterative Polish (Pass 2: Brand & Pass 3: Positioning)

### Brand Guide Pass
If the user provides a Brand Guide (PDF, image, Google Drive link, or hex codes/fonts):
1. Extract the exact color tokens, typography pairing, and contrast rules.
2. Update CSS custom properties in `styles.css`, Google Fonts links in `index.html` and `resume.html`, and SVG fills so the entire site and resume feel cohesive.
3. Check text contrast (avoid low-contrast accent text on light backgrounds).
4. Redeploy to production and re-verify in the browser.

### Copy & Positioning Pass
Whenever the user refines their positioning, removes/changes a role keyword, or updates a metric:
1. Search **all** portfolio surfaces (`index.html`, `resume.html`, and the PDF resume source/file) for every occurrence of the old term.
2. Update all three surfaces together and regenerate the PDF so the website, web resume, and downloadable PDF never contradict each other.
3. Confirm **0 stale occurrences** remain, redeploy to production, and verify live.

---

## 6. Ongoing Maintenance

Support these follow-up workflows on request:
- **Pull live source files** from the latest Vercel deployment if local files were moved or cleaned up.
- **Add new case studies** or update experience/metrics across all 3 surfaces.
- **Connect a custom domain** (add domain to Vercel project and provide exact DNS `A` / `CNAME` records).
- **Roll back production** to a previous `READY` deployment if needed.

---

## 7. Final Output Summary

After completing a build or update, present a concise summary with:
- **Live URLs:** Portfolio homepage, `/resume`, and downloadable PDF link
- **What Changed:** Key sections, brand tokens, or copy updates applied
- **Verification Status:** Confirmation that production is publicly accessible (no login wall) and checked live
