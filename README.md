# Croper — Flipkart & Amazon Label Cropper

Crop, manage, and process Flipkart and Amazon shipping labels instantly,
with inventory tracking and secure data sharing.

**Live:** https://croper-multiplatform.vercel.app/

## Features

- Crop Flipkart and Amazon shipping-label PDFs in the browser
  (PDF.js for reading, pdf-lib for producing the cropped output)
- Inventory tracking alongside label processing
- User accounts and data sync (Firebase)
- Dark mode with the choice remembered between visits
- Drag-to-reorder lists (SortableJS)
- Privacy policy and terms pages included

## Tech stack

- Plain HTML, CSS and JavaScript for the app (`index.html`, `styles.css`,
  `app_final.js`, `auth.js`) — no build step
- A small serverless endpoint in `api/` for transfer emails
  (nodemailer + firebase-admin, deployed on Vercel)
- PDF.js and pdf-lib loaded from CDN for client-side PDF handling

## Run it locally

```bash
git clone https://github.com/Tirthkapatel/Croper.git
cd Croper
# serve the folder with any static server, for example:
python3 -m http.server 8000
```

The `api/` endpoint runs on Vercel and needs its own environment
variables (mail and Firebase credentials) — keep real values in the
Vercel project settings, never in this repository.

## Project structure

```
index.html    App page
styles.css    Styles (light + dark themes)
app_final.js  Label cropping and inventory logic
auth.js       Sign-in and account handling
api/          Serverless endpoint (transfer emails)
privacy.html  Privacy policy
terms.html    Terms of use
vercel.json   Vercel configuration (clean URLs)
```

Made by Tirth Kapatel.
