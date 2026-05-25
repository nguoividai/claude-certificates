# Phần 2: Xây dựng MCP Server (Hands-on MCP servers)

**Chứng chỉ:** Introduction to Model Context Protocol  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

---

## Ba primitives — chi tiết triển khai

### 1. Tools

**Tools** là các hàm server expose để client/LLM **thực thi hành động**.

| Field | Ý nghĩa |
|-------|---------|
| `name` | ID duy nhất trong namespace server (e.g. `weather_current`) |
| `title` | Tên hiển thị cho user |
| `description` | LLM dùng để quyết định khi nào gọi tool |
| `inputSchema` | JSON Schema — validate tham số |
| `outputSchema` | *(Tùy chọn)* Schema kết quả — hỗ trợ typed client |

**Luồng:**

```
tools/list  →  client biết tools available
tools/call  →  server thực thi, trả content[] (text, image, resource, …)
```

**Response mẫu:**

```json
{
  "result": {
    "content": [
      { "type": "text", "text": "68°F, partly cloudy in San Francisco" }
    ]
  }
}
```

**Thiết kế tool tốt:**

- Tên có namespace: `calculator_arithmetic` thay vì `calc`
- `description` cụ thể — LLM chọn tool chính xác hơn
- `inputSchema` rõ required/optional, có `default` khi phù hợp
- Tool **idempotent** khi có thể; side-effect cần mô tả rõ trong description

### 2. Resources

**Resources** cung cấp **dữ liệu read-only** làm context — file, record DB, API response.

| Method | Mục đích |
|--------|----------|
| `resources/list` | Liệt kê resource URIs available |
| `resources/read` | Đọc nội dung theo URI |

Resources phù hợp khi LLM cần **đọc** thay vì **gọi hàm** — schema DB, config file, documentation snapshot.

### 3. Prompts

**Prompts** là template tương tác có cấu trúc — system prompt, few-shot, workflow prompt.

| Method | Mục đích |
|--------|----------|
| `prompts/list` | Discovery prompts available |
| `prompts/get` | Lấy template + arguments |

User hoặc host có thể invoke prompt trực tiếp; LLM cũng có thể dùng khi phù hợp.

---

## So sánh nhanh ba primitives

| | Tools | Resources | Prompts |
|---|-------|-----------|---------|
| **Hành vi** | Execute / mutate | Read context | Template message |
| **LLM role** | `tool_use` | Context injection | Structured turn |
| **Discovery** | `tools/list` | `resources/list` | `prompts/list` |
| **Ví dụ** | Gửi email, query API | File content, DB schema | Code review template |

---

## Python SDK — FastMCP

Khóa học dùng **Python SDK** chính thức (`pip install mcp` hoặc `uv add mcp`).

### Server tối thiểu

```python
from mcp.server.fastmcp import FastMCP

mcp = FastMCP("weather")

@mcp.tool()
async def get_weather(location: str, units: str = "metric") -> str:
    """Get current weather for a location."""
  # ... logic ...
    return f"Weather in {location}: 22°C, sunny"

if __name__ == "__main__":
    mcp.run(transport="stdio")
```

**Pattern quan trọng:**

- Decorator `@mcp.tool()` — SDK tự sinh `inputSchema` từ type hints + docstring
- `@mcp.resource("file://...")` — expose resource URI
- `@mcp.prompt()` — định nghĩa prompt template
- `mcp.run(transport="stdio")` — chạy local qua stdin/stdout

### Cấu trúc project gợi ý

```
my-mcp-server/
├── pyproject.toml
├── server.py          # FastMCP entry point
└── README.md
```

**Dependencies phổ biến:** `mcp`, runtime Python 3.10+

---

## Transport-agnostic design

**Transport-agnostic** nghĩa là **business logic server không phụ thuộc transport** — cùng tool/resource/prompt handlers chạy trên Stdio hoặc HTTP.

```
┌──────────────┐     JSON-RPC      ┌──────────────┐
│ MCP Client   │ ◄──────────────► │ MCP Server   │
└──────────────┘   Stdio | HTTP    │  (logic)     │
                                   └──────────────┘
```

SDK abstract transport — bạn đổi `transport=` hoặc deploy HTTP wrapper mà không viết lại handlers.

| Transport | Khi dùng |
|-----------|----------|
| **stdio** | Local, subprocess, Claude Desktop/Cursor config |
| **streamable HTTP** | Remote, multi-client, production |

**Quy tắc Stdio quan trọng:**

- Chỉ ghi **valid MCP JSON** ra `stdout`
- Log debug → `stderr` (client có thể bỏ qua)
- Messages phân tách bằng **newline**, không embed newline trong JSON

---

## MCP Inspector — debug server

**MCP Inspector** là công cụ chính thức test server **không cần client đầy đủ**.

```bash
npx @modelcontextprotocol/inspector uv run server.py
# hoặc
npx @modelcontextprotocol/inspector python server.py
```

**Inspector cho phép:**

- Kết nối server qua Stdio (hoặc URL HTTP)
- Xem/chạy thủ công `tools/list`, `tools/call`
- Kiểm tra resources, prompts
- Theo dõi JSON-RPC messages raw
- Debug lifecycle (`initialize`, capabilities)

**Workflow khuyến nghị:**

1. Viết server minimal (1 tool)
2. Chạy Inspector — verify `initialize` + `tools/list`
3. Gọi tool thủ công — kiểm tra schema và output
4. Tích hợp vào Claude Desktop / Cursor config
5. Test end-to-end với LLM

---

## Ví dụ luồng JSON-RPC đầy đủ

### Initialize

```json
// Client → Server
{ "method": "initialize", "params": { "protocolVersion": "2025-06-18", "capabilities": {}, "clientInfo": { "name": "inspector", "version": "1.0" } } }

// Server → Client
{ "result": { "protocolVersion": "2025-06-18", "capabilities": { "tools": { "listChanged": true } }, "serverInfo": { "name": "weather", "version": "1.0" } } }
```

### Tool discovery & call

```json
// tools/list
{ "method": "tools/list" }

// tools/call
{
  "method": "tools/call",
  "params": {
    "name": "get_weather",
    "arguments": { "location": "Hanoi", "units": "metric" }
  }
}
```

---

## Kết nối server với Claude Desktop (local)

File config `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "weather": {
      "command": "uv",
      "args": ["run", "/path/to/server.py"]
    }
  }
}
```

Cursor tương tự qua MCP settings — command + args launch subprocess Stdio.

---

## Lỗi thường gặp khi build server

| Triệu chứng | Nguyên nhân | Cách xử lý |
|-------------|-------------|------------|
| Client không connect | `print()` ra stdout | Chuyển log sang stderr |
| Tool không xuất hiện | Chưa `@mcp.tool()` hoặc lỗi import | Inspector → `tools/list` |
| Schema validation fail | Type hint không khớp args LLM gửi | Mô tả rõ trong docstring + schema |
| Initialize fail | Protocol version mismatch | Cập nhật SDK |

---

## Giá trị cốt lõi — tóm tắt

> **Hands-on MCP server = primitives rõ ràng + SDK + Inspector** — viết logic một lần, transport-agnostic, debug nhanh trước khi gắn LLM.

**Pattern triển khai:**

```
1. Chọn primitive (tool/resource/prompt)
2. FastMCP decorator + type hints
3. Inspector verify JSON-RPC
4. Config host (Desktop/Cursor)
5. Test với LLM thật
```

**Mẹo thực hành:**

- Bắt đầu với **một tool** — đừng expose 20 tools cùng lúc
- Docstring = description cho LLM — viết như hướng dẫn cho agent, không phải comment nội bộ
- Luôn test bằng Inspector **trước** khi debug qua chat LLM (tách lỗi protocol vs lỗi prompt)
- Tham khảo [reference servers](https://github.com/modelcontextprotocol/servers) cho pattern production
