# AI Banking Assistant — Frontend

React frontend for the [AI Banking Assistant](../README.md): multilingual loan advisory UI with chatbot, voice input, and theme support.

## Features

- Multilingual UI and content translation
- Voice interaction (speech-to-text and text-to-speech)
- Floating chatbot for loan queries
- Loan calculator and information pages
- Responsive layout with dark/light theme

## Technology stack

- React with TypeScript
- Tailwind CSS
- Lucide React icons
- React Router
- React Context (language and theme)

## Project structure

```
src/
├── components/
│   ├── FloatingChatbot/    # AI chatbot
│   ├── LanguageSelector/   # Language switching
│   ├── MainLayout/
│   ├── ThemeToggle/
│   └── VoiceRecorder/
├── contexts/
│   ├── LanguageContext/
│   └── ThemeContext/
├── services/
│   ├── api.ts              # Backend / loan API
│   └── sarvamAI.ts         # Sarvam AI integration
└── pages/
    ├── Home/
    ├── Loans/
    ├── Calculator/
    ├── About/
    └── Contact/
```

## Getting started

```bash
npm install
npm run dev
```

Production build and preview:

```bash
npm run build
npm run preview
```

Optional Node server:

```bash
npm run start        # node server.js
npm run dev:server   # nodemon server.js
```

## Backend integration

The UI talks to:

- **Loan Q&A API** — `POST /ask` on the main backend (`basic_main.py`, default `:8000`)
- **Sarvam AI** — TTS, STT, and translation (via `sarvamAI.ts` and/or backend `:9000`)

Configure API base URLs in the frontend service layer (`src/services/api.ts`, `src/services/sarvamAI.ts`) to match your running backend.

## Supported languages

English, Hindi, Kannada, Tamil, Telugu, Malayalam, Bengali, Marathi, and Gujarati (e.g. `en-IN`, `hi-IN`, `kn-IN`).

## Scripts

| Command | Description |
|---------|-------------|
| `npm run dev` | Vite development server |
| `npm run build` | Production build |
| `npm run preview` | Preview production build |
| `npm run lint` | ESLint |

For prerequisites, architecture, and running the full stack, see the [root README](../README.md).
