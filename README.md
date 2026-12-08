# Funny AI Agent 🎭

A small chatbot web app that answers everything with a punchline. It is built with
[Streamlit](https://streamlit.io/), [LangChain](https://www.langchain.com/) and
Google Gemini (`gemini-3.5-flash-lite`).

## Features

- Chat interface with a custom dark "stage" theme
- Conversation memory for the whole session (the bot remembers earlier messages)
- Funny persona set by a system prompt
- Type `0` to end the show
- Friendly error messages for a missing API key or a failed request
- API key kept in a local `.env` file, never in the code

## Project structure

```
.
├── chat_models/
│   └── UI.py              # The Streamlit app
├── .env.example           # Template for your API key
├── .gitignore
├── .python-version
├── pyproject.toml         # Dependencies (used by uv)
├── requirements.txt       # Same dependencies for pip users
├── uv.lock
└── README.md
```

## Requirements

- Python 3.12 or newer
- A Google AI Studio API key: <https://aistudio.google.com/app/apikey>
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## Installation

```bash
git clone <your-repo-url>
cd <your-repo-folder>
```

Create your environment file and add your key:

```bash
# macOS / Linux
cp .env.example .env

# Windows (PowerShell)
Copy-Item .env.example .env
```

Open `.env` and replace `your_google_api_key_here` with your real key.

### Option A: uv (recommended)

```bash
uv sync
```

### Option B: pip

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

## Run

With uv:

```bash
uv run python -m streamlit run chat_models/UI.py
```

With pip (virtual environment activated):

```bash
python -m streamlit run chat_models/UI.py
```

Streamlit prints a local URL (usually <http://localhost:8501>). Open it in your browser.

## Configuration

| Variable         | Description                      |
| ---------------- | -------------------------------- |
| `GOOGLE_API_KEY` | Your Google AI Studio API key    |

To change the model or the bot's personality, edit `get_model()` and the
`SystemMessage` in `chat_models/UI.py`.

## Security

- `.env` is listed in `.gitignore`. Do not remove it from there.
- Never paste API keys into Python files, issues or commits.
- If a key was ever shared or committed, revoke it and create a new one.

## License

Add a license of your choice (for example MIT) before publishing.
