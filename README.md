# Premium Property – Free Valuation Landing Page

Static landing page (plain HTML/CSS/JS, no build step).

```
index.html      the page
images/         all page images
vercel.json     caching + security headers
```

## Before going live
- In `index.html`, set `LEAD_ENDPOINT` to your Google Apps Script web app URL (search for `PASTE_YOUR_WEB_APP_URL_HERE`).
- Replace the placeholder privacy note under the form with your real privacy policy link.
- Optional: in the Google Ads tracking code (`CONV` near the bottom) add your form and email conversion labels.

## Deploy
1. Push this folder to a GitHub repository.
2. In Vercel: Add New → Project → import the repo.
3. Framework Preset: **Other**. Leave Build Command and Output Directory empty.
4. Deploy. Add your custom domain under Project → Settings → Domains.
