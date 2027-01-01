# Week 7 Lab: Next-Token Probabilities with GPT-2

Inspect next-token logits, softmax probabilities, and top-5 candidate tokens from `openai-community/gpt2` using Hugging Face `transformers` and PyTorch, then export the results to CSV.

---

## Project Structure

```text
week_7/
├── .gitignore                     # Excludes .venv/, __pycache__/, *.pyc, and .DS_Store
├── README.md                      # Lab documentation and observed output
├── main.py                        # Loads GPT-2, prints top-k next-token probabilities, writes CSV
├── requirements.txt               # Python dependencies (torch, transformers)
├── sample_output.txt              # Saved console output from main.py
└── week7_probability_results.csv  # Generated results (20 rows: 4 prompts × top 5 tokens)
```

---

## Setup & Execution

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

*(On Windows PowerShell: `python -m venv .venv`, `.venv\Scripts\Activate.ps1`, `pip install -r requirements.txt`, `python main.py`.)*

---

## Observed Results (`TOP_K = 5`)

Run environment: macOS (Apple Silicon), Python `3.14.6`, `torch 2.16.0`, `transformers 5.27.1`, model `openai-community/gpt2`.

| Prompt | Input Token IDs | Rank 1 | Rank 2 | Rank 3 | Rank 4 | Rank 5 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `The cat is` | `[464, 3797, 318]` | `' a'` (0.064333) | `' still'` (0.033349) | `' not'` (0.029781) | `' now'` (0.023039) | `' in'` (0.020841) |
| `Artificial intelligence is` | `[8001, 9542, 4430, 318]` | `' a'` (0.120450) | `' the'` (0.052542) | `' not'` (0.043238) | `' an'` (0.030921) | `' now'` (0.020619) |
| `India is a` | `[21569, 318, 257]` | `' country'` (0.078007) | `' very'` (0.030766) | `' nation'` (0.030165) | `' major'` (0.024703) | `' world'` (0.019372) |
| `Machine learning helps` | `[37573, 4673, 5419]` | `' us'` (0.298635) | `' you'` (0.126126) | `' to'` (0.085227) | `' people'` (0.027376) | `' the'` (0.017393) |

Full tabular output is saved in `week7_probability_results.csv` with columns: `Prompt`, `Rank`, `Candidate Token`, `Token ID`, `Probability`.
