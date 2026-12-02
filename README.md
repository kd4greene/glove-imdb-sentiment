# IMDB Sentiment with GloVe: Frozen vs. Fine-Tuned Embeddings

Classifying **IMDB movie reviews** as positive or negative using pretrained **GloVe word embeddings**, and measuring what each design choice is worth.

## Experiments
| Configuration | Validation accuracy |
|---|---|
| Frozen GloVe, averaged embeddings (baseline) | 79.6% |
| **Fine-tuned** GloVe + larger classifier head | 86.7% |
| Vocabulary size and max review length sweeps | up to 87.7% |
| **300-d fine-tuned GloVe** (15M trainable parameters) | **88.3%** |

**Takeaway:** **letting the embeddings learn the task was the biggest jump (+7 points).** Word meanings in general-purpose GloVe aren't tuned for sentiment, so a word like "unpredictable" reads differently in a thriller review. Larger embeddings helped further, at the cost of 15M parameters and longer training.

**Skills:** word embeddings · transfer learning for NLP · text preprocessing · vocabulary and sequence-length trade-offs

<sub>Built for Advanced Machine Learning & AI (DX703), M.S. in Data Science and Artificial Intelligence, Boston University, Fall 2026.</sub>
