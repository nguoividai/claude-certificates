# Phần 6: Tính năng Claude trên Vertex (Features of Claude)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Extended thinking

```python
response = client.messages.create(
    model=MODEL,
    max_tokens=16000,
    thinking={"type": "enabled", "budget_tokens": 10000},
    messages=[...],
)
```

Dùng cho troubleshooting phức tạp (multi-service outage analysis) — monitor cost trên GCP billing labels.

---

## Image support

User message với image block — phân tích architecture diagram, screenshot Grafana.

Media từ GCS: download → base64 hoặc signed URL pattern theo SDK support.

---

## PDF support

Document content blocks — upload PDF hợp đồng, spec. Pair ingest RAG cho corpus lớn; direct PDF cho one-off Q&A.

---

## Citations

Response citations trỏ chunk/source — compliance bot nội bộ GCP. Wire metadata từ Vector Search vào document blocks.

---

## Prompt caching

```python
system=[{
    "type": "text",
    "text": large_policy_corpus,
    "cache_control": {"type": "ephemeral"},
}]
```

**Rules:**

- Static system + tool defs + KB headers → cache  
- User query dynamic → cuối prompt  
- Traffic ổn định Cloud Run min instances giữ cache warm  

Theo dõi cache hit qua usage fields API.

---

## Feature checklist Vertex

| Feature | Ghi chú |
|---------|---------|
| Thinking | Model ID specific |
| Vision/PDF | Region availability |
| Caching | Ephemeral TTL |
| Code execution | Check parity docs |

Validate trên staging project trước prod rollout.

---

## Giá trị cốt lõi — tóm tắt

> **Features nhân sức mạnh RAG/tool đã có** — caching và thinking là lever cost/quality chính trên Vertex scale.
