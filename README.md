# 🇩🇪 Sprechzeit — 90 Days to Spoken Fluency

A single-file web app with a complete 90-day speaking curriculum for a **B2 learner whose speaking lags behind**. Goal: confident spoken fluency in 3 months, **15 minutes a day**, speaking only.

## Use it

Open `index.html` in any browser — it works on mobile and desktop with no build step, no dependencies, no account.

- **Locally:** double-click `index.html`, or run `python3 -m http.server` and open `http://localhost:8000` (the built-in voice recorder needs `localhost` or HTTPS to access the mic; everything else works from a plain file).
- **On your phone:** enable GitHub Pages for this repo (Settings → Pages → deploy from branch) and open the URL. Add it to your home screen — it behaves like an app.

Progress is stored in your browser (localStorage). To use the app on several devices, open **☁️ Geräte-Sync** at the bottom of the page: create a sync code on one device and enter it on the other — progress *and* recordings then sync automatically (backed by a small Supabase project; the code is the only key to your data, so treat it like a password).

## How each day works

Every day gives you exactly three things:

1. **🎯 One task, max 15 minutes** — fully self-contained (question lists, phrase lists, and topics are included in the task, so you never spend your 15 minutes searching for material).
2. **✅ A pass/fail criterion** — measurable, e.g. *"no pause longer than 3 seconds"* or *"8 of 10 subordinate clauses with the verb at the end"*. You always know whether you did it right.
3. **🚫 A "not today" rule** — the specific time-waster to skip that day (grammar books, vocab apps, scripting, passive watching…).

If a day fails its criterion, repeat it tomorrow. The plan advances by completion, not by calendar — a bad day costs one day, never the plan.

## Why this path leads to spoken fluency

At B2 the bottleneck is **retrieval speed, not knowledge** — so there is zero "study" in the plan; every day is output. Four engines:

| Engine | What it does | Where |
|---|---|---|
| Automaticity drills | 4/3/2 repetitions, speed answers, shadowing — faster sentence assembly | ~3 days/week throughout |
| Record → transcribe → correct | You find and fix your own recurring errors (the only correction that sticks) | 7 sessions, one grammar target each |
| Real conversations | Unpredictability that solo practice can't fake | 12 sessions, weekly from day 33, 2×/week in month 3 |
| Benchmark recordings | Same topic on days 1, 28, 50, 89 — progress you can *hear* | 4 checkpoints |

The difficulty ratchets: allowed pauses shrink 3 s → 2 s, monologues grow 2 → 6 minutes, topics move everyday → abstract, partners go patient → native speed. The endpoint (day 89) is a concrete, testable definition of the goal: **5 unbroken minutes, no pause over 2 seconds, ≤2 errors per minute, C1-level structure — in one cold take.**

### Phases

| Phase | Days | Focus |
|---|---|---|
| 1 · Flow — kill the pause | 1–30 | Fillers out, pauses down, chunks in, first real conversation booked |
| 2 · Precision under pressure | 31–60 | Correct grammar at speed: Konjunktiv II, connectors, structured opinions, weekly real conversations |
| 3 · Spontaneity & real world | 61–90 | Native speed, debates, zero-prep conversations, C1 exam-style tasks, final benchmark |

## App features

- 15-minute countdown timer (beeps when time is up)
- Built-in voice recorder with playback and download (save your benchmark recordings!)
- Recordings persist on-device in IndexedDB
- ☁️ Cross-device sync of progress and recordings via a private sync code (Supabase-backed)
- Progress grid for all 90 days, done-count, and streak counter
- Works offline once loaded; dark mode follows your system setting
