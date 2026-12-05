# Lab 9: Abstractive Review Summarization

* **Name:** Fatima Kashif
* **SAP ID:** 70177832
* **Subject:** Introduction to AI (AI-101L)
* **Instructor:** Ateeq ur Rehman

## Overview

This folder contains two sequence-to-sequence models trained on `Reviews.csv` (loaded from `/content/drive/MyDrive/Lab9/Reviews.csv`) to generate short summaries from product review text:

1. **Fine-Tuned `t5-small` (`t5_review_summarizer.ipynb`)**
   * Cleans HTML tags and extra whitespace, filters out generic one-word summaries and summaries shorter than 2 words, samples 30,000 rows, and splits into 28,500 training and 1,500 validation examples.
   * Uses the `summarize: ` prompt prefix (max input length: 128, max target length: 16) and trains for 3 epochs using `Seq2SeqTrainer` (`lr=3e-4`, batch size 32).
   * Evaluates on validation reviews using beam search (`num_beams=4`, `no_repeat_ngram_size=2`).

2. **LSTM Encoder–Decoder with Attention (`lstm_attention_summarizer.ipynb`)**
   * Cleans text (lowercasing, removing HTML tags and non-alphabet characters), filters reviews up to 80 words and summaries up to 8 words (with `sostok` and `eostok` tokens), samples 50,000 rows initially (resulting in 31,864 filtered rows), and splits 90/10 into train (28,677) and validation sets.
   * Builds a TensorFlow/Keras LSTM encoder–decoder with an `Attention` layer (`embed_dim=128`, `latent_dim=256`, vocab sizes 20,000 and 8,000) and trains with Adam and `EarlyStopping`.
   * Performs greedy inference using separate encoder and decoder models.
