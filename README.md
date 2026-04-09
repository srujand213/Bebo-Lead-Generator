# Bebo — Brand Partnership Lead Generator

A minimalist, AI-powered lead generation tool for brand partnerships. Built with vanilla HTML/CSS/JS. No frameworks, no build step. Host anywhere in seconds.

![Bebo screenshot](./preview.png)

---

## What it does

Bebo searches across multiple sources — LinkedIn, Crunchbase, company team pages, conference speaker lists, press releases, and more — to surface real decision-makers for your brand partnership outreach.

**Roles supported:**
- Partnerships (Head of Partnerships, Brand Partnerships Manager, VP of Partnerships…)
- Growth & Marketing (CMO, Growth Manager, Influencer Marketing Manager…)
- HR & People (Head of HR, CPO, People & Culture Lead, Talent Acquisition…)
- Business Development (BD Manager, Head of BD, Account Executive…)

**For each lead you get:**
- Full name + exact title
- Company + domain
- LinkedIn profile URL
- Guessed/discovered work email + confidence level
- Source where they were found
- One-line brief on why they're a good fit

**Export options:** CSV download, copy all emails, copy all LinkedIns.

---

## Quickstart

### 1. Clone the repo

```bash
git clone https://github.com/YOUR_USERNAME/bebo-lead-generator.git
cd bebo-lead-generator
```

### 2. Add your Anthropic API key

Open `index.html` and find this line near the bottom of the `<script>` block:

```js
const ANTHROPIC_API_KEY = ""; /* ← paste your key here */
```

Paste your key from [console.anthropic.com](https://console.anthropic.com).

> **Important:** For production, never expose your API key in client-side code. Use a serverless proxy (see below).

### 3. Open locally

```bash
open index.html
# or just double-click it
```

---

## Deploy to Vercel (recommended)

### Option A — Vercel CLI

```bash
npm i -g vercel
vercel
```

Follow the prompts. Done — you'll get a live URL.

### Option B — Vercel dashboard

1. Push this repo to GitHub
2. Go to [vercel.com/new](https://vercel.com/new)
3. Import your GitHub repo
4. Click **Deploy** — no build config needed (it's a static site)

### Protecting your API key in production

For a production deployment, move the API call to a Vercel Edge Function so your key stays server-side:

Create `/api/search.js`:

```js
export default async function handler(req, res) {
  const response = await fetch("https://api.anthropic.com/v1/messages", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "x-api-key": process.env.ANTHROPIC_API_KEY,
      "anthropic-version": "2023-06-01"
    },
    body: JSON.stringify(req.body)
  });
  const data = await response.json();
  res.json(data);
}
```

Then in `index.html` change the fetch URL from `https://api.anthropic.com/v1/messages` to `/api/search`.

Set `ANTHROPIC_API_KEY` in **Vercel → Project Settings → Environment Variables**.

---

## Deploy to GitHub Pages

1. Go to your repo → **Settings → Pages**
2. Set source to **main branch / root**
3. Your site is live at `https://YOUR_USERNAME.github.io/bebo-lead-generator`

---

## Stack

| Layer | Choice |
|---|---|
| Frontend | Vanilla HTML + CSS + JS |
| Font | Cormorant Garamond (Google Fonts) |
| AI | Claude claude-sonnet-4-20250514 via Anthropic API |
| Search | Anthropic web_search tool |
| Hosting | Vercel / GitHub Pages / anywhere static |

---

## Notes on email accuracy

Emails are either directly discovered or inferred from company domain patterns. Always verify with:
- [Hunter.io](https://hunter.io)
- [Apollo.io](https://apollo.io)
- [RocketReach](https://rocketreach.co)

---

## License

MIT — do whatever you want with it.
