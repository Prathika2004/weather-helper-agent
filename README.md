# Global Weather Assistant — Conversational Weather Agent

## Problem Statement
Raw weather APIs return dense JSON that isn't useful to a non-technical user, and most weather sites only answer the single question "what's the weather right now" — not follow-up, conversational questions like "is it a good day for a hike?" or "how does the air quality compare to yesterday?"

## What This Project Solves
A Flask web app with a chat interface where a user can ask natural-language weather questions for anywhere in the world and get a conversational, context-aware answer — including:
- Current conditions, hourly/daily forecasts, and 5-day-ahead style summaries.
- Air quality (PM2.5/PM10-based), marine/wave conditions for coastal locations, and historical weather lookups.
- Activity suggestions ("is it good for a picnic?") and general climate/travel advice, reasoned over live data rather than canned answers.
- Multi-turn conversation — it remembers the last location you asked about, so "what about tomorrow?" works without repeating the city name.

## Approach
- **Agent orchestration:** A LangGraph state machine (`workflow.py`) classifies user intent (forecast, air quality, activity advice, general knowledge, etc.), decides whether external data is needed, fetches it, then reasons over it with an LLM to produce the final answer.
- **LLM:** Groq-hosted `llama-3.3-70b-versatile` for intent classification and response generation.
- **Data source:** Open-Meteo's free APIs (geocoding, forecast, air quality, marine, historical archive) — no API key required for the weather data itself.
- **Persistence:** Conversation history is logged to a database via SQLAlchemy (SQLite by default, configurable via `DB_URL`).
- **Two frontends:** a Flask + vanilla JS chat UI (`app.py`, `templates/`, `static/`), and a standalone Streamlit chat app (`streamlit.py`) as an alternative.

## Tech Stack
Flask, LangGraph, LangChain, Groq API, SQLAlchemy, Open-Meteo APIs, Streamlit, Bootstrap + Leaflet (frontend).

## How to Run
```bash
pip install -r requirements.txt
```
Create a `.env` file in the project root:
```
GROQ_API_KEY=your_groq_api_key_here
```
Run the Flask app:
```bash
python app.py
```
Then open `http://localhost:5000`. Alternatively, run the Streamlit version:
```bash
streamlit run streamlit.py
```

## Why This Matters
Turns a set of disparate weather/air-quality/marine data APIs into one natural-language interface — the same pattern (intent routing -> tool fetch -> LLM reasoning over structured data) generalizes to any domain where you want a chatbot to answer questions grounded in live external data instead of hallucinating.
