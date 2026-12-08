# Ask the Paper: RAG over a published research article

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Naima-Mushfika-Naoum/ask-the-paper-rag/blob/main/RAG_from_scratch.ipynb)
[![Website](https://img.shields.io/badge/demo-GitHub%20Pages-1F5C34)](https://naima-mushfika-naoum.github.io/ask-the-paper-rag/)

A retrieval-augmented generation (RAG) pipeline, built from first principles, that answers questions about
*Semantic Analysis of Strawberry Leaf Scorch for Disease Detection, Symptom Diagnosis, and Severity Prediction* (International Journal of Computational Intelligence Systems 19, 368 (2026), [doi:10.1007/s44196-026-01458-x](https://doi.org/10.1007/s44196-026-01458-x)) and cites the page
each answer comes from.

**[Try the website](https://naima-mushfika-naoum.github.io/ask-the-paper-rag/)**: the answers below with their source passages, full-text search, and the evaluation.

## Pipeline

```mermaid
flowchart LR
  A[PDF] --> B[Clean text: running headers and references removed]
  B --> C[Chunks: 800 chars, 150 overlap, 137 chunks]
  C --> D[Dense index: bge-small-en-v1.5 + ChromaDB]
  C --> E[BM25 index]
  Q[Question] --> D & E
  D --> F[Candidate pool: top-20 from each]
  E --> F
  F --> G[Cross-encoder rerank: ms-marco-MiniLM-L-6-v2]
  G --> H[Top-4 passages]
  H --> I[Qwen2.5-1.5B-Instruct: answer with citations]
```

## Results

Retrieval on 24 questions (16 in the paper's wording, 8 paraphrased).
A question counts as a hit when a top-4 chunk contains the expected answer string.

| Retriever | Hit@4 (all) | MRR@10 (all) | Hit@4 paper wording | Hit@4 paraphrased |
|---|---|---|---|---|
| Hybrid + rerank | 0.75 | 0.672 | 0.75 | 0.75 |
| BM25 | 0.75 | 0.611 | 0.75 | 0.75 |
| Hybrid (RRF) | 0.67 | 0.539 | 0.69 | 0.62 |
| Dense | 0.58 | 0.473 | 0.56 | 0.62 |

The reranker's candidate pool contains the answer for 100% of questions.

With `Hybrid + rerank` retrieval (k = 4), **10 of 24** generated answers contain the expected fact (8 model misses, 6 retrieval misses), and **3 of 3** off-topic questions are refused. Mean time per answer: 1.03 s on CUDA.

The test set is small: one question changes Hit@4 by about 0.04. Per-question ranks are in `results/ranks.csv`
and every generated answer, with its passages, is in `results/answers.json`.

## Run it

Open the notebook in Colab, select a T4 GPU, and run all cells. Section 8 starts a Gradio app; Section 9 rebuilds
this folder, including `docs/index.html`.

## Limitations

- Tables are flattened by PDF text extraction, so answers stored only in tables are the hardest to retrieve.
- Each question is answered independently; the app does not use conversation history.
- Answer correctness is checked by string matching, which undercounts correct paraphrased answers.
- One paper and 24 questions: the comparison shows direction, not statistical significance.

## Citation

```bibtex
@article{mushfika2026semantic,
  title   = {Semantic Analysis of Strawberry Leaf Scorch for Disease Detection, Symptom Diagnosis, and Severity Prediction},
  author  = {Mushfika, Naima and Jaha, Emad Sami},
  journal = {International Journal of Computational Intelligence Systems},
  volume  = {19},
  pages   = {368},
  year    = {2026},
  doi     = {10.1007/s44196-026-01458-x}
}
```

The paper is published open access under CC BY 4.0.
