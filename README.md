# SimBot

A Python chatbot that combines conversational AI with an email-sending workflow using LangGraph, FastAPI, and Gmail OAuth.

This repository extracts the chatbot contribution originally developed in [my Sim fork](https://github.com/donnie256/sim). It excludes the upstream platform code, bundled virtual environment, and credentials. The original [Sim Studio](https://github.com/simstudioai/sim) project is MIT-licensed; its license is retained here.

## How it works

- FastAPI exposes a chat endpoint and Gmail OAuth routes.
- A LangGraph agent detects email intent, extracts the recipient, subject, and body, and calls an OpenRouter-hosted language model.
- A conditional edge routes email requests to a Gmail send node; other messages end with a conversational response.
- The original React chatbot component demonstrates how the backend was integrated into the Sim frontend.

```mermaid
flowchart LR
    UI[Chat client] --> API[FastAPI]
    API --> Agent[LangGraph agent]
    Agent --> Model[OpenRouter LLM]
    Model --> Agent
    Agent --> Decision{Email intent?}
    Decision -->|Yes| Gmail[Gmail send node]
    Decision -->|No| Reply[Response]
    Gmail --> Reply
```

## Run the backend locally

Use Python 3.9–3.12. The dependencies are pinned to the versions from the original project.

```bash
git clone https://github.com/donnie256/SimBot.git
cd SimBot
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
uvicorn chat_handler:app --host 127.0.0.1 --port 8000
```

Set `OPENROUTER_API_KEY` in `.env` and choose an available OpenRouter model; free model availability may change. Open http://localhost:8000/docs to inspect and call the chat API. Send a normal non-email message to exercise the conversational path.

To experiment with Gmail, configure your own Google Cloud OAuth web client and enable Gmail API with the `gmail.send` scope. Register the loopback callback shown in `.env.example` and visit `/auth/google` on the running server. Do not enable real email sending until using a dedicated test account and reviewing the recipient, subject, and message; sending is disabled by default in this extracted version.

## Source map

| File | Responsibility |
| --- | --- |
| `chat_handler.py` | FastAPI chat endpoint |
| `email_agent.py` | LangGraph state, email extraction and conditional routing |
| `gmail_handler.py` | Gmail OAuth and sending |
| `mcp-chatbot.tsx` | Original React UI integration component; requires the Sim frontend's existing UI components and helpers |
| `requirements.txt` | Python dependencies |

## Status and limitations

Educational prototype for local experimentation, not a production email service. The original code uses keyword/regex intent detection, a single in-memory OAuth token store, and lacks robust OAuth state verification, user isolation, confirmation, and comprehensive tests. The extracted backend disables real email sends and tracing by default and makes the model configurable. Never expose it publicly or use it with a real mailbox without addressing those limitations. The React component is included as original source, not a standalone frontend build. End-to-end OAuth and model calls have not been verified in this extraction.
