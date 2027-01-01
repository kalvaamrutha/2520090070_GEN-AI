# Week 8 Lab: Scaled Dot-Product & Multi-Head Attention

Implement Scaled Dot-Product Attention (with optional causal masking) and Multi-Head Attention from scratch using PyTorch.

---

## Project Structure

```text
week_8/
├── .gitignore         # Excludes .venv/, __pycache__/, *.pyc, and .DS_Store
├── README.md          # Lab documentation and observed output
├── main.py            # Scaled Dot-Product Attention and MultiHeadAttention implementation + demo
├── requirements.txt   # Python dependencies (torch)
└── sample_output.txt  # Saved console output from main.py
```

---

## Setup & Execution

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

*(Note: The handout wrote `pip install requirements.py` as a typo; the correct command is `pip install -r requirements.txt`. On Windows PowerShell: `python -m venv .venv`, `.venv\Scripts\Activate.ps1`, `pip install -r requirements.txt`, `python main.py`.)*

---

## Observed Results

Run environment: macOS (Apple Silicon), Python `3.12.16`, `torch 2.16.0`.

Exact tensor values vary on each run because `torch.randn` is unseeded. Shapes match the expected output:

- **Scaled Dot-Product Attention**
  - Query / Key / Value Shape: `torch.Size([1, 3, 4])`
  - Output Shape: `torch.Size([1, 3, 4])`
- **Multi-Head Attention**
  - Input Shape: `torch.Size([1, 3, 8])`
  - Number of Heads: `2`
  - Attention Weights Shape: `torch.Size([1, 2, 3, 3])`
  - Output Shape: `torch.Size([1, 3, 8])`

Full output from the run is saved in `sample_output.txt`.
