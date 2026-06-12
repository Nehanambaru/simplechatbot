# Simple ChatBot

A simple command-line chatbot built with Python and the OpenRouter API.

## Features
- Interactive chat in terminal
- Uses OpenRouter Chat Completions API
- GPT-4o Mini model by default
- Easy to customize

## Requirements

```bash
pip install requests
```

## Configuration

Replace:

```python
OPENROUTER_API_KEY = "your_openrouter_api_key_here"
```

with your actual OpenRouter API key.

## Run

```bash
python chatbot.py
```

## How It Works

1. User enters a message.
2. Message is sent to OpenRouter.
3. AI generates a response.
4. Response is displayed in the terminal.
5. Type `exit` to quit.

## Example

```text
You: Hello
Bot: Hi! How can I help you today?
```

## Files

- SimpleChatBot.ipynb — Jupyter notebook implementation
- README.md — Project documentation
