# Phần 5: RAG trên Bedrock (Retrieval Augmented Generation)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## RAG fundamentals

RAG bổ sung knowledge ngoài training cho Claude trên Bedrock:

```
Ingest → Chunk → Embed → Index (OpenSearch / Aurora pgvector / Kendra)
Query → Retrieve → (Rerank) → Prompt → Bedrock Invoke → Answer
```

Bedrock có **embedding models** (Titan, Cohere embed) — embed trong cùng VPC compliance boundary.

---

## Text chunking strategies

| Chiến lược | Ghi chú AWS |
|------------|-------------|
| Fixed + overlap | Lambda ingest từ S3 event |
| Heading-aware | Parse PDF với Textract → section chunk |
| Metadata | `s3_key`, `page`, `tenant_id` cho filter |

Store chunk + metadata trong OpenSearch hoặc S3 + vector index.

---

## Text embeddings

```python
# Ví dụ embed qua Bedrock
embed_response = bedrock.invoke_model(
    modelId="amazon.titan-embed-text-v2:0",
    body=json.dumps({"inputText": chunk_text}),
)
vector = json.loads(embed_response["body"].read())["embedding"]
```

Query embed → k-NN search → top chunks làm context XML trong prompt (giống khóa API trực tiếp).

---

## Full RAG flow & implementation

**Offline:** S3 documents → Glue/Lambda pipeline → index  
**Online:** API → retrieve k=20 → rerank → top 5 → Bedrock với `<documents>`

Fail-safe: nếu score < threshold → trả “không tìm thấy” thay hallucinate.

---

## BM25 lexical search

OpenSearch **hybrid query**: dense vector + BM25 text.

| Lexical mạnh | Semantic mạnh |
|--------------|---------------|
| Mã SKU, error code | Diễn giải câu hỏi user |

**Multi-search RAG pipeline** (khóa học): union kết quả từ nhiều index (docs, tickets, runbooks).

---

## Reranking results

Retrieve top-k lớn (k=50) → **reranker** thu hẹp top-n (n=5):

- Bedrock **Rerank** models (Cohere Rerank on Bedrock) hoặc cross-encoder  
- Cải thiện precision — chunk đúng ý lên đầu prompt  
- Tradeoff: thêm latency + cost rerank call  

```
Query + [chunk1..chunk50] → Rerank API → [chunk3, chunk7, ...] → Claude
```

---

## Contextual retrieval

Kỹ thuật Anthropic: **prepend context chunk** trước khi embed:

```
Chunk gốc: "Nó có hiệu lực 30 ngày."
Contextualized: "Document: Chính sách hoàn tiền. Chunk: Nó có hiệu lực 30 ngày."
```

Embed bản contextualized → retrieval hiểu “Nó” là gì. Ingest pipeline thêm bước LLM summarize context (1 lần offline).

Kết hợp BM25 + embeddings + contextual + rerank = pipeline production khóa Bedrock.

---

## Quiz / đánh giá RAG

Metric: recall@k, MRR, answer groundedness (eval phần 2). Log retrieve scores CloudWatch để debug miss.

---

## Giá trị cốt lõi — tóm tắt

> **RAG Bedrock = S3 ingest + hybrid OpenSearch + rerank + contextual embed** — generation chỉ tốt bằng retrieval; reranking và contextual retrieval là differentiator khóa AWS.
