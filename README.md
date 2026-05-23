# AI Banking Assistant

An AI-powered loan advising platform that helps users get banking and loan-related information through a conversational, multilingual interface. The project combines a React frontend with a FastAPI backend that uses document retrieval, OpenAI models, and Sarvam AI for speech and language services.

## Features

- **Intelligent Q&A** — Answers banking and loan questions using LangChain, OpenAI, and a Chroma vector store over bank document corpora
- **Multilingual support** — Detects query language and translates responses across Indian languages
- **Voice interaction** — Speech-to-text and text-to-speech via Sarvam AI
- **Conversation memory** — Maintains context for coherent multi-turn chats
- **Responsive UI** — React app with dark/light theme, loan calculator, and floating chatbot
- **Document retrieval** — RAG pipeline over structured banking documents from multiple institutions

## Repository structure

```
ubs/
├── AI-Banking-Assistant-frontend/   # React + TypeScript UI
├── AI-Banking-Assitant-backend/     # FastAPI + LangChain backend
└── README.md                        # This file
```

| Component | Stack | Default URL |
|-----------|--------|-------------|
| Frontend | React, TypeScript, Tailwind CSS, Vite | `http://localhost:5173` (dev) |
| Main API | FastAPI, LangChain, Chroma, OpenAI | `http://127.0.0.1:8000` |
| AI services | FastAPI, Sarvam AI (TTS, STT, transliteration) | `http://0.0.0.0:9000` |

## Architecture

```mermaid
flowchart LR
  subgraph frontend [Frontend]
    UI[React UI]
    Chat[Floating Chatbot]
  end
  subgraph backend [Backend]
    Main[basic_main.py :8000]
    RAG[Chroma + LangChain]
    AI[backend_interface.py :9000]
  end
  subgraph external [External APIs]
    OpenAI[OpenAI]
    Sarvam[Sarvam AI]
  end
  UI --> Main
  Chat --> Main
  Chat --> AI
  Main --> RAG
  Main --> OpenAI
  AI --> Sarvam
  RAG --> OpenAI
```

1. **Document pipeline** — `process_bank_docs.py` and `embed_documents.py` prepare and embed bank documents.
2. **Retrieval** — `query_bank_docs.py` and Chroma provide similarity search for RAG.
3. **Main app** — `basic_main.py` handles `/ask` and orchestrates language detection and translation.
4. **AI services** — `backend_interface.py` exposes TTS, STT, transliteration, and text analytics.

## Prerequisites

- **Node.js** 18+ (frontend)
- **Python** 3.8+ (backend)
- **OpenAI API key**
- **Sarvam AI API key**

## Quick start

### 1. Backend

```bash
cd AI-Banking-Assitant-backend
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
# Edit .env with OPENAI_API_KEY and SARVAM_API_KEY
python process_bank_docs.py   # if embeddings are not built yet
python basic_main.py          # main API on :8000
```

In a second terminal, start AI services (optional, for voice features):

```bash
cd AI-Banking-Assitant-backend
uvicorn backend_interface:app --host 0.0.0.0 --port 9000
```

### 2. Frontend

```bash
cd AI-Banking-Assistant-frontend
npm install
npm run dev
```

Point the frontend at your backend URLs as configured in the app (see [frontend README](AI-Banking-Assistant-frontend/README.md)).

## Supported languages

English, Hindi, Kannada, Tamil, Telugu, Malayalam, Bengali, Marathi, and Gujarati (Indian locale codes, e.g. `en-IN`, `hi-IN`).

## API overview

| Service | Endpoint | Method | Description |
|---------|----------|--------|-------------|
| Main | `/welcome` | GET | Welcome message |
| Main | `/ask` | POST | Loan/banking Q&A with sources |
| AI services | `/tts/` | POST | Text to speech |
| AI services | `/stt/` | POST | Speech to text |
| AI services | `/transliterate/` | POST | Script transliteration |
| AI services | `/text_analytics/` | POST | Text analytics |
| AI services | `/audio/{filename}` | GET | Generated audio files |

Example:

```bash
curl -X POST "http://localhost:8000/ask" \
  -H "Content-Type: application/json" \
  -d '{"question": "What documents are required for a home loan?"}'
```

## Technologies

| Layer | Technologies |
|-------|----------------|
| Frontend | React, TypeScript, Tailwind CSS, React Router, Lucide React |
| Backend | FastAPI, LangChain, Chroma, OpenAI embeddings & chat |
| AI / voice | Sarvam AI (TTS, STT, transliteration, analytics) |

## Component documentation

- [Frontend setup & structure](AI-Banking-Assistant-frontend/README.md)
- [Backend setup, APIs & project layout](AI-Banking-Assitant-backend/README.md)

## License

See the LICENSE file in each component directory where applicable.
