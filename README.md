# Khet Doctor AI

AI-powered crop health assistant for farmers. Upload or capture a crop photo and get a practical assessment — likely problem, severity, what to do today, what to avoid, and smart follow-up questions.

> This is a **preliminary AI assessment**, not a certified diagnosis. Always verify with a local agricultural expert when needed.

## Features

- **Photo analysis** — camera capture or gallery upload (max 5MB)
- **Demo crops** — try wheat, tomato, or cotton samples without your own photo
- **Multilingual** — Hindi, English, Hinglish, Punjabi, Marathi, Bengali, Tamil, Telugu
- **Voice context** — add spoken notes (via browser speech recognition) to improve the assessment
- **Action-focused results**
  - Likely problem, confidence, and severity
  - Visible symptoms and possible causes
  - Immediate actions and next 2–3 day monitoring
  - Things to avoid and worsening signs
  - Follow-up questions to refine the diagnosis
  - Short voice-friendly summary
- **Safety-first prompts** — avoids blind chemical dosage advice; flags blurry or non-crop images

## Tech stack

| Layer | Tools |
|--------|--------|
| Frontend | React 19, Vite, Tailwind CSS, Motion, Lucide |
| Backend | Express + TypeScript (`tsx` in development) |
| AI | Google Gemini (`@google/genai`) |

## Prerequisites

- [Node.js](https://nodejs.org/) 18+ (LTS recommended)
- A [Google Gemini API key](https://aistudio.google.com/apikey)

## Quick start

```bash
# 1. Clone and enter the project
git clone https://github.com/kapilcyber/Crops-health-ai.git
cd Crops-health-ai

# 2. Install dependencies
npm install

# 3. Configure environment
cp .env.example .env
# Edit .env and set GEMINI_API_KEY

# 4. Run in development
npm run dev
```

Open **http://localhost:3000**

### Environment variables

Create a `.env` file in the project root (same folder as `package.json`):

```env
GEMINI_API_KEY=your_gemini_api_key_here
APP_URL=http://localhost:3000
```

| Variable | Required | Description |
|----------|----------|-------------|
| `GEMINI_API_KEY` | Yes | Google Gemini API key used by `/api/analyze-crop` |
| `APP_URL` | No | App base URL (useful for deployed environments) |

> Do not commit `.env`. It is already listed in `.gitignore`.

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Start Express + Vite on port **3000** |
| `npm run build` | Build client and bundle server to `dist/` |
| `npm start` | Run the production server (`dist/server.cjs`) |
| `npm run lint` | Type-check with TypeScript |

## How it works

1. You upload or capture a crop image (optionally add voice/text context).
2. The frontend sends the image to `POST /api/analyze-crop`.
3. The Express server calls Gemini with a structured farmer-friendly prompt.
4. Results are returned as JSON and shown in the result dashboard.

```
Browser (React)  →  Express (/api/analyze-crop)  →  Gemini API  →  Dashboard
```

## Project structure

```
khet-doctor-ai/
├── server.ts                 # Express API + Vite middleware
├── src/
│   ├── App.tsx               # Main UI (upload, voice, analysis flow)
│   ├── types.ts              # Analysis result types
│   ├── components/
│   │   ├── ResultDashboard.tsx
│   │   ├── LoadingState.tsx
│   │   └── Background.tsx
│   └── assets/               # Demo crop images
├── .env.example
├── package.json
└── vite.config.ts
```

## Production build

```bash
npm run build
npm start
```

Ensure `GEMINI_API_KEY` is set in the environment where the server runs.

## Disclaimer

Khet Doctor AI provides educational, AI-assisted crop assessments based on visible symptoms in photos. It may be incomplete or incorrect. For serious crop loss, pesticide decisions, or uncertain cases, consult a local agronomist or agricultural extension officer.
