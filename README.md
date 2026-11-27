# English Spin

A 40-day English practice web app. Open it, tap **Spin**, get a random topic, prep for 10 minutes, record yourself explaining it in 3–5 minutes. Built as the daily practice engine for someone preparing to take English-medium training and seminar work.

**Live:** deploy via Vercel (see below) → `https://learn-eng.vercel.app` (or your own subdomain)
**Repo:** [github.com/vvvvvivekkk/learn-ENG](https://github.com/vvvvvivekkk/learn-ENG)

---

## Why this exists

Reading English, writing English, understanding English — these come fast. What takes long is *speaking* English fluently, without filler words, on any topic, in front of people. The only known fix is daily spoken practice on a wide range of topics. This app forces that.

Rules of the engine:
1. A topic you didn't choose (so you can't dodge the hard ones).
2. A 10-minute prep timer (short enough to simulate real teaching prep).
3. A video recording (so you can watch yourself back — the single biggest lever in public-speaking improvement).
4. No topic ever repeats until you reset.

---

## Features

### Spinner tab
- **200 topics** across six categories:
  - 70 AI & tech (your home turf)
  - 35 daily life (personal, relatable)
  - 30 opinion / debate (practise taking a stance)
  - 25 travel & culture
  - 20 science & general knowledge
  - 20 career & business
- **No-repeat guarantee** — your history is saved in the browser. Once you mark a topic done, it never shows again until you reset.
- **10-minute prep timer** with a visual progress ring, pause/resume, and reset.
- **In-browser video recording** using the browser's camera and mic. Download each video to your device.
- **Session stats** — see how many of the 200 topics you've practised.

### Daily Talk tab
Ten real-world conversational scenarios, each with a complete dialogue and five "phrases to steal":
- Ordering coffee, small talk, scheduling, asking favours, declining invitations, complaining, agreeing / disagreeing, phone calls, checking in on a friend, ending a conversation politely.

### Trip Phrases tab
Ten travel scenarios with dialogue and phrases:
- Airport check-in, immigration, hotel check-in, restaurant ordering, asking directions, public transport, shopping / bargaining, lost items, making friends while travelling, hotel checkout.

### Meeting People tab
Three self-introduction templates (casual, professional, student), icebreaker questions that actually work, follow-up questions that keep conversations going, polite exits, and the common mistakes to avoid.

### Vocabulary tab
Six categories of everyday English words and phrases, each with meaning and example sentence:
- **Phrasal verbs** (50) — "figure out", "put up with", "run into"
- **Idioms** (30) — "break the ice", "cost an arm and a leg"
- **Better than basic** (20) — alternatives to "good", "bad", "very big", "very happy"
- **Connectors** (15) — "by the way", "having said that", "come to think of it"
- **Feelings** (15) — "swamped", "torn", "pumped", "underwhelmed"
- **Opinions** (15) — "if you ask me", "I'm on the fence", "let me play devil's advocate"

---

## How to use it (the actual plan)

A suggested 40-day pattern for the spinner:
- **Days 1–10:** 3 topics a day. Prefer the easier categories (Daily Life, Travel) to warm up.
- **Days 11–25:** 5 topics a day. Mix in Opinion and AI.
- **Days 26–40:** 5 topics a day, but rewatch the earlier videos and notice your own progress.

Reference tabs (Daily Talk, Trip, People, Vocab) are not meant to be read front-to-back. Treat them as a lookup — when a specific real-life situation comes up, open that tab the night before.

---

## Tech

- Plain HTML + CSS + vanilla JavaScript — no framework, no build step, no package.json.
- `MediaRecorder` API for video recording in the browser.
- `localStorage` for persisting history and progress across visits.
- Works offline after the first page load.
- Single file: `index.html` is the whole app.

---

## Run it locally

Open `index.html` directly in a browser, or serve it statically:

```bash
# any of these work
python3 -m http.server 8000
npx serve .
php -S localhost:8000
```

Then open http://localhost:8000.

**Note on camera/mic:** browsers only allow `MediaRecorder` on `https://` URLs or on `localhost`. Opening the file via `file://` will block recording. Use a local server (as above) or deploy to Vercel.

---

## Deploy to Vercel

### Dashboard (recommended, one-time setup)

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Pick `vvvvvivekkk/learn-ENG` from the list and click **Import**.
3. **Framework Preset:** Other. Leave Build Command and Output Directory empty. Vercel auto-detects the root `index.html`.
4. Click **Deploy**.

In about 30 seconds you'll have a live URL with HTTPS (which the camera/mic APIs need). Every `git push` to `main` auto-deploys from there — no further setup.

### Vercel CLI

```bash
npm i -g vercel
vercel login
vercel --prod
```

### Custom domain

Once deployed, add a custom domain under **Settings → Domains** in the Vercel project. A subdomain of something you already own (e.g. `english.varavox.in`) works well.

### Add it to your phone's home screen

After deploying:
- **Chrome on Android:** menu → "Add to Home screen"
- **Safari on iPhone:** share button → "Add to Home Screen"

The app will launch full-screen like a native app.

---

## Project structure

```
learn-ENG/
├── index.html      # the whole app — HTML, CSS, JS, all content
├── vercel.json     # Vercel config (clean URLs, security headers, cache)
└── README.md       # this file
```

---

## What it does not do (yet)

- Videos are not uploaded anywhere — they stay in browser memory until you download them. If you don't download, closing the tab loses them.
- No cloud sync of progress — if you clear browser data or use a different device, your history is gone.
- No difficulty levels — all 200 topics are drawn from the same pool.
- No text-note area for prep outlines (you can use a separate note app for now).

Possible next versions:
1. Save prep notes alongside each topic.
2. Difficulty tags (easy / medium / hard).
3. Export of history as a text file or JSON.
4. A daily-goal setter ("5 topics today").
5. IndexedDB storage for keeping a handful of recent videos in-app.

---

## Credits

Built with Claude. The 200 topics, the ten daily dialogues, the ten trip scenarios, the meeting-people templates, and the vocabulary bank were all composed for this app — not scraped or reused.

---

## Licence

MIT. Fork it, change it, share it, use it in your own teaching work.
