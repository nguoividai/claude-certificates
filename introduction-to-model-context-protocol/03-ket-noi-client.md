# Phần 3: Kết nối Client (Connecting clients)

**Chứng chỉ:** Introduction to Model Context Protocol  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

---

## Client trong kiến trúc MCP

**MCP Client** không phải ứng dụng end-user — đó là **component trong Host** duy trì kết nối 1:1 với một Server.

```
User ↔ MCP Host (chat UI + LLM)
         ├── ClientSession → Server A
         └── ClientSession → Server B
```

Host chịu trách nhiệm:

- Tạo và quản lý `ClientSession` cho mỗi server
- Aggregate tools từ mọi server → registry thống nhất cho LLM
- Route `tool_use` từ LLM về đúng server
- Xử lý notifications (`list_changed`, …)

---

## Client implementation — luồng chính

### 1. Kết nối transport (Stdio)

```python
from mcp import ClientSession, StdioServerParameters
from mcp.client.stdio import stdio_client
from contextlib import AsyncExitStack

async def connect_to_server(self, server_script_path: str):
    server_params = StdioServerParameters(
        command="python",
        args=[server_script_path],
        env=None
    )
    stdio_transport = await self.exit_stack.enter_async_context(
        stdio_client(server_params)
    )
    read, write = stdio_transport
    self.session = await self.exit_stack.enter_async_context(
        ClientSession(read, write)
    )
    await self.session.initialize()
```

**Điểm then chốt:**

- `stdio_client` spawn subprocess server
- `ClientSession` wrap read/write streams
- **`initialize()` bắt buộc** trước mọi operation khác

### 2. Discovery tools

```python
response = await self.session.list_tools()
tools = response.tools
# Chuyển sang format LLM API:
available_tools = [{
    "name": tool.name,
    "description": tool.description,
    "input_schema": tool.inputSchema
} for tool in tools]
```

### 3. Tool execution loop với LLM

Pattern chuẩn khi build chatbot client:

```
User query
    → LLM (kèm available_tools)
    → LLM trả tool_use
    → session.call_tool(name, arguments)
    → Append tool_result vào messages
    → LLM tiếp tục (có thể chain nhiều tool)
    → Final text response
```

**Pseudo-code:**

```python
async def process_query(self, query: str) -> str:
    messages = [{"role": "user", "content": query}]
    tools = await self.get_tools_for_llm()

    response = self.anthropic.messages.create(
        model="claude-sonnet-4-20250514",
        messages=messages,
        tools=tools
    )

    while response has tool_use:
        result = await self.session.call_tool(tool_name, tool_args)
        messages.append(assistant_tool_use)
        messages.append(user_tool_result)
        response = self.anthropic.messages.create(...)

    return final_text
```

### 4. Cleanup

Dùng `AsyncExitStack` để đóng transport và terminate subprocess khi client shutdown.

---

## Mapping MCP tools → LLM tool calling

| MCP | Anthropic Messages API |
|-----|------------------------|
| `tools/list` → `inputSchema` | `tools[].input_schema` |
| `tools/call` → `content[]` | `tool_result` block |
| Tool `name` | Phải khớp chính xác khi `call_tool` |

**Lỗi thường gặp:** LLM gọi tên tool không tồn tại — refresh `tools/list` sau `list_changed` notification.

---

## Multi-server client

Host thường kết nối **nhiều server**:

```python
available_tools = []
for session in app.mcp_server_sessions():
    tools_response = await session.list_tools()
    available_tools.extend(tools_response.tools)
```

**Namespace collision:** Prefix tool name theo server (`salesforce_updateRecord`) hoặc map nội bộ `server_id + tool_name`.

**Routing tool call:**

```python
session = app.find_mcp_session_for_tool(tool_name)
result = await session.call_tool(tool_name, arguments)
```

---

## Xử lý notifications

Khi server gửi `notifications/tools/list_changed`:

```python
async def on_tools_changed(session):
    tools_response = await session.list_tools()
    app.update_tool_registry(session, tools_response.tools)
    # Nếu conversation active — notify LLM capabilities mới
```

Tương tự cho `notifications/resources/list_changed` và `notifications/prompts/list_changed`.

---

## Client primitives — host phải implement (nếu hỗ trợ)

Server có thể gọi **ngược** client. Host cần handler nếu declare capability:

| Capability | Server request | Host làm gì |
|------------|----------------|-------------|
| `sampling` | `sampling/createMessage` | Gọi LLM, human-in-the-loop |
| `roots` | `roots/list` | Trả workspace paths được phép |
| `elicitation` | `elicitation/create` | Hiện UI hỏi user |

Trong khóa intro, focus **server primitives**; client primitives chi tiết ở Advanced Topics.

---

## Kết nối remote server (HTTP)

Intro tập trung Stdio; remote dùng **Streamable HTTP**:

- Client POST JSON-RPC tới MCP endpoint
- Header `MCP-Session-Id` sau initialize
- Header `MCP-Protocol-Version`

SDK hỗ trợ HTTP client — pattern tương tự `ClientSession` nhưng transport khác.

---

## So sánh: dùng Host có sẵn vs custom client

| | Claude Desktop / Cursor | Custom Python client |
|---|-------------------------|----------------------|
| **Ai viết client** | Host built-in | Bạn |
| **Use case** | Dùng server có sẵn | Chatbot, automation, CI |
| **Effort** | Config JSON | Full tool loop + LLM |
| **Control** | Hạn chế | Toàn quyền routing, UI |

---

## Checklist client production-ready (cơ bản)

| # | Item |
|---|------|
| 1 | `initialize()` + handle version mismatch |
| 2 | Graceful shutdown — đóng subprocess/HTTP session |
| 3 | Timeout cho `call_tool` dài |
| 4 | Refresh tools on `list_changed` |
| 5 | Không leak API keys vào server (server không cần key nếu chỉ expose tools) |
| 6 | Log JSON-RPC errors với `id` để correlate |

---

## Giá trị cốt lõi — tóm tắt

> **Client implementation = kết nối transport + initialize + aggregate tools + tool loop với LLM** — Host là orchestrator; ClientSession là cầu nối protocol.

**Công thức client chatbot:**

```
AsyncExitStack
  → stdio_client(StdioServerParameters)
  → ClientSession(read, write)
  → initialize()
  → list_tools() → LLM tools param
  → loop: call_tool() ↔ messages API
```

**Mẹo thực hành:**

- Clone [mcp-client-python quickstart](https://github.com/modelcontextprotocol/quickstart-resources/tree/main/mcp-client-python) — đừng viết từ đầu
- Debug client bằng log raw JSON-RPC trước khi gắn LLM
- Test với **một server, một tool** trước khi multi-server
- Inspector test server độc lập — tách lỗi server vs lỗi client loop
