<h1 align="center">SiteAudit</h1>

<p align="center">Automated GDPR & Mobile Compliance Scanner for Local Businesses</p>

<p align="center">
  <img alt="Status: MVP" src="https://img.shields.io/badge/status-MVP-3f3f46?style=flat-square">
  <img alt="Node.js 18+" src="https://img.shields.io/badge/node-%3E%3D18-3f3f46?style=flat-square&logo=node.js&logoColor=white">
  <img alt="Puppeteer" src="https://img.shields.io/badge/puppeteer-headless%20chrome-3f3f46?style=flat-square&logo=puppeteer&logoColor=white">
  <img alt="License: Proprietary" src="https://img.shields.io/badge/license-proprietary-3f3f46?style=flat-square">
</p>

<p align="center">
  <img alt="SiteAudit Screenshot" src="https://placehold.co/800x400/09090b/38bdf8?text=SiteAudit+UI+Preview" width="800">
</p>

---

## What it does

SiteAudit checks a local business website for three common EU compliance problems in one scan: Google Fonts loaded from Google's servers, missing privacy or terms pages, and no mobile viewport. Enter a URL, get a pass or risk verdict for each check, and print the result as a one-page PDF report to hand to the owner.

Most small business sites are built with page builders that fill in content with JavaScript, so a plain HTTP request often sees an empty page. SiteAudit loads every site in headless Chrome and waits for the network to go quiet, so it checks the page as a visitor sees it, including links and fonts added after load.

## Features

- **GDPR fonts check.** Flags any request to `fonts.googleapis.com` or `fonts.gstatic.com`, including fonts pulled in through CSS `@import` that never appear in the HTML.
- **Legal pages check.** Looks for a link labelled Privacy Policy, Privacybeleid, Terms of Service or Algemene Voorwaarden, in English and Dutch.
- **Mobile check.** Confirms the page has a `<meta name="viewport">` tag.
- **PDF reports.** One click opens the print dialog with a black-on-white report: scanned URL, date and time, results and a VibeCode Labs footer.
- **Focused interface.** A dark, single-screen UI with monospaced data and one clear verdict per check. No dashboards to learn.
- **Safe by default.** Blocks scans of internal network addresses, limits scans per visitor, and always shuts the browser down after each scan.

## How it works

```
Browser (Vanilla JS)  ──POST /api/scan──>  Express  ──>  Puppeteer (headless Chrome)
                                              │                    │
                                              │          renders the page, records
                                              │          every network request
                                              │                    │
                                              └──<── cheerio parses the rendered HTML
```

| Layer | Technology | Role |
| :---- | :--------- | :--- |
| Frontend | Vanilla HTML, CSS, JS | Single page in `public/`. No framework, no build step. |
| Server | Express | Serves the page and the `/api/scan` endpoint |
| Rendering | Puppeteer | Opens the site in headless Chrome with `waitUntil: 'networkidle2'` |
| Parsing | cheerio | Runs the checks on the fully rendered HTML |

### The checks

| Check | Marked as a risk when | Why it matters |
| :---- | :-------------------- | :------------- |
| **GDPR** | The page requests `fonts.googleapis.com` or `fonts.gstatic.com` | Each visitor's IP address is sent to Google without consent. German courts have fined site owners for this. |
| **Legal** | No link reads "Privacy Policy", "Privacybeleid", "Terms of Service" or "Algemene Voorwaarden" | A site that collects any personal data must publish a privacy policy. |
| **Mobile** | No `<meta name="viewport">` in `<head>` | The page renders zoomed out on phones, where most local searches happen. |

### API

```http
POST /api/scan
Content-Type: application/json

{ "url": "example.com" }
```

```json
{
  "url": "https://example.com/",
  "gdprRisk": false,
  "missingPrivacy": true,
  "missingViewport": false
}
```

| Status | Meaning |
| :----- | :------ |
| `400` | Invalid URL, or an internal network address |
| `429` | More than 5 scans per minute from one visitor |
| `502` | The site could not be loaded or timed out after 30 seconds |
| `503` | Two scans are already running, try again shortly |

## Quick start

Requires Node.js 18 or later.

```bash
git clone https://github.com/Qrdz0/SiteAudit.git
cd SiteAudit
npm install
node server.js
```

Open http://localhost:3000, enter a URL and click **Scan website**.

If `npm install` did not download Chrome (some npm setups block install scripts), install it once with:

```bash
npx puppeteer browsers install chrome-headless-shell
```

## Deployment (Render)

<a href="https://render.com/deploy?repo=https://github.com/Qrdz0/SiteAudit"><img src="https://render.com/images/deploy-to-render-button.svg" alt="Deploy to Render"></a>

1. In the Render dashboard, click **New > Web Service** and connect this repository.
2. Use these settings:

| Setting | Value |
| :------ | :---- |
| Runtime | Node |
| Build command | `npm install` |
| Start command | `node server.js` |

3. Deploy. Render sets `PORT` automatically and SiteAudit reads it.

Notes:

- The one-click button only works while the repository is public. For a private repository, use the manual steps above.
- On the free tier the service sleeps after 15 minutes of inactivity and takes about 50 seconds to wake up. Open it before a client demo.
- Each scan starts a full Chrome process. Use at least 512 MB of RAM.
- Render runs behind a proxy. Add `app.set('trust proxy', 1)` to `server.js` so the rate limit applies per visitor, not to everyone at once.

## Roadmap

- [ ] Check for broken links
- [ ] Scan for SEO meta tags
- [ ] Automated email reports
- [ ] Deploy public API

## Limitations

- Only the homepage is scanned.
- The legal check matches link text in English and Dutch only.
- A pass is not legal advice. SiteAudit flags common risks, it does not certify a site as GDPR compliant.

## License

Copyright (c) 2026 VibeCode Labs. All rights reserved. This code may not be copied or redistributed without explicit permission.

---

<p align="center">Built by VibeCode Labs · <a href="mailto:hello@vibecodelabs.be">hello@vibecodelabs.be</a></p>
