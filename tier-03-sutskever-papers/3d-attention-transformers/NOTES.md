# 3D: Attention & Transformers

**Type:** Research Papers / Blog Posts
**Cluster:** Sutskever List — Group D
**Read order:** Fourth cluster — the pivot point of the entire curriculum

## Why This Cluster Matters

This is the most important cluster in the list. The Bahdanau paper introduced attention as a mechanism for sequence models. The Vaswani paper showed you could build the entire model out of attention and nothing else. Every LLM in existence today is a scaled-up descendant of the Vaswani architecture. Read the Annotated Transformer alongside the original paper, not after — Rush's line-by-line implementation turns an abstract paper into something you can actually run.

---

## Papers in This Cluster

| # | Paper | Author(s) | Link | Read |
|---|-------|-----------|------|------|
| 1 | Neural Machine Translation by Jointly Learning to Align and Translate | Bahdanau et al. | https://arxiv.org/abs/1409.0473 | [ ] |
| 2 | Attention Is All You Need | Vaswani et al. | https://arxiv.org/abs/1706.03762 | [ ] |
| 3 | The Annotated Transformer (blog + code) | Sasha Rush et al. | https://nlp.seas.harvard.edu/annotated-transformer/ | [ ] |

---

## Status

- [ ] Not started
- [ ] In progress
- [ ] Complete

---

## Paper Notes

---

### 1. Neural Machine Translation — Bahdanau et al.

**Read:** [ ]

#### Summary


#### The Alignment Mechanism — How Attention Was Born


#### What Problem It Solved (Fixed-Length Encoder Bottleneck)


#### Questions Raised


---

### 2. Attention Is All You Need — Vaswani et al.

**Read:** [ ]

#### Summary


#### The Transformer Architecture

- Multi-head self-attention
- Positional encoding
- Feed-forward layers
- Encoder-decoder structure

#### Key Equations to Understand

- Scaled dot-product attention: `Attention(Q,K,V) = softmax(QK^T / sqrt(d_k))V`

#### Why "All You Need"


#### What Was Removed (RNNs) and Why That Mattered for Parallelism


#### Questions Raised


---

### 3. The Annotated Transformer — Rush et al.

**Read:** [ ]

#### Notes on the Implementation


#### Parts That Were Confusing in the Paper but Clear in Code


#### Things to Try Running Yourself


---

## Cross-Paper Synthesis

> Draw the line from Bahdanau attention → multi-head self-attention → the models in your Tier 4+ books.

