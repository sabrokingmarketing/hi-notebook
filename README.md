# The HiNoterBook website

A complete static website (plain HTML, CSS and JavaScript). There is **no build step**, so Vercel serves the files exactly as they are. One small server function (`api/pre-order.js`) sends the pre-order emails.

## Deploying on Vercel (for the team)

1. In Vercel, choose **Add New → Project** and import `sabrokingmarketing/hi-notebook`.
2. **Framework Preset:** `Other`.
3. **Build Command:** leave empty. **Output Directory:** leave empty (the site is in the repository root). **Install Command:** leave empty.
4. **Environment variable:** `RESEND_API_KEY` (your Resend API key) for Production. It powers the pre-order emails. Without it the site still works, and customers get a WhatsApp/email fallback instead.
5. Deploy.

## Pre-order emails (Resend)

`api/pre-order.js` runs on Vercel when someone sends the pre-order form. It:
- emails the full order to **info@survivalguide.co.za** (reply goes straight to the customer), and
- emails the customer a branded thank-you with what they'll get and what happens next (replies go to info@survivalguide.co.za).

Emails are sent from **orders@hinoterbook.co.za**, so the domain `hinoterbook.co.za` must be verified in Resend (Resend → Domains). To change the addresses, edit the top of `api/pre-order.js`.

`index.html` is the homepage and `404.html` is shown automatically for missing pages.
`.vercelignore` keeps the source and project files (`_src`, `.claude`, `CLAUDE.md`, this README) off the live site.

## Editing the text, prices and contact details

All business text, prices, contact details and the to-do list live in **`_src/content.py`**.
After editing it, rebuild the pages (needs Python 3, nothing to install):

```
python3 _src/build.py
```

Then commit and push. Vercel redeploys automatically.

Layout, colours and behaviour live in `assets/css/site.css` and `assets/js/site.js`.

## Still to fill in before going live

See the `TODO` list at the bottom of `_src/content.py`. Most important: the real **WhatsApp number, phone number and email**.
Until those are filled in, pre-orders and questions cannot reach the team.

## Search (SEO)

- Live address: **https://thehinoterbook.com** (set as `DOMAIN` in `_src/content.py`). Every page points Google to this address. Page addresses are clean: `/features`, `/pricing`, `/pre-order` (Vercel `cleanUrls` in `vercel.json`).
- Each page's search title (50–60 characters) and description (140–160 characters) live in the `SEO` list in `_src/content.py`.
- `vercel.json` sends www and the old hinoterbook.co.za addresses to https://thehinoterbook.com, hides *.vercel.app preview addresses from Google, and adds security headers.
- Share images: one per page in `assets/og/` (1200×630).
- Full details, the keyword map and the owner's checklist are in **SEO.md**.
