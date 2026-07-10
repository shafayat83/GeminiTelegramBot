# Gemin AI Telegram Bot

A friendly AI assistant bot for Telegram powered by Google's Gemini AI.

## Features
- **Conversational AI**: Powered by `gemini-3.1-flash-lite`.
- **Context Awareness**: Remembers conversation history within a session.
- **Memory Control**: Use `/clear` to reset the conversation history.

## Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/shafayat83/GeminiTelegramBot.git
   cd Gemini
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Environment Setup**:
   Create a `.env` file in the root directory and add your credentials:
   ```env
   TELEGRAM_BOT_TOKEN=your_telegram_bot_token_here
   GEMINI_API_KEY=your_gemini_api_key_here
   ```

## Usage

Run the bot using Python:
```bash
python main.py
```

### Bot Commands
- `/start`: Initializes the bot and starts a new conversation.
- `/clear`: Clears the current chat history.
- **Text Messages**: Send any text message to interact with the AI.

## Requirements
- Python 3.x
- `python-telegram-bot`
- `google-generativeai`
- `python-dotenv`
