# learn-ENG

**English Spin — a 40-day practice app.** A topic spinner, 10-minute prep timer, in-browser video recording, and a reference library for daily conversations, trip phrases, meeting people, and everyday vocabulary.

Built as a single self-contained `index.html` — no build step, no dependencies.

## What's in it

- **Spinner** — 200 unique topics (70 AI/tech, 35 daily life, 30 opinion, 25 travel, 20 science, 20 career). No repeats until you reset.
- **10-min prep timer** with pause and reset.
- **Video recorder** — uses the browser's camera/mic. Download the file after each session.
- **Daily Talk** — 10 full dialogues for everyday situations.
- **Trip Phrases** — 10 travel scenarios with phrases to steal.
- **Meeting People** — self-intro templates, icebreakers, follow-ups, exits.
- **Vocabulary** — 50 phrasal verbs, 30 idioms, word swaps, connectors, feelings, opinion phrases.

All progress is saved in your browser (`localStorage`). Works offline after the first load.

## Local preview

Open `index.html` directly in a browser, or run a quick static server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deploy to Vercel

### One-time setup (via Vercel dashboard — easiest)

1. Go to [vercel.com/new](https://vercel.com/new) and sign in with GitHub.
2. Click **Import Project** and pick `vvvvvivekkk/learn-ENG`.
3. Framework Preset: **Other**. Build command: leave empty. Output directory: `.` (or leave empty — Vercel auto-detects the root `index.html`).
4. Click **Deploy**. You'll get a live URL in about 30 seconds.

After that, every `git push` to `main` auto-deploys. No further setup needed.

### Or via Vercel CLI

```bash
npm i -g vercel
vercel login
vercel --prod
```

## Tech

- Plain HTML + CSS + vanilla JavaScript.
- `MediaRecorder` API for video recording.
- `localStorage` for progress.
- No frameworks, no bundlers, no external assets.
