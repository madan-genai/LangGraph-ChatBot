# LangGraph Chatbot

A small Streamlit-based chatbot project using LangGraph and Google Gemini (via langchain-google-genai).

**About**
- Simple conversational agent wired with `langgraph` state graph and a SQLite-backed checkpointer.
- Streamlit frontends included: standard, streaming, threading, and database-backed frontends.

**Contents**
- `langgraph_backend.py` - core graph definitions and state handling.
- `langgraph_database_backend.py` - graph plus SQLite checkpointer.
- `streamlit_frontend.py` - Streamlit UI for the chatbot.
- `streamlit_frontend_streaming.py` - streaming frontend variant.
- `streamlit_frontend_threading.py` - threading-enabled frontend.
- `streamlit_frontend_database.py` - frontend that persists into the database.

**Setup**
1. Create and activate the virtual environment (already included as `myvenv` in this workspace; prefer creating a fresh one):

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

2. Provide your Google Gemini API key as an environment variable before running the app:

```powershell
$env:GOOGLE_API_KEY = "your_api_key_here"
```

**Run**
Start the preferred Streamlit frontend, for example:

```powershell
streamlit run streamlit_frontend_streaming.py
```

**Notes**
- The local SQLite database `chatbot.db` is ignored from git.
- Do not commit `myvenv/` — use a requirements file instead.

**License**
MIT (replace with your preferred license)
