# O(10) Digest

> A **single-file, zero-deployment daily learning reader** built to run **locally and effectively right on your phone** (and laptop) — no cloud backend, no hosting, no subscriptions, and no external CDN dependencies.

![Single File](https://img.shields.io/badge/architecture-single%20HTML%20file-blue)
![Zero Backend](https://img.shields.io/badge/backend-none%20%28localStorage%29-success)
![Zero Cost](https://img.shields.io/badge/cost-%240%20free%20tier-brightgreen)
![License: MIT](https://img.shields.io/badge/license-MIT-lightgrey)

---

## Why I Built This

Most reading and learning apps force a trade-off: either pay for a hosted subscription, maintain a backend server, or wrestle with flaky mobile web apps that break without reliable internet.

I wanted something genuinely simple that **works locally and effectively on my phone** every day:
- **Open one file, read anywhere:** All HTML, CSS, JavaScript, and SVG icons live inside [`o10_digest.html`](./o10_digest.html). Once a digest is generated, it stays cached in `localStorage` and opens cleanly offline.
- **Built for thumbs and commutes:** Bottom navigation bar, safe-area padding, tap-friendly inline dictionary **bottom sheet**, collapsible Hinglish summaries, Focus Mode, a 10-minute timer, and built-in offline text-to-speech (`window.speechSynthesis`) for hands-free listening.
- **Zero deployment, zero maintenance:** No Vercel, no Firebase, no database migrations, no cron servers — just a lightweight file you own completely.
- **100% free stack:** Uses the Google AI Studio free tier (`gemini-3.5-flash-lite`) and the public Hacker News Algolia API (no API key or billing required).

---

## The Daily 10 + 10 Routine (20 min/day)

| Slot | Duration | Focus | Source |
| :--- | :---: | :--- | :--- |
| **Morning** | 10 min | Tech Current Affairs (~1,000 words): AI, systems, dev tools, engineering blogs | Live **Hacker News** front-page API + **Gemini** Structured JSON *(optional Google Search grounding toggle in Settings)* |
| **Evening** | 10 min | Deep Learning essay + 4 conceptual MCQs with Hinglish explanations | **Gemini** Structured JSON Output |

### Evening Weekly Rotation

| Day | Track | What It Covers |
| :--- | :--- | :--- |
| **Mon** | DSA Intuition & Trade-offs | Invariants, amortized analysis, cache behavior, real-world analogies |
| **Tue** | CP Patterns & Mindset | Binary search on answer, DP state design, greedy proofs, spotting reductions |
| **Wed** | Core CS (OS / DBMS / CN) | MVCC, WAL, virtual memory, TCP congestion control, B+ trees, epoll, TLS |
| **Thu** | Tech Interview Communication | Clarifying ambiguity, thinking aloud, trade-off articulation, recovery tactics |
| **Fri** | Networking, Outreach & Stories | Cold messages that get replies, coffee chats, crisp STAR behavioral stories |
| **Sat** | Engineering Case Study | Real production architectures, migrations, and postmortem heuristics |
| **Sun** | Weekly Revision | Connects tough recent topics and saved vocabulary from your own history |

---

## Architecture

Everything runs client-side inside one file (`o10_digest.html`) with zero external CSS/JS/font CDNs:

```mermaid
flowchart LR
    Phone["Phone / Laptop Browser\n(o10_digest.html)"]
    HN["Hacker News Algolia API\n(Public, No Key)"]
    Gemini["Gemini REST API\n(gemini-3.5-flash-lite)"]
    Store[("localStorage\n(Articles, Vocab, Notes, Streak)")]
    TTS["window.speechSynthesis\n(Offline Audio)"]

    Phone -->|"Morning headlines"| HN
    HN -->|"Live stories"| Phone
    Phone -->|"Direct fetch (Structured JSON)"| Gemini
    Gemini -->|"Article + Vocab + Quiz"| Phone
    Phone <-->|"Read / Write Offline"| Store
    Phone -->|"Hands-free playback"| TTS
```

### Article Structure (Consistent Schema)
Every generated digest renders with:
- **Pre-Read TL;DR Card ("What You'll Get"):** `tldr_en`, 1-line `tldr_hinglish` hook, and a `why_it_matters_tag` (e.g., `#InterviewTalkingPoint`, `#CPIntuition`, `#TechAwareness`).
- **4–5 Deep Sections:** Clean prose (`content_en`) paired with a collapsible **"Samjho easily (Hinglish)"** breakdown (`hinglish_summary`).
- **6–10 Inline Vocabulary Words:** Highlighted directly inside the article prose with English meaning, Hinglish meaning, and an interview/networking usage example.
- **"Use This in Real Life" Closing Box:** Copyable 1-sentence `interview_punchline`.
- **4 Recall MCQs (Evening Slot):** Prompted at the start of the next Evening session with instant Hinglish feedback (and a **Skip for now** option).

---

## Features

### Reading & Learning UX
- **Evening Quiz Gate:** Unlocks today's Evening read after quick recall on yesterday's 4 MCQs (or skip anytime).
- **Interactive Inline Dictionary:** Hover/click on laptop or **tap on mobile** (opens a native-feeling bottom sheet) to see meanings and hit **Save Word**.
- **Expandable Vocabulary Glossary:** Quick end-of-article list of all highlighted words.
- **Hinglish Breakdown Toggle:** Collapsed by default so you practice reading English first, then tap to verify intuition.
- **Low-Friction Calibration:** **Regenerate** if a topic doesn't click; 1-tap **Easy / Good / Tough** rating logs your streak and tunes future prompt depth.

### Phone-First Reader Comfort
- **Font Size Controls:** `A-` / `A+` (14px–26px, persisted).
- **Three Reading Themes:** **Light**, **Sepia**, and **Dark**.
- **10:00 Countdown Timer:** Start, pause, reset, and gentle offline Web Audio chime on completion.
- **Scroll Progress Bar** & **Distraction-Free Focus Mode** (hides chrome and navigation while reading).
- **Offline Audio Mode (TTS):** Play, pause, stop, and speed toggle (`0.9x` – `1.4x`) using the browser's built-in speech engine.
- **Section Bookmarks & 1-Line Notes:** Searchable inside the **Word Bank & Notes** tab with jump-to-article links.

### Resilient Model Setup
- Defaults to **`gemini-3.5-flash-lite`** (auto-migrates older saved `gemini-2.5-*` model selections on load).
- Includes a **Fetch Models** button in **Settings** (`GET /v1beta/models`) that loads the live list of `generateContent`-capable models supported by your API key — so the app stays usable even as Google updates model names.

---

## Quick Start

### 1. Get a Free Gemini API Key
1. Open [Google AI Studio](https://aistudio.google.com/).
2. Create an API key (no billing card required for the free tier).
3. Keep it private — paste it only into the app's **Settings** tab on your device.

### 2. Run on Phone (Recommended Daily Workflow)

**Android (Chrome / Brave):**
1. Transfer [`o10_digest.html`](./o10_digest.html) to your phone (USB, Quick Share, Drive download, or Telegram Saved Messages).
2. Open the file from your **Files** app with **Chrome** (or Brave).
3. Go to **Settings**, paste your Gemini API key, click **Save**, then **Test Connection**.
4. Bookmark the page in Chrome for one-tap daily access.

**iPhone / iPad (iOS):**
1. Save [`o10_digest.html`](./o10_digest.html) into the **Files** app.
2. Note: iOS's built-in Quick Look preview restricts `localStorage` persistence across reloads. For reliable local storage on iOS, open the file via a lightweight local viewer/editor that keeps a real browser context (such as **Koder**, **Runestone**, or serving `127.0.0.1` locally with **a-Shell** / **iSH**).
3. Open **Settings**, save your API key, and verify with **Test Connection**.

### 3. Run on Laptop (Windows / macOS / Linux)
1. Clone or download this repo.
2. Double-click [`o10_digest.html`](./o10_digest.html) to open it in any modern browser.
3. Paste your API key in **Settings**, click **Save**, and hit **Test Connection**.
4. *(Optional)* Click **Preview Sample** on either tab to test every reader feature before adding a key.

---

## Phone ↔ Laptop Sync (Export / Import JSON)

Since there is no cloud database, syncing takes a few seconds:

1. Open **Settings → Backup & Sync**.
2. Tap **Export JSON** — downloads `backup_o10_digest_YYYY-MM-DD.json` (your API key is **excluded by default**).
3. Send the file to your other device.
4. Open **Settings → Backup & Sync → Import JSON** and select the file.
   - Imports **merge** articles, saved words, bookmarks, notes, quiz history, and streak without wiping newer entries.

---

## Privacy & Security

- **No hardcoded secrets:** Zero API keys exist anywhere in the HTML, JS, docs, or Git history.
- **Local-only key storage:** Your key stays strictly in your browser's `localStorage` and is only sent directly to Google's Gemini endpoint when you tap Generate / Test Connection / Fetch Models.
- **Safe rendering:** All model outputs and user notes are HTML-escaped, and external source links allow only `http://` and `https://` URLs.
- **Personal-use warning:** Direct client-side API calls expose your key inside DevTools on *your* device. Never host or share a deployed copy with an embedded API key.

---

## Repository Structure

```text
o10-digest/
├── o10_digest.html   # Complete self-contained app (HTML + inline CSS + inline JS)
├── .gitignore        # Excludes .env files, backups, exports, OS & editor files
├── .env.example      # Placeholder template for local reference
├── README.md         # Project documentation & mobile/laptop setup
└── LICENSE           # MIT License
```

---

## License

Released under the [MIT License](./LICENSE).
