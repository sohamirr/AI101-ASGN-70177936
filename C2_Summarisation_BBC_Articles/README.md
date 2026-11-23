# Task C2: Abstractive Summarisation of BBC News Articles (XSum)

## Overview
This notebook implements and evaluates supervised sequence-to-sequence models for single-sentence abstractive summarisation on the **BBC XSum** (`EdinburghNLP/xsum`) dataset. Because XSum reference summaries are concise journalist-written teasers that rarely copy sentences verbatim from the article, extractive baselines struggle compared to neural abstractive architectures.

---

## Dataset & Sampling
- **Source:** Hugging Face `EdinburghNLP/xsum`
- **Sampled Subsets (Seed = `42`):**
  - **Train:** `20,000` articles
  - **Validation:** `1,000` articles
  - **Test:** `1,000` articles
- **Exploratory Statistics Computed:**
  - Mean, median, and 95th percentile word counts for articles and summaries
  - Summary-to-article compression ratio
  - Percentage of novel summary bigrams absent from the source article

---

## Models & Baselines
1. **Lead-1 (Extractive Baseline):** Selects the first sentence of the news article (capped at 60 words) as the summary.
2. **Model 1 — GRU Encoder–Decoder with Bahdanau Attention (Trained from Scratch):**
   - Bidirectional GRU encoder + unidirectional GRU decoder with additive attention
   - Vocabulary capped at `25,000` tokens (`min_freq = 3`), source truncated to `400` tokens, target truncated to `40` tokens
   - Trained with AdamW, gradient clipping, and early stopping on validation loss
3. **Model 2 — Fine-Tuned `google/flan-t5-small`:**
   - Pretrained Seq2Seq Transformer fine-tuned on `summarize: <article>` prompts (`max_src_len = 512`, `max_tgt_len = 64`)
   - Decoded using beam search (`num_beams = 4`) with `no_repeat_ngram_size = 3`

---

## Evaluation & Outputs
All systems are evaluated on the `1,000`-article test set using **ROUGE-1**, **ROUGE-2**, and **ROUGE-L** (F1) alongside average generated summary length.

### Generated Artifacts
```text
├── C2_notebook.ipynb            # Complete 6-cell pipeline
├── figures/
│   ├── C2_stats.png             # Article & summary length distributions
│   ├── C2_loss_model1.png       # Model 1 (GRU + Attention) train/val loss curve
│   └── C2_loss_model2.png       # Model 2 (flan-t5-small) train/val loss curve
└── outputs/
    ├── model1_gru_attn.pt       # Best Model 1 checkpoint
    ├── model2_flan_t5_small/    # Fine-tuned Model 2 weights & tokenizer
    └── C2_results.json          # Metrics, corpus stats, 5 examples & 20-item audit log
