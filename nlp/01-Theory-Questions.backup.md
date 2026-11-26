| **RTL/LTR mixing** | English text containing Arabic or Hebrew | Use proper bidirectional text handling |
| **Mojibake (double encoding)** | "cafÃ©" (UTF-8 bytes interpreted as Latin-1) | Detect encoding with `chardet`; re-encode |
| **Emoji / CJK characters** | "Great job! 🚀 太好了" | Use character-level tokenizers or SentencePiece |
| **HTML/XML artifacts** | "<p>Hello</p>" scraped from web | Strip tags with `BeautifulSoup`; handle entities |

**Production Considerations:**
- **Pipeline versioning**: Version preprocessing config alongside model weights; a tokenizer change breaks reproducibility
- **Streaming vs. batch**: For real-time APIs, preprocess in-memory with memoized lookups; for batch, use Spark/Dataflow with UDFs
- **Monitoring**: Track preprocessing failure rate (encoding errors, OOM on long docs); alert on drift in avg document length
- **Latency budget**: Tokenization for BERT takes ~2-5ms/doc on CPU; keep this under 10% of total inference budget
- **Determinism**: Set seeds for any random augmentation; log `unicodedata.normalize` choice explicitly

**Common Interview Mistakes:**
- Assuming `str.split()` is sufficient tokenization — fails on contractions, hyphenated words, CJK
- Not handling Unicode normalization — causes duplicate entries ("café" vs "café")
- Over-aggressive cleaning: removing punctuation destroys sentiment signals (e.g., "not bad!" vs "not bad")
- Ignoring the difference between sentence-level and document-level preprocessing

**Likely Follow-up Questions:**
1. **How would you handle preprocessing for a multi-lingual document containing English, Chinese, and Arabic?** Use language detection (e.g., `langdetect` or fastText LID) per segment; apply language-specific tokenizers (jieba for Chinese, ArabicTokenizer for Arabic); use Unicode segmentation boundaries (UAX #29) as a universal fallback.
2. **How do you version and reproduce preprocessing pipelines?** Serialize the pipeline config (regexes, stopwords list version, normalization mode) as JSON/YAML alongside model artifacts in MLflow or a similar registry; include a `preprocessing_hash` in model metadata.

---

## Q14. Semantic Similarity & Text Embeddings — Cosine, Sentence-BERT, Production

How do you compute semantic similarity between documents, and what's the production architecture for an embedding-based similarity service?

**Answer:** Semantic similarity measures whether two texts convey similar meaning. There are three main approaches:

**1. Word-level embedding averaging (naive):**
```python
# Averages word vectors — ignores word order
from sentence_transformers import SentenceTransformer
model = SentenceTransformer('all-MiniLM-L6-v2')
embeddings = model.encode(["The cat sat on the mat", "A feline was sitting on a rug"])
similarity = (embeddings[0] * embeddings[1]).sum() / (
    np.linalg.norm(embeddings[0]) * np.linalg.norm(embeddings[1])
)  # cosine similarity
```

**2. Sentence-BERT (Siamese network with mean pooling):**
```
Input: "The cat sat on the mat"
   → BERT encoder (12-layer Transformer)
   → [CLS] token or mean-pooled hidden states
   → L2-normalized 384-d vector (MiniLM)
   → Cosine similarity = dot product (after normalization)
```

Training uses a triplet loss or multiple similarity pairs:
```
Triplet Loss = max(0, cos(anchor, negative) - cos(anchor, positive) + margin)
```

**3. Production embedding service architecture:**

```mermaid
graph LR
    A[Text Source<br/>API/Batch] --> B[Embedding Service]
    B --> C[(Vector DB<br/>FAISS/Milvus/Pinecone)]
    D[Query] --> B
    B --> C
    C --> E[Top-K Results]
```

| Component | Choices | Trade-off |
|-----------|---------|-----------|
| **Model** | MiniLM (384d, 22M params) vs. all-mpnet-base (768d, 110M) | Speed vs. accuracy; MiniLM: ~5ms/doc, mpnet: ~25ms |
| **Vector DB** | FAISS (in-memory), Milvus (distributed), Pinecone (managed) | Latency/cost vs. scale |
| **Index** | IVF_PQ (quantized, fast) vs. HNSW (higher recall) | Memory vs. recall; HNSW ~95% recall at 10K vectors/sec |
| **Batching** | Dynamic batching (batch sizes 1-32) | Higher throughput; adds 5-50ms latency |

**Index selection guide:**
```python
import faiss
# IVF: 4096 clusters, PQ: 16 sub-vectors, 8 bits each (good for millions of vectors)
index = faiss.IndexIVFPQ(dims, nlist=4096, M=16, nbits=8)
index.train(vectors)  # Must train before adding
index.add(vectors)
D, I = index.search(query_vectors, k=10)
```

**Production Considerations:**
- **Dimensionality**: MiniLM 384d uses ~1.5MB for 100K vectors (float32); mpnet 768d uses 300MB. Choose based on accuracy needs and memory budget.
- **Indexing strategy**: For <100K vectors, brute-force is fine; for 1M+, use IVF_PQ or HNSW; for 10M+, consider disk-based HNSW (hnswlib with M=16, ef_construction=200).
- **Freshness**: Re-embed on update; use change-data-capture from source DB; batch re-embeds every 1-5 minutes for near-real-time.
- **Cost**: Self-hosted FAISS: ~$0.50/hr for 100K vectors on c5.xlarge; Pinecone: ~$250/mo for 1M 384-d vectors at 1000 RPM.

**Common Interview Mistakes:**
- Using cosine similarity on non-normalized embeddings (should normalize vectors first or use dot product on normalized)
- Treating word-level and sentence-level embeddings interchangeably
- Not considering the curse of dimensionality in vector search (>1024 dims degrades index performance)
- Forgetting that embeddings are approximate — 0.92 cosine ≠ identical semantics

**Likely Follow-up Questions:**
1. **How do you handle semantic search for very long documents (>8K tokens)?** Chunk into overlapping segments (e.g., 256-512 tokens with 50-token overlap), embed each chunk, and merge results by chunk with score aggregation (e.g., max score per document, or weighted average by position).
2. **What's the trade-off between dense (embedding) and sparse (BM25) retrieval?** Dense captures semantics ("big" ≈ "large") but can miss rare terms; BM25 excels at exact keyword matching. Hybrid search (combine both with weighted scoring, e.g., 0.5×BM25 + 0.5×dense) gives best recall in production.

---

## Q15. Information Retrieval — Inverted Index, BM25, Dense Retrieval, Hybrid Search

Explain the architecture of a modern search system combining lexical and semantic retrieval.

**Answer:** Modern IR systems combine sparse (lexical) and dense (semantic) retrieval for optimal recall and precision.

**Inverted Index (Lexical Retrieval):**
```
Term → Posting List
"cat" → [doc_id=1, pos=3], [doc_id=4, pos=1], [doc_id=7, pos=5]
"sat" → [doc_id=1, pos=4], [doc_id=5, pos=2]
"mat" → [doc_id=1, pos=6], [doc_id=3, pos=1]
```

**BM25 scoring formula:**
```
BM25(D, Q) = Σ IDF(qi) × (f(qi, D) × (k1 + 1)) / (f(qi, D) + k1 × (1 - b + b × |D|/avgdl))

Where:
  f(qi, D) = term frequency of qi in document D
  |D| = length of document D
  avgdl = average document length in corpus
  k1 = 1.2-2.0 (term frequency saturation)
  b = 0.75 (length normalization)
  IDF(qi) = log((N - n(qi) + 0.5) / (n(qi) + 0.5) + 1)
```

**Hybrid Search Architecture:**

```mermaid
graph TB
    A[Query] --> B{Sparse Retrieval<br/>BM25/ELK}
    A --> C{Dense Retrieval<br/>Embedding + FAISS}
    B --> D[Top-K Sparse]
    C --> E[Top-K Dense]
    D --> F[Reranker<br/>Cross-Encoder]
    E --> F
    F --> G[Final Ranked Results]
```

**Implementation:**
```python
from rank_bm25 import BM25Okapi
import numpy as np

# BM25 index
corpus_tokens = [doc.split() for doc in corpus]
bm25 = BM25Okapi(corpus_tokens)
sparse_scores = bm25.get_scores(query_tokens)

# Dense retrieval
query_emb = embed_model.encode([query])[0]
dense_scores, _ = faiss_index.search(query_emb.reshape(1, -1), k=50)

# Hybrid: reciprocal rank fusion (RRF)
def rrf_score(sparse_ranks, dense_ranks, k=60):
    """Combine rankings without needing score calibration."""
    score = np.zeros(len(corpus))
    for rank, doc_id in enumerate(sparse_ranks):
        score[doc_id] += 1 / (k + rank)
    for rank, doc_id in enumerate(dense_ranks):
        score[doc_id] += 1 / (k + rank)
    return np.argsort(-score)
```

**Reciprocal Rank Fusion (RRF)** vs. weighted score combination:
| Method | Pros | Cons |
|--------|------|------|
| **RRF** | No score calibration needed; robust | Ignores score magnitudes |
| **Weighted combination** | Uses confidence scores | Requires normalization; sensitive to scaling |
| **Cross-encoder reranking** | Highest precision | O(n) re-encoding; 10-100× slower |

**Production Considerations:**
- **Index size**: An inverted index for 10M docs is ~10-50GB (compressed); use FST (Finite State Transducer) for compression (Lucene does this)
- **Refresh strategy**: Near-real-time indexing in Elasticsearch uses segments (merge small segments periodically); for FAISS, use incremental `index.add()`
- **Tuning**: BM25 k1 and b parameters should be tuned per corpus (news: k1=1.5, b=0.75; code search: k1=2.0, b=0.0)
- **Sharding**: Distribute index across nodes by doc_id hash; query broadcasts to all shards, merges results

**Common Interview Mistakes:**
- Confusing BM25 with TF-IDF (BM25 has term frequency saturation and length normalization)
- Assuming embeddings replace keyword search (they complement it; embeddings fail on specific product codes, URLs)
- Not considering that hybrid search doubles infrastructure cost but typically increases recall by 10-20%

**Likely Follow-up Questions:**
1. **How do you handle faceted search with dense retrieval?** Maintain separate inverted indexes for facet fields (category, date, author) in the sparse engine; use dense for full-text; intersect results. Elasticsearch handles this natively.
2. **What is the latency budget breakdown for a search query at scale?** Parsing: 1ms, Sparse retrieval: 2-5ms, Dense retrieval: 5-15ms (vector DB), Reranking (top-50): 50-200ms (cross-encoder). Total: ~60-220ms P99.

---

## Q16. RAG (Retrieval-Augmented Generation) — Architecture, Chunking, Reranking

Design a production RAG system. What are the key architectural decisions and trade-offs?

**Answer:** RAG combines retrieval with generation to ground LLM responses in external knowledge, reducing hallucination and enabling up-to-date answers.

**Core Architecture:**

```mermaid
graph TB
    subgraph "Indexing Pipeline"
        A[Raw Documents] --> B[Chunking<br/>512-1024 tokens]
        B --> C[Embedding<br/>MiniLM/SBERT]
        C --> D[(Vector Store<br/>Pinecone/Milvus)]
        D --> E[Optional: BM25 Index]
    end
    subgraph "Query Pipeline"
        F[User Query] --> G[Query Transform]
        G --> H[Hybrid Retrieval]
        H --> I[(Vector Store)]
        H --> J[(BM25 Index)]
        I --> K[Top-10 Chunks]
        J --> K
        K --> L[Reranker<br/>Cross-Encoder]
        L --> M[Top-3 Ranked]
        M --> N[LLM + Prompt]
        N --> O[Answer + Citations]
    end
```

**Chunking strategies:**

| Strategy | Chunk Size | Best For | Drawback |
|----------|-----------|----------|----------|
| **Fixed token** | 512 tokens, 50 overlap | General documents | Splits semantic units |
| **Sentence boundary** | 3-5 sentences | Articles, blogs | Uneven sizes |
| **Semantic** | By coherence score (BERT embeddings) | Mixed content | Computationally expensive |
| **Recursive** | Try paragraph → sentence → word | Hierarchical docs | Complex implementation |

```python
# Recursive character splitting (LangChain approach)
from langchain.text_splitter import RecursiveCharacterTextSplitter
splitter = RecursiveCharacterTextSplitter(
    chunk_size=1000, chunk_overlap=200,
    separators=["\n\n", "\n", " ", ""]
)
chunks = splitter.split_text(document)
```

**Query transformation techniques:**
1. **HyDE (Hypothetical Document Embeddings)**: Generate a hypothetical answer, embed it for retrieval
2. **Multi-query**: Generate 3-5 rephrasings of the query, retrieve for each, merge results
3. **Step-back prompting**: Generate a higher-level question to retrieve broader context

**Reranking:**
```python
# Cross-encoder reranker (e.g., BGE-reranker, Cohere Rerank)
from sentence_transformers import CrossEncoder
reranker = CrossEncoder('cross-encoder/ms-marco-MiniLM-L-6-v2')
scores = reranker.predict([(query, chunk) for chunk in top_50_chunks])
top_3 = np.argsort(scores)[-3:][::-1]
```

**Production Considerations:**
- **Chunk size tuning**: Too small → loss of context; too large → noise in retrieval. Start with 512 tokens; measure answer quality with human eval.
- **Latency**: Full RAG pipeline: chunk retrieval (10-50ms) + reranking (20-100ms for top-50) + LLM generation (500ms-5s). Target P95 < 3s for chat.
- **Citation/traceability**: Return source document IDs and chunk offsets so users can verify claims.
- **Cost model**: Embedding (3K docs × 512 tokens × $0.0001/1K tokens) + Reranking ($0.0005/query) + LLM ($0.01-0.50/query depending on model and output tokens).

**Common Interview Mistakes:**
- Not including reranking: raw embedding retrieval has ~60-70% recall@5; reranking boosts to 85-90%
- Using only one retrieval method: hybrid (BM25 + dense) captures both keyword and semantic matches
- Ignoring chunk overlap: no overlap means critical information at chunk boundaries is missed
- Not handling retrieval failure: when no relevant chunks found, the LLM should say "I don't know" rather than hallucinate

**Likely Follow-up Questions:**
1. **How do you evaluate RAG quality?** Three metrics: (a) Retrieval recall@K: what % of needed facts are in retrieved chunks; (b) Faithfulness: does the answer stick to retrieved content (check with a factuality LLM); (c) Answer relevance: human-rated quality. Use Ragas framework for automated evaluation.
2. **When would you NOT use RAG?** When the domain knowledge is small enough to fit in context (< 8K tokens), when queries are simple factual lookups (use a database directly), or when real-time sub-100ms response is required (LLM latency dominates).

---

## Q17. Large Language Models — Scaling Laws, Mixture of Experts, Architecture Variants

What are the scaling laws of LLMs, and how do MoE architectures change the game?

**Answer:**

**Chinchilla Scaling Laws (Hoffman et al., 2022):**
Optimal training for a given compute budget:
```
Optimal parameters (N) ∝ C^0.5
Optimal tokens (T) ∝ C^0.5
Where C = total compute budget (FLOPs)

Loss ≈ (N/6T)^(-0.28) + T^(-0.28)
```

This means: for a fixed compute budget, doubling the model size should be paired with doubling the training tokens. Undertrained (too few tokens) is more wasteful than oversized.

| Model | Parameters | Training Tokens | FLOPs | Loss |
|-------|-----------|----------------|-------|------|
| GPT-3 | 175B | ~300B | 3.14e23 | 2.55 |
| Chinchilla | 70B | ~1.4T | 3.14e23 | 2.30 |

**Mixture of Experts (MoE):**

```mermaid
graph LR
    A[Input Token] --> B[Router/Gating Network]
    B --> C1[Expert 1<br/>FFN Layer]
    B --> C2[Expert 2<br/>FFN Layer]
    B --> C3[Expert 3<br/>FFN Layer]
    B --> C4[Expert 4<br/>FFN Layer]
    C1 --> D[Weighted Sum]
    C2 --> D
    C3 --> D
    C4 --> D
    D --> E[Output]
```

**Key MoE properties:**
- **Sparse activation**: Only top-k experts (usually k=2) process each token; the rest are inactive
- **Capacity factor**: total_expert_parameters / active_parameters_per_token; typically 4-8x
- **Total parameters**: can be 100s of billions while activating only 10-20B per token

| Architecture | Total Params | Active Params | Inference Speed | Training Complexity |
|-------------|-------------|---------------|----------------|-------------------|
| Dense (GPT-4) | ~1.8T | ~1.8T | Slow | Standard |
| MoE (Mixtral 8x7B) | 46.7B | 12.9B | 3.6× faster | Load balancing needed |
| MoE (GShard) | 600B | 53B | 11× faster | Expert parallelism |

**Router/Gating network:**
```python
# Simple top-k gating
def gate(x, W_gate, k=2):
    """Select top-k experts for each token."""
    scores = torch.softmax(x @ W_gate, dim=-1)  # [batch, seq, n_experts]
    top_k_weights, top_k_indices = torch.topk(scores, k, dim=-1)
    # Route tokens to selected experts
    return top_k_weights, top_k_indices
```

**Training challenges with MoE:**
- **Load balancing**: Add auxiliary loss: `aux_loss = Σ (fraction_of_tokens_to_expert_i)² × n_experts` to prevent all tokens going to one expert
- **Expert parallelism**: Each expert on a different GPU; requires all-to-all communication for token routing
- **Cold start problem**: Early in training, routers are unstable; use warm-up period with uniform routing

**Architecture variants comparison:**

| Feature | GPT-family | LLaMA | Mistral | Mixtral |
|---------|-----------|-------|---------|---------|
| **Attention** | Multi-head | Multi-head | GQA | GQA |
| **FFN** | GELU | SwiGLU | SwiGLU | SwiGLU + MoE |
| **Norm** | RMSNorm | RMSNorm | RMSNorm | RMSNorm |
| **RoPE** | No | Yes | Yes | Yes |
| **Context** | 4K | 4K-8K | 32K | 32K |

**Production Considerations:**
- **MoE deployment**: Use vLLM or TensorRT-LLM with expert parallelism; Mixtral 8x7B needs 8+ GPUs for full precision, 4 GPUs for 4-bit
- **Cost/performance**: Mixtral 8x7B (active 12.9B) often matches Llama-2 70B quality at 1/5 the inference cost
- **Router stability**: In production, monitor expert load distribution; skewed routing indicates training issues
- **Scaling decisions**: At Atlassian/Snowflake scale, choose model size based on (a) latency SLA, (b) cost per query, (c) quality requirements — not just accuracy benchmarks

**Common Interview Mistakes:**
- Confusing total parameters with active parameters in MoE models
- Not considering that MoE training requires specialized infrastructure (all-to-all communication)
- Ignoring the Chinchilla finding: more data often beats bigger model for same compute
- Assuming linear scaling: performance gains from 7B→13B are smaller than from 1B→7B

**Likely Follow-up Questions:**
1. **What is Grouped-Query Attention (GQA) and why does Mistral use it?** GQA groups multiple attention heads to share a single key-value (KV) head. In Mistral, 8 query heads share 1 KV head each. This reduces KV cache by 8× without significant quality loss, enabling longer contexts and faster decoding.
2. **How do you decide between fine-tuning an open-source model vs. using an API?** Fine-tune when: (a) domain-specific vocabulary/knowledge, (b) privacy requirements (data can't leave your infrastructure), (c) cost at scale (self-hosted 70B model costs ~$0.50-2/query at 1M queries/mo vs. $10-50/query on API), (d) latency control (self-hosted on-prem = predictable). Use API when: startup phase, low volume, or need cutting-edge capability without ops overhead.

---

## Q18. Prompt Engineering & LLM APIs — Best Practices, Evaluation, Guardrails

How do you design, evaluate, and harden LLM-based systems in production?

**Answer:**

**Prompt Design Principles:**

```python
# Structured prompt with role, context, task, and constraints
SYSTEM_PROMPT = """
You are a senior data engineering consultant.
Answer questions about data pipeline architecture, focusing on scalability and reliability.
Use markdown formatting for code examples.
Keep answers under 500 words unless asked for detail.
If you don't know the answer, say "I don't have enough information" — do not speculate.
"""

# Dynamic user prompt with retrieved context
USER_PROMPT_TEMPLATE = """
Given the following context from our documentation:

{context}

Answer this question: {question}

Cite specific sections from the context. If the context doesn't contain the answer, state that clearly.
"""
```

**Guardrail layers:**

```mermaid
graph TB
    A[User Input] --> B[Input Guardrails]
    B --> C{Pass?}
    C -->|No| D[Reject/Sanitize]
    C -->|Yes| E[LLM Call]
    E --> F[Output Guardrails]
    F --> G{Pass?}
    G -->|No| H[Regenerate/Block]
    G -->|Yes| I[Return Response]
```

| Guardrail Layer | Technique | Example |
|----------------|-----------|---------|
| **Input validation** | Regex, keyword filtering, length limits | Block SQL injection patterns, prompts > 4K tokens |
| **PII detection** | Named entity recognition (Presidio, Spark NLP) | Mask SSN, email, phone before sending to LLM |
| **Prompt injection detection** | LLM-based classifier, pattern matching | Detect "ignore previous instructions" patterns |
| **Output validation** | Schema validation, fact-checking LLM, toxicity filter | Ensure JSON output matches expected schema |
| **Rate limiting** | Token budget per user/session | Max 100K tokens/hour per API key |

**Prompt evaluation framework:**
```python
# Evaluate prompts across multiple dimensions
def evaluate_prompt(prompt, expected_output, llm_call):
    result = llm_call(prompt)
    scores = {
        "relevance": cosine_similarity(embed(result), embed(expected_output)),
        "faithfulness": check_facts_against_context(result, context),
        "format_compliance": validate_json_schema(result),
        "toxicity": toxicity_score(result),
        "latency": measure_latency(llm_call, prompt),
    }
    return scores
```

**A/B testing prompts in production:**
- Run multiple prompt variants in parallel (traffic split 50/50 or 80/20)
- Track: user satisfaction (thumbs up/down), task completion rate, cost per query, latency
- Use statistical significance testing (A/B with p<0.05) before promoting winner

**Production Considerations:**
- **Prompt versioning**: Treat prompts as code — version in Git, test with unit tests, deploy with feature flags
- **Fallback strategy**: When LLM API is down or slow, fall back to rule-based/keyword search
- **Cost monitoring**: Track tokens per request; set budget alerts; cache common responses
- **Latency optimization**: Stream responses (SSE), use smaller models for simple queries, implement request coalescing
- **Compliance**: Log all inputs/outputs for audit (with PII redaction); maintain data retention policies

**Common Interview Mistakes:**
- Over-relying on prompt engineering instead of fine-tuning or retrieval for domain-specific tasks
- Not testing prompts against edge cases (adversarial inputs, ambiguous queries)
- Ignoring output validation — LLMs can output invalid JSON, hallucinated facts, or policy-violating content
- Not implementing rate limiting and cost controls — a single runaway loop can cost thousands

**Likely Follow-up Questions:**
1. **How do you handle prompt injection attacks?** Layer defenses: (a) system prompt isolation (use separate delimiters for context), (b) input sanitization (detect instruction-like patterns), (c) output verification (check if response respects system instructions), (d) use structured output (JSON schema) to limit attack surface.
2. **What's your strategy for prompt regression testing?** Maintain a test suite of 50-200 representative queries with expected outputs (or acceptable output ranges). Run against each new prompt version. Use embedding-based similarity for fuzzy matching. Integrate into CI/CD pipeline.

---

## Q19. NLP Model Evaluation — Metrics (BLEU, ROUGE, F1, Perplexity, Exact Match), When to Use Which

How do you choose evaluation metrics for different NLP tasks, and what are the limitations of each?

**Answer:**

**Metric Selection Guide:**

| Task | Primary Metrics | Secondary Metrics | Why |
|------|----------------|-------------------|-----|
| **Machine Translation** | BLEU, COMET | chrF, TER | BLEU: n-gram overlap; COMET: neural quality estimation |
| **Summarization** | ROUGE-L, BERTScore | METEOR, Summa-Q | ROUGE: recall-oriented for summaries |
| **QA / Factoid** | Exact Match, F1 | BERTScore | EM: exact string match; F1: token-level precision/recall |
| **Classification** | F1 (macro/micro), Accuracy | AUC-ROC, Precision@K | F1 handles imbalance; macro for rare classes |
| **Text Generation** | Perplexity, BLEURT | Human eval | Perplexity: likelihood of test set; BLEURT: learned metric |
| **NER / Token Classification** | Entity-level F1, Token F1 | Precision, Recall | Entity F1: must match span exactly |

**BLEU (Bilingual Evaluation Under Studies):**
```
BLEU = BP × exp(Σ w_i × log(p_i))

Where:
  BP = brevity penalty = min(1, exp(1 - ref_len/cand_len))
  p_i = modified n-gram precision for n-grams of length i
  w_i = weights (typically uniform 0.25 for n=1..4)

Modified precision prevents over-counting:
  p_n = min(count_match(cand, ref), count_in_ref) / count_in_cand
```

**Limitations of BLEU:**
- Measures lexical overlap, not semantic equivalence
- Penalizes synonyms heavily ("big" ≠ "large")
- Single-reference bias (translations with one reference score lower)
- Correlates moderately with human judgment (ρ ≈ 0.5-0.7)

**ROUGE (Recall-Oriented Understudy for Gisting Evaluation):**
```python
# ROUGE-L (longest common subsequence)
def rouge_l(candidate, reference):
    # LCS-based F1
    lcs_length = longest_common_subsequence(candidate, reference)
    precision = lcs_length / len(candidate)
    recall = lcs_length / len(reference)
    f1 = 2 * precision * recall / (precision + recall)
    return f1
```

**ROUGE variants:**
| Variant | Measures | Use Case |
|---------|----------|----------|
| **ROUGE-N** | N-gram overlap (like BLEU but recall-oriented) | General summarization |
| **ROUGE-L** | Longest common subsequence | Summary fluency and coverage |
| **ROUGE-S** | Skip-gram co-occurrence | Handling word order variations |

**Perplexity:**
```
PPL = exp(-1/T × Σ log P(w_t | w_1...w_{t-1}))

Lower perplexity = better language model.
GPT-2 on WikiText-2: PPL ≈ 24
Human language PPL (theoretical): ~20-30 on clean text
```

**Entity-level F1 for NER:**
```python
# An entity is correct only if type AND both boundaries match exactly
predicted = [("Apple", "ORG", 0, 5), ("iPhone", "PRODUCT", 7, 13)]
gold = [("Apple", "ORG", 0, 5), ("iPhone", "PRODUCT", 7, 13)]
# True positive: Apple matches exactly; iPhone matches → P=1, R=1, F1=1
```

**Production Considerations:**
- **Automatic metrics ≠ human satisfaction**: Always supplement with human evaluation for production systems
- **Metric drift**: Monitor metrics on production data (which differs from test set distribution)
- **Task-specific thresholds**: For medical QA, require >95% F1; for creative summarization, 0.35 ROUGE-L may be acceptable
- **Perplexity ceiling**: PPL improvements diminish as model size grows; beyond ~7B parameters, human eval matters more

**Common Interview Mistakes:**
- Using accuracy for imbalanced classification (99% accuracy on 1% positive class is meaningless)
- Reporting BLEU as the sole translation metric (COMET or human eval is more correlated with quality)
- Not distinguishing macro-F1 (equal weight per class) vs micro-F1 (weighted by class frequency)
- Ignoring that automatic metrics don't capture factual correctness in generation

**Likely Follow-up Questions:**
1. **How do you set up a continuous evaluation pipeline in production?** (a) Maintain a held-out golden set of 100-500 representative queries with human-annotated expected outputs, (b) run evaluation batch jobs hourly/daily against current model, (c) alert on metric degradation > threshold, (d) periodically add new production queries to the golden set with human review.
2. **What's the difference between macro and micro F1, and when would each be misleading?** Macro F1 averages per-class F1 (treats all classes equally — good for rare classes). Micro F1 aggregates true positives/negatives across all classes then computes F1 (dominated by majority class). Macro is misleading when rare classes are noise; micro is misleading when rare classes matter (fraud detection).

---

## Q20. Topic Modeling — LDA, BERTopic, Neural Topic Models

How have topic modeling methods evolved, and when would you use each in production?

**Answer:**

**Latent Dirichlet Allocation (LDA):**

```
Generative model:
  1. For each topic k: draw word distribution φ_k ~ Dirichlet(η)
  2. For each document d:
     a. Draw topic distribution θ_d ~ Dirichlet(α)
     b. For each word position i in d:
        i. Draw topic z_{d,i} ~ Multinomial(θ_d)
        ii. Draw word w_{d,i} ~ Multinomial(φ_{z_{d,i}})

Inference: Variational Bayes or Gibbs sampling to estimate θ_d and φ_k
```

**LDA implementation:**
```python
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.decomposition import LatentDirichletAllocation

vectorizer = CountVectorizer(max_features=10000, stop_words='english')
doc_term = vectorizer.fit_transform(documents)

lda = LatentDirichletAllocation(n_components=20, random_state=42)
lda.fit(doc_term)

# Top words per topic
for i, topic in enumerate(lda.components_):
    top_words = [vectorizer.get_feature_names_out()[j] for j in topic.argsort()[-10:][::-1]]
    print(f"Topic {i}: {', '.join(top_words)}")
```

**Limitations of LDA:**
| Issue | Impact | Workaround |
|-------|--------|------------|
| **Bag-of-words assumption** | Loses word order and semantics | Use word embeddings as features |
| **Number of topics fixed** | Must set n_components manually | Use BIC, perplexity, or coherence score |
| **Sparse representations** | Topics can be incoherent with high sparsity | Tune α (doc-topic sparsity) and η (topic-word sparsity) |
| **Slow on large corpora** | O(n_docs × n_topics × n_iterations) | Online LDA or use neural approaches |

**BERTopic:**
```python
from bertopic import BERTopic
from umap import UMAP

# BERTopic pipeline:
# 1. Embed documents using Sentence-Transformers
# 2. Reduce dimensions with UMAP (20D)
# 3. Cluster with HDBSCAN (handles noise, finds arbitrary shapes)
# 4. Extract topics with c-TF-IDF (class-based TF-IDF)

topic_model = BERTopic(
