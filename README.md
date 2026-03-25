# AI & Machine Learning Reading Curriculum

A structured reading order across three layers:

- **Textbooks** — *why* learning works; statistical and mathematical foundations
- **Sutskever Papers** — *how* the field evolved; the key architectural discoveries
- **Applied Books** — *how to build* with what the field produced today

> The three layers must be read together. Most practitioners have only the third layer, which is why their mental models have gaps.

---

## Progress Overview

| Tier | Topic | Items | Done |
|------|-------|-------|------|
| [0](#tier-0--mathematical-prerequisites) | Math Prerequisites | 4 topics | ☐ |
| [1](#tier-1--statistical-foundations) | Statistical Foundations | 2 books | ☐ |
| [2](#tier-2--deep-learning-theory) | Deep Learning Theory | 1 book | ☐ |
| [3A](#tier-3a--information-theory--complexity) | Papers: Information Theory & Complexity | 6 papers | ☐ |
| [3B](#tier-3b--papers-convolutional-networks--vision) | Papers: CNNs & Vision | 4 papers | ☐ |
| [3C](#tier-3c--papers-sequence-models--rnns) | Papers: Sequence Models & RNNs | 6 papers | ☐ |
| [3D](#tier-3d--papers-attention--transformers) | Papers: Attention & Transformers | 3 papers | ☐ |
| [3E](#tier-3e--papers-graphs--relational-reasoning) | Papers: Graphs & Relational Reasoning | 3 papers | ☐ |
| [3F](#tier-3f--papers-generative-models--scaling) | Papers: Generative Models & Scaling | 3 papers | ☐ |
| [4](#tier-4--practical-llm-foundations) | Practical LLM Foundations | 4 books | ☐ |
| [5](#tier-5--pytorch--implementation) | PyTorch & Implementation | 5 books | ☐ |
| [6](#tier-6--apis-prompting--design-patterns) | APIs, Prompting & Design Patterns | 7 books | ☐ |
| [7](#tier-7--rag--retrieval) | RAG & Retrieval | 3 books | ☐ |
| [8](#tier-8--orchestration-frameworks) | Orchestration Frameworks | 3 books | ☐ |
| [9](#tier-9--agents--multi-agent-systems) | Agents & Multi-Agent Systems | 2 books | ☐ |
| [10](#tier-10--model-context-protocol) | Model Context Protocol | 2 books | ☐ |
| [11](#tier-11--security-enterprise--operations) | Security, Enterprise & Operations | 5 books | ☐ |
| [12](#tier-12--leadership--strategy) | Leadership & Strategy | 2 books | ☐ |

---

## Tier 0 — Mathematical Prerequisites

These are free resources, not books to purchase. Shore up any gaps here before Tier 1.

| Topic | Resource | Notes |
|-------|----------|-------|
| Linear Algebra | [3Blue1Brown: Essence of Linear Algebra](https://www.youtube.com/playlist?list=PLZHQObOWTQDPD3MizzM2xVFitgF8hE_ab) | |
| Calculus / Chain Rule | [3Blue1Brown: Essence of Calculus](https://www.youtube.com/playlist?list=PLZHQObOWTQDMsr9K-rj53DwVRMYO3t5Yr) | |
| Probability & Statistics | [Khan Academy: Statistics and Probability](https://www.khanacademy.org/math/statistics-probability) | |
| Information Theory Basics | [Visual Information Theory — Olah](https://colah.github.io/posts/2015-09-Visual-Information/) | |

📓 [Tier 0 Notes](./tier-00-math-prerequisites/NOTES.md)

---

## Tier 1 — Statistical Foundations

**Start here. These build the conceptual vocabulary everything else uses.**

| # | Title | Author | Publisher | Notes |
|---|-------|--------|-----------|-------|
| 1 | Learning from Data: A Short Course | Abu-Mostafa, Magdon-Ismail, Lin | AMLbook | [📓 Notes](./tier-01-statistical-foundations/01-learning-from-data/NOTES.md) |
| 2 | The Elements of Statistical Learning | Hastie, Tibshirani, Friedman | Springer ([free PDF](https://hastie.su.domains/ElemStatLearn/)) | [📓 Notes](./tier-01-statistical-foundations/02-elements-of-statistical-learning/NOTES.md) |

**Why this order:** Abu-Mostafa first because it answers *why learning works at all* before ESL dives into *how to do it*. ESL without that framing is a bag of techniques without a unifying principle.

---

## Tier 2 — Deep Learning Theory

| # | Title | Author | Publisher | Notes |
|---|-------|--------|-----------|-------|
| 3 | Deep Learning | Goodfellow, Bengio, Courville | MIT Press ([free online](https://www.deeplearningbook.org/)) | [📓 Notes](./tier-02-deep-learning-theory/03-deep-learning-goodfellow/NOTES.md) |

**Reading strategy:** Skim Part 1 (math review). Read Part 2 carefully. Read Part 3 alongside the Sutskever papers in Tier 3 — the sequence modeling chapter before Tier 3C, the generative models chapter before Tier 3F.

---

## Tier 3 — The Sutskever / Ilya Paper List

> "If you really learn all of these, you'll know 90% of what matters today."
> — Ilya Sutskever to John Carmack

These papers were given by Ilya Sutskever (OpenAI co-founder) to John Carmack when Carmack asked how to get up to speed on AI. The list was reconstructed from community sources and has not been canonically published by Sutskever. Read them in thematic clusters, not as a flat list.

### Tier 3A — Papers: Information Theory & Complexity

*Read first — establishes the philosophical grounding for why compression = intelligence.*

| # | Paper | Author(s) | Link | Notes |
|---|-------|-----------|------|-------|
| P1 | The First Law of Complexodynamics | Scott Aaronson | [Blog](https://scottaaronson.blog/?p=762) | |
| P2 | The Coffee Automaton | Aaronson et al. | [arXiv](https://arxiv.org/abs/1405.6903) | |
| P3 | Kolmogorov Complexity and Algorithmic Randomness | Shen, Uspensky, Vereshchagin | [PDF](https://www.lirmm.fr/~ashen/kolmbook-eng-scan.pdf) | |
| P4 | A Tutorial Introduction to MDL | Peter Grunwald | [arXiv](https://arxiv.org/abs/math/0406077) | |
| P5 | Keeping Neural Networks Simple (MDL for Weights) | Hinton & van Camp | [PDF](https://www.cs.toronto.edu/~hinton/absps/colt93.pdf) | |
| P6 | Machine Super Intelligence (thesis) | Shane Legg | [PDF](https://www.vetta.org/documents/Machine_Super_Intelligence.pdf) | |

📓 [Tier 3A Notes](./tier-03-sutskever-papers/3a-information-theory-complexity/NOTES.md)

---

### Tier 3B — Papers: Convolutional Networks & Vision

*Read after Goodfellow Chapter 9. The story of how deep learning proved itself.*

| # | Paper | Author(s) | Link | Notes |
|---|-------|-----------|------|-------|
| P7 | ImageNet Classification with Deep CNNs (AlexNet) | Krizhevsky, Sutskever, Hinton | [NeurIPS](https://papers.nips.cc/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html) | |
| P8 | Deep Residual Learning for Image Recognition (ResNet) | He et al. | [arXiv](https://arxiv.org/abs/1512.03385) | |
| P9 | Identity Mappings in Deep Residual Networks | He et al. | [arXiv](https://arxiv.org/abs/1603.05027) | |
| P10 | Multi-Scale Context Aggregation by Dilated Convolutions | Yu & Koltun | [arXiv](https://arxiv.org/abs/1511.07122) | |

📓 [Tier 3B Notes](./tier-03-sutskever-papers/3b-convolutional-networks-vision/NOTES.md)

---

### Tier 3C — Papers: Sequence Models & RNNs

*Read after Goodfellow Chapter 10. Start with the blog posts — they are the best intuition primers available.*

| # | Paper | Author(s) | Link | Notes |
|---|-------|-----------|------|-------|
| P11 | The Unreasonable Effectiveness of RNNs | Andrej Karpathy | [Blog](https://karpathy.github.io/2015/05/21/rnn-effectiveness/) | |
| P12 | Understanding LSTM Networks | Christopher Olah | [Blog](https://colah.github.io/posts/2015-08-Understanding-LSTMs/) | |
| P13 | Recurrent Neural Network Regularization | Zaremba et al. | [arXiv](https://arxiv.org/abs/1409.2329) | |
| P14 | Neural Turing Machines | Graves et al. | [arXiv](https://arxiv.org/abs/1410.5401) | |
| P15 | Pointer Networks | Vinyals et al. | [arXiv](https://arxiv.org/abs/1506.03134) | |
| P16 | Order Matters: Sequence to Sequence for Sets | Vinyals et al. | [arXiv](https://arxiv.org/abs/1511.06391) | |

📓 [Tier 3C Notes](./tier-03-sutskever-papers/3c-sequence-models-rnns/NOTES.md)

---

### Tier 3D — Papers: Attention & Transformers

*The pivot point of the entire curriculum. Read the Annotated Transformer alongside the Vaswani paper, not after.*

| # | Paper | Author(s) | Link | Notes |
|---|-------|-----------|------|-------|
| P17 | Neural Machine Translation by Jointly Learning to Align and Translate | Bahdanau et al. | [arXiv](https://arxiv.org/abs/1409.0473) | |
| P18 | Attention Is All You Need | Vaswani et al. | [arXiv](https://arxiv.org/abs/1706.03762) | |
| P19 | The Annotated Transformer | Sasha Rush et al. | [Blog + Code](https://nlp.seas.harvard.edu/annotated-transformer/) | |

📓 [Tier 3D Notes](./tier-03-sutskever-papers/3d-attention-transformers/NOTES.md)

---

### Tier 3E — Papers: Graphs & Relational Reasoning

| # | Paper | Author(s) | Link | Notes |
|---|-------|-----------|------|-------|
| P20 | Neural Message Passing for Quantum Chemistry | Gilmer et al. | [arXiv](https://arxiv.org/abs/1704.01212) | |
| P21 | A Simple Neural Network Module for Relational Reasoning | Santoro et al. | [arXiv](https://arxiv.org/abs/1706.01427) | |
| P22 | Relational Recurrent Neural Networks | Santoro et al. | [arXiv](https://arxiv.org/abs/1806.01822) | |

📓 [Tier 3E Notes](./tier-03-sutskever-papers/3e-graphs-relational-reasoning/NOTES.md)

---

### Tier 3F — Papers: Generative Models & Scaling

*Scaling Laws is the most important paper in this cluster for understanding the current LLM moment.*

| # | Paper | Author(s) | Link | Notes |
|---|-------|-----------|------|-------|
| P23 | Variational Lossy Autoencoder | Xi Chen et al. | [arXiv](https://arxiv.org/abs/1611.02731) | |
| P24 | Deep Speech 2 | Dario Amodei et al. | [arXiv](https://arxiv.org/abs/1512.02595) | |
| P25 | Scaling Laws for Neural Language Models | Kaplan et al. | [arXiv](https://arxiv.org/abs/2001.08361) | |

📓 [Tier 3F Notes](./tier-03-sutskever-papers/3f-generative-models-scaling/NOTES.md)

---

## Tier 4 — Practical LLM Foundations

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 4 | Mastering NLP from Foundations to LLMs | Packt | [📓 Notes](./tier-04-practical-llm-foundations/04-mastering-nlp/NOTES.md) |
| 5 | Transformers for Natural Language Processing, 3E | Packt | [📓 Notes](./tier-04-practical-llm-foundations/05-transformers-for-nlp/NOTES.md) |
| 6 | Hands-On Large Language Models | O'Reilly | [📓 Notes](./tier-04-practical-llm-foundations/06-hands-on-large-language-models/NOTES.md) |
| 7 | Generative AI Foundations in Python | Packt | [📓 Notes](./tier-04-practical-llm-foundations/07-generative-ai-foundations-python/NOTES.md) |

---

## Tier 5 — PyTorch & Implementation

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 8 | Machine Learning with PyTorch and Scikit-Learn | Packt | [📓 Notes](./tier-05-pytorch-implementation/08-ml-with-pytorch-sklearn/NOTES.md) |
| 9 | Mastering PyTorch, 2E | Packt | [📓 Notes](./tier-05-pytorch-implementation/09-mastering-pytorch/NOTES.md) |
| 10 | AI and ML for Coders in PyTorch | O'Reilly | [📓 Notes](./tier-05-pytorch-implementation/10-ai-ml-coders-pytorch/NOTES.md) |
| 11 | Generative AI with Python and PyTorch | Packt | [📓 Notes](./tier-05-pytorch-implementation/11-generative-ai-python-pytorch/NOTES.md) |
| 12 | Modern Computer Vision with PyTorch, 2E *(optional)* | Packt | [📓 Notes](./tier-05-pytorch-implementation/12-modern-computer-vision-pytorch/NOTES.md) |

---

## Tier 6 — APIs, Prompting & Design Patterns

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 13 | Practical Generative AI with ChatGPT *(skim)* | Packt | [📓 Notes](./tier-06-apis-prompting-patterns/13-practical-genai-chatgpt/NOTES.md) |
| 14 | Building AI Applications with OpenAI APIs | Packt | [📓 Notes](./tier-06-apis-prompting-patterns/14-building-ai-apps-openai/NOTES.md) |
| 15 | Azure OpenAI Essentials *(if Azure in stack)* | Packt | [📓 Notes](./tier-06-apis-prompting-patterns/15-azure-openai-essentials/NOTES.md) |
| 16 | Visualizing Generative AI | O'Reilly | [📓 Notes](./tier-06-apis-prompting-patterns/16-visualizing-generative-ai/NOTES.md) |
| 17 | Prompt Engineering for Generative AI | O'Reilly | [📓 Notes](./tier-06-apis-prompting-patterns/17-prompt-engineering-genai/NOTES.md) |
| 18 | LLM Design Patterns | Packt | [📓 Notes](./tier-06-apis-prompting-patterns/18-llm-design-patterns/NOTES.md) |
| 19 | Generative AI Design Patterns | O'Reilly | [📓 Notes](./tier-06-apis-prompting-patterns/19-generative-ai-design-patterns/NOTES.md) |

---

## Tier 7 — RAG & Retrieval

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 20 | Building Data-Driven Applications with LlamaIndex | Packt | [📓 Notes](./tier-07-rag-retrieval/20-llamaindex/NOTES.md) |
| 21 | RAG-Driven Generative AI | Packt | [📓 Notes](./tier-07-rag-retrieval/21-rag-driven-generative-ai/NOTES.md) |
| 22 | Unlocking Data with Generative AI and RAG *(skim)* | Packt | [📓 Notes](./tier-07-rag-retrieval/22-unlocking-data-genai-rag/NOTES.md) |

---

## Tier 8 — Orchestration Frameworks

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 23 | Generative AI with LangChain, 2E | Packt | [📓 Notes](./tier-08-orchestration-frameworks/23-genai-langchain/NOTES.md) |
| 24 | Learning LangChain | O'Reilly | [📓 Notes](./tier-08-orchestration-frameworks/24-learning-langchain/NOTES.md) |
| 25 | Building LLM Powered Applications | Packt | [📓 Notes](./tier-08-orchestration-frameworks/25-building-llm-powered-apps/NOTES.md) |

---

## Tier 9 — Agents & Multi-Agent Systems

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 26 | Building Agentic AI Systems | Packt | [📓 Notes](./tier-09-agents-multiagent/26-building-agentic-ai-systems/NOTES.md) |
| 27 | Building Applications With AI Agents: Designing and Implementing Multiagent Systems | O'Reilly | [📓 Notes](./tier-09-agents-multiagent/27-building-apps-with-ai-agents/NOTES.md) |

---

## Tier 10 — Model Context Protocol

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 28 | Learn Model Context Protocol with Python | Packt | [📓 Notes](./tier-10-model-context-protocol/28-mcp-with-python/NOTES.md) |
| 29 | Learn Model Context Protocol with TypeScript | Packt | [📓 Notes](./tier-10-model-context-protocol/29-mcp-with-typescript/NOTES.md) |

---

## Tier 11 — Security, Enterprise & Operations

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 30 | The Developer's Playbook for Large Language Model Security | O'Reilly | [📓 Notes](./tier-11-security-enterprise-ops/30-llm-security-playbook/NOTES.md) |
| 31 | LLMs in Enterprise | Packt | [📓 Notes](./tier-11-security-enterprise-ops/31-llms-in-enterprise/NOTES.md) |
| 32 | LLM Engineer's Handbook | Packt | [📓 Notes](./tier-11-security-enterprise-ops/32-llm-engineers-handbook/NOTES.md) |
| 33 | Essential Guide to LLMOps | Packt | [📓 Notes](./tier-11-security-enterprise-ops/33-essential-guide-llmops/NOTES.md) |
| 34 | LLMOps | O'Reilly | [📓 Notes](./tier-11-security-enterprise-ops/34-llmops-oreilly/NOTES.md) |

---

## Tier 12 — Leadership & Strategy

*Read last. These land differently once you have built real things.*

| # | Title | Publisher | Notes |
|---|-------|-----------|-------|
| 35 | The Engineering Executive's Primer | O'Reilly | [📓 Notes](./tier-12-leadership-strategy/35-engineering-executives-primer/NOTES.md) |
| 36 | Crafting Engineering Strategy | O'Reilly | [📓 Notes](./tier-12-leadership-strategy/36-crafting-engineering-strategy/NOTES.md) |

---

## How the Three Layers Map to Each Other

| Layer | Purpose | Sources |
|-------|---------|---------|
| **Textbooks** (Tiers 1–2) | Why learning works; statistical and mathematical grounding | Abu-Mostafa, Hastie, Goodfellow |
| **Papers** (Tier 3) | How the field actually evolved; the key architectural ideas | Sutskever / Ilya list |
| **Applied books** (Tiers 4–12) | How to build things with what the field produced | Humble Bundle |

---

## Recommended Entry Point

If you are already working with LLMs professionally, enter at **Tier 1** and move fast. Abu-Mostafa will take a focused weekend. ESL is a multi-week project — read the priority chapters and use the rest as reference.

For the papers, the highest-leverage reads for agent and orchestration work are:

- **Scaling Laws** (3F) — the empirical foundation for why the current moment is different
- **Attention Is All You Need + Annotated Transformer** (3D) — you should be able to read the architecture and know what every component does
- **Neural Turing Machines** (3C) — the conceptual ancestor of tool-using LLMs
- **Relational Recurrent Neural Networks** (3E) — maps to state management in multi-agent systems

---

*Generated from curriculum discussion. Update the progress table as you complete each tier.*
