<h1 align="center">SiteAudit</h1>

<p align="center">Automated GDPR & Mobile Compliance Risk Scanner for local businesses</p>

<p align="center">
  <img alt="Node.js 18+" src="https://img.shields.io/badge/node-%3E%3D18-3f3f46?style=flat-square&logo=node.js&logoColor=white">
  <img alt="Puppeteer" src="https://img.shields.io/badge/puppeteer-headless%20chrome-3f3f46?style=flat-square&logo=puppeteer&logoColor=white">
  <img alt="License: Proprietary" src="https://img.shields.io/badge/license-proprietary-3f3f46?style=flat-square">
</p>

<p align="center"><img src="docs/scan-pass.png" alt="SiteAudit showing a scan where all three checks pass" width="800"></p>

---

SiteAudit is an automated GDPR & mobile compliance risk scanner. It loads a website in headless Chrome and checks it for three common EU compliance risks: Google Fonts tracking, missing legal pages and no mobile viewport. VibeCode Labs uses it to give local business owners a printed health check in under a minute, showing exactly what to fix on their site.

> SiteAudit flags common risks. It does not certify that a site is GDPR compliant, and a clean scan is not legal advice. Cookies, analytics, forms and data processing are not checked.

## Features

- **GDPR check.** Flags any request to `fonts.googleapis.com` or `fonts.gstatic.com`, which sends each visitor's IP address to Google.
- **Legal check.** Looks for a Privacy Policy, Privacybeleid, Terms of Service or Algemene Voorwaarden link.
- **Mobile check.** Confirms the page has a `<meta name="viewport">` tag.
- **Printable report.** The **Download PDF report** button opens the browser's print dialog with a black-on-white layout (URL, scan time, results), so it can be saved as PDF and handed to the owner.
- **No legal certification.** Every check flags a risk to look at. A passing scan does not mean the site is GDPR compliant.
- **Headless Chrome scraping.** Puppeteer renders the page like a real browser, so links and fonts added by JavaScript are checked too.
- **Abuse limits.** Rejects private, loopback and cloud metadata addresses (SSRF guard), rate-limits scans per IP and caps how many run at once.

## How it works

| Step | What happens |
| :--- | :----------- |
| **1. Enter URL** | The page posts the URL to `POST /api/scan`. The server rejects anything that isn't a public `http(s)` address. |
| **2. Headless scan** | Puppeteer launches headless Chrome with a normal Chrome User-Agent, opens the page with `waitUntil: 'domcontentloaded'` (30 s limit), then waits up to 5 s more for JavaScript to finish. Every network request is logged, so Google Fonts loaded from CSS are caught too. |
| **3. Get report** | cheerio parses the rendered HTML and runs the three checks, then Chrome is always closed. Bot-challenge pages and timeouts return an error instead of a false result. |

<p align="center"><img src="docs/scan-risk.png" alt="SiteAudit flagging a missing privacy policy link" width="800"></p>

## Local setup

Requires Node.js 18 or later.

```bash
git clone https://github.com/Qrdz0/SiteAudit.git
cd SiteAudit
npm install
node server.js
```

Open http://localhost:3000, paste a URL and click **Scan website**.

If `npm install` did not download Chrome, install it once:

```bash
npx puppeteer browsers install chrome-headless-shell
```

Sites behind heavy bot protection, such as Cloudflare challenges, may refuse the scan. SiteAudit reports that as an error instead of a false result.

## Deployment

SiteAudit runs a real Chrome process, so it needs a Node.js server, not static hosting like GitHub Pages. Any Linux VPS or a Node host that allows Puppeteer works.

```bash
npm ci --omit=dev
npx puppeteer browsers install chrome-headless-shell
PORT=3000 node server.js
```

- **Port.** Set `PORT`; it defaults to `3000`.
- **Process manager.** Run it under `systemd` or `pm2` so it restarts after a crash or reboot.
- **HTTPS.** Put it behind a reverse proxy such as Caddy or nginx. Behind a proxy, every request shares the proxy's IP, so the per-IP rate limit needs Express `trust proxy` set before it works per visitor.
- **Memory.** Each scan starts its own Chrome. Budget a few hundred MB of RAM per concurrent scan.
- **Linux libraries.** On a minimal Debian or Ubuntu image Chrome may need extra system packages. See the [Puppeteer troubleshooting guide](https://pptr.dev/troubleshooting).

## Roadmap

- [ ] Automated email reports (`mailer.js` is a draft and not wired up yet)
- [ ] SEO checks
- [ ] Broken link scanner

## License

Copyright (c) 2026 VibeCode Labs. All rights reserved. This code may not be copied or redistributed without explicit permission.
