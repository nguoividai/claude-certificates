# Phần 6: Tính năng Claude trên Bedrock (Features of Claude)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Extended thinking

Bật trên request body (model và region hỗ trợ):

```python
body = {
    ...
    "thinking": {"type": "enabled", "budget_tokens": 8000},
}
```

Dùng cho suy luận phức tạp trong workflow Step Functions — monitor `max_tokens` tổng (thinking + output).

---

## Image support

Content block image base64 trong `messages` — phân tích diagram CloudWatch, screenshot architecture.

Region/model matrix: kiểm tra Bedrock doc trước deploy vision production.

---

## PDF support

Document blocks hoặc Textract → text → chunk (RAG). Một số model Bedrock đọc PDF trực tiếp qua content block `document` — parity với API trực tiếp tùy rollout.

---

## Citations

Khi pipeline RAG gắn document blocks có citation support, response trích dẫn nguồn — quan trọng cho internal policy bot trên AWS.

---

## Prompt caching trên Bedrock

Cache prefix ổn định (system, tool defs, KB tĩnh):

```python
"system": [{
    "type": "text",
    "text": large_static_context,
    "cache_control": {"type": "ephemeral"},
}]
```

**Rules:**

1. Static content trước, dynamic user input sau  
2. Warm traffic trong TTL (~5 phút) để hit cache  
3. Theo dõi billing cache read vs creation trên Cost Explorer  

Giảm cost cho chatbot enterprise gọi cùng policy document mỗi request.

---

## Feature availability trên AWS

| Tính năng | Lưu ý Bedrock |
|-----------|---------------|
| Extended thinking | Model + region specific |
| Prompt caching | Kiểm tra model ID |
| Code execution | Có thể khác parity API trực tiếp |

Luôn validate trên **staging account** trước production region.

---

## Giá trị cốt lõi — tóm tắt

> **Tối ưu Bedrock = chọn đúng model ID + caching static AWS context** — thinking cho độ chính xác; caching cho cost/latency ở scale.
