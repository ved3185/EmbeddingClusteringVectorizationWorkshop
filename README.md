# Lab 3 — Embeddings, Clustering & Vectorization Workshop

Machine Learning Programming (PROG8245)

Prepared for submission by Ved Vishal Patel.

## Notebook

[EmbeddingClusteringVectorizationWorkshop_Fall2025.ipynb](EmbeddingClusteringVectorizationWorkshop_Fall2025.ipynb) is the Fall 2025 instructor workshop notebook. It demonstrates CBOW and Skip-gram Word2Vec on a short sample passage, hierarchical clustering on Brown Corpus word co-occurrences, and lookup from Stanford's pretrained GloVe vectors. The corpus-trained GloVe implementation and shared-corpus comparison requested in Part 2 are still pending.

## Setup

Run these commands in the repository directory using Python 3.12.

```sh
python -m pip install -r requirements.txt
python -m nltk.downloader -d nltk_data brown punkt punkt_tab
python -m jupyter lab EmbeddingClusteringVectorizationWorkshop_Fall2025.ipynb
```

For the pretrained GloVe demo, download Stanford's GloVe 6B archive from the project page and extract the 50-dimensional text file to `glove.6B.50d/glove.6B.50d.txt` relative to the notebook directory.

## Data sources

- The clustering demo uses the first 50 sentences of the Brown Corpus, a collection of published American English text. The NLTK data index lists non-commercial use terms. [Corpus download](https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/corpora/brown.zip) · [NLTK data index and license](https://github.com/nltk/nltk_data/blob/gh-pages/index.xml)
- The pretrained GloVe demo uses Stanford's 50-dimensional GloVe 6B vectors, trained on Wikipedia 2014 and Gigaword 5. [Stanford GloVe downloads and terms](https://nlp.stanford.edu/projects/glove/)
