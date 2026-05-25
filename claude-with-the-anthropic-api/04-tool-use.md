# Phần 4: Tool use (Tool use with Claude)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Tool use là gì?

**Tool use** (function calling) cho phép Claude **quyết định** gọi hàm bên ngoài với tham số có cấu trúc — thay vì bạn parse JSON từ prose.

Luồng cơ bản:

```
User → Claude → tool_use block → App chạy hàm → tool_result → Claude → text answer
```

Claude không tự thực thi code — **ứng dụng của bạn** chạy tool và trả kết quả.

---

## Định nghĩa tools trong request

```python
tools = [
    {
        "name": "get_weather",
        "description": "Lấy thời tiết hiện tại theo thành phố.",
        "input_schema": {
            "type": "object",
            "properties": {
                "city": {"type": "string", "description": "Tên thành phố"}
            },
            "required": ["city"],
        },
    }
]

response = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "Thời tiết Hà Nội?"}],
)
```

Schema dùng **JSON Schema** subset — `name`, `description`, `input_schema` là bắt buộc.

---

## Tool schemas — thiết kế tốt

| Field | Gợi ý |
|-------|-------|
| `name` | snake_case, động từ + danh từ (`search_orders`) |
| `description` | **Khi nào** dùng tool + giới hạn |
| `properties` | Mô tả từng param; enum nếu hữ hạn |
| `required` | Liệt kê field bắt buộc |

Description kém → Claude gọi sai tool hoặc hallucinate args.

---

## Xử lý message blocks

Response `stop_reason` thường là `tool_use`. Duyệt `content`:

```python
for block in response.content:
    if block.type == "tool_use":
        tool_name = block.name
        tool_input = block.input
        tool_use_id = block.id
        result = run_tool(tool_name, tool_input)
```

**Assistant message** gửi lại phải giữ **nguyên** content blocks (kể cả `tool_use`).

---

## Gửi tool results

```python
messages.append({"role": "assistant", "content": response.content})
messages.append({
    "role": "user",
    "content": [{
        "type": "tool_result",
        "tool_use_id": tool_use_id,
        "content": str(result),
    }],
})
final = client.messages.create(
    model="claude-sonnet-4-20250514",
    max_tokens=1024,
    tools=tools,
    messages=messages,
)
```

`tool_result.content` có thể là string hoặc mảng blocks (text/image) nếu tool trả rich media.

---

## Multi-turn với tools

Vòng lặp agent tối thiểu:

```python
while response.stop_reason == "tool_use":
  # execute tools, append assistant + user tool_result
  response = client.messages.create(...)
```

Một user turn có thể kích hoạt **nhiều** `tool_use` blocks song song — xử lý tất cả trước khi request tiếp.

---

## Nhiều tools và fine-grained calling

- Đăng ký nhiều tools cùng lúc; Claude chọn theo description
- **Fine-grained tool streaming:** stream partial JSON args (SDK hỗ trợ) — UX nhanh hơn
- Tránh trùng chức năng giữa các tool — gây nhầm routing

---

## Built-in tools (Anthropic)

| Tool | Mục đích |
|------|----------|
| **web_search** | Tìm kiếm web real-time (region/policy theo account) |
| **text_edit** | Sửa file theo diff/str replace — pair với code agent |

Built-in tools khai báo qua API `tools` type đặc biệt (xem docs phiên bản hiện tại) — không tự implement executor.

---

## Tool use vs structured output

| | Tool use | JSON trong text |
|---|----------|-----------------|
| Khi nào | Hành động ngoài, API, DB | Chỉ cần structure, không side effect |
| Validation | Schema per tool | Parse + retry |
| Multi-step | Tự nhiên | Khó |

---

## Giá trị cốt lõi — tóm tắt

> **Tool use biến Claude thành orchestrator:** schema rõ ràng + vòng lặp message blocks đúng chuẩn là nền cho agent, MCP, và Claude Code.

**Checklist debug:** `tool_use_id` khớp; assistant turn không bị cắt; tool error trả trong `tool_result` với `is_error: true` nếu cần.
