<p align="center"><img src="static/img/enokiLogo.png" width="360" alt="Enoki logo"></p>

# Enoki

Enoki is a web chatbot for mental health support, built for users in the Philippines. It reads the emotion in a message first, then decides what kind of reply is needed. This was our team capstone project.

> [!IMPORTANT]
> Enoki is a student project. It is not therapy, medical advice, or an emergency service. If you or someone near you is in danger, call 911 or the National Center for Mental Health crisis hotline at 1553.

## How a message is handled

1. The Django app sends the message to a small FastAPI service, which scores its emotions with a RoBERTa model ([`SamLowe/roberta-base-go_emotions`](https://huggingface.co/SamLowe/roberta-base-go_emotions)).
2. The message is checked against a list of explicit crisis phrases. A match goes straight to the crisis response, which includes Philippine hotlines.
3. Otherwise Gemini uses the message and its emotion scores to classify it as grief, panic, high distress, or a normal conversation.
4. Gemini writes the reply using that category, the recent conversation, and the tone the user picked.

```mermaid
flowchart LR
    U[Browser] --> D[Django app]
    D -->|message| F[FastAPI emotion service]
    F -->|emotion scores| D
    D --> C{Crisis phrase?}
    C -->|yes| H[Crisis response with hotlines]
    C -->|no| G[Gemini]
    G --> U
    H --> U
    D <--> P[(PostgreSQL)]
```

## Features

- **Conversation memory.** Each chat keeps a running summary and notes on things like stressors and what has helped.
- **Reply tones.** Empathetic, supportive, professional, gentle, casual, and Batman.
- **Chat without an account.** Visitors can talk anonymously. Those messages stay in the temporary browser session and are not added to chat history unless the visitor agrees to storage.
- **Accounts and history.** Sign up with a password or Google, then reopen, switch between, or delete past chats. Storage is on by default for new accounts.
- **Message encryption.** When `ENCRYPTION_KEY` is set, saved messages are encrypted with Fernet before they reach the database. Without a key they are saved as plain text.

## Built with

| Part | Tools |
|---|---|
| Web app | Django 5.2, HTML, CSS, JavaScript |
| Emotion service | FastAPI, Hugging Face Transformers, PyTorch |
| Replies | Gemini 2.0 Flash |
| Data | PostgreSQL, or SQLite for local work |
| Deployment | Docker, Gunicorn, Railway config |

## Run it locally

You need Docker and a [Gemini API key](https://aistudio.google.com/apikey).

1. Clone the repo and create your settings file:

   ```bash
   git clone https://github.com/jayceebasa/EnokiMentalHealthChatbot.git
   cd EnokiMentalHealthChatbot
   cp .env.example .env
   ```

2. Fill in `.env`. These are the settings the app reads:

   | Setting | What it is |
   |---|---|
   | `GEMINI_API_KEY` | Your Gemini key |
   | `SECRET_KEY` | Any long random string |
   | `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD` | Database name and login |
   | `AI_SERVICE_URL` | `http://ai:8001` when using Docker Compose |
   | `ENCRYPTION_KEY` | Turns on message encryption (see below) |
   | `DEBUG` | `1` for local development |
   | `GOOGLE_OAUTH2_KEY`, `GOOGLE_OAUTH2_SECRET` | Optional, for Google sign-in |

   To make an encryption key:

   ```bash
   python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
   ```

3. Start everything:

   ```bash
   docker compose up --build
   ```

   Then open <http://localhost:8000>. The first start is slow because the emotion model has to download.

`docker-compose.yml` creates a development admin account. Change its `DJANGO_SUPERUSER_*` values before running this anywhere other people can reach.

## Project layout

```
core/         chat, accounts, consent, encryption, Gemini prompts
ai-service/   FastAPI emotion service
enoki/        Django settings and URLs
templates/    chat, login, and register pages
static/       styles, scripts, and images
```

## Team

Built by [everyone who contributed](https://github.com/jayceebasa/EnokiMentalHealthChatbot/graphs/contributors).
