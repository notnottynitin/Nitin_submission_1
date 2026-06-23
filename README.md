# Merchant AI Assistant 🤖

An AI-powered merchant assistant that generates personalized WhatsApp marketing messages for local businesses based on customer behavior and business events.

The assistant uses Large Language Models (LLMs) to create context-aware and engaging campaigns in English, Hindi, and Hinglish, helping merchants improve customer retention and engagement.

---

## ✨ Features

* Trigger-based campaign generation

  * Festival campaigns
  * Customer re-engagement
  * Loyalty rewards
  * Promotional offers

* Context-aware message generation

* Multi-turn conversational workflow

* Hinglish, Hindi and English language support

* WhatsApp-style personalized marketing messages

* LLM integration using OpenRouter

---

## 🏗️ Project Architecture

```text
User Input / Merchant Event
            │
            ▼
    Conversation Manager
            │
            ▼
      Context Store
            │
            ▼
      Prompt Composer
            │
            ▼
     OpenRouter LLM
            │
            ▼
 Personalized Message
```

---

## 📂 Project Structure

```text
.
├── main.py                  # FastAPI application entry point
├── composer.py              # Prompt and message composition
├── conversation.py          # Multi-turn conversation handling
├── context_store.py         # Conversation and context storage
├── generate_submission.py   # Submission generation utilities
├── requirements.txt         # Python dependencies
├── Dockerfile               # Docker configuration
├── Procfile                 # Process definition
├── render.yaml              # Render deployment config
└── README.md