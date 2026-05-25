# Phần 7: Model Context Protocol (MCP)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## MCP là gì?

**Model Context Protocol (MCP)** là lớp chuẩn hóa kết nối LLM với **tools, data, prompts** — client ↔ server qua JSON-RPC, thay vì mỗi app viết adapter riêng.

```
┌─────────────┐     MCP      ┌─────────────┐
│ MCP Client  │ ◄──────────► │ MCP Server  │
│ (Claude,    │              │ (GitHub, DB, │
│  IDE, app)  │              │  filesystem)│
└─────────────┘              └─────────────┘
```

---

## MCP clients

Client (Claude Desktop, Claude Code, app tự build) **khở t tạo session**, liệt kê capabilities server, gọi tools/resources/prompts.

Trong khóa học: implement client Python kết nối local server — pattern giống production IDE integration.

---

## Project setup (server)

Stack phổ biến: Python `mcp` SDK hoặc TypeScript `@modelcontextprotocol/sdk`.

```python
# Khái niệm — server đăng ký handlers
server = Server("my-server")

@server.list_tools()
async def list_tools():
    return [Tool(name="search", description="...", inputSchema={...})]

@server.call_tool()
async def call_tool(name, arguments):
    ...
```

Chạy server stdio hoặc SSE/HTTP tùy host client.

---

## Defining tools with MCP

Tương đương tool use API nhưng **server-owned**:

| MCP Tool | Anthropic API Tool |
|----------|-------------------|
| Server implement logic | App implement `run_tool` |
| Client expose cho model | `tools=` trong messages.create |
| JSON Schema input | `input_schema` |

Lợi ích: một MCP server dùng cho nhiều client (Desktop, Code, custom agent).

---

## Server inspector

**MCP Inspector** (dev tool) — kết nối server, xem list tools/resources/prompts, gọi thử không qua Claude. Debug schema và latency trước khi gắn model.

---

## Resources

**Resources** = data **application-controlled** (read-only context): file tree, ticket list, config.

- URI scheme: `file://`, custom `db://`
- Client **subscribe/list/read** — UI có thể hiển thị picker
- Khác tools: resources không “side effect” mặc định

Use case: `@mention` tài liệu trong Claude Desktop.

---

## Prompts (MCP)

**Prompts** = template tối ưu sẵn, user-triggered (`/summarize`, `/review-pr`):

```python
@server.list_prompts()
async def list_prompts():
    return [Prompt(name="review", arguments=[...])]
```

Client render prompt với args → inject vào conversation.

---

## MCP review — ba primitive

| Primitive | Ai chủ động | Ví dụ |
|-----------|-------------|-------|
| **Tools** | Model gọi | search, create_issue |
| **Resources** | App/user attach | file contents |
| **Prompts** | User chọn | code review template |

---

## Gắn MCP với Claude Code

Claude Code đọc `mcpServers` trong config — mở rộng agent dev với GitHub, Slack, DB mà không fork Claude Code core (phần 8).

---

## Giá trị cốt lõi — tóm tắt

> **MCP = USB cho AI integrations:** viết server một lần; mọi MCP client nhận cùng tools/resources/prompts — giảm N×M adapter code.

**Security:** Server chạy với least privilege; audit tool mà model có thể invoke autonomously.
