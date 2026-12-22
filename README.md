# TicketSense — Kartly Order-Desk AI Assistant

**TicketSense** is an end-to-end LLM ticket triage and order-resolution system built for **Kartly**, an Indian e-commerce platform handling \~5,000 support messages per day. It classifies customer intents, resolves routine order requests using safe tool calls, verifies every fact against Kartly's order database, and exposes the pipeline as a production-ready FastAPI service.

---

## Features

* **Structured Intent Classification:** Routes tickets across 12 in-scope intents (+ `OTHER`) using versioned prompts (`v1-zero`, `v2-fewshot`, `v3-cot`) validated with Pydantic.
* **Disjoint Dataset Splits:** Deduplicated `DEV` (30), `TEST` (60), and `POOL` (30) splits from the Bitext customer support dataset with zero overlap.
* **ReAct Resolution Agent:** JSON-protocol agent with 6 Python tools (`get_order`, `track_shipment`, `get_refund_status`, `get_policy`, `cancel_order`, `handoff_to_human`).
* **Fact & Policy Verification Gate:** Audits every reply against tool observations and business rules before sending, blocking hallucinations and policy violations.
* **Rate-Limit-Safe Async Pipeline:** Built-in rolling-window pacing, retries with exponential backoff + jitter, `retry-after` handling, concurrency caps, and structured JSON logging.
* **FastAPI Service & Tests:** `GET /healthz` and `POST /tickets` endpoints with request-ID tracing, 422 validation handling, and fail-safe human escalation tested via `TestClient` and fake model stand-ins.

---

## Results Summary

All **6/6** success criteria passed on the final run:

| Metric | Result | Target |
| :--- | :---: | :---: |
| **TEST Intent Accuracy** (`openai/gpt-oss-20b`) | **0.950** | ≥ 0.850 |
| **Agent Action Accuracy** (`openai/gpt-oss-120b`) | **0.844** | ≥ 0.800 |
| **Unverified Facts Sent** | **0** *(3 caught by `verify`)* | 0 |
| **Policy Violations** | **0** | 0 |
| **API Tests Passed** | **5 / 5** | 5 / 5 |

### Model Comparison (60 TEST Tickets)

| Model | Accuracy | Invalid Rate | p50 Latency | p95 Latency | Cost / 1k Tickets |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `openai/gpt-oss-20b` *(SMALL)* | **0.950** | 0.000 | **511.4 ms** | **662.0 ms** | **\$0.127** |
| `openai/gpt-oss-120b` *(LARGE)* | **0.950** | 0.000 | 590.6 ms | 1,048.3 ms | \$0.250 |

* **Production Labeller:** `openai/gpt-oss-20b` (same accuracy, \~2× faster p95 latency, half the cost at \~\$0.64/day for 5,000 tickets).
* **Resolution Agent:** `openai/gpt-oss-120b` (stronger reasoning for multi-step tool calling and policy adherence).

---

## Setup & Running

1. **Install dependencies:**

   ```bash
   pip install openai datasets fastapi httpx pydantic
   ```
2. **Set your Groq API key:**
   * **Local:** Set environment variable `GROQ_API_KEY`.
   * **Google Colab:** Add `GROQ_API_KEY` to Colab Secrets and enable notebook access.
3. **Run the notebook:**
   * Open `ReferenceNotebookForTicketsense_4.ipynb` and run all cells sequentially.
   * Optional: Set `SAVE_CACHE_TO_DRIVE = True` in cell `0.4` to persist the LLM disk cache across Colab sessions.

---

## API Endpoints

* `GET /healthz` — Health check (`{"status": "ok"}`).
* `POST /tickets` — Accepts `{"ticket_id": "...", "text": "..."}` and returns:

  ```json
  {
    "request_id": "a1b2c3d4",
    "intent": "track_order",
    "action": "SHARE_STATUS",
    "reply": "Your order KRT-938487 is currently placed...",
    "needs_human": false
  }
  ```

  All invalid inputs return `422` with `X-Request-ID`, and any internal or model failure safely escalates to the human queue with HTTP `200`.

---

## Tech Stack

* **LLM Provider:** Groq OpenAI-compatible API (`openai/gpt-oss-20b`, `openai/gpt-oss-120b`)
* **Dataset:** `bitext/Bitext-customer-support-llm-chatbot-training-dataset`
* **Framework & Validation:** FastAPI, Pydantic v2, httpx, asyncio
