# NLPy (Natural Language Processing with Python) — Interview Preparation

> **Target:** Principal Data Engineer (17 YOE)
> **Companies:** Atlassian, Snowflake, Databricks, Uber, Google, Adobe, Confluent
> **Focus:** Production NLP pipelines, LLM architecture, transformer internals, text platform design, scalability, cost optimization

---

## Files

| File | Description |
|---|---|
| [01-Theory-Questions.md](01-Theory-Questions.md) | 30 theory Q&As with Principal-level depth, examples, follow-ups |
| [02-Practical-Questions.md](02-Practical-Questions.md) | 30 hands-on Q&As with code, debugging, architecture decisions |

---

## Topics Covered

### Theory Questions (01-Theory-Questions.md)

| # | Topic |
|---|---|
| Q1 | NLP Pipeline Fundamentals — Tokenization, Stemming, Lemmatization |
| Q2 | Bag of Words, TF-IDF and Sparse Representations |
| Q3 | Word Embeddings — Word2Vec, GloVe, FastText |
| Q4 | Transformer Architecture — Self-Attention, Encoder/Decoder |
| Q5 | BERT — Bidirectional Pretraining, Fine-tuning, Limitations |
| Q6 | Named Entity Recognition (NER) — CRF, Transformer-based, Production |
| Q7 | Text Classification at Scale — Multi-class, Multi-label, Imbalanced Data |
| Q8 | Language Models — GPT, Decoder-only, Training Objectives |
| Q9 | Attention Mechanism — Math, Variants (Sparse, Sliding, Multi-Query) |
| Q10 | Sequence-to-Sequence Models — Translation, Summarization, Machine Translation |
| Q11 | Transfer Learning in NLP — Pretrain/Finetune vs. Train-from-Scratch |
| Q12 | Tokenization Deep Dive — BPE, WordPiece, Unigram, SentencePiece |
| Q13 | Text Preprocessing for Production — Pipeline Design, Unicode, Edge Cases |
| Q14 | Semantic Similarity & Text Embeddings — Cosine, Sentence-BERT, Production |
| Q15 | Information Retrieval — Inverted Index, BM25, Dense Retrieval, Hybrid Search |
| Q16 | RAG (Retrieval-Augmented Generation) — Architecture, Chunking, Reranking |
| Q17 | Large Language Models — Scaling Laws, Mixture of Experts, Architecture Variants |
| Q18 | Prompt Engineering & LLM APIs — Best Practices, Evaluation, Guardrails |
| Q19 | NLP Model Evaluation — Metrics (BLEU, ROUGE, F1, Perplexity), When to Use |
| Q20 | Topic Modeling — LDA, BERTopic, Neural Topic Models |
| Q21 | Dependency Parsing, POS Tagging and Syntactic Analysis |
| Q22 | Aspect-Based Sentiment Analysis — Fine-grained, Production Scenarios |
| Q23 | Speech-to-Text & Text-to-Speech — Whisper, Integration, Pipeline Design |
| Q24 | Multi-lingual NLP — Cross-lingual Embeddings, Translation, Tokenization |
| Q25 | NLP Model Serving — ONNX, TensorRT, Triton, Batch vs. Real-time |
| Q26 | Caching, Rate Limiting and Cost Optimization for LLM APIs |
| Q27 | PII Detection and Data Privacy in NLP Pipelines |
| Q28 | Few-shot, Zero-shot and In-context Learning — Theory, Limitations |
| Q29 | Hallucination, Factuality and LLM Reliability — Mitigation Strategies |
| Q30 | The Future of NLP — Multimodal, Agentic Systems, On-device LLMs |

### Practical Questions (02-Practical-Questions.md)

| # | Topic |
|---|---|
| Q1 | Build a Production Text Preprocessing Pipeline (Unicode, Edge Cases) |
| Q2 | Implement TF-IDF from Scratch and Compare with sklearn |
| Q3 | Build a Word2Vec Training and Evaluation Pipeline |
| Q4 | Implement Self-Attention from Scratch (NumPy) |
| Q5 | Fine-tune BERT for Text Classification (Hugging Face) |
| Q6 | Build a Production NER Pipeline (spaCy + Custom Entities) |
| Q7 | Build a Multi-label Text Classifier (Imbalanced Data) |
| Q8 | Implement a Simple Transformer Encoder (PyTorch) |
| Q9 | Build a Summarization Pipeline (Extractive + Abstractive) |
| Q10 | Implement Semantic Search with Sentence Transformers |
| Q11 | Build a Hybrid Search Engine (BM25 + Dense + Reranking) |
| Q12 | Implement RAG from Scratch (Chunking, Embedding, Retrieval, Generation) |
| Q13 | Build a Prompt Template Engine with Guardrails |
| Q14 | Implement PII Detection and Redaction in Text |
| Q15 | Build a Text Embedding Cache with TTL and Rate Limiting |
| Q16 | Implement a Production-ready Text Chunking Strategy |
| Q17 | Build an LLM Output Evaluator (Factuality, Relevance, Toxicity) |
| Q18 | Debug a Failing NLP Model in Production |
| Q19 | Optimize Transformer Inference (ONNX, Quantization, Batching) |
| Q20 | Build a Multi-tenant NLP Service with Quota Management |
| Q21 | Implement Cross-lingual Semantic Search |
| Q22 | Build a Topic Modeling Pipeline for Support Tickets |
| Q23 | Implement a Text Deduplication Pipeline at Scale |
| Q24 | Build a Real-time Sentiment Analysis Service |
| Q25 | Implement Query Understanding and Intent Classification |
| Q26 | Build a Knowledge Graph from Unstructured Text |
| Q27 | Implement A/B Testing for LLM Prompts and Models |
| Q28 | Build a Document Classification Pipeline with Active Learning |
| Q29 | Implement Continuous Monitoring for NLP Model Drift |
| Q30 | Design a Complete AI Search Platform (End-to-end) |

---

## How to Use

1. **Theory First:** Read the 30 theory questions to build strong conceptual foundations.
2. **Practice Next:** Work through the 30 practical questions implementing real code.
3. **Mock Interviews:** Use the follow-up questions for self-practice.
4. **Review:** Revisit weak areas identified during practice.

---

## Prerequisites for This Interview Prep

- Strong Python, PyTorch and Hugging Face Transformers
- Hands-on experience with production data platforms and ML pipelines
- Familiarity with LLM APIs, vector databases and RAG architecture
- Understanding of distributed systems and cloud infrastructure
