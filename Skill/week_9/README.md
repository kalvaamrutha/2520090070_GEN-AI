# Week 9 Lab: Visualizing Attention in BERT vs GPT-2

Extract and visualize self-attention matrices from `bert-base-uncased` (encoder-only, bidirectional) and `gpt2` (decoder-only, causal masked) using Hugging Face `transformers`, PyTorch, Matplotlib, and Seaborn.

---

## Project Structure

```text
week_9/
├── .gitignore                   # Excludes .venv/, __pycache__/, *.pyc, and .DS_Store
├── README.md                    # Lab documentation and observed output
├── bert_multihead_grid.png      # 2×2 grid of BERT Layer 1, Heads 1–4
├── bert_vs_gpt2_attention.png   # Side-by-side Layer 6, Head 4 comparison (BERT vs GPT-2)
├── main.py                      # Extracts attentions and generates both heatmap figures
├── requirements.txt             # Python dependencies (torch, transformers, numpy, matplotlib, seaborn)
└── sample_output.txt            # Saved stdout from main.py
```

---

## Setup & Execution

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

*(For headless runs without opening GUI windows, run `MPLBACKEND=Agg python main.py`. On Windows PowerShell: `python -m venv .venv`, `.venv\Scripts\Activate.ps1`, `pip install -r requirements.txt`, `python main.py`.)*

---

## Observed Results

Run environment: macOS (Apple Silicon), Python `3.12.16`, `torch 2.16.0`, `transformers 5.27.1`, `numpy 2.6.0`, `matplotlib 3.11.2`, `seaborn 0.13.2`.

Input sentence: `"The animal didn't cross the street because it was too tired."`

### Extracted Shapes (`sample_output.txt`)

- `BERT layers: 12, tensor shape per layer: (1, 12, 16, 16)`
  - Tokens (`16`): `['[CLS]', 'the', 'animal', 'didn', "'", 't', 'cross', 'the', 'street', 'because', 'it', 'was', 'too', 'tired', '.', '[SEP]']`
- `GPT-2 layers: 12, tensor shape per layer: (1, 12, 13, 13)`
  - Tokens (`13`): `['The', '·animal', '·didn', "'t", '·cross', '·the', '·street', '·because', '·it', '·was', '·too', '·tired', '.']`

### Key Heatmap Observations (Layer 6, Head 4)

- **BERT (`bert-base-uncased`) — Bidirectional:**
  - `it` → `animal`: `0.1495` vs `it` → `street`: `0.0202`
  - Strong delimiter attention column on `[SEP]` (`it` → `[SEP]`: `0.3806`, mean across queries: `0.5655`).
- **GPT-2 (`gpt2`) — Causal Masked:**
  - Upper-triangular max weight: `0.000000` (future tokens strictly masked).
  - `·it` → `·animal`: `0.1108` vs `·it` → `·street`: `0.0316`
  - Strong initial-token attention column on `The` (`·it` → `The`: `0.3281`, mean across queries: `0.5402`).

### Notes

- `BertModel` logs `UNEXPECTED` keys for pretraining MLM/NSP heads (`cls.predictions.*`, `cls.seq_relationship.*`) because `AutoModel` loads only the base encoder; these can be ignored.
- Under `MPLBACKEND=Agg`, `plt.show()` emits a `UserWarning` about a non-interactive canvas, after both PNG figures have already been saved.
