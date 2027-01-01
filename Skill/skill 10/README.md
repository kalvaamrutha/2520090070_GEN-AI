# Week 10 Lab: BERT vs DistilGPT-2 vs Flan-T5 Web App

Compare three Transformer families behind one FastAPI server:

- **Encoder-only:** `bert-base-uncased` (`fill-mask`)
- **Decoder-only:** `distilgpt2` (`text-generation`, greedy decoding)
- **Encoder–decoder:** `google/flan-t5-small` (`AutoModelForSeq2SeqLM`)

---

## Project Structure

```text
skill 10/
├── .gitignore          # Excludes .venv/, __pycache__/, *.pyc, and .DS_Store
├── README.md           # Lab documentation and observed output
├── app.py              # FastAPI server exposing /, /compare, /golden, and /docs
├── requirements.txt    # Python dependencies (transformers, torch, sentencepiece, protobuf, fastapi, uvicorn)
├── sample_output.txt   # Saved HTTP test responses from /, /docs, /compare, and /golden
└── static/
    └── index.html      # Single-page UI calling POST /compare
```

---

## Setup & Execution

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
uvicorn app:app --reload
```

*(Alternatively, `python app.py` starts Uvicorn on `127.0.0.1:8000`. Run from inside `skill 10/`, because `GET /` serves the relative path `static/index.html`.)*

Endpoints:

- `http://127.0.0.1:8000/` — Web comparison UI (`POST /compare`)
- `http://127.0.0.1:8000/compare` — JSON comparison endpoint (`bert_text`, `text`, optional `context`)
- `http://127.0.0.1:8000/golden` — Runs the 5-item DSA golden set and returns per-model scores
- `http://127.0.0.1:8000/docs` — Interactive Swagger UI

---

## Observed Results

Run environment: macOS (Apple Silicon), Python `3.12.16`, `torch 2.16.0`, `transformers 5.27.1`, `sentencepiece 0.2.3`, `protobuf 7.37.1`, `fastapi 0.170.9`, `uvicorn 0.58.0`.

Full HTTP responses are saved in [sample_output.txt](sample_output.txt).

### Endpoint Checks

- `GET /` → `200 OK` (`text/html; charset=utf-8`, 2627 bytes)
- `GET /docs` → `200 OK` (`text/html; charset=utf-8`)
- `POST /compare` (default question, no context):
  - BERT: `this (0.338), the (0.148), cyclic (0.028)` `[517 ms]`
  - DistilGPT-2: `LIFO is a LIFO order that is used to determine the number of LIFO orders. LIFO` `[524 ms]`
  - Flan-T5-small: `arithmetic` `[43 ms]`
- `POST /compare` (with LIFO/FIFO context):
  - BERT: `queue (0.7), precedence (0.01), stack (0.009)` `[182 ms]`
  - DistilGPT-2: `LIFO order.\nQuestion: Which data structure uses LIFO order?\nAnswer: LIFO order.` `[160 ms]`
  - Flan-T5-small: `queue` `[15 ms]`
- `POST /compare` (sentence start, missing `[MASK]`):
  - BERT: `Add [MASK] to the BERT sentence (0)` `[0 ms]`
  - DistilGPT-2: `bit more complex than the LIFO order, but it is still a bit more complex than the LIFO order.` `[252 ms]`
  - Flan-T5-small: `compass` `[22 ms]`

### Golden Set (`GET /golden`)

| Question | Expected | BERT | DistilGPT-2 | Flan-T5-small |
| --- | --- | --- | --- | --- |
| Which data structure uses LIFO order? | `stack` | `database` | `bit` | `sys` |
| Which data structure uses FIFO order? | `queue` | `database` | `bit` | `advance` |
| Which search halves a sorted array at every step? | `binary` | `a` | `the` | `sorted` |
| Which graph traversal uses a queue? | `breadth` | `breadth` (hit) | `a` | `sys` |
| A function that calls itself is called what? | `recursive` | `call` | `function` | `a` |
| **Score** | **5** | **1 / 5** | **0 / 5** | **0 / 5** |

### Notes

- `google/flan-t5-small` emits a startup warning about `shared.weight` and `lm_head.weight` having different values and remaining untied; this matches its checkpoint (`tie_word_embeddings: false` in `config.json`).
- `flan-t5-small` produced identical outputs and encoder hidden states under both `transformers 5.27.1` and `4.57.3` (e.g., `"l'ondre"` for `"What is the capital of France?"`), so its low zero-shot accuracy is a limitation of the small (~77M) model with greedy decoding, not a `transformers 5.x` regression.
- `bert-base-uncased` logs `UNEXPECTED` keys (`cls.seq_relationship.*`, `bert.pooler.dense.*`) when loaded as `BertForMaskedLM`; these can be ignored.
- `static/index.html` only calls `POST /compare`; use `GET /golden` directly or through `/docs` to run the golden-set check.
