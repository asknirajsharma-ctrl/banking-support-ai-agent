# Banking Customer Support AI Agent (Multi-Agent Architecture)

Capstone project for the **Applied Generative AI Specialisation** (Simplilearn).

A multi-agent GenAI assistant for banking customer support. A Classifier Agent reads each customer message, labels it **Positive Feedback**, **Negative Feedback** or **Query**, and a LangGraph conditional edge routes it to the right handler:

| Agent | What it does |
|---|---|
| Classifier Agent | LLM classification with JSON output, few-shot examples, rule-based fallback and reviewer feedback memory |
| Positive Feedback Handler | Warm, personalised thank-you: fixed opening line plus one sentence written by the LLM |
| Negative Feedback Handler | Creates a unique 6-digit ticket in `support_tickets` (status Unresolved) and replies with empathy |
| Query Handler | Extracts the ticket number and returns its live status from the database |

Ticket numbers and statuses always come from the database, never from the model.

## Architecture

```
                           ┌─────────────────────────┐
Customer message ─────────►│     Classifier Agent    │  LLM (JSON) + rules
                           └────────────┬────────────┘
              ┌─────────────────────────┼─────────────────────────┐
      Positive feedback         Negative feedback               Query
              ▼                         ▼                         ▼
  ┌───────────────────────┐ ┌───────────────────────┐ ┌───────────────────────┐
  │   Positive Feedback   │ │   Negative Feedback   │ │     Query Handler     │
  │        Handler        │ │        Handler        │ │                       │
  │                       │ │                       │ │                       │
  │  warm thank-you (LLM) │ │   new 6-digit ticket  │ │   extract ticket no.  │
  │                       │ │   + empathetic reply  │ │    + look up status   │
  └───────────────────────┘ └───────────┬───────────┘ └───────────┬───────────┘
                                        ▼                         ▼
                        ┌──────────────────────────────────────────────────┐
                        │    SQLite: support_tickets, interaction_logs,    │
                        │                  user_feedback                   │
                        └─────────────────────────┬────────────────────────┘
                                                  ▼
                  Evaluation   |   Logs and prompt traces   |   Streamlit UI
```

## LLMOps

- **Evaluation:** 34 labelled test cases (including sarcasm, mixed sentiment, unknown tickets and missing ticket numbers), pass/fail QA checks, routing success rate, confusion matrix, and LLM-as-judge scores for empathy, clarity and relevance
- **Logs and debugging:** every interaction is stored with its full prompt trace; per-agent success, degraded and failure rates
- **Feedback loop:** reviewer corrections are reused by the classifier
- **Streamlit dashboard:** Chat, Test scenarios, Tickets, Logs and debugging, Evaluation

## How to run

1. Install the libraries: `pip install -r requirements.txt`
2. Open `Banking_Customer_Support_MultiAgent_Capstone.ipynb`.
3. In Section 1, enter an OpenAI or Anthropic API key. With no key, the project runs in offline mode with rule-based agents.
4. Run all cells. The notebook writes the `banking_agent/` package, the SQLite database and `app.py`, then runs the evaluation.
5. Start the dashboard from the same folder: `streamlit run app.py`

| Setting | Values |
|---|---|
| `LLM_PROVIDER` | `auto` (default), `openai`, `anthropic`, `mock` |
| `OPENAI_MODEL` / `ANTHROPIC_MODEL` | Model name to use |
| `OPENAI_BASE_URL` | Optional: any OpenAI-compatible endpoint |

API keys are read from environment variables and are never saved in the notebook.

## Project structure (created by the notebook)

```
banking_agent/
  config.py            settings, labels, statuses, LLM provider detection
  llm.py               one client for OpenAI / Anthropic / offline mode
  database.py          SQLite: support_tickets, interaction_logs, user_feedback
  common.py            ticket-number regex, topic detection, trace records
  classifier_agent.py  Agent 1: Classifier
  feedback_agent.py    Agent 2: Feedback Handler (positive + negative)
  query_agent.py       Agent 3: Query Handler
  workflow.py          LangGraph graph + BankingSupportSystem
  evaluation.py        test suite, QA checks, LLM-as-judge
app.py                 Streamlit dashboard
```

## Author

Niraj Sharma
