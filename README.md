# Darvis — setup guide

Darvis is a web app that installs on the Lenovo Tab like a normal app. It needs to be served over **HTTPS** (Chrome only allows the microphone on secure sites).

## 1. Get a Claude API key
1. Sign in at https://console.anthropic.com and add billing.
2. Create an API key just for Darvis.
3. Set a **monthly spend limit** on it (Settings → Limits) so costs can never surprise you.

## 2. Host the files (free, ~5 minutes)
Upload this whole folder (index.html, manifest.webmanifest, sw.js, both icons) to any static HTTPS host:

- **GitHub Pages:** new repo → upload the files → Settings → Pages → Deploy from branch `main` / root. URL looks like `https://<you>.github.io/darvis/`.
- **Cloudflare Pages / Netlify:** create a project and drag-drop the folder.

The API key is **not** in these files, so the site is safe to host publicly.

## 3. Install on the tablet
1. Open the URL in **Chrome** on the Lenovo Tab.
2. Menu ⋮ → **Add to Home screen** (or **Install app**).
3. Open Darvis from the home screen, tap to wake, and allow the microphone.
4. First run opens **Parent settings**: enter your son's name, the API key, and a 4–8 digit PIN.

## What the parent panel controls
- Child's name and age (Darvis adapts its language)
- Listening language (English, Arabic, Malayalam, Hindi) and Darvis's voice, speed, pitch
- Daily chat limit (default 60) and sleep mode hours (default 21:00–06:30)
- Daily routines/reminders
- Full conversation history for review (last 300 messages, stored on the tablet)

## Modes
Talk · Homework (hints, never answers) · Games · Crafts & Art (camera feedback on his work) · Routines (voice timers and reminders)

## Good to know
- Timers and reminders only ring while Darvis is open on screen. For must-not-miss alarms, use the tablet's Clock app.
- The key and PIN are stored in the tablet's browser storage. Fine for a 9-year-old, but use a dedicated key with a spend limit. For stronger protection, put the key behind a small proxy (e.g. a Cloudflare Worker) — an easy next step.
- Voice recognition uses Chrome's built-in speech service, which needs internet.
- Default model is `claude-haiku-5-5` (fast, low cost); change it in settings if needed.
