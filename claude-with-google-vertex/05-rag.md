# Phần 5: RAG trên Vertex (Retrieval Augmented Generation)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## RAG pipeline overview

```
GCS / Drive docs → chunk → Vertex embeddings → Vector Search / AlloyDB pgvector
User query → retrieve → rerank → Claude Vertex → cited answer
```

Vertex **Matching Engine / Vector Search** hoặc AlloyDB cho k-NN — chọn theo scale và ops model team.

---

## Text chunking strategies

- Fixed size + overlap cho PDF kỹ thuật  
- Semantic split theo heading Markdown docs  
- Metadata: `source_uri`, `version`, `product`  

Ingest: Cloud Functions trigger GCS upload → chunk job Dataflow.

---

## Text embeddings

```python
# Vertex AI text-embedding model (API riêng embedding)
# embedding = embed_client.get_embeddings([chunk_text])
```

Store vector + text chunk; query embed cùng model family để cosine search nhất quán.

---

## Full RAG flow & BM25

**Hybrid:** Vector Search + keyword (Elasticsearch on GCE hoặc hybrid config) — BM25 mạnh cho error codes, SKU GCP.

Multi-index: tách `docs`, `release-notes`, `internal-runbooks`.

---

## Reranking results

Retrieve k=50 → **rerank** xuống n=5:

- Vertex reranking API / cross-encoder  
- Cải thiện precision context đưa vào Claude  
- Chi phí thêm 1 call — đáng khi hallucination cost cao  

---

## Contextual retrieval

Offline bước contextualize chunk (LLM prepend document context) trước embed:

```
"Sản phẩm: Cloud Run. Chunk: Giới hạn concurrency mặc định là 80."
```

Giảm miss khi chunk thiếu đại từ — kết hợp rerank cho RAG enterprise GCP.

Quiz khóa kiểm tra hiểu full flow + hai kỹ thuật nâng cao.

---

## Generation với Claude Vertex

```xml
<documents>...</documents>
<instructions>Chỉ trả lời từ documents. Trích dẫn source_uri.</instructions>
```

Kết hợp citations feature (phần 6) nếu model hỗ trợ.

---

## Giá trị cốt lõi — tóm tắt

> **RAG Vertex = GCS ingest + hybrid retrieve + rerank + contextual embed** — generation là bước cuối; đầu tư retrieval giảm token waste và hallucination.
