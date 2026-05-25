# Phần 1: Giới thiệu và truy cập API (Accessing Claude with the API)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Tổng quan dòng model Claude

| Họ model | Đặc điểm | Khi chọn |
|----------|----------|----------|
| **Claude Opus** | Suy luận phức tạp nhất, chi phí cao | Agent, phân tích sâu, code khó |
| **Claude Sonnet** | Cân bằng chất lượng / tốc độ / giá | Production mặc định, chatbot, RAG |
| **Claude Haiku** | Nhanh, rẻ | Phân loại, routing, grading, volume cao |

Mỗi request chỉ định `model` string (ví dụ `claude-sonnet-4-20250514`) — luôn dùng ID mới nhất trong docs cho region/account của bạn.

---

## Xác thực và client

```python
from anthropic import Anthropic

client = Anthropic()  # Đọc ANTHROPIC_API_KEY từ env
```

- API key tạo tại [Console](https://console.anthropic.com/) — **không commit** vào repo
- Header: `x-api-key`, `anthropic-version` (SDK tự gắn)
- Rate limit và billing theo token đầu vào/ra

---

## Request Messages API cơ bản

Endpoint chính: **`POST /v1/messages`**

```python
message = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[
        {"role": "user", "content": "Xin chào!"}
    ],
)
print(message.content[0].text)
```

### Tham số quan trọng

| Tham số | Vai trò |
|---------|---------|
| `model` | Model ID |
| `max_tokens` | Giới hạn token **đầu ra** (bắt buộc) |
| `messages` | Lịch sử hội thoại |
| `system` | Hướng dẫn hệ thống (tách khỏi user turn) |
| `temperature` | Ngẫu nhiên (0 = deterministic hơn) |
| `stop_sequences` | Dừng sớm khi gặp chuỗi |

---

## Multi-turn conversations

Claude **không nhớ** giữa các HTTP request — bạn phải gửi lại toàn bộ `messages`:

```python
messages = [
    {"role": "user", "content": "Tên tôi là An."},
    {"role": "assistant", "content": "Chào An! Rất vui được gặp bạn."},
    {"role": "user", "content": "Tên tôi là gì?"},
]
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=256,
    messages=messages,
)
```

**Quy tắc vai trò:** Luân phiên `user` / `assistant`; nội dung assistant lấy từ response trước (text hoặc full content blocks nếu có tool use).

---

## System prompts

`system` là chuỗi hoặc mảng content blocks — đặt persona, ràng buộc, format đầu ra:

```python
response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=512,
    system="Bạn là trợ lý pháp lý. Trả lời ngắn gọn, trích dẫn điều khoản khi có.",
    messages=[{"role": "user", "content": "Giải thích force majeure."}],
)
```

System prompt **ổn định** giữa các turn → ứng viên tốt cho **prompt caching** (phần 6).

---

## Temperature và kiểm soát đầu ra

| `temperature` | Hành vi gợi ý |
|---------------|---------------|
| `0` – `0.3` | Trích xuất, JSON, classification |
| `0.7` – `1` | Sáng tạo, brainstorm |
| `> 1` | Rất ngẫu nhiên — hiếm dùng production |

**Structured data:** Kết hợp system prompt yêu cầu JSON thuần + `stop_sequences` hoặc tool/schema (phần 4) thay vì parse prose.

---

## Response streaming

```python
with client.messages.stream(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    messages=[{"role": "user", "content": "Kể chuyện ngắn."}],
) as stream:
    for text in stream.text_stream:
        print(text, end="", flush=True)
```

- Cải thiện **perceived latency** cho UI chat
- Event stream: `message_start`, `content_block_delta`, `message_stop`
- Vẫn tính token đầu ra khi stream hoàn tất

---

## Content blocks (nền tảng cho phần sau)

Response `content` là mảng blocks, không chỉ string:

| Block type | Ý nghĩa |
|------------|---------|
| `text` | Văn bản thường |
| `tool_use` | Claude yêu cầu gọi tool |
| `thinking` | Extended thinking (phần 6) |

User message cũng có thể là mảng: `text`, `image`, `document` (PDF).

---

## Giá trị cốt lõi — tóm tắt

> **Anthropic API = stateless Messages API:** bạn quản lý context, system, và tham số sampling; mọi tính năng nâng cao (tools, vision, caching) đều mở rộng trên cùng mô hình message + content blocks.

**Checklist triển khai:**

1. API key qua env / secret manager  
2. Chọn model theo task và budget  
3. Multi-turn = append messages, không rely session server  
4. Streaming cho UX; temperature thấp cho output máy đọc được  
