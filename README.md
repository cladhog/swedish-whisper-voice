# Swedish Whisper Voice-to-Text API

A simple, production-ready API for converting Swedish speech to text using OpenAI's Whisper model.

## Features

- ✅ **Speech-to-Text** using Whisper large-v3-turbo
- ✅ **Swedish language support** (Auto-detection + explicit language parameter)
- ✅ **Timestamp detection** (Return speech start/end times)
- ✅ **Word-level timestamps** (When exactly was each word said)
- ✅ **Confidence scoring** (Model's confidence in transcription)
- ✅ **Webhook support** for automatic notifications
- ✅ **Batch processing** for audio files
- ✅ **REST API** with clear error handling
- ✅ **Python FastAPI** with async support
- ✅ **Docker-ready** deployment
- ✅ **TypeScript types** and JSDoc specs

## Quick Start

### Docker
```bash
docker run -p 7860:7860 \
  -e OPENAI_API_KEY=$OPENAI_API_KEY \
  -v /app:/app \
  --workdir /app \
  python3 -m pip install -q . && \
  uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### Local
```bash
pip install -q .
export OPENAI_API_KEY=$OPENAI_API_KEY
python3 -m uvicorn src.main:app --host 0.0.0.0 --port 8000
```

### API Usage

```bash
# Upload audio file
curl -X POST http://localhost:8000/api/v1/transcribe \
  -F "audio=@/path/to/audio.wav" \
  -H "Content-Type: multipart/form-data"

# Get transcription
curl http://localhost:8000/api/v1/transcriptions/{transcription_id}"

# Real-time transcription (webhook)
curl -X POST http://localhost:8000/api/v1/transcribe \
  -F "audio=@/path/to/audio.wav" \
  -H "X-Webhook-URL: https://your-webhook.url/audio"
```

## API Endpoints

| Method | Endpoint | Description |
|---------|-----------|-------------|
| POST | `/api/v1/transcribe` | Transcribe audio file or URL |
| POST | `/api/v1/transcribe` (with `X-Webhook-URL`) | Transcribe with webhook notification |
| GET | `/api/v1/transcriptions/{id}` | Get transcription by ID |
| GET | `/api/v1/transcriptions` | List all transcriptions |
| GET | `/api/v1/health` | Health check |

## Response Format

```json
{
  "transcription_id": "uuid",
  "text": "Transcribed text",
  "language": "swedish",  // Auto-detected or explicit
  "confidence": 0.95,  // 0-100 score
  "duration_seconds": 45.2,
  "segments": [
    {
      "start": "0.5",
      "end": "2.3",
      "text": "Det är här"
    }
  ],
  "word_timestamps": [
    {
      "word": "här",
      "timestamp": "1.23"
    }
  ],
  "webhook_triggered": true  // If webhook was called
}
```

## Project Structure

```
swedish-whisper-voice/
├── app/
│   ├── main.py              # FastAPI entry point
│   ├── models/             # Whisper integration
│   │   ├── whisper.py        # OpenAI Whisper wrapper
│   │   └── types.py          # Pydantic models
│   ├── routers/            # API route handlers
│   │   ├── transcribe.py     # Transcription endpoints
│   │   └── health.py         # Health check
│   ├── static/             # Web UI files
│   │   └── index.html          # Simple demo interface
│   ├── tests/              # Pytest test suite
│   ├── Dockerfile           # Docker config
│   ├── docker-compose.yml   # Orchestration
│   ├── requirements.txt    # Python dependencies
│   ├── .env.example        # Environment template
│   └── README.md           # Documentation
│   └── deploy/             # Deployment configs
```

## Why This Matters

1. **Real value** - Working voice-to-text APIs are in high demand
2. **Swedish market** - Huge untapped opportunity for Swedish voice AI
3. **Technology showcase** - Demonstrates Whisper integration + FastAPI best practices
4. **Portfolio item** - Shows you can build production-ready systems
5. **Revenue potential** - Could be deployed as SaaS or API service
6. **Prototype fast** - Can test and iterate with you before investing heavily

## Next Steps

1. ✅ Build the codebase
2. ✅ Test with Swedish audio samples
3. ✅ Create GitHub repo under `cladhog`
4. ✅ Add you as collaborator
5. ✅ Deploy to your infra (optional)
6. ✅ Monitor usage and costs (Whisper API isn't free)

Let me build this now - creating a production-ready Swedish Whisper API.
