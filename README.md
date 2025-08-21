# Telegram Bot on Render (24/7, Free Plan)

This is a minimal Python Telegram bot that runs as a **Background Worker** on Render using long polling.

## Quick Start

1) **Create your bot token** via @BotFather and copy the token.
2) **Create a new GitHub repo** and upload these files (from this folder).
3) Go to **Render → New → Blueprint** and select your GitHub repo (it must contain `render.yaml`).
4) Render will ask for **Environment Variables** (from `render.yaml`):
   - `TELEGRAM_TOKEN` → paste your token from BotFather.
5) Click **Deploy**.
6) Open your bot in Telegram and send `/start`.

## Local run (optional)

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate
pip install -r requirements.txt
export TELEGRAM_TOKEN=123:ABC   # Windows: set TELEGRAM_TOKEN=123:ABC
python main.py
```

## Files

- `main.py` — bot code (python-telegram-bot v21, asyncio).
- `requirements.txt` — Python dependencies.
- `render.yaml` — Render Blueprint to create a **Worker** service.
- `.gitignore` — basic Python ignores.
- `README.md` — this file.
