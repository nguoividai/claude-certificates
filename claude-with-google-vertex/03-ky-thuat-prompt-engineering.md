# Phần 3: Kỹ thuật prompt engineering (Prompt engineering techniques)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Bốn trụ cột (khóa học)

### 1. Being clear and direct

Câu mở đầu = hành động cụ thể. Tránh hướng dẫn mơ hồ khi deploy chatbot Cloud Run phục vụ nhiều team.

### 2. Being specific

Ràng buộc đo được: format, độ dài, audience, ngôn ngữ. Với GCP docs bot: “chỉ trả lời dựa context, cite page”.

### 3. Structure with XML tags

```xml
<context>
{{retrieved_chunks}}
</context>
<instructions>
Trả lời câu hỏi về GKE. Nếu thiếu context, nói rõ.
</instructions>
<question>{{user_query}}</question>
```

Phù hợp RAG phần 5 + prompt caching phần 6 (static template cache, dynamic context cuối).

### 4. Providing examples

Few-shot classification intent support ticket → route workflow phần 9.

---

## Controlling model output (Vertex)

Kết hợp XML + prefill + `max_tokens` + tools — ưu tiên tool schema khi output vào BigQuery structured.

---

## Liên kết eval

Mỗi revision chạy lại dataset GCS — không merge prompt template trên main nếu pass rate < baseline.

---

## Giá trị cốt lõi — tóm tắt

> **Prompt trên Vertex = giảm ambiguity + format kiểm soát được** — XML tách RAG context; examples dạy routing và JSON contract.
