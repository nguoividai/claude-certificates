# Phần 4: Tool use trên Vertex (Tool use with Claude)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Tool use fundamentals

```python
tools = [{
    "name": "query_bigquery",
    "description": "Chạy SQL read-only trên dataset analytics.",
    "input_schema": {
        "type": "object",
        "properties": {"sql": {"type": "string"}},
        "required": ["sql"],
    },
}]

response = client.messages.create(
    model=MODEL,
    max_tokens=1024,
    tools=tools,
    messages=[{"role": "user", "content": "Doanh thu Q1?"}],
)
```

Loop `tool_use` → execute → `tool_result` — giống Anthropic API.

---

## Tool functions & schemas

Executor chạy trên Cloud Run / Cloud Functions với SA có `bigquery.jobs.create` — **không** embed credential trong prompt.

Description schema phải nói rõ when-to-use và giới hạn (read-only).

---

## Handling message blocks & multi-turn

- Giữ nguyên assistant `content` array khi có `tool_use`  
- `tool_use_id` khớp trong `tool_result`  
- `while response.stop_reason == "tool_use"`  

Log tool calls Cloud Logging cho audit.

---

## The batch tool

Vertex course gồm **batch tool** — nhiều invocation parallel trong một model turn:

Giảm latency khi agent cần `Read` nhiều GCS object metadata hoặc query nhiều key Firestore.

---

## Tools for structured data

Định nghĩa tool output contract thay vì free-form JSON text — pipeline Dataflow nhận validated object.

---

## Text edit & web search tools

Built-in tools (theo model/policy Vertex):

| Tool | Use case |
|------|----------|
| **text_edit** | Sửa code/config trong agent |
| **web_search** | Thông tin realtime ngoài KB |

Kiểm tra availability region trước production.

---

## Giá trị cốt lõi — tóm tắt

> **Tool use Vertex = Messages tools + GCP executor IAM** — batch tool và structured tools là pattern giảm round-trip và parse lỗi trên Cloud Run agents.
