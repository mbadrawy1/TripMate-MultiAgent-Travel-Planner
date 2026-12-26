# TripMate AI — Multi-Agent Travel Planner

TripMate AI is a multi-agent travel planning web application built with **LangGraph**, **FastAPI**, **Groq (`qwen/qwen3.8-27b`)**, **PostgreSQL**, **Tavily**, and **AviationStack**. Given a natural-language travel request, it fetches live flight information, searches for hotel recommendations, generates a practical day-by-day itinerary, and formats a complete travel plan you can copy or export as a PDF.

---

## Features

- **Multi-Agent Workflow (LangGraph):** Chains specialized agents for flight lookup, hotel search, itinerary planning, and final response formatting.
- **Live Flight Lookup (AviationStack):** Parses cities, countries, and IATA codes (e.g., `from Dhaka to Tokyo`, `DAC to NRT`, or global flights) and resolves them using `airportsdata` and `pycountry`.
- **Hotel Discovery (Tavily):** Searches the web for relevant hotel options based on your travel request and returns concise summaries with source links.
- **AI Itinerary & Final Plan (Groq):** Uses `qwen/qwen3.8-27b` to build a budget-aware day-by-day itinerary and format the final response into clear sections (Trip Summary, Flight Information, Hotel Suggestions, Day-by-Day Itinerary, Estimated Budget, and Final Recommendations).
- **Persistent Conversation Threads (PostgreSQL):** Stores graph checkpoints using `PostgresSaver` and reuses `thread_id` in browser `localStorage`.
- **Modern Web UI & PDF Export:** Responsive interface with quick-prompt buttons, `Ctrl + Enter` submission, Markdown rendering, one-click copy, and PDF download (`ai-travel-plan.pdf`).
- **Docker Ready:** Includes a `Dockerfile` for containerized deployment.

---

## Architecture

The LangGraph pipeline in [`backend.py`](backend.py) runs sequentially:

```text
START
  │
  ▼
flight_agent     ──► Queries AviationStack API via tools/flight_tool.py
  │
  ▼
hotel_agent      ──► Searches hotels via Tavily (tools/tavily_tool.py)
  │
  ▼
itinerary_agent  ──► Calls Groq LLM to create a practical, budget-aware itinerary
  │
  ▼
final_agent      ──► Calls Groq LLM to assemble the formatted 6-section response
  │
  ▼
END
```

State is persisted per `thread_id` in PostgreSQL via `langgraph-checkpoint-postgres`.

---

## Tech Stack

| Layer | Technology |
| --- | --- |
| Backend API | FastAPI, Uvicorn, Pydantic |
| Agent Orchestration | LangGraph, LangChain |
| LLM Provider | Groq (`qwen/qwen3.8-27b`) via `langchain-groq` |
| State Checkpointing | PostgreSQL (`psycopg`, `langgraph-checkpoint-postgres`) |
| Web Search (Hotels) | Tavily (`tavily-python`) |
| Live Flight Data | AviationStack API, `airportsdata`, `pycountry` |
| Frontend | Jinja2 Templates, HTML/CSS/JS, `marked.js` (CDN), `html2pdf.js` (CDN) |
| Deployment | Docker (`python:3.11-slim`) |

---

## Project Structure

```text
TripMate-MultiAgent-Travel-Planner/
├── app.py                  # FastAPI server and API endpoints
├── backend.py              # LangGraph multi-agent workflow and PostgreSQL checkpointer
├── test.py                 # Simple CLI test runner for the travel agent
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container build configuration
├── .dockerignore
├── .gitignore
├── LICENSE                 # Apache License 2.0
├── README.md
├── static/
│   ├── script.js           # Frontend logic (API calls, Markdown render, copy, PDF export)
│   └── style.css           # Styling and print/responsive rules
├── templates/
│   └── index.html          # Main web UI template
└── tools/
    ├── __init__.py
    ├── flight_tool.py      # Route parsing and AviationStack live flight search
    └── tavily_tool.py      # Tavily hotel search helper
```

---

## Prerequisites

- **Python 3.11+** (or Docker)
- **PostgreSQL database** (for example, Render PostgreSQL or a local instance)
- API keys for:
  - [Groq](https://console.groq.com/) (`GROQ_API_KEY`)
  - [Tavily](https://tavily.com/) (`TAVILY_API_KEY`)
  - [AviationStack](https://aviationstack.com/) (`AVIATIONSTACK_API_KEY`)

---

## Environment Variables

Create a `.env` file in the project root (`TripMate-MultiAgent-Travel-Planner/.env`):

```env
GROQ_API_KEY=your_groq_api_key
TAVILY_API_KEY=your_tavily_api_key
AVIATIONSTACK_API_KEY=your_aviationstack_api_key
DATABASE_URL=postgresql://user:password@host:5432/dbname
DEFAULT_ORIGIN_IATA=DAC
```

| Variable | Required | Description |
| --- | --- | --- |
| `GROQ_API_KEY` | Yes | Groq API key used by `itinerary_agent` and `final_agent`. Raises an error on startup if missing. |
| `DATABASE_URL` | Yes | PostgreSQL connection URL for LangGraph checkpointing. Raises an error on startup if missing. `sslmode=require` is appended automatically if no `sslmode=` parameter is present. |
| `TAVILY_API_KEY` | Yes | Tavily API key used by `hotel_agent` to search for hotels. |
| `AVIATIONSTACK_API_KEY` | Yes* | AviationStack key used by `flight_agent`. If missing, the flight step returns an error message instead of crashing the server. |
| `DEFAULT_ORIGIN_IATA` | No | Default departure airport IATA code when a query only mentions a destination. Defaults to `DAC` (Dhaka). |

> **Local PostgreSQL note:** If your local database does not use SSL, explicitly add `?sslmode=disable` to `DATABASE_URL` so the app does not append `sslmode=require`.

---

## Running Locally

1. **Clone the repository:**

   ```bash
   git clone https://github.com/mbadrawy1/TripMate-MultiAgent-Travel-Planner.git
   cd TripMate-MultiAgent-Travel-Planner
   ```

2. **Create and activate a virtual environment:**

   - **Windows (PowerShell):**
     ```powershell
     python -m venv .venv
     .venv\Scripts\Activate.ps1
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv .venv
     source .venv/bin/activate
     ```

3. **Install dependencies:**

   ```bash
   pip install -r requirements.txt
   ```

4. **Configure your `.env` file** using the variables listed above.

5. **Start the FastAPI server:**

   ```bash
   python app.py
   ```
   *(Or run `uvicorn app:app --host 127.0.0.1 --port 8000 --reload`.)*

6. **Open the app in your browser:**

   Visit [http://127.0.0.1:8000](http://127.0.0.1:8000).

---

## Running with Docker

1. **Build the image:**

   ```bash
   docker build -t tripmate-ai .
   ```

2. **Run the container** (passing your `.env` file):

   ```bash
   docker run -p 8000:8000 --env-file .env tripmate-ai
   ```

3. Open [http://127.0.0.1:8000](http://127.0.0.1:8000). The container binds Uvicorn to `0.0.0.0:8000`.

---

## How to Use

### Web UI

1. Enter a travel request in the text box — for example:
   - `Plan a complete 7 days Japan trip from Bangladesh including flights, hotels and sightseeing under 2 lakhs.`
   - `Plan a 5 days Dubai trip from Dhaka with flights, hotels and sightseeing.`
   - `Give me all country flight info.`
2. Click **Generate Plan** (or press `Ctrl + Enter`).
3. Review the generated travel plan, then optionally:
   - Click **Copy** to copy the formatted text to your clipboard.
   - Click **Download PDF** to save it as `ai-travel-plan.pdf`.

You can also use the built-in quick-prompt pills (`Japan Trip`, `Dubai Trip`, `Thailand Trip`, `Global Flights`). The browser stores your `thread_id` in `localStorage` under the key `travel_thread_id`.

### CLI Test Scripts

- **Run the full multi-agent flow from the terminal:**
  ```bash
  python test.py
  ```
  Prompts for a travel request, executes `run_travel_agent` with `thread_id="test_user"`, and prints the final response.

- **Test flight search directly:**
  ```bash
  python -m tools.flight_tool
  ```

---

## API Reference

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/` | Renders the web UI (`templates/index.html`). |
| `POST` | `/api/travel` | Runs the multi-agent travel planner and returns the result JSON. |
| `GET` | `/health` | Health check returning `{"status": "ok", "message": "AI Travel Planner API is running"}`. |
| `GET` | `/favicon.ico` | Returns an empty JSON object (`{}`). |

### `POST /api/travel`

**Request body:**

```json
{
  "message": "Plan a 5 days Dubai trip from Dhaka with flights, hotels and sightseeing.",
  "thread_id": null
}
```

**Success response (`200 OK`):**

```json
{
  "success": true,
  "thread_id": "user_<uuid>",
  "answer": "...",
  "flight_results": "...",
  "hotel_results": "...",
  "itinerary": "...",
  "llm_calls": 4
}
```

**Error responses:**
- `400 Bad Request` — `message` is empty or whitespace.
- `500 Internal Server Error` — returns `{"success": false, "error": "<details>"}`.

**Example `curl` request:**

```bash
curl -X POST http://127.0.0.1:8000/api/travel \
  -H "Content-Type: application/json" \
  -d '{"message": "Plan a 5 days Dubai trip from Dhaka with flights, hotels and sightseeing."}'
```

---

## Notes & Limitations

- **No Live Ticket Prices:** AviationStack returns live/scheduled flight status data rather than ticket fares. The final prompt explicitly instructs the model to mention when pricing is unavailable.
- **Startup Connection:** `backend.py` connects to PostgreSQL and executes `checkpointer.setup()` on import, so valid `DATABASE_URL` and `GROQ_API_KEY` values are required before starting `app.py` or `test.py`.
- **`llm_calls` Counter:** The `llm_calls` field in the API response counts graph node executions (4 nodes per run), including the two non-LLM tool nodes (`flight_agent` and `hotel_agent`).

---

## Author

**Mohamad Badrawy** — [TripMate-MultiAgent-Travel-Planner](https://github.com/mbadrawy1/TripMate-MultiAgent-Travel-Planner)

## License

This project is licensed under the Apache License 2.0 — see the [LICENSE](LICENSE) file for details.
