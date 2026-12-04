
# Day 9 – Capstone: Sweet Crumbs AI Team

## Project Overview
This project connects our Day 8 AI agent team to real-world services.

The AI assistant helps Sweet Crumbs Home Bakery communicate with customers, process orders and maintain business records.

## Features
- Telegram chatbot for customer interaction.
- AI-powered order handling.
- Owner approval using Telegram buttons.
- Google Sheets integration for storing orders.
- Gmail integration for sending invoice copies.
- Asynchronous execution using asyncio.
- CSV fallback if Google Sheets fails.

## Architecture

Customer / Owner
       |
    Telegram
       |
     bot.py
       |
    team.py
       |
    agents.py
       |
    tools.py
     /     \
Google    Gmail
Sheets    Invoice

## Technologies Used
- Python
- LangChain / LangGraph
- Telegram Bot API
- Google Sheets API
- Gmail SMTP
- asyncio
- gspread

## Project Files
| File | Responsibility |
|---|---|
| bot.py | Telegram communication and approval |
| agents.py | Operations agent |
| tools.py | Google Sheets and Gmail integration |
| README.md | Project documentation |

## Setup

Install dependencies:

```bash
pip install python-telegram-bot gspread python-dotenv
```

Configure your `.env` file with:
- GROQ_API_KEY
- TELEGRAM_BOT_TOKEN
- OWNER_CHAT_ID
- SHEET_ID
- GMAIL_ADDRESS
- GMAIL_APP_PASSWORD
- OWNER_EMAIL

Place your Google service account file as `credentials.json`.

Run the application:

```bash
python bot.py
```

## Security
Never upload `.env`, `credentials.json`, or `team.log` to GitHub.

## Learning Outcomes
- Connecting AI agents to external services.
- Telegram bot development.
- Asynchronous Python programming.
- Human-in-the-loop approval.
- Google Sheets and Gmail integration.
