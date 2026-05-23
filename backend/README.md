# AI Banking Assistant — Backend

FastAPI backend for the [AI Banking Assistant](../README.md): document retrieval (RAG), loan Q&A, and Sarvam AI voice/language services.

## Prerequisites

- Python 3.8+
- OpenAI API key
- Sarvam AI API key

## Installation

```bash
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file (see `.env.example`):

```env
OPENAI_API_KEY=your_openai_api_key
SARVAM_API_KEY=your_sarvam_api_key
```

Process bank documents if embeddings are not already built:

```bash
python process_bank_docs.py
```

## Running

**Main application** (Q&A API):

```bash
python basic_main.py
```

Available at `http://127.0.0.1:8000`.

**AI services** (TTS, STT, transliteration, analytics):

```bash
./run_server.sh
```

Or:

```bash
uvicorn backend_interface:app --host 0.0.0.0 --port 9000
```

Available at `http://0.0.0.0:9000`.

## API endpoints

### Main application (`basic_main.py`)

| Method | Path | Description |
|--------|------|-------------|
| GET | `/welcome` | Welcome message |
| POST | `/ask` | Question with answer and source information |

### AI services (`backend_interface.py`)

| Method | Path | Description |
|--------|------|-------------|
| POST | `/tts/` | Text to speech |
| POST | `/stt/` | Speech to text |
| POST | `/transliterate/` | Transliteration between scripts |
| POST | `/text_analytics/` | Text analytics |
| GET | `/audio/{filename}` | Retrieve generated audio |

### Example

```bash
curl -X POST "http://localhost:8000/ask" \
  -H "Content-Type: application/json" \
  -d '{"question": "What documents are required for a home loan?"}'

curl -X POST "http://localhost:9000/tts/" \
  -H "Content-Type: application/json" \
  -d '{"text": "Hello, welcome to the loan advising system!", "target_language_code": "en-IN"}'
```

## Project structure

```
.
├── All Banks Files/       # Source banking documents
├── backend/               # Backend service components
├── embeddings_db/         # Chroma vector store
├── basic_main.py          # Main FastAPI app
├── backend_interface.py   # TTS/STT/transliteration API
├── process_bank_docs.py   # Document loading and splitting
├── query_bank_docs.py     # Retrieval chain
├── embed_documents.py     # Embedding generation
├── TTS.py / STT.py        # Sarvam integrations
├── Transliteration.py
├── Text_analytics.py
├── translate_text.py      # Language detection and translation
├── requirements.txt
└── run_server.sh
```

## Components

| Module | Role |
|--------|------|
| `process_bank_docs.py` | Load, process, and chunk banking documents |
| `embed_documents.py` | Embeddings via OpenAI `text-embedding-3-small` |
| `query_bank_docs.py` | Retrieval chain and Chroma similarity search |
| `basic_main.py` | Main API and orchestration |
| `backend_interface.py` | Sarvam AI service endpoints |

## Technologies

- **LangChain** — Document processing and retrieval
- **OpenAI** — Embeddings and chat models
- **FastAPI** — HTTP APIs
- **Chroma** — Vector database
- **Sarvam AI** — TTS, STT, transliteration, analytics

For full-stack setup and architecture, see the [root README](../README.md).
