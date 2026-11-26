## Q5. Attention Mechanisms — Scaled Dot-Product, Multi-Head, Cross-Attention, Self-Attention, Sparse Patterns

**What is the underlying mathematical operation behind all attention, and how do the different variants (self vs cross, full vs sparse) change the computational graph?**

**Answer:**

**Core Concept:**
- All attention mechanisms follow the same formula: **compute relevance (QK^T), weight values (softmax), aggregate**
- **Self-attention:** Q, K, V all come from the same sequence — every token attends to every other token
- **Cross-attention:** Q comes from one sequence (e.g., decoder), K and V from another (e.g., encoder) — used in encoder-decoder models
- **Sparse attention:** Reduces O(n²) complexity to O(n × k) by restricting which tokens can attend to which

**Detailed Explanation:**

**The attention formula — why each step exists:**

```
Attention(Q, K, V) = softmax(Q × K^T / √d_k) × V
```

**Step 1: Q × K^T** — Compute a score matrix S of shape (seq_len_q × seq_len_k). Cell S_ij = dot product of query i and key j. In self-attention, this is the similarity between token i and token j.

**Step 2: Scale by √d_k** — The variance of each dot product ≈ d_k (if Q and K have unit variance). Without scaling, large d_k pushes all softmax values toward 0 or 1 (extreme gradients). Scaling keeps the softmax in its linear region.

**Step 3: Softmax** — Row-wise softmax converts scores to probabilities. Row i sums to 1, representing the attention distribution of token i over all tokens.

**Step 4: × V** — Weighted sum of value vectors. If token i attends 80% to itself and 20% to token j, its output = 0.8 × V_i + 0.2 × V_j.

**Multi-Head Attention:**

The core insight: one attention distribution is not enough. Each head learns a different projection:

```
head_i = Attention(X × W_Q_i, X × W_K_i, X × W_V_i)
Output = Concat(head_1, ..., head_h) × W_O
```

In practice, heads specialize: some learn positional patterns (attend to adjacent tokens), others learn syntactic patterns (attend to modifiers), others learn semantic patterns (attend to coreferent entities).

**Cross-Attention vs Self-Attention:**

| Variant | Q from | K, V from | Use case |
|---|---|---|---|
| Self-attention (encoder) | Encoder input | Encoder input | Learning token relationships |
| Self-attention (decoder) | Decoder input | Decoder input | Autoregressive generation |
| Cross-attention | Decoder | Encoder | Conditioning generation on input |
| Encoder-decoder attention | Decoder | Encoder | Translation, summarization |

**Sparse Attention Patterns:**

| Pattern | Complexity | Tokens attended | Used in |
|---|---|---|---|
| Full | O(n²) | All | BERT, GPT |
| Sliding window | O(n × k) | ±k neighbors | Longformer, Mistral |
| Dilated sliding | O(n × k) | Strided neighbors | Longformer |
| Global+sliding | O(n × k + g×n) | Few global + local | BigBird, Longformer |
| Sinkhorn / Bloom | O(n × n/k) | Block-sparse | Sparse Transformers |

**Why sparse?** For long sequences (books, genomics), O(n²) memory is prohibitive. A 100K-token sequence with full attention requires 10 billion attention scores.

### Examples

```python
import torch
import torch.nn.functional as F

def scaled_dot_product_attention(Q, K, V, mask=None):
    """Manual implementation for understanding."""
    d_k = Q.size(-1)
    scores = torch.matmul(Q, K.transpose(-2, -1)) / (d_k ** 0.5)
    
    if mask is not None:
        scores = scores.masked_fill(mask == 0, float('-inf'))
    
    attn_weights = F.softmax(scores, dim=-1)
    return torch.matmul(attn_weights, V), attn_weights

# Example: seq_len=4, d_model=8, batch=2
Q = torch.randn(2, 4, 8)
K, V = Q, Q  # self-attention

output, weights = scaled_dot_product_attention(Q, K, V)
# weights shape: (2, 4, 4) — each row sums to 1
print(weights[0])  
# tensor for first batch item:
# [[0.25, 0.25, 0.25, 0.25],  # uniform attention (random init)
#  [0.15, 0.55, 0.20, 0.10],  # attends mostly to itself
#  ...]

# Multi-head in PyTorch
mha = torch.nn.MultiheadAttention(embed_dim=512, num_heads=8, dropout=0.1)
x = torch.randn(10, 32, 512)  # (seq, batch, embed)
attn_output, attn_weights = mha(x, x, x)

# Sparse attention with Longformer (Hugging Face)
from transformers import LongformerModel, LongformerConfig
config = LongformerConfig.from_pretrained('allenai/longformer-base-4096')
config.attention_window = [512]  # sliding window of 512
model = LongformerModel(config)
# input_ids = tokenized text of length 4096
# outputs = model(input_ids)  # Uses O(4096×512) not O(4096²)
```

### Interview Context
- Principal interviews test attention understanding with **memory profiling** questions: "A 100K-token sequence with 16 heads, d_model=1024 — compute the attention matrix memory." Answer: 100K² × 16 × 4 bytes = 64 GB for float32 — impossible on a single GPU, which is why sparse attention is required
- Advanced questions: "How would you implement FlashAttention?" (Tiling the attention computation to use SRAM, avoiding materializing the full attention matrix)
- Architecture design: "Design a custom attention mechanism for a long-document QA system"

**Follow-up Questions:**

**Q: What is the difference between causal masking and padding masking, and where are they applied?**
**A:** Causal masking (used in decoder self-attention) prevents token i from attending to tokens j > i by setting those scores to -∞ before softmax. This ensures the model can't "cheat" by looking at future tokens. Padding masking ignores padding tokens (tokens added to make sequences uniform length) so they don't contribute to the attention computation. Causal masking is triangular; padding masking masks specific positions.

**Q: FlashAttention achieves 2-4× speedup over standard attention. How?**
**A:** Standard attention materializes the full N×N attention matrix in HBM (high-bandwidth memory), which is slow. FlashAttention tiles the computation: it loads blocks of Q, K, V into fast on-chip SRAM, computes the partial softmax within each block, and only writes the final output to HBM. The key algorithmic contribution is **recomputation** in the backward pass — it recomputes the attention matrix (not storing it) to save memory, which is faster because recomputing from SRAM is cheaper than reading from HBM.

---

## Q6. BERT Architecture and Training — Masked LM, NSP, Encoder-Only, Bidirectionality, Fine-Tuning

**Why does BERT use a masked language model instead of autoregressive language modeling, and what are the practical implications for downstream tasks?**

**Answer:**

**Core Concept:**
- BERT (Bidirectional Encoder Representations from Transformers) is an **encoder-only** transformer that reads the entire input sequence bidirectionally
- Trained with **Masked Language Modeling (MLM)** — randomly mask 15% of tokens, predict them from context
- Trained with **Next Sentence Prediction (NSP)** — predict if sentence B follows sentence A (later shown to be unnecessary)
- Fine-tuned by adding a task-specific head on top of the [CLS] token or individual token representations

**Detailed Explanation:**

**Why bidirectional?** Language models before BERT (GPT-1, ELMo) were unidirectional (left-to-right). BERT showed that bidirectional context produces significantly richer representations for understanding tasks. The cost: BERT cannot generate text (no autoregressive path).

**Masked Language Model:**

```
Input:  [CLS] The man went to the [MASK] to buy milk [SEP]
Labels: (no loss) (no) (no) (no) (no) (no)  (store) (no) (no) (no)

Strategy (Devlin et al., 2019):
  15% of tokens selected for masking:
    - 80% replaced with [MASK]
    - 10% replaced with random token
    - 10% kept unchanged

Why not 100% [MASK]? The model would never see unmasked input during fine-tuning.
Why replace with random tokens? Forces the model to learn contextual representations,
not just memorize that [MASK] means "predict me."
Why keep some unchanged? Teaches the model that even "known" tokens matter.
```

**The 80/10/10 trick** is one of those key engineering insights that make a huge practical difference. Without it, BERT would fail to learn robust bidirectional representations.

**Next Sentence Prediction:**

```
Input:  [CLS] The cat sat on the mat [SEP] It was very comfortable [SEP]
Label:  IsNext (1)

Input:  [CLS] The cat sat on the mat [SEP] Protons are subatomic particles [SEP]
Label:  NotNext (0)
```

Later papers (RoBERTa, 2019) showed NSP is **unnecessary** — removing it or replacing it with full-sentence prediction improves performance. RoBERTa trains only with MLM on longer sequences.

**Fine-Tuning Architecture:**

```
Pre-trained BERT (12 layers, 110M params for base)

Task:     Classification          NER              QA
Head:     [CLS] → Linear          Token → Linear   Start/End logits
Loss:     Cross-entropy           CRF or CE        Cross-entropy
Input:    Sentence                Tokens + tags    Question + Passage
```

### Key Differences / Comparison

| Feature | BERT | GPT | T5 |
|---|---|---|---|
| Architecture | Encoder-only | Decoder-only | Encoder-decoder |
| Directionality | Bidirectional | Unidirectional (left) | Bidirectional encoder |
| Training objective | MLM + NSP | Autoregressive LM | Span corruption |
| Generation | No | Yes (autoregressive) | Yes (encoder-decoder) |
| Best for | Understanding | Generation | Both (seq2seq) |
| Input format | Single/paired | Single | Text-to-text |

### Examples

```python
from transformers import BertTokenizer, BertForSequenceClassification, BertForTokenClassification
import torch

# Fine-tuning BERT for classification
tokenizer = BertTokenizer.from_pretrained('bert-base-uncased')
model = BertForSequenceClassification.from_pretrained('bert-base-uncased', num_labels=2)

texts = ["This movie is amazing!", "This movie is terrible."]
inputs = tokenizer(texts, padding=True, truncation=True, return_tensors='pt')
labels = torch.tensor([1, 0])  # positive, negative

outputs = model(**inputs, labels=labels)
loss = outputs.loss  # Cross-entropy loss
logits = outputs.logits  # Shape: (2, 2)

print(f"Loss: {loss.item():.4f}")

# For NER — token-level classification
ner_model = BertForTokenClassification.from_pretrained('bert-base-uncased', num_labels=9)
tokens = tokenizer(["John lives in New York"], return_tensors='pt')
ner_outputs = ner_model(**tokens)
predictions = torch.argmax(ner_outputs.logits, dim=-1)
# predictions: [CLS]=0, John=1(B-PER), lives=0(O), in=0(O), New=5(B-LOC), York=6(I-LOC)

# Custom fine-tuning loop
from torch.utils.data import DataLoader, Dataset

class ReviewDataset(Dataset):
    def __init__(self, texts, labels, tokenizer, max_len=128):
        self.encodings = tokenizer(texts, truncation=True, padding=True, 
                                    max_length=max_len, return_tensors='pt')
        self.labels = torch.tensor(labels)
    
    def __getitem__(self, idx):
        return {k: v[idx] for k, v in self.encodings.items()}, self.labels[idx]

# Train with AdamW, linear warmup, 3 epochs at 2e-5
```

### Interview Context
- Principal interviews ask about BERT to understand your grasp of **pre-training objectives** and their tradeoffs. "Why MLM and not autoregressive?" exposes whether you understand the fundamental difference between representation learning and generative modeling
- Production questions: "Your fine-tuned BERT is slow at inference — how do you speed it up?" (Distillation, quantization, ONNX, removing unnecessary layers, teacher-student pruning)
- The [CLS] token question: "Why does [CLS] work as a sentence representation?" (It attends to all tokens via self-attention, so it accumulates global sentence information)

**Follow-up Questions:**

**Q: BERT's maximum sequence length is 512 tokens. How would you handle documents longer than 512 tokens?**
**A:** Multiple strategies: (1) **Sliding window** — segment the document into overlapping 512-token chunks, classify each, then aggregate (majority vote for classification, max-score for QA). (2) **Longformer/BigBird** — use sparse attention variants that scale linearly. (3) **Hierarchical BERT** — encode each segment independently with BERT, then use a second transformer (or pooling) on the segment representations. (4) **ColBERT-style** — encode query and document tokens separately, then do late interaction (cheap MaxSim). Strategy (1) is most common in production; (3) is best when inter-segment reasoning matters.

**Q: What happens if you fine-tune BERT with too high a learning rate?**
**A:** BERT's pre-trained representations are delicate. At learning rates above 5e-5, the model suffers from **catastrophic forgetting** — the fine-tuning loss decreases rapidly, but the model forgets general language understanding and overfits to the specific task. The optimal range is 1e-5 to 5e-5 with linear warmup over the first 10% of steps. The AdamW optimizer is critical because weight decay prevents the fine-tuned head from dominating.

---

## Q7. GPT Architecture and Training — Autoregressive, Decoder-Only, Causal Masking, Scaling Laws

**Why are decoder-only architectures dominant in modern LLMs, and what makes autoregressive training so effective at scale?**

**Answer:**

**Core Concept:**
- GPT is a **decoder-only** transformer with **causal (autoregressive) masking** — each token can only attend to itself and previous tokens
- Trained with **next token prediction**: given tokens 1...t-1, predict token t
- **Scaling laws** (Kaplan et al., 2020) show that performance follows a power law with compute, data, and parameters
- The decoder-only design is simpler, cheaper to train, and naturally supports **in-context learning** — the ability to perform tasks from examples in the prompt without weight updates

**Detailed Explanation:**

**Causal Masking:**

```
Self-attention matrix (for seq_len=4):
Token 1: [1, 0, 0, 0]  ← attends only to itself
Token 2: [1, 1, 0, 0]  ← attends to 1 and 2
Token 3: [1, 1, 1, 0]  ← attends to 1, 2, 3
Token 4: [1, 1, 1, 1]  ← attends to all (in final layer)

Implemented as:
mask = torch.triu(torch.ones(seq_len, seq_len), diagonal=1).bool()
scores = scores.masked_fill(mask, float('-inf'))
```

This ensures the model never sees future tokens during training. At inference, it generates one token at a time, appending it to the input for the next step.

**Why decoder-only?**

The original Transformer had an encoder-decoder architecture. GPT showed that a decoder-only model with causal masking can:
1. Learn both understanding and generation in a single objective
2. Scale more efficiently (no encoder parameters to maintain)
3. Generalize to arbitrary tasks via in-context learning
4. Train on any text data without needing paired inputs

**Scaling Laws (Kaplan et al., 2020):**

```
Test Loss ≈ (C_min / C_compute)^0.05 + irreducible_loss

Where C_compute = 6 × N × D (FLOPs)
  N = number of parameters
  D = number of training tokens
  6 = forward+backward multiply-accumulates per parameter per token
```

**Key findings:**
- Performance improves smoothly with scale — no "emergence" threshold
- Larger models are more sample-efficient (need fewer tokens per parameter)
- For optimal compute, allocate most to model size, not data size (at the time; later Chinchilla paper corrected this)
- The optimal model size scales as N ∝ C_compute^0.73

**Chinchilla scaling law (Hoffmann et al., 2022):**
For compute-optimal training, the ratio should be: 20 tokens per parameter. A 7B model needs 140B tokens; a 70B model needs 1.4T tokens.

### Examples

```python
from transformers import GPT2Tokenizer, GPT2LMHeadModel, GPT2Config
import torch

# GPT-2 inference
tokenizer = GPT2Tokenizer.from_pretrained('gpt2')
model = GPT2LMHeadModel.from_pretrained('gpt2')

prompt = "The future of AI is"
inputs = tokenizer(prompt, return_tensors='pt')

# Generate 50 tokens
output = model.generate(
    inputs.input_ids,
    max_new_tokens=50,
    temperature=0.8,
    top_k=50,
    top_p=0.95,
    do_sample=True,
    pad_token_id=tokenizer.eos_token_id
)
print(tokenizer.decode(output[0]))
# "The future of AI is uncertain but full of possibilities. As we continue..."
```

```python
# Causal mask implementation from scratch
def create_causal_mask(seq_len):
    """Upper triangular matrix — attends only to current + past."""
    mask = torch.triu(torch.ones(seq_len, seq_len), diagonal=1)
    return mask == 0  # True where attention is allowed

mask = create_causal_mask(5)
print(mask)
# tensor([[ True, False, False, False, False],
#         [ True,  True, False, False, False],
#         [ True,  True,  True, False, False],
#         [ True,  True,  True,  True, False],
#         [ True,  True,  True,  True,  True]])
```

```python
# Computing FLOPs for a GPT model
def compute_training_flops(N, D):
    """Estimate training FLOPs for a dense transformer."""
    return 6 * N * D  # forward + backward pass

# GPT-3 175B, 300B tokens
N = 175e9
D = 300e9
flops = compute_training_flops(N, D)
print(f"GPT-3 training FLOPs: {flops:.2e}")
# Output: 3.15e23 FLOPs ≈ 3.15 × 10^23
```

### Interview Context
- Principal interviews ask about scaling laws to test your understanding of **resource allocation** — "We have $10M budget for training a model. How should we split it between data collection and compute?"
- The in-context learning question: "Why does next-token prediction lead to few-shot learning?" (The training data contains many implicit task demonstrations — translation, QA, reasoning — all formatted as prefix→completion)
- Production: "You have a 70B parameter model. How do you serve it with <200ms latency?" (Quantization, speculative decoding, KV-cache optimization, model parallelism)

**Follow-up Questions:**

**Q: Why does KV-cache improve inference throughput by up to 10×?**
**A:** During autoregressive generation, at step t we only need the attention between the new token and all previous tokens. However, without caching, we recompute K and V for all previous tokens at every step — O(t²) cost. KV-cache stores the K and V tensors from previous steps in GPU memory, so each step only computes K_t, V_t and the attention scores for the last row — O(t) cost. For a 4096-token generation, this is a 4096× reduction in attention computation. The tradeoff: KV-cache for a 70B model with 4096 tokens consumes ~2.5 GB of GPU memory per request.

**Q: What is speculative decoding and how does it speed up inference?**
**A:** Speculative decoding uses a small "draft" model (e.g., 1B params) to generate K candidate tokens, then the large "target" model (e.g., 70B) validates them in one forward pass. If all K are accepted, we process K tokens at the cost of one large-model pass + K small-model passes. Since small models are 20-50× faster, effective throughput increases by 2-3×. The rejection sampling ensures the output distribution matches the target model exactly — no quality loss.

---

## Q8. Transformer Variants — RoBERTa, DistilBERT, ALBERT, T5, Longformer

**What specific weaknesses of the original BERT/GPT does each variant address, and what architectural innovations do they introduce?**

**Answer:**

**Core Concept:**
- Each variant fixes a specific bottleneck: training inefficiency (RoBERTa), inference speed (DistilBERT), parameter efficiency (ALBERT), unified architecture (T5), sequence length (Longformer)
- Many innovations are orthogonal and can be combined (e.g., DistilBERT + Longformer attention)

**Detailed Explanation:**

**RoBERTa (Robustly optimized BERT approach, 2019):**

**Problem:** BERT was undertrained; its design choices (NSP, small batches, short sequences) were suboptimal.

**Fixes:**
- **Removed NSP** — trained on full sentences (not sentence pairs), showing NSP was unnecessary
- **Larger batches** — 8K vs BERT's 256 sequences per step
- **More data** — 160 GB text (BooksCorpus + Wikipedia + CC-News + OpenWebText) vs BERT's 16 GB
- **Longer training** — 500K steps vs BERT's 1M steps (with larger batches, more total tokens)
- **Dynamic masking** — generate masking pattern on-the-fly instead of pre-processing

**Result:** RoBERTa matched or beat BERT on every benchmark without any architectural change — proving BERT was under-trained, not poorly designed.

**DistilBERT (2019):**

**Problem:** BERT is too slow for production — 110M parameters for base, 340M for large.

**Solution: Knowledge distillation**

```
Student (DistilBERT) learns to mimic Teacher (BERT):
  Loss = α × task_loss + β × distillation_loss + γ × cosine_similarity_loss

Distillation loss: KL divergence between teacher and student softmax probabilities
  Teacher temperature T=2 (softens probabilities, reveals dark knowledge)
  Student temperature T=2 during training, T=1 at inference

Architecture changes:
  - Removes token-type embeddings (not needed for single-sentence tasks)
  - Removes pooler layer
  - Reduces layers from 12 to 6 (half the depth)
  - Keeps hidden size (768) and attention heads (12)
```

**Result:** 40% fewer parameters, 60% faster inference, 97% of BERT's performance.

**ALBERT (A Lite BERT, 2019):**

**Problem:** BERT's 340M parameters for large are mostly from the embedding matrix (30K × 1024 = 30M) and FFN weights.

**Innovations:**

1. **Factorized embedding parameterization** — Decompose embedding matrix into two smaller matrices: V × E then E × H where E << H (E=128, H=1024). Instead of V×H parameters, we have V×E + E×H = 30K×128 + 128×1024 = 3.97M vs 30K×1024 = 30.7M — 87% reduction.

2. **Cross-layer parameter sharing** — Share FFN weights and attention weights across all 12 layers. All 12 layers use the same parameters, reducing from 12× to 1×.

**Result:** 89% fewer parameters (12M vs BERT's 110M), 1.5× faster training, comparable or better performance.

**T5 (Text-to-Text Transfer Transformer, 2020):**

**Innovation:** Unify all NLP tasks into a single text-to-text format.

```
Input:  "translate English to German: The cat sat on the mat."
Output: "Die Katze saß auf der Matte."

Input:  "colossal: beautiful"  (sentiment classification as text generation)
Output: "positive"

Input:  "stsb sentence1: The bird is flying. sentence2: A bird is in the air."
Output: "4.0"  (similarity score as decimal text)
```

**Span corruption (instead of MLM):** Mask contiguous spans of tokens (average span length = 3), and predict the sequence of corrupted spans. This is harder than predicting individual tokens, forcing the model to learn more robust representations.

**Longformer (2020):**

**Problem:** BERT's O(n²) attention limits to 512 tokens. Legal, medical, and scientific documents are 10K-100K tokens.

**Solution:** Replace full attention with a combination of:
- **Sliding window attention** (w=512) — each token attends to ±256 neighbors: O(n×w)
- **Global attention** — select tokens (e.g., [CLS], domain-specific markers) that attend to all tokens: O(g×n)

```
Attention for token i:
  if global(i):
    attn to ALL tokens
  else:
    attn to tokens [i-w/2, i+w/2]

Total: O(n × w + g × n) ≈ O(n) when w, g << n
```

### Key Differences / Comparison

| Variant | Year | Problem it solves | Key innovation | Speed vs BERT | Parameters (base) |
|---|---|---|---|---|---|
| RoBERTa | 2019 | Under-training | Better training recipe | Same | 125M (+15%) |
| DistilBERT | 2019 | Slow inference | Knowledge distillation | 1.6× faster | 66M (-40%) |
| ALBERT | 2019 | Too many parameters | Factorized embeddings + sharing | 1.5× faster | 12M (-89%) |
| T5 | 2020 | Task-specific architectures | Text-to-text + span corruption | Same (larger) | 220M (×2) |
| Longformer | 2020 | Long sequences | Sliding window + global attention | O(n) vs O(n²) | 150M (+35%) |

### Examples

```python
from transformers import (
    AutoTokenizer, AutoModel,
    RobertaModel, DistilBertModel,
    AlbertModel, T5ForConditionalGeneration,
    LongformerModel
)
import torch

# RoBERTa
roberta = RobertaModel.from_pretrained('roberta-base')
tokenizer = AutoTokenizer.from_pretrained('roberta-base')
inputs = tokenizer("RoBERTa was a revelation!", return_tensors='pt')
outputs = roberta(**inputs)

# DistilBERT (60% faster)
distilbert = DistilBertModel.from_pretrained('distilbert-base-uncased')
outputs_d = distilbert(**inputs)

# ALBERT (12M params vs 110M)
albert = AlbertModel.from_pretrained('albert-base-v2')
print(f"ALBERT params: {sum(p.numel() for p in albert.parameters()):,}")
# 12,043,008

# T5 (text-to-text)
t5 = T5ForConditionalGeneration.from_pretrained('t5-base')
t5_tokenizer = AutoTokenizer.from_pretrained('t5-base')
input_text = "summarize: The quick brown fox jumps over the lazy dog."
inputs = t5_tokenizer(input_text, return_tensors='pt')
summary_ids = t5.generate(inputs.input_ids, max_length=50)
summary = t5_tokenizer.decode(summary_ids[0], skip_special_tokens=True)
print(summary)  # "the quick brown fox jumps over the lazy dog."

# Longformer (4096 tokens)
longformer = LongformerModel.from_pretrained('allenai/longformer-base-4096')
tokenizer = AutoTokenizer.from_pretrained('allenai/longformer-base-4096')
inputs = tokenizer("Long " * 2000, return_tensors='pt', max_length=4096, truncation=True)
# global_attention_mask: mark [CLS] as global
global_mask = torch.zeros_like(inputs['input_ids'])
global_mask[:, 0] = 1  # [CLS] token
outputs = longformer(**inputs, global_attention_mask=global_mask)
```

### Interview Context
- Principal interviews ask about variants to test your ability to **choose the right model** for a production constraint: "You need to serve 10M requests/day on 4 GPUs — which model do you pick?" (DistilBERT for low latency, ALBERT for memory-constrained, Longformer for long documents)
- The distillation question: "Can you distill a model without access to its training data?" (Yes — black-box distillation using the teacher's API, training the student on unlabeled data from the target domain)
- T5 question: "Why is text-to-text format powerful?" (Unified training objective enables multi-task learning, zero-shot transfer, and simple inference pipeline — one model, one tokenizer, one generation loop)

**Follow-up Questions:**

**Q: You need to process 10,000-token legal documents. Would you use Longformer or a different approach, and why?**
**A:** Longformer is the straightforward choice, but I'd also consider: (1) **BigBird** — uses global + sliding + random attention, sometimes more robust than Longformer's fixed global tokens. (2) **Reformer** — uses locality-sensitive hashing (LSH) for approximate attention, trading some accuracy for O(n log n) complexity. (3) **Hierarchical approach** — chunk into 512-token segments, encode each with BERT, then process segment representations with a smaller transformer. For legal documents where accuracy is paramount, Longformer or BigBird with their exact sparse attention are preferred over approximate methods.

**Q: ALBERT shares parameters across layers — doesn't that hurt expressiveness?**
**A:** Yes, but less than you'd think. The parameters define a **transformation function** that is applied iteratively. Even with shared weights, the model's effective capacity grows with depth because each application of the shared transformation operates on a different input (the previous layer's output). Layer-wise analysis of ALBERT shows that different layers still specialize in different linguistic phenomena, despite sharing parameters. The savings in memory (~90%) far outweigh the small performance drop (~0.5% on GLUE).

---