# Kiko

**Open-source AI flashcards, active recall, and spaced repetition — without paywalls.**

Kiko turns PDFs, lecture notes, YouTube videos, web articles, or any topic into gamified study sessions with fill-in-the-blank word banks, 3D flip flashcards, multiple-choice quizzes, Speed Match games, step-by-step micro-lessons, and an AI tutor.

---

## Features

- **Magic Import:** Generate mixed cloze, MCQ, and active-recall decks from topics, uploaded PDF/TXT/MD/CSV files (in-browser PDF extraction), pasted notes, Quizlet TSV exports, YouTube URLs, or web pages.
- **Click-to-Blank Cloze Builder:** Type or paste any sentence and click individual words to toggle `{{blanks}}` instantly.
- **5 Study Modes:**
  - **Memorise:** Interactive Word Bank tap-chips or strict typing, fuzzy typo tolerance, AI semantic grading, SM-2 spaced repetition, hearts (with free refill & infinite toggle), XP, streaks, and sound effects.
  - **Practice Test:** Timed mixed-format tests with instant scoring and missed-card review.
  - **Speed Match:** Race the clock clearing shuffled prompt/answer tile pairs.
  - **Step-by-Step Lesson:** AI-guided micro-lessons with analogies and quick checks.
  - **AI Tutor:** Conversational tutor grounded in your decks; convert explanations into cards in one click.
- **Bring Your Own AI Provider (BYOK):** Works out of the box with free **Cloudflare Workers AI**, or connect **OpenAI**, **Anthropic (Claude)**, **Google Gemini**, **OpenRouter**, **Groq**, **NVIDIA NIM**, or any **Custom OpenAI-Compatible** endpoint. API keys are encrypted at rest with AES-256-GCM.
- **Accounts & Guest Sync:** Start studying immediately as a guest, or create an email/password account (PBKDF2-SHA256 + HttpOnly session cookies) with automatic guest deck migration.

---

## Tech Stack

- **Frontend:** React 18, Vite 6, Tailwind CSS v4, Lucide Icons, `pdfjs-dist`
- **Backend:** Cloudflare Workers (single-worker API + static asset hosting)
- **Database:** Cloudflare D1 (serverless SQLite, auto-migrated on boot)
- **AI:** Cloudflare Workers AI + multi-provider adapter (`worker/providers.js`)

---

## Self-Hosting on Cloudflare (5 minutes)

### 1. Clone & install
```bash
git clone https://github.com/<your-username>/kiko.git
cd kiko
npm install
```

### 2. Create a Cloudflare D1 database
```bash
npx wrangler d1 create kiko-db
```

### 3. Configure Wrangler
Copy `wrangler.example.jsonc` to `wrangler.jsonc` and paste your `database_id`:
```bash
cp wrangler.example.jsonc wrangler.jsonc
```

### 4. Set Worker secrets
```bash
npx wrangler secret put APP_ENCRYPTION_KEY   # 32+ char random string for encrypting saved keys
npx wrangler secret put NVIDIA_API_KEY       # Optional: built-in NVIDIA NIM default (falls back to Workers AI if omitted)
```
*(You can also change AI providers or models anytime at the hidden `/settings/ai` page or with `Ctrl+Shift+A` / `Cmd+Shift+A`.)*

### 5. Build & deploy
```bash
npm run deploy
```

---

## Local Development

```bash
npm run dev
```

For full-stack local testing with D1 and Workers AI:
```bash
npm run build
npx wrangler dev
```

---

## Project Structure

```text
src/
  components/       # UI views (Home, StudySession, DeckDetail, Tutor, Provider, Auth, etc.)
  lib/              # API client, SM-2 & cloze engine, Web Audio sound effects
worker/
  index.js          # Cloudflare Worker API router + auto D1 schema migration
  auth.js           # PBKDF2-SHA256 auth, HttpOnly sessions, AES-256-GCM key encryption
  providers.js      # Multi-provider LLM adapters (Workers AI, OpenAI, Anthropic, Gemini, etc.)
  seed.js           # Curated starter public decks
```

---

## License

MIT — see [LICENSE](./LICENSE).
