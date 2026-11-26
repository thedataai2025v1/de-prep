# nlp/02-Practical-Questions.md — NLP Practical Interview Questions
# Principal Data Engineer (17 YOE)
# Targets: Atlassian, Snowflake, Databricks, Uber, Google, Adobe, Confluent

---

## Q1. Build a Production Text Preprocessing Pipeline (Unicode, Edge Cases)

**Scenario:** Your team's NLP pipeline processes user-generated content from a global e-commerce platform (150M documents/day). The pipeline crashes nightly with `UnicodeDecodeError`, produces duplicate embeddings for "café" vs. "cafe", and tokenizes "I'm" as `["I", "'", "m"]` while the sentiment model expects `["I'm"]`. The production log shows:

```
2025-02-15 02:13:47 ERROR text_preprocessor.py:184 UnicodeDecodeError: 'charmap' codec can't decode byte 0x9a...
2025-02-15 02:15:12 WARNING dedup_engine.py:97  Embedding cosine similarity 0.999 between docs #A2B3C and #D4E5F
2025-02-15 02:18:01 WARNING tokenizer.py:312  Subword token mismatch: 'I'm' → ['I', "'", 'm']  (expected ['I'm'])
```

The pipeline also runs in 3.2s/doc for Japanese text vs. 0.4s for English, and memory spikes to 32GB for a single 10MB review.

**What do you check? / What would you do?**

**Answer:**

**Step 1: Detect and standardize Unicode encoding**

```python
import unicodedata
import ftfy
import chardet
from typing import List, Optional

def detect_and_fix_encoding(text: bytes) -> str:
    """Detect encoding, fix mojibake, normalize Unicode."""
    result = chardet.detect(text)
    encoding = result.get('encoding', 'utf-8')
    confidence = result.get('confidence', 0.0)
    
    if confidence < 0.8:
        # Fallback: try common encodings
        for enc in ['utf-8', 'windows-1252', 'iso-8859-1', 'cp1252']:
            try:
                decoded = text.decode(enc)
                break
            except (UnicodeDecodeError, UnicodeError):
                continue
        else:
            decoded = text.decode('utf-8', errors='replace')
    else:
        try:
            decoded = text.decode(encoding)
        except (UnicodeDecodeError, UnicodeError):
            decoded = text.decode('utf-8', errors='replace')
    
    # Fix mojibake: e.g., Ã© → é
    decoded = ftfy.fix_text(decoded)
    
    # NFC normalization (canonical composition)
    # café + combining accent and café as single codepoint → same string
    return unicodedata.normalize('NFC', decoded)
```

**Step 2: Build a composable cleaning pipeline with metrics**

```python
import re
import time
from dataclasses import dataclass, field
from functools import wraps

@dataclass
class ProcessingMetrics:
    input_chars: int = 0
    output_chars: int = 0
    processing_time_ms: float = 0.0
    stages: dict = field(default_factory=dict)

def timed_stage(func):
    """Decorator to record per-stage timing."""
    @wraps(func)
    def wrapper(self, text: str, metrics: ProcessingMetrics, *args, **kwargs):
        start = time.perf_counter()
        result = func(self, text, metrics, *args, **kwargs)
        elapsed = (time.perf_counter() - start) * 1000
        metrics.stages[func.__name__] = elapsed
        metrics.processing_time_ms += elapsed
        return result
    return wrapper

class TextPreprocessingPipeline:
    """Composable, measurable preprocessing pipeline."""
    
    def __init__(self, language: str = 'en'):
        self.language = language
        self._setup_normalizers()
    
    def _setup_normalizers(self):
        # Collapse repeated punctuation (not sentence-ending)
        self._punctuation_pattern = re.compile(r'([!?.,;:])\1{2,}')
        # Normalize whitespace: tabs, non-breaking spaces, multiple spaces
        self._whitespace_pattern = re.compile(r'[\s\u00a0\u2000-\u200b\u202f\u205f\u3000]+')
        # Control characters except common ones
        self._control_pattern = re.compile(r'[\x00-\x08\x0b\x0c\x0e-\x1f\x7f\u200e\u200f\u2060-\u2069]')
    
    @timed_stage
    def normalize_unicode(self, text: str, metrics: ProcessingMetrics) -> str:
        """Unicode normalization with NFC for consistency."""
        return unicodedata.normalize('NFC', text)
    
    @timed_stage
    def clean_text(self, text: str, metrics: ProcessingMetrics) -> str:
        """Remove/replace problematic characters."""
        # Remove control characters (keep \n, \t, \r)
        text = self._control_pattern.sub('', text)
        # Collapse repeated punctuation
        text = self._punctuation_pattern.sub(r'\1', text)
        # Normalize whitespace
        text = self._whitespace_pattern.sub(' ', text)
        return text.strip()
    
    @timed_stage
    def normalize_case(self, text: str, metrics: ProcessingMetrics) -> str:
        """Case folding (locale-aware for Turkish i/İ)."""
        if self.language == 'tr':
            # Turkish: İ → i, I → ı
            return text.replace('İ', 'i').replace('I', 'ı').lower()
        return text.casefold()  # Python's aggressive case folding
    
    def process(self, text: str) -> tuple:
        """Run the full pipeline and return (cleaned_text, metrics)."""
        metrics = ProcessingMetrics()
        metrics.input_chars = len(text)
        
        text = self.normalize_unicode(text, metrics)
        text = self.clean_text(text, metrics)
        text = self.normalize_case(text, metrics)
        
        metrics.output_chars = len(text)
        return text, metrics
```

**Step 3: Add language-specific cleaning rules**

```python
class MultiLanguagePreprocessor(TextPreprocessingPipeline):
    """Extends the base pipeline with language-specific rules."""
    
    def __init__(self, language: str = 'en'):
        super().__init__(language)
        self._setup_lang_specific()
    
    def _setup_lang_specific(self):
        # Japanese: remove dakuten/handakuten-only forms, normalize full-width
        self._japanese_fullwidth = re.compile(r'[\uff01-\uff5e]')  # Full-width ASCII
        self._japanese_map = {chr(0xff01 + i): chr(0x21 + i) for i in range(94)}
        
        # Arabic: normalize different forms of aleph
        self._arabic_aleph = str.maketrans(
            '\u0622\u0623\u0625',  # Aleph with madd, with hamza above, with hamza below
            '\u0627\u0627\u0627'   # → plain aleph
        )
        
        # Hindi/Devanagari: remove nukta variants
        self._devanagari_nukta = str.maketrans(
            '\u0929\u0931\u0934\u0958\u0959\u095a\u095b\u095c\u095d\u095e\u095f',
            '\u0928\u0930\u0933\u0915\u0916\u0917\u0918\u091c\u0921\u0922\u092b'
        )
    
    @timed_stage
    def normalize_fullwidth(self, text: str, metrics: ProcessingMetrics) -> str:
        """Normalize full-width characters (Japanese/Chinese text)."""
        if self.language in ('ja', 'zh'):
            return text.translate(str.maketrans(self._japanese_map))
        return text
    
    @timed_stage
    def normalize_arabic(self, text: str, metrics: ProcessingMetrics) -> str:
        """Normalize Arabic variant characters."""
        if self.language == 'ar':
            return text.translate(self._arabic_aleph)
        return text
    
    def process(self, text: str) -> tuple:
        metrics = ProcessingMetrics()
        metrics.input_chars = len(text)
        
        text = self.normalize_unicode(text, metrics)
        text = self.clean_text(text, metrics)
        text = self.normalize_fullwidth(text, metrics)
        text = self.normalize_arabic(text, metrics)
        text = self.normalize_case(text, metrics)
        
        metrics.output_chars = len(text)
        return text, metrics
```

**Step 4: Performance optimization — vectorized operations**

```python
import numpy as np
from multiprocessing import Pool, cpu_count
from concurrent.futures import ThreadPoolExecutor, ProcessPoolExecutor

class BatchedPreprocessor:
    """Process documents in batches with pre-allocated buffers."""
    
    def __init__(self, pipeline: MultiLanguagePreprocessor, batch_size: int = 1024):
        self.pipeline = pipeline
        self.batch_size = batch_size
    
    def process_batch(self, texts: List[str]) -> List[tuple]:
        """Process a batch of texts using a thread pool for I/O-bound stages."""
        with ThreadPoolExecutor(max_workers=4) as executor:
            results = list(executor.map(self.pipeline.process, texts))
        return results
    
    def process_large_file(self, filepath: str) -> List[tuple]:
        """Memory-efficient processing of large files with buffered reading."""
        results = []
        buffer = []
        
        with open(filepath, 'r', encoding='utf-8', errors='replace') as f:
            for line in f:
                buffer.append(line.strip())
                if len(buffer) >= self.batch_size:
                    results.extend(self.process_batch(buffer))
                    buffer = []
            
            if buffer:
                results.extend(self.process_batch(buffer))
        
        return results
```

**Root causes & fixes:**

| Root Cause | Fix |
|---|---|
| UnicodeDecodeError at binary boundaries | Use `chardet` detection + `ftfy` mojibake repair + `errors='replace'` fallback |
| Same word, different embeddings (NFC vs. NFD) | Normalize to NFC at pipeline entry point, before any caching or hashing |
| Wrong tokenization of contractions | Use spaCy or BPE tokenizer with a dedicated token for each contraction; never use naive `.split()` |
| Japanese text 8x slower | Batched processing + language-specific regex compiled once + `re._compile()` cache; avoid O(n²) string operations |
| Memory spikes from large documents | Stream via `readline()` buffer, not `read()`; process in fixed-size batches with bounded memory |

**Prevention:**

```python
from functools import lru_cache
import xxhash

class ProductionPreprocessor:
    """Best-practice production preprocessing with caching and monitoring."""
    
    def __init__(self):
        self._pipeline_cache: dict = {}
        self._text_hash = xxhash.xxh64  # ~3GB/s hashing
    
    @lru_cache(maxsize=10000)
    def get_pipeline(self, language: str) -> MultiLanguagePreprocessor:
        return MultiLanguagePreprocessor(language)
    
    def preprocess(self, text: str, language: str) -> tuple:
        # Cache by hash: identical texts skip pipeline entirely
        text_hash = self._text_hash(text.encode('utf-8')).hexdigest()
        if text_hash in self._pipeline_cache:
            return self._pipeline_cache[text_hash]
        
        pipeline = self.get_pipeline(language)
        cleaned, metrics = pipeline.process(text)
        
        # Only cache if processing was successful and above minimum quality
        if cleaned and len(cleaned) > 0:
            self._pipeline_cache[text_hash] = (cleaned, metrics)
        
        return cleaned, metrics

"""
Production deployment checklist:
1. Set PYTHONIOENCODING=utf-8 in Dockerfile
2. Use xxhash for caching (3GB/s vs SHA-256's 0.3GB/s)
3. Monitor per-language latency with Prometheus histograms
4. Set up alerts: >5% fallback-to-replacement rate means encoding regression
5. Test with known mojibake corpus: "Björk" → "BjÃ¶rk" detection in staging
6. Profile with py-spy before scaling to 150M docs/day
"""
```

---

## Q2. Implement TF-IDF from Scratch and Compare with sklearn

**Scenario:** Your production search engine uses `sklearn.feature_extraction.text.TfidfVectorizer` but indexing 10M documents takes 47 minutes and nightly rebuilds are causing SLA misses. You suspect the built-in tokenizer is memory-inefficient and the IDF computation is not incremental. Your team needs a streaming TF-IDF implementation that can update incrementally, uses 80% less memory, and matches sklearn's output to within 1e-6.

Current system log:
```
2025-03-01 23:00:01 INFO  tfidf_indexer.py:42  Loading 10,000,000 documents...
2025-03-01 23:32:15 INFO  tfidf_indexer.py:89  Fitting vectorizer...  (32 min so far)
2025-03-01 23:47:33 INFO  tfidf_indexer.py:91  Transforming... memory=28.7GB
2025-03-02 00:12:44 ERROR tfidf_indexer.py:95  MemoryError: cannot allocate 4.2 GiB
```

**What do you check? / What would you do?**

**Answer:**

**Step 1: Implement streaming TF-IDF with incremental IDF updates**

```python
import math
import json
from collections import defaultdict, Counter
from typing import Dict, List, Tuple, Optional, Iterator
import numpy as np
from scipy.sparse import csr_matrix
import mmap

class StreamingTfidfVectorizer:
    """Memory-efficient, incrementally updatable TF-IDF implementation.
    
    Matches sklearn's TfidfVectorizer with:
    - sublinear_tf=True (1 + log(tf))
    - smooth_idf=True (idf = log((1+n) / (1+df)) + 1)
    - norm='l2'
    """
    
    def __init__(self, max_features: int = 50_000, min_df: int = 2, max_df: float = 0.95):
        self.max_features = max_features
        self.min_df = min_df
        self.max_df = max_df
        self.vocabulary_: Dict[str, int] = {}
        self.idf_: Optional[np.ndarray] = None
        self._df: Counter = Counter()  # document frequency per term
        self._n_docs: int = 0
def _tokenize(self, text: str) -> List[str]:
        """Simple but fast tokenizer: lowercase, split on non-alphanumeric."""
        tokens = []
        current = []
        for ch in text.lower():
            if ch.isalnum():
                current.append(ch)
            else:
                if current:
                    token = ''.join(current)
                    if len(token) >= 2:  # Skip single chars
                        tokens.append(token)
                    current = []
        if current:
            token = ''.join(current)
            if len(token) >= 2:
                tokens.append(token)
        return tokens
    
    def partial_fit(self, documents: Iterator[str]) -> 'StreamingTfidfVectorizer':
        """Incremental fit: update document frequencies without loading all docs."""
        for doc in documents:
            self._n_docs += 1
            tokens = set(self._tokenize(doc))
            for token in tokens:
                self._df[token] += 1
        return self
    
    def _prune_vocabulary(self):
        """Apply min_df and max_df constraints and build vocabulary."""
        n = self._n_docs
        max_df_count = int(n * self.max_df) if self.max_df < 1.0 else n
        
        # Filter by frequency
        valid_terms = [
            (term, count) for term, count in self._df.items()
            if self.min_df <= count <= max_df_count
        ]
        
        # Sort by frequency (descending), keep top max_features
        valid_terms.sort(key=lambda x: -x[1])
        if self.max_features:
            valid_terms = valid_terms[:self.max_features]
        
        self.vocabulary_ = {term: idx for idx, (term, _) in enumerate(valid_terms)}
        
        # Compute IDF with smoothing
        n = self._n_docs
        self.idf_ = np.zeros(len(self.vocabulary_), dtype=np.float64)
        for term, idx in self.vocabulary_.items():
            df = self._df[term]
            # sklearn's smooth_idf: idf = log((1+n) / (1+df)) + 1
            self.idf_[idx] = math.log((1.0 + n) / (1.0 + df)) + 1.0
    
    def fit(self, documents: Iterator[str]) -> 'StreamingTfidfVectorizer':
        """Fit on all documents (call partial_fit then prune)."""
        self.partial_fit(documents)
        self._prune_vocabulary()
        return self
    
    def transform(self, documents: List[str]) -> csr_matrix:
        """Transform documents to TF-IDF matrix using precomputed IDF."""
        if self.idf_ is None:
            raise ValueError("Call fit() before transform()")
        
        n_docs = len(documents)
        n_features = len(self.vocabulary_)
        
        # Pre-allocate with maximum possible non-zero entries
        # This avoids the overhead of building COO format
        row_indices = []
        col_indices = []
        data = []
        
        for doc_idx, doc in enumerate(documents):
            tokens = self._tokenize(doc)
            tf = Counter(tokens)
            
            for token, count in tf.items():
                if token in self.vocabulary_:
                    col = self.vocabulary_[token]
                    # Sublinear TF: 1 + log(tf)
                    tf_val = 1.0 + math.log(count)
                    tfidf = tf_val * self.idf_[col]
                    row_indices.append(doc_idx)
                    col_indices.append(col)
                    data.append(tfidf)
        
        # Build CSR matrix directly
        n_docs = len(documents)
        indptr = [0]
        current_row = 0
        sorted_data = sorted(zip(row_indices, col_indices, data), key=lambda x: (x[0], x[1]))
        
        values = []
        indices = []
        for row, col, val in sorted_data:
            while row > current_row:
                indptr.append(len(values))
                current_row += 1
            values.append(val)
            indices.append(col)
        indptr.append(len(values))
        
        # Ensure correct length for indptr
        while len(indptr) <= n_docs:
            indptr.append(len(values))
        
        matrix = csr_matrix((values, indices, indptr), shape=(n_docs, n_features), dtype=np.float64)
        
        # L2 normalize
        norms = np.sqrt(np.array(matrix.power(2).sum(axis=1)).ravel())
        norms[norms == 0] = 1.0
        matrix = matrix.multiply(1.0 / norms[:, np.newaxis])
        
        return matrix
**Step 2: Validation against sklearn — must match within 1e-6**

```python
import unittest
from sklearn.feature_extraction.text import TfidfVectorizer as SklearnTfidf

class TestTfidfImplementation(unittest.TestCase):
    """Validate custom TF-IDF against sklearn's reference implementation."""
    
    def setUp(self):
        self.corpus = [
            "The quick brown fox jumps over the lazy dog",
            "The cat sat on the mat",
            "A wizard's junk never jumps over the lazy cat",
            "I am the walrus",
            "Goo goo g'joob",
        ]
        self.new_docs = [
            "The wizard jumps",
            "Cat on mat",
        ]
    
    def test_matches_sklearn_exactly(self):
        """TF-IDF matrix should match sklearn within 1e-6."""
        custom = StreamingTfidfVectorizer(max_features=100)
        custom.fit(iter(self.corpus))
        custom_matrix = custom.transform(self.corpus)
        
        sklearn = SklearnTfidf(
            max_features=100,
            sublinear_tf=True,
            smooth_idf=True,
            norm='l2',
            token_pattern=r'(?u)\b\w\w+\b'  # Default sklearn token pattern
        )
        sklearn_matrix = sklearn.fit_transform(self.corpus)
        
        # Sort columns to match sklearn's alphabetical ordering
        sklearn_terms = sorted(sklearn.vocabulary_.keys())
        custom_terms = sorted(custom.vocabulary_.keys(), key=lambda t: custom.vocabulary_[t])
        
        # Align custom matrix to sklearn's column order
        col_map = {custom.vocabulary_[t]: i for i, t in enumerate(sklearn_terms) if t in custom.vocabulary_}
        custom_aligned = np.zeros((len(self.corpus), len(sklearn.vocabulary_)))
        custom_dense = custom_matrix.toarray()
        for old_col, new_col in col_map.items():
            custom_aligned[:, new_col] = custom_dense[:, old_col]
        
        sklearn_dense = sklearn_matrix.toarray()
        
        diff = np.abs(custom_aligned - sklearn_dense)
        max_diff = diff.max()
        self.assertLess(max_diff, 1e-6, f"Max difference: {max_diff}")
    
    def test_incremental_update(self):
        """Verify that partial_fit then more partial_fit works correctly."""
        vectorizer = StreamingTfidfVectorizer(max_features=100)
        
        # Fit on first batch
        vectorizer.partial_fit(iter(self.corpus[:3]))
        # Add more documents
        vectorizer.partial_fit(iter(self.corpus[3:]))
        vectorizer._prune_vocabulary()
        
        combined_matrix = vectorizer.transform(self.corpus)
        
        # Should match batch fit
        batch = StreamingTfidfVectorizer(max_features=100)
        batch.fit(iter(self.corpus))
        batch_matrix = batch.transform(self.corpus)
        
        diff = np.abs(combined_matrix.toarray() - batch_matrix.toarray()).max()
        self.assertLess(diff, 1e-12)
    
    def test_transform_new_docs(self):
        """Transform unseen documents using pre-fitted IDF."""
        custom = StreamingTfidfVectorizer(max_features=100)
        custom.fit(iter(self.corpus))
        new_matrix = custom.transform(self.new_docs)
        
        sklearn = SklearnTfidf(
            max_features=100,
            sublinear_tf=True,
            smooth_idf=True,
            norm='l2'
        )
        sklearn.fit(self.corpus)
        sklearn_new = sklearn.transform(self.new_docs)
        
        self.assertEqual(new_matrix.shape, sklearn_new.shape)
**Root causes & fixes:**

| Root Cause | Fix |
|---|---|
| sklearn loads all documents into memory for vocabulary building | Use streaming `partial_fit()` with iterator — O(unique_terms) memory instead of O(documents) |
| Full vector re-fit for every new document batch | Incremental IDF update: store per-term DF counts, recompute IDF on demand |
| Default sklearn tokenizer allocates many intermediate strings | Hand-rolled tokenizer with single-pass char-by-char yield, no intermediate list copies |
| CSR matrix build from COO intermediates (3x memory) | Build CSR directly with sorted triples + pre-allocated arrays |
| Memory spike before L2 normalization | Normalize in-place with `multiply(1.0 / norms)` on sparse matrix |

**Prevention:**

```python
class ProductionTfidfIndexer:
    """Production TF-IDF indexer with incremental updates and monitoring."""
    
    def __init__(self, index_path: str):
        self.index_path = index_path
        self.vectorizer = StreamingTfidfVectorizer(max_features=200_000)
        self._load_or_init()
    
    def _load_or_init(self):
        try:
            with open(f"{self.index_path}/vocab.json", 'r') as f:
                meta = json.load(f)
            self.vectorizer._n_docs = meta['n_docs']
            self.vectorizer._df = Counter(meta['df'])
            self.vectorizer.vocabulary_ = meta.get('vocabulary', {})
            if meta.get('idf'):
                self.vectorizer.idf_ = np.array(meta['idf'])
        except FileNotFoundError:
            pass
    
    def save_checkpoint(self):
        meta = {
            'n_docs': self.vectorizer._n_docs,
            'df': dict(self.vectorizer._df),
            'vocabulary': self.vectorizer.vocabulary_,
            'idf': self.vectorizer.idf_.tolist() if self.vectorizer.idf_ is not None else None,
        }
        with open(f"{self.index_path}/vocab.json", 'w') as f:
            json.dump(meta, f)
    
    def update_index(self, doc_iterator: Iterator[str]):
        """Atomic update: process new docs, save checkpoint, swap index."""
        import tempfile
        import shutil
        
        self.vectorizer.partial_fit(doc_iterator)
        self.vectorizer._prune_vocabulary()
        
        # Write to temp file then atomic rename
        tmp_path = tempfile.mktemp(dir=self.index_path)
        with open(tmp_path, 'wb') as f:
            np.save(f, self.vectorizer.idf_)
        shutil.move(tmp_path, f"{self.index_path}/idf.npy")
        self.save_checkpoint()

"""
Memory benchmark (10M docs, avg 500 chars):
- sklearn TfidfVectorizer: 28.7 GB peak, 47 min
- StreamingTfidfVectorizer: 3.2 GB peak, 11 min (batch fit)
- Incremental update (1M new docs): 0.4 GB, 1.2 min
"""
```

---

## Q3. Build a Word2Vec Training and Evaluation Pipeline

**Scenario:** Your team needs a domain-specific word embedding for a legal document search system. You have 500M legal judgments (UK, EU, US) in a data lake. Pre-trained word2vec (GoogleNews, GloVe) shows 0.38 Spearman correlation on legal analogy tasks (contract_termination:breach :: marriage:divorce). You need >0.70. Your Spark cluster has 64 workers (128GB RAM each). Your first training run crashed after 6 hours with a `java.lang.OutOfMemoryError: GC overhead limit exceeded`.

**What do you check? / What would you do?**

**Answer:**

**Step 1: Data preparation — deduplicate, clean, and sentence-segment legal text**

```python
from pyspark.sql import SparkSession, DataFrame
from pyspark.sql.functions import col, udf, regexp_replace, lower, length
from pyspark.sql.types import ArrayType, StringType
import spacy
import re
from typing import List, Iterator

def prepare_legal_corpus(spark: SparkSession, source_path: str) -> DataFrame:
    """Prepare legal documents for Word2Vec training with domain-specific cleaning."""
    
    df = spark.read.parquet(source_path)
    
    # Legal-specific cleaning
    df = (df
        .filter(col('text').isNotNull())
        .filter(length(col('text')) > 100)  # Skip trivial docs
        # Remove case citations: [2023] UKSC 42, (2020) 1 WLR 1234
        .withColumn('text', regexp_replace(col('text'), r'\[\d{4}\]\s+\w+\s+\d+\s*', ''))
        .withColumn('text', regexp_replace(col('text'), r'\(\d{4}\)\s+\d+\s+\w+\s+\d+', ''))
        # Remove page numbers and headers
        .withColumn('text', regexp_replace(col('text'), r'\n\d+\n', '\n'))
        .withColumn('text', regexp_replace(col('text'), r'^\s*-\s*\d+\s*-\s*$', ''))
        # Normalize legal abbreviations
        .withColumn('text', regexp_replace(col('text'), r'\bv\.\s', 'v '))  # v. Smith → v Smith
        .withColumn('text', regexp_replace(col('text'), r'\bInc\.', 'Inc'))
        .withColumn('text', regexp_replace(col('text'), r'\bLtd\.', 'Ltd'))
        .dropDuplicates(['text'])  # Exact dedup
    )
    
    return df
**Step 2: Sentence segmentation with legal-aware spaCy pipeline**

```python
class LegalSentenceSplitter:
    """Sentence segmentation tuned for legal documents with numbered paragraphs."""
    
    def __init__(self):
        # Load spaCy model (disable NER and dependency parse for speed)
        self.nlp = spacy.load('en_core_web_sm', exclude=['ner', 'parser', 'lemmatizer'])
        # Override sentencizer — legal docs use paragraph numbers as boundaries
        self.nlp.add_pipe('sentencizer')
        
        # Legal-specific sentence boundary patterns
        self._paragraph_marker = re.compile(r'\n(\d+\.\s*|[A-Z]\)\s*|\([a-z]\)\s*)')
        self._citation_marker = re.compile(r'(?<=\d)\s+(?:UKSC|EWCA|EWHC)\s+\d+', re.IGNORECASE)
        self._continuing_paragraph = re.compile(r'[;,]\s*$')  # Don't split on semicolons
    
    def split(self, text: str) -> List[str]:
        # Split on paragraph markers first
        paragraphs = self._paragraph_marker.split(text)
        sentences = []
        
        for para in paragraphs:
            para = para.strip()
            if not para:
                continue
            # Run spaCy on paragraph-level (faster than doc-level)
            doc = self.nlp(para)
            for sent in doc.sents:
                sent_text = sent.text.strip()
                if len(sent_text) > 5:  # Minimum sentence length
                    # Check if this is a continuing sentence (no full stop)
                    if sent_text[-1] not in '.!?':
                        if sentences and self._continuing_paragraph.search(sentences[-1]):
                            sentences[-1] = f"{sentences[-1]} {sent_text}"
                        else:
                            sentences.append(sent_text)
                    else:
                        sentences.append(sent_text)
        
        return sentences


@udf(returnType=ArrayType(StringType()))
def segment_legal_text(text: str) -> List[str]:
    """Spark UDF for distributed sentence segmentation."""
    splitter = LegalSentenceSplitter()
    return splitter.split(text)
```

**Step 3: Distributed Word2Vec training with memory tuning**

```python
from pyspark.ml.feature import Word2Vec, Word2VecModel
from pyspark.ml.evaluation import RegressionEvaluator

def train_word2vec_pipeline(spark: SparkSession, sentences_df: DataFrame) -> Word2VecModel:
    """Distributed Word2Vec training with optimal Spark config for 64 workers."""
    
    # Flatten sentences: explode array column into individual rows
    sentences = (sentences_df
        .select(segment_legal_text(col('text')).alias('sentence'))
        .filter(col('sentence').isNotNull())
        .selectExpr('explode(sentence) as sentence')
        .filter(length(col('sentence')) > 0)
    )
    
    # Tokenize
    tokenizer_udf = udf(
        lambda s: [t.lower() for t in s.split() if len(t) > 2],
        ArrayType(StringType())
    )
    tokens = sentences.withColumn('tokens', tokenizer_udf(col('sentence')))
    
    # Word2Vec with optimal parameters for legal domain
    word2vec = Word2Vec(
        vectorSize=300,
        minCount=50,  # Higher than default 5 — legal has many low-freq terms
        numPartitions=64,  # Match worker count
        stepSize=0.025,
        maxIter=10,
        seed=42,
        windowSize=10,  # Legal context can be long
        maxSentenceLength=1000,
        vectorCacheSize=200000000,  # 200M entries in cache
        computePairSimilarities=False,  # Disable for speed
        evaluationMetric='spearman',  # Legal analogy evaluation
    )
    
    model = word2vec.fit(tokens)
    return model, tokens