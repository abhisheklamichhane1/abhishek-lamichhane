# Abhishek Lamichhane — React Portfolio

This is a React + Vite migration of the existing portfolio. It is designed to be copied into the **existing GitHub repository**, not published as a separate repository.

## Features
- React component-based portfolio UI and responsive navigation.
- Original image assets retained under `public/assets`.
- React mini-games: Reflex Rush, Memory Grid and Number Hacker.
- Music Lounge with rotating local portfolio images and optional YouTube embed.
- EmailJS contact form (existing service/template/public-key integration retained).
- Optional Google AdSense slot, disabled until the site is approved and real IDs are configured.
- Existing `/projects/` and `/experience/` static sections are retained under `public/`.

## EmailJS integration — preserved
The contact form uses `@emailjs/browser` and the existing configuration:
- Public key: `m_3YRTAtXsibgsNbw`
- Service ID: `service_rriftxe`
- Template ID: `template_xsfzlau`
- Form fields: `name`, `email`, `phone`, `message`

The values are in `.env.local` for local development. `.env.local` is ignored by Git. The public key is intended for browser use; configure EmailJS allowed domains / reCAPTCHA or rate controls in your EmailJS dashboard to reduce abuse. Make sure your EmailJS template uses the matching variables `{{name}}`, `{{email}}`, `{{phone}}`, and `{{message}}`.

## Run locally
Requires Node.js 18+.

```bash
npm install
npm run dev
```
Open the local URL printed by Vite (usually `http://localhost:5173`).

## Build for deployment
```bash
npm run build
npm run preview
```
Vite outputs the production website to `dist/`.

## Google AdSense
AdSense is optional and disabled by default. After Google approves your domain and you create an ad unit, set these variables in `.env.local` (and in your hosting provider's environment-variable settings):
- `VITE_ADSENSE_ENABLED=true`
- `VITE_ADSENSE_CLIENT=ca-pub-your-publisher-id`
- `VITE_ADSENSE_SLOT=your-ad-unit-id`

Do not enable with placeholder IDs. Ad display is subject to Google's site approval and policy requirements.

## Add this to your existing GitHub project

Repository: https://github.com/abhisheklamichhane1

1. Back up or commit your current working tree first.
2. Download and extract this ZIP.
3. Copy the **contents** of the `abhishek-lamichhane-react` folder into the root of your existing repository. Do not copy the outer folder as a nested folder.
4. Keep your existing `.git` directory untouched. If asked to overwrite `index.html`, `assets`, or other old files, this React build is intended to replace the old static homepage while preserving the copied assets.
5. In Terminal, `cd` into your existing repository folder and run:

```bash
npm install
npm run dev
```

6. Test the site and contact form. Then build:

```bash
npm run build
```

7. Commit and push:

```bash
git add .
git commit -m "Migrate portfolio to React and add interactive experiences"
git push origin main
```

If your default branch is not `main`, use the branch name shown by `git branch --show-current`.

### Important deployment note
If GitHub Pages currently publishes from the repository root, update the deployment workflow to publish Vite's `dist/` output. If you use a GitHub Actions Pages workflow, it should run `npm ci` (or `npm install` if no lockfile), `npm run build`, then upload `dist/` as the Pages artifact. The `base: './'` setting in `vite.config.js` supports relative asset paths for this deployment style.
