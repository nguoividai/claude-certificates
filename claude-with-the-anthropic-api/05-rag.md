# Phần 5: RAG — Retrieval Augmented Generation

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## RAG giải quyết gì?

LLM có **knowledge cutoff** và không biết dữ liệu riêng của bạn. **RAG** = retrieve tài liệu liên quan → đưa vào prompt → generate câu trả lời grounded.

```
Query → Retriever → Top-k chunks → Prompt augmentation → Claude → Answer (+ citations)
```

---

## Text chunking strategies

| Chiến lược | Mô tả | Tradeoff |
|------------|-------|----------|
| Fixed size | 500–1000 token + overlap 10–20% | Đơn giản, có thể cắt giữa câu |
| Semantic | Chia theo đoạn/heading | Giữ ngữ nghĩa, cần parser |
| Recursive | Tree split theo separator | Cân bằng cho docs dài |

**Overlap** giảm mất context ở biên chunk. Metadata (source, page, section) giúp citation và debug.

---

## Text embeddings

1. Chunk → embedding vector (model embedding riêng, không phải Claude chat)
2. Lưu vector DB (Pinecone, pgvector, Chroma, …)
3. Query → embed query → **cosine similarity** → top-k

Embedding capture **semantic similarity** — “refund policy” match “hoàn tiền” dù khác từ.

---

## Full RAG flow

```
Ingestion (offline):
  Documents → clean → chunk → embed → index

Query (online):
  User question → embed → retrieve → rerank (optional)
  → build prompt with <documents> → Claude → answer
```

**Generation prompt pattern:**

```xml
<documents>
  {% for chunk in chunks %}
  <document index="{{ loop.index }}">
    <source>{{ chunk.source }}</source>
    <document_content>{{ chunk.text }}</document_content>
  </document>
  {% endfor %}
</documents>

Trả lời dựa trên documents. Trích dẫn index nguồn.
<question>{{ query }}</question>
```

---

## BM25 lexical search

**BM25** = tìm theo từ khóa (lexical), bổ sung embedding (semantic):

| | Embedding | BM25 |
|---|-----------|------|
| Mạnh | Paraphrase, ngữ nghĩa | SKU, tên riêng, mã lỗi |
| Yếu | Exact token hiếm | Đồng nghĩa xa |

**Hybrid search:** Score = α × semantic + (1-α) × BM25, hoặc union top-k từ hai index.

---

## Multi-index RAG pipeline

Khóa học demo **multi-index**: tách index theo loại nội dung:

| Index | Nội dung | Retriever |
|-------|----------|-----------|
| `docs` | Help center | Embedding |
| `code` | API reference | BM25 + embedding |
| `policies` | Legal | Embedding + metadata filter |

Router (rule hoặc LLM nhỏ) chọn index trước retrieve — giảm noise và latency.

---

## Agentic search (hướng mở rộng)

Thay retrieve một lần, agent **lặp**: search → đọc chunk → quyết định search tiếp hoặc trả lời. Cần tool `search_kb` + budget bước — phù hợp câu hỏi multi-hop.

---

## Đánh giá RAG

| Metric | Đo gì |
|--------|-------|
| Retrieval recall@k | Chunk gold có trong top-k? |
| Answer faithfulness | Có bịa ngoài context? |
| Latency | Embed + retrieve + LLM |

Kết hợp eval phần 2 với dataset Q&A có `expected_sources`.

---

## Giá trị cốt lõi — tóm tắt

> **RAG production = chunking + hybrid retrieve + prompt XML có citation** — chất lượng phụ thuộc retrieval ít nhất bằng generation.

**Anti-pattern:** Embed cả file PDF 200 trang một chunk; không metadata; không kiểm tra “không biết” khi retrieve miss.
