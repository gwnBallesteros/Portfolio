# Gwen Ballesteros — Insurance Virtual Assistant (Portfolio)

A fast, professional portfolio for **Gwen Ballesteros**, inspired by the n8n.io visual style. It highlights U.S. carrier experience and a U.S. map with focus states (AK, NV, CA, TX, AZ, CO). Includes a secure contact form that emails **gballesteros.info@gmail.com** via Gmail SMTP (App Password).

## 1) One‑click deploy (Vercel)

1. Create a new GitHub repo and push these files.
2. Go to **Vercel → New Project → Import** your repo.
3. Add these **Environment Variables** (Project → Settings → Environment Variables):
   - `EMAIL_USER` = your Gmail address (e.g. `gballesteros.info@gmail.com`)
   - `EMAIL_PASS` = **App Password** generated in your Google Account
   - `EMAIL_TO`   = where to receive messages (e.g. `gballesteros.info@gmail.com`)
   - (optional) `EMAIL_FROM` = e.g. `Gwen Ballesteros Site <gballesteros.info@gmail.com>`
4. Deploy. Your contact form will POST to `/api/contact` and land in your inbox.

> App Passwords require 2‑Step Verification in your Google account. See Google’s steps: https://support.google.com/accounts/answer/185833

## 2) Local preview

```bash
npm i
npx vercel dev
# open http://localhost:3000
```

## 3) Swap / extend carrier logos

Logos are hot‑linked from Wikimedia for convenience. Replace any `<img>` `src` under the **Carriers** section with your own files (e.g. `/public/logos/travelers.svg`).

> Note: Logos are trademarks of their respective owners and are shown for identification only.

## 4) Security & anti‑spam

- Serverless function uses a **Gmail App Password** (not your normal password).
- Front‑end includes a hidden **honeypot** input and length checks.
- Vercel automatically handles TLS (HTTPS).

## 5) Netlify alternative (optional)

If you prefer Netlify Functions:

- Move `api/contact.js` to `netlify/functions/contact.js`
- Install `nodemailer` in your build
- Add env vars in Netlify site settings
- Update the form `fetch('/.netlify/functions/contact', …)`

## 6) Attribution

- UI inspired by n8n (https://n8n.io/).
- D3 + TopoJSON and `us-atlas` for the U.S. map.
- Carrier marks belong to their owners; this site displays them only for identification.

