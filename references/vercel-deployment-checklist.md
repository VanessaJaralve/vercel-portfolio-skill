# Vercel Portfolio Deployment & QA Checklist

Use this checklist whenever deploying or updating a portfolio on Vercel.

---

## 1. Pre-Deploy Checks
- [ ] `index.html`, `resume.html`, `styles.css`, `script.js`, `favicon.svg`, and `vercel.json` are present.
- [ ] `vercel.json` has `"cleanUrls": true` so `/resume` loads without `.html`.
- [ ] Downloadable PDF resume is in `assets/` and linked from both `index.html` and `resume.html`.
- [ ] Open Graph metadata (`og:title`, `og:description`, `og:type`, `og:image`) is set in `index.html` so LinkedIn/Slack link previews look sharp.
- [ ] No personal secrets, API keys, or private phone numbers/addresses are hardcoded.

---

## 2. Public Access (Most Common Vercel Gotcha)
By default, some Vercel teams enable **Vercel Authentication / SSO Protection** on new projects.
- [ ] Set **SSO / Vercel Authentication Protection** to **`preview`-only** (or disabled) — **never** `all` or `production`.
- [ ] Confirm **Password Protection** is **disabled**.
- [ ] Open the production `.vercel.app` URL in a **private/incognito window** (or via browser automation without Vercel cookies) to confirm it returns `HTTP 200` with no login screen.

---

## 3. Live Browser QA
- [ ] **Desktop view (~1280×800):** Hero, metrics strip, case study banner, and navigation align cleanly.
- [ ] **Mobile view (~390×844):** No horizontal scroll, readable font sizes, stacked cards and buttons.
- [ ] **Contrast & Brand Check:** All text is legible against its background (especially accent buttons and dark bands).
- [ ] **Theme Toggle (if included):** Switching between Light and Dark mode updates colors cleanly and persists on reload.
- [ ] **Links & Downloads:**
  - `/resume` loads cleanly and formats well in Print / Save as PDF.
  - `/assets/<Name>_Resume.pdf` opens/downloads cleanly.
  - External links (LinkedIn, email `mailto:`) work properly.

---

## 4. 3-Surface Copy Sync Check
Whenever you update your headline, metrics, time zone, or role terminology:
- [ ] Updated in `index.html`
- [ ] Updated in `resume.html`
- [ ] Regenerated / updated in `assets/<Name>_Resume.pdf`
- [ ] Verified 0 leftover occurrences of replaced terms across all files

---

## 5. Connecting a Custom Domain (Optional)
1. In Vercel Project Settings → **Domains** (or via Vercel MCP `add_project_domain`), add `yourdomain.com` and `www.yourdomain.com`.
2. Add the DNS records Vercel provides at your domain registrar:
   - Apex domain (`@`): `A` record pointing to Vercel's IP (typically `76.76.21.21` or the IP shown in your Vercel dashboard).
   - `www` subdomain: `CNAME` pointing to `cname.vercel-dns.com`.
3. Wait for SSL certificate issuance (usually a few minutes) and verify `https://yourdomain.com` loads over HTTPS.
