# Week 4 Lab: Comparison of BPE, WordPiece, and SentencePiece Tokenizers

Compare three subword tokenization approaches—**Byte Pair Encoding (BPE)**, **WordPiece**, and **SentencePiece**—across **English**, **Telugu**, and **Hindi** text, observing how each tokenizer splits text into tokens and comparing token counts.

---

## Project Structure

```text
week_4/
├── .gitignore                 # Ignores .venv, __pycache__, and OS metadata
├── .venv/                     # Local Python virtual environment
├── requirements.txt           # Project dependencies (transformers, sentencepiece)
├── tokenizer_comparison.py    # Script comparing GPT-2, mBERT, and XLM-R tokenizers
└── README.md                  # Lab documentation, observed output, and viva answers
```

---

## Setup & Execution

### 1. Activate the Virtual Environment

From inside `week_4/`:

```bash
source .venv/bin/activate
```

*(If creating the environment from scratch: `python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt`)*

### 2. Run the Program

```bash
python tokenizer_comparison.py
```

---

## Models & Tokenizers Compared

| Tokenizer Approach | Basic Idea | Pretrained Model Used |
| :--- | :--- | :--- |
| **BPE (Byte Pair Encoding)** | Builds subword units by repeatedly merging frequent adjacent symbol pairs. GPT-2 uses byte-level BPE. | `gpt2` |
| **WordPiece** | Uses a learned subword vocabulary; splits words into subword pieces (`##` continuation prefix) when the whole word is absent. | `bert-base-multilingual-cased` |
| **SentencePiece** | A language-independent framework that learns subword units directly from raw text (using `▁` for spaces). XLM-R uses SentencePiece with BPE. | `xlm-roberta-base` |

> **Note:** Because these are real pretrained tokenizers trained on different corpora with different vocabulary sizes (GPT-2 is primarily English-trained; mBERT and XLM-R are multilingual), token-count differences reflect both the tokenization algorithm and each model's vocabulary and training data.

---

## Observed Token Counts

| Language | Input Text | BPE (`gpt2`) | WordPiece (`bert-base-multilingual-cased`) | SentencePiece (`xlm-roberta-base`) |
| :--- | :--- | :---: | :---: | :---: |
| **English** | `Artificial intelligence is changing the world.` | 8 | 10 *(incl. `[CLS]`, `[SEP]`)* | 10 *(incl. `<s>`, `</s>`)* |
| **Telugu** | `కృత్రిమ మేధస్సు ప్రపంచాన్ని మారుస్తోంది.` | 112 | 18 *(incl. `[CLS]`, `[SEP]`)* | 14 *(incl. `<s>`, `</s>`)* |
| **Hindi** | `कृत्रिम बुद्धिमत्ता दुनिया को बदल रही है।` | 68 | 17 *(incl. `[CLS]`, `[SEP]`)* | 14 *(incl. `<s>`, `</s>`)* |

---

## Practice / Viva Questions & Answers

1. **What is tokenization, and why do language models need it?**  
   Tokenization is the process of breaking raw text into smaller units called tokens (words, subwords, characters, or bytes) and mapping them to numeric token IDs. Language models operate on numerical vectors rather than raw strings, so tokenization provides the discrete vocabulary indices needed for embedding lookup and sequence processing.

2. **What is the difference between a word and a subword token?**  
   A word token represents an entire word (delimited by spaces/punctuation), which causes out-of-vocabulary (OOV) issues for rare, misspelled, or morphologically rich words. A subword token represents a smaller meaningful or frequent fragment of a word (such as prefixes, roots, suffixes, or character sequences), allowing models to represent any word without an excessively large vocabulary.

3. **Explain the basic idea of Byte Pair Encoding (BPE).**  
   BPE starts with a base vocabulary of individual characters (or bytes in byte-level BPE) and iteratively counts adjacent symbol pairs in the training corpus, merging the most frequent pair into a new subword symbol until a target vocabulary size is reached.

4. **How does WordPiece split an unknown or rare word?**  
   If a whole word is not in the vocabulary, WordPiece breaks it into the longest matching subword units from left to right. Subsequent pieces inside the word are prefixed with `##` (e.g., `Artificial` → `Arti`, `##ficial`) to mark that they continue the previous piece. If even a character cannot be matched, it falls back to `[UNK]`.

5. **What is SentencePiece? Does SentencePiece always mean the Unigram algorithm?**  
   SentencePiece is a language-independent tokenization framework that treats input text as a raw stream of Unicode characters (including spaces, marked with `▁`) without requiring language-specific pre-tokenization. It does **not** always mean Unigram—SentencePiece supports both **Unigram** and **BPE** models (for example, `xlm-roberta-base` uses SentencePiece with BPE).

6. **Why might GPT-2 split Telugu or Hindi text into more tokens than a multilingual tokenizer?**  
   GPT-2 was trained primarily on English text and uses byte-level BPE with merges learned overwhelmingly for Latin/English byte sequences. Because Telugu and Hindi characters require 3 bytes each in UTF-8 and rarely appear as merged sequences in GPT-2's vocabulary, GPT-2 falls back to individual UTF-8 bytes or tiny byte fragments (112 tokens for Telugu, 68 for Hindi), whereas multilingual models like mBERT and XLM-R include Telugu and Devanagari subwords in their vocabularies.

7. **Does a lower token count always mean that a tokenizer is better? Give a reason.**  
   No. A very large vocabulary could reduce token counts by storing whole rare words, which increases embedding matrix size, memory usage, and sparsity of rare-token training updates. Conversely, slightly smaller subwords can generalize better across inflections and morphology. Tokenizer quality depends on the trade-off between vocabulary size, compression, cross-lingual coverage, and downstream task performance.

8. **What are token IDs, and where are they used?**  
   Token IDs are unique integers assigned to each token in a tokenizer's vocabulary. They are passed as `input_ids` into a language model's embedding layer to look up dense vector representations, and the model's output logits predict the next or masked token IDs before decoding back to text.

9. **Why should we compare tokenizers using the same input sentences?**  
   Using identical input sentences controls for text length, wording, punctuation, and linguistic complexity, ensuring that observed differences in token pieces and counts come from the tokenizers themselves rather than differences in the input data.

10. **What is the difference between token count and the number of characters in a sentence?**  
    Character count measures the total individual Unicode characters (letters, spaces, punctuation) in a string, whereas token count measures how many vocabulary units the tokenizer splits the text into (plus any added special tokens like `[CLS]`, `[SEP]`, `<s>`, `</s>`). Depending on the tokenizer and language, token count can be much smaller than character count (common English words merged into single tokens) or larger than character count (e.g., GPT-2 splitting multi-byte Telugu characters into 3 UTF-8 byte tokens each).
