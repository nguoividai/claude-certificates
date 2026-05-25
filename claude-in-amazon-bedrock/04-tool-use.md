# Phần 4: Tool use trên Bedrock (Tool use)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Tool fundamentals trên Bedrock

Tool use trên Bedrock mirror Anthropic Messages API:

```
Request tools[] → stop_reason tool_use → execute locally → tool_result → continue
```

Claude **không** chạy Lambda thay bạn — app AWS (Lambda, ECS) implement executor.

---

## JSON Schema for tools

```python
tools = [{
    "name": "lookup_order",
    "description": "Tra cứu đơn hàng theo order_id trong DynamoDB.",
    "input_schema": {
        "type": "object",
        "properties": {
            "order_id": {"type": "string"}
        },
        "required": ["order_id"],
    },
}]

body = {
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 1024,
    "tools": tools,
    "messages": [{"role": "user", "content": "Đơn #A123 trạng thái?"}],
}
```

Khóa học nhấn **JSON Schema** chính xác — Bedrock trả lỗi validation nếu schema sai format.

---

## Handling tool use responses

Parse response body:

```python
for block in result["content"]:
    if block["type"] == "tool_use":
        name = block["name"]
        args = block["input"]
        tool_use_id = block["id"]
```

Append assistant content nguyên vẹn + user `tool_result` block trước invoke tiếp.

---

## Multi-turn và multiple tools

- Một response có thể nhiều `tool_use` — parallel invoke (ThreadPool) nếu tools độc lập  
- Vòng `while stop_reason == "tool_use"` — agent loop cơ bản  

**IAM:** Tool executor cần quyền riêng (DynamoDB, S3) — tách role Lambda khỏi `bedrock:InvokeModel`.

---

## Batch tool use

Khóa học **batch tool** — gom nhiều tool call một lượt để giảm round-trip latency:

| Single-turn tools | Batch pattern |
|-------------------|---------------|
| N lần invoke model | 1 lần model trả N tool_use → execute batch → 1 lần tool_result aggregate |

Hữu ích khi Claude cần đọc nhiều file / query nhiều key song song.

---

## Structured data with tools

Thay vì parse JSON từ text, định nghĩa tool `submit_result` với schema = output contract:

```python
"input_schema": {
    "type": "object",
    "properties": {
        "items": {"type": "array", "items": {...}},
    },
    "required": ["items"],
}
```

Reliability cao hơn stop sequences cho pipeline Step Functions.

---

## Flexible tool extraction & text editor tool

- **Flexible extraction:** Model có thể trả tool_use hoặc text — app normalize  
- **Text editor tool:** Built-in cho sửa file (khi model hỗ trợ trên Bedrock) — pair với Claude Code workflow  

---

## AWS integration patterns

```
API Gateway → Lambda (orchestrator)
                ├─ bedrock-runtime InvokeModel
                ├─ Tool → DynamoDB / RDS / external API
                └─ Log tool latency CloudWatch
```

---

## Giá trị cốt lõi — tóm tắt

> **Tool use trên Bedrock = schema + IAM executor + vòng message blocks** — batch tool và structured tool là pattern AWS production cho giảm latency và parse errors.
