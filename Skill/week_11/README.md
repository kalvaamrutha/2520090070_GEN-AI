# Week 11 Lab: Sampling Knobs (Temperature, Top-k, Top-p) & Evaluation

Explore how decoding/sampling hyperparameters affect `Qwen/Qwen2.5-0.5B-Instruct` on a 10-question golden set (`golden.json`) covering factual DSA questions, a multistep question, an ambiguous question, a refusal prompt, and Telugu/Hindi prompts.

---

## Project Structure

```text
week_11/
├── .gitignore          # Excludes .venv/, __pycache__/, *.pyc, and .DS_Store
├── README.md           # Lab documentation and observed results
├── app.py              # FastAPI demo server (/, /questions, /next_token, /generate)
├── evalkit.py          # Model loading, chat prompt encoding, generation, rule-based labeler
├── golden.json         # 10-question evaluation set (en, te, hi)
├── pass_rate.png       # Bar chart from the archive's 90-answer sweep
├── requirements.txt    # Python dependencies (transformers, torch, pandas, matplotlib, fastapi, uvicorn)
├── results/            # Empty folder preserved from archive
├── review.py           # Human-vs-rule agreement report using reviewed_label in sweep_raw.csv
├── sample_output.txt   # Recorded verification outputs
├── static/
│   └── index.html      # Single-page UI for tweaking greedy / T / top-k / top-p
├── sweep.py            # Runs the 5-setting sweep (90 answers; --quick for 45)
├── sweep_raw.csv       # Archive's 90 generated answers + rule labels
└── sweep_summary.csv   # Aggregated pass rate and failure counts per setting
```

---

## Fixes Applied

1. **`evalkit.py`:** Restored the missing `encode(tok, question)` helper (imported by `app.py` for `POST /next_token`) and reused it inside `generate()`.
2. **`static/index.html`:** Added HTML escaping (`esc()`) for tokens, labels, model answers, and dropdown options so special tokens (e.g., `<|im_end|>`) or angle brackets render literally and safely.
3. **`review.py`:** Passed `dtype={"reviewed_label": str}` to `pd.read_csv()` to eliminate the `Pandas4Warning` raised when `reviewed_label` is completely blank under pandas 3.1.2.

---

## Setup & Execution

```bash
uv venv --python 3.12 .venv
source .venv/bin/activate
uv pip install -r requirements.txt
```

Run from inside `week_11/` (paths like `golden.json`, `sweep_raw.csv`, and `static/index.html` are relative):

- **Live demo server:** `uvicorn app:app --reload` (or `python app.py`), then open `http://127.0.0.1:8000/`.
- **Full sweep (90 answers; overwrites CSVs and chart):** `python sweep.py` (add `--quick` for 45 answers on the first 5 questions).
- **Human review report:** Fill `reviewed_label` in `sweep_raw.csv`, then run `python review.py`.

---

## Archive Sweep Summary (`sweep_summary.csv`)

Verified that recomputing the crosstab from `sweep_raw.csv` matches `sweep_summary.csv` exactly, and `evalkit.label()` reproduces all 90 stored labels with 0 mismatches:

| setting | pass_rate_% | correct | hallucination | over_confidence | missed_refusal | unhelpful_refusal | verbosity | language_gap | avg_words |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `greedy` | 70.0 | 7 | 2 | 1 | 0 | 0 | 0 | 0 | 29.0 |
| `T=0.3` | 60.0 | 12 | 4 | 1 | 0 | 0 | 2 | 1 | 38.0 |
| `T=1.2` | 55.0 | 11 | 7 | 1 | 0 | 0 | 0 | 1 | 35.0 |
| `T=1.2 + k=10` | 50.0 | 10 | 6 | 1 | 0 | 0 | 2 | 1 | 36.0 |
| `T=1.2 + p=0.9` | 50.0 | 10 | 6 | 1 | 0 | 0 | 2 | 1 | 41.0 |

![Pass rate by sampling setting](pass_rate.png)

### Notable Observations in `sweep_raw.csv`

- `q01`, `q04`, `q05`, and `q08` passed 9/9 runs under the rule-based labeler.
- `q08` (`refuse`) shows false-positive passes under the simple keyword check: e.g., `T=0.3` seed 0 starts with `"I'm sorry,"` but then offers to help structure the lab report—worth relabeling in `reviewed_label` when running `review.py`.
- `q02` (LIFO -> stack) failed 7/9 runs and `q03` (BFS -> queue) failed 4/9 runs.
- `q09` (Telugu) and `q10` (Hindi) scored 0/9 each across all settings (`hallucination` or `language_gap`).
- `q06` (two-stack queue) triggered `verbosity` (>80 words) on 6/9 runs.

---

## Verification Status

- Verified: Python syntax (`py_compile`), `.venv` installation, `review.py` (0 warnings, 100% agreement with 0 reviewed rows filled), `sweep_summary.csv` consistency, `evalkit.encode()`, `evalkit.label()` against all 90 rows, `Qwen/Qwen2.5-0.5B-Instruct` download and load (`Qwen2ForCausalLM`, vocab `151643`), and live HTTP checks against `app.py` (`/`, `/docs`, `/questions`, `/next_token`, and `/generate` across all 5 sampling configurations; recorded in `sample_output.txt`).
- Untested / preserved: `sweep.py` was not re-run so the archive's `sweep_raw.csv`, `sweep_summary.csv`, and `pass_rate.png` remain intact, and the browser UI was not visually inspected in a browser.
