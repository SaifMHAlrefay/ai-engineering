# Retrieval-augmented generation

## Build order

1. **Questions and eval set first**: 50–200 real queries with gold passages (document + span).
2. **Chunking**: ~200–800 tokens, structure-aware (split on headings, sections, table rows;
   keep tables whole; small overlap only where sentences cross boundaries). Store metadata
   (source, page, section, date, permissions).
3. **Hybrid retrieval**: BM25 (keyword) + dense vectors, merged with reciprocal-rank fusion
   (`score = Σ 1/(k + rank)`, k ≈ 60).
4. **Contextual chunk headers** (Anthropic Contextual Retrieval, Sep 2024): prepend 50–100 tokens
   of chunk-specific context (generated once per chunk, cheap with prompt caching) before embedding
   and before BM25 indexing.
5. **Rerank**: take top 20–150 candidates, rerank with a cross-encoder/reranker model, keep 3–10.
6. **Generate with citations**: instruct the model to answer only from provided passages, quote or
   cite IDs, and say when the answer isn't present.

## Evidence (Anthropic's own corpora; top-20 retrieval failure rate)

Baseline embeddings 5.7% → contextual embeddings 3.7% (−35%) → + contextual BM25 2.9% (−49%) →
+ reranking 1.9% (−67%). An independent reimplementation (Vespa) reported ~40% improvement —
expect smaller gains on your data and measure.

## Metrics

- Retrieval: recall@k (is the gold passage in the top k?), MRR, nDCG.
- Generation: faithfulness/groundedness (claims supported by retrieved text), answer correctness,
  citation accuracy, refusal when unanswerable.
- Track latency and cost per query.

## Common failure modes and fixes

| Symptom | Likely cause | Fix |
|---|---|---|
| Right doc exists, not retrieved | Pure vector search misses exact terms (codes, part numbers, Arabic names) | Hybrid BM25; query rewriting; metadata filters |
| Retrieved but wrong chunk | Chunks too big/small, lost context | Contextual headers; structure-aware chunking |
| Hallucinated answer | Weak instruction, no "not found" path | Answer-only-from-context prompt; require citations; eval refusals |
| Leaks other users' docs | No permission filter at retrieval | Enforce ACL filters in the query, not after generation |
| Stale answers | No re-indexing | Incremental indexing with document versions/dates |
| Arabic/English mixed corpus | Monolingual embeddings/tokenisers | Multilingual embedding model; language metadata; test both languages |

## When long context beats RAG

If the whole corpus fits and is reused (e.g. one building code, one product catalogue), cache it in
the prompt and compare quality, latency and cost against RAG on the same eval. Long context still
needs recall testing ("needle" tests on your own documents).
