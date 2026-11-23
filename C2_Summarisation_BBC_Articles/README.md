# Task C2: Abstractive Summarisation of BBC News Articles (XSum)

Source Dataset: Downloaded directly from Hugging Face via EdinburghNLP/xsum (the BBC XSum single-sentence news summarisation dataset), fetched programmatically during notebook execution rather than manually downloaded and committed as raw files.

Reproducible Subsampling (seed = 42): From the loaded dataset splits, the notebook samples 20,000 training articles, 1,000 validation articles, and 1,000 test articles so experiments run reproducibly within a manageable compute budget.
