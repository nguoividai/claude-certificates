# Phần 2: Tính năng Core nâng cao (Core MCP features)

**Chứng chỉ:** Model Context Protocol — Advanced Topics  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/model-context-protocol-advanced-topics)

---

## JSON message types — chi tiết

MCP data layer = **JSON-RPC 2.0**. Hiểu đúng ba loại message là nền debug mọi tính năng advanced.

### Request

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "method": "tools/call",
  "params": {
    "name": "query_db",
    "arguments": { "sql": "SELECT 1" },
    "_meta": {
      "progressToken": "job-abc"
    }
  }
}
```

- **`id`:** Bắt buộc — correlate response
- **`method`:** Tên RPC
- **`params`:** Payload + optional `_meta` (progress token, trace context)

### Response — success

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "result": { "content": [{ "type": "text", "text": "ok" }] }
}
```

### Response — error

```json
{
  "jsonrpc": "2.0",
  "id": 42,
  "error": {
    "code": -32602,
    "message": "Invalid params",
    "data": { "reason": "..." }
  }
}
```

| Code | Ý nghĩa phổ biến |
|------|------------------|
| `-32601` | Method not found (capability không support) |
| `-32602` | Invalid params |
| `-32603` | Internal error |
| `-1` | Application-specific (e.g. user rejected sampling) |

### Notification

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/progress",
  "params": {
    "progressToken": "job-abc",
    "progress": 50,
    "total": 100,
    "message": "Processing batch 5/10..."
  }
}
```

- **Không có `id`** — không expect response
- Receiver xử lý async — không block request pipeline

### Server → Client requests

Sampling và roots là **request từ server tới client** — client phải implement handler và trả response JSON-RPC bình thường.

---

## Sampling

### Mục đích

Server cần **LLM completion** nhưng **không embed API key** hoặc model SDK — delegate qua client (`sampling/createMessage`).

**Use cases:**

- Server agentic: phân tích data rồi quyết định bước tiếp
- Model-independent server code
- Nested LLM call trong tool handler

### Capability declaration

Client khai báo lúc `initialize`:

```json
{
  "capabilities": {
    "sampling": {}
  }
}
```

Với tool use trong sampling:

```json
{
  "capabilities": {
    "sampling": {
      "tools": {}
    }
  }
}
```

Server **MUST NOT** gửi tool-enabled sampling tới client không declare `sampling.tools`.

### Request cơ bản

```json
{
  "method": "sampling/createMessage",
  "params": {
    "messages": [
      {
        "role": "user",
        "content": { "type": "text", "text": "Summarize this dataset..." }
      }
    ],
    "systemPrompt": "You are a data analyst.",
    "maxTokens": 500,
    "modelPreferences": {
      "hints": [{ "name": "claude-3-sonnet" }],
      "intelligencePriority": 0.8,
      "speedPriority": 0.5,
      "costPriority": 0.3
    }
  }
}
```

### Model preferences vs hints

| Mechanism | Vai trò |
|-----------|---------|
| **`modelPreferences`** | Tradeoffs trừu tượng (cost/speed/intelligence 0–1) |
| **`hints`** | Gợi ý model name substring — **advisory**, client quyết định cuối |

Client có thể map `claude-3-sonnet` hint → model provider khác tương đương.

### Human-in-the-loop (bắt buộc)

Spec yêu cầu **human in the loop**:

- UI review sampling request trước khi gửi LLM
- User có thể edit prompt
- Review response trước khi trả server
- User **có thể deny** → error code `-1`

### Sampling with tools — multi-turn loop

```
Server → sampling/createMessage (+ tools)
Client → User approve → LLM → tool_use (stopReason: "toolUse")
Client → User approve tool calls → return tool_use to server
Server → execute tools locally
Server → sampling/createMessage (+ history + tool_results + tools)
Client → LLM → final text (stopReason: "endTurn")
```

**Constraints quan trọng:**

- User message với `tool_result` **chỉ được chứa tool results** — không mix text
- Mọi `tool_use` phải có matching `tool_result` trước message khác
- `toolChoice`: `auto` | `required` | `none`

### toolChoice modes

| Mode | Hành vi |
|------|---------|
| `auto` | Model tự quyết (default) |
| `required` | Model MUST dùng ít nhất một tool |
| `none` | Model MUST NOT dùng tool — force final answer |

---

## Roots (filesystem access)

### Mục đích

Client expose **ranh giới filesystem** cho server — server biết directory/file nào được phép thao tác.

Thay vì server hardcode path, server gọi `roots/list` để biết workspace user chọn.

### Capability

```json
{
  "capabilities": {
    "roots": {
      "listChanged": true
    }
  }
}
```

### Protocol flow

```
Server → roots/list
Client → [{ "uri": "file:///home/user/project", "name": "My Project" }]

(User đổi workspace)
Client → notifications/roots/list_changed
Server → roots/list (refresh)
```

### Root data type

| Field | Mô tả |
|-------|-------|
| `uri` | **Bắt buộc** `file://` URI (spec hiện tại) |
| `name` | Tên hiển thị optional |

**Multi-root ví dụ:** monorepo frontend + backend repos riêng.

### Security

**Client MUST:**

- Consent user trước khi expose roots
- Validate URI — chống path traversal
- Access control phù hợp

**Server SHOULD:**

- Check roots capability trước khi dùng
- Validate mọi path against roots
- Handle root trở nên unavailable

---

## Progress notifications

### Mục đích

Cập nhật **real-time** cho operation dài — import DB, batch processing, deploy.

### Cách kích hoạt

Requester gắn token trong `_meta`:

```json
{
  "params": {
    "_meta": { "progressToken": "import-2024" }
  }
}
```

Receiver **MAY** gửi notifications:

```json
{
  "method": "notifications/progress",
  "params": {
    "progressToken": "import-2024",
    "progress": 750,
    "total": 1000,
    "message": "Imported 750/1000 rows..."
  }
}
```

### Quy tắc

| Rule | Detail |
|------|--------|
| `progress` MUST tăng dần | Kể cả khi `total` unknown |
| Token unique | Across active requests |
| Stop after complete | Không gửi sau response |
| Rate limit | Tránh flood UI |
| Task-augmented requests | Cùng token suốt task lifetime |

**UI pattern:** Progress bar + message; link token tới request ID trong host logs.

---

## Logging notifications

### Mục đích

Server gửi **structured log** về client — thay vì chỉ stderr (stdio) hoặc external log aggregator.

### Capability

Server declare:

```json
{ "capabilities": { "logging": {} } }
```

### Set log level

Client **MAY** configure verbosity:

```json
{
  "method": "logging/setLevel",
  "params": { "level": "info" }
}
```

### Log levels (RFC 5424)

| Level | Use case |
|-------|----------|
| `debug` | Function entry/exit |
| `info` | Progress, normal ops |
| `notice` | Config changes |
| `warning` | Deprecated API |
| `error` | Operation failures |
| `critical` / `alert` / `emergency` | System failures |

### Log notification

```json
{
  "method": "notifications/message",
  "params": {
    "level": "error",
    "logger": "database",
    "data": {
      "error": "Connection failed",
      "details": { "host": "localhost", "port": 5432 }
    }
  }
}
```

### Security

**MUST NOT log:** credentials, PII, internal attack-surface details.

Server SHOULD rate limit; client MAY persist/filter/display in UI.

---

## Elicitation (bổ sung)

Server request thêm input từ user qua `elicitation/create` — form fields, confirmation trước destructive action.

Client declare `elicitation` capability. Pattern tương tự sampling: **user consent required**.

*(URL Mode Elicitation — extension cho out-of-band secure interactions.)*

---

## Bảng tổng hợp client vs server features

| Feature | Hướng | Init capability | Method chính |
|---------|-------|-----------------|--------------|
| Tools/Resources/Prompts | Server → Client | Server caps | `*/list`, `tools/call`, … |
| Sampling | Server ← Client LLM | Client `sampling` | `sampling/createMessage` |
| Roots | Server ← Client FS | Client `roots` | `roots/list` |
| Elicitation | Server ← Client UI | Client `elicitation` | `elicitation/create` |
| Logging | Server → Client | Server `logging` | `notifications/message` |
| Progress | Either | — | `notifications/progress` |
| List changed | Either | `listChanged: true` | `notifications/*/list_changed` |

---

## Giá trị cốt lõi — tóm tắt

> **Core advanced features biến MCP từ "tool pipe" thành platform tương tác hai chiều** — server agentic qua sampling, sandbox filesystem qua roots, observable qua progress/logging.

**Pattern implement host:**

```
initialize → parse both-side capabilities
Register notification handlers (progress, message, list_changed)
Implement sampling/roots/elicitation handlers with HITL UI
Forward server logging to observability stack
```

**Mẹo thực hành:**

- Implement **logging handler trước** — debug mọi feature khác dễ hơn
- Sampling: cap multi-turn tool loop iterations — tránh runaway
- Roots: re-fetch sau mỗi `list_changed` — đừng cache stale paths
- Progress: update UI mỗi 200–500ms max — balance UX vs flood
- Test bằng Inspector + server gọi `sampling/createMessage` mock client
