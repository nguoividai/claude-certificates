# Phần 6: Tính năng Claude (Features of Claude)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Extended thinking

Cho phép Claude **suy luận nội bộ** trước câu trả lời cuối — hữu ích math, logic, planning.

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",  # model hỗ trợ thinking
    max_tokens=16000,
    thinking={
        "type": "enabled",
        "budget_tokens": 10000,
    },
    messages=[{"role": "user", "content": "Chứng minh ..."}],
)
```

| Tradeoff | |
|----------|---|
| + | Độ chính xác task khó |
| − | Latency, token billing (thinking tokens) |

Thinking blocks tách khỏi text — UI có thể ẩn khỏi end user.

---

## Image support (vision)

User content block type `image`:

```python
{
  "role": "user",
  "content": [
    {"type": "image", "source": {"type": "base64", "media_type": "image/jpeg", "data": "..."}},
    {"type": "text", "text": "Mô tả biểu đồ này."},
  ],
}
```

- Hỗ trợ JPEG, PNG, GIF, WebP (xem docs giới hạn kích thước)
- **Prompt chi tiết vẫn quan trọng** — chỉ rõ focus (axis, legend, anomaly)

---

## PDF support

Block type `document` với `media_type: application/pdf` — Claude đọc trực tiếp PDF (base64 hoặc Files API).

Use case: hợp đồng, báo cáo — thay pipeline OCR thủ công cho nhiều doc.

---

## Citations

Khi dùng `document` blocks với citation-enabled flow, response có thể gồm **citations** trỏ chunk/page nguồn — giảm hallucination trong RAG/compliance.

Cấu hình theo docs `citations` trên Messages API; kết hợp chunk metadata từ pipeline RAG.

---

## Prompt caching

Cache prefix prompt **ổn định** (system, tools, documents lớn) → giảm cost và latency request sau.

**Rules of prompt caching:**

1. Nội dung cache đặt **đầu** prompt (system → tools → static docs)
2. Phần thay đổi mỗi request (user message) ở **cuối**
3. Đánh dấu block với `cache_control: {"type": "ephemeral"}` (SDK/API)
4. TTL cache ~5 phút (mặc định) — warm traffic giữ hit rate cao

```python
system=[{
    "type": "text",
    "text": long_system_and_docs,
    "cache_control": {"type": "ephemeral"},
}]
```

Monitor `usage.cache_creation_input_tokens` vs `cache_read_input_tokens` trên billing.

---

## Code execution

Claude có thể chạy code trong **sandbox** (tính năng API tùy model/region) — phân tích số liệu, validate logic mà không deploy executor riêng.

Pair với **Files API** upload input/output files.

---

## Files API

Upload file một lần, reference bằng `file_id` trong messages — tránh gửi lại base64 lớn mỗi turn.

```
POST /v1/files → file_id → content block type file reference trong messages
```

Phù hợp PDF/image lặp lại trong multi-turn agent.

---

## Ma trận chọn tính năng

| Nhu cầu | Tính năng |
|---------|-----------|
| Suy luận phức tạp | Extended thinking |
| Diagram, screenshot | Image |
| Hợp đồng PDF | Document / Files API |
| RAG trích dẫn | Citations |
| System prompt + KB lớn cố định | Prompt caching |
| Data analysis nhanh | Code execution |

---

## Giá trị cốt lõi — tóm tắt

> **Tính năng nâng cao không thay prompt kém** — chúng nhân capability (vision, thinking, cache) khi bạn đã có Messages API và content blocks vững.
