# Phần 4: Tổng kết và đánh giá (Assessment)

**Chứng chỉ:** Introduction to Model Context Protocol  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

---

## Kiến thức cốt lõi cần nắm

### Kiến trúc

| Khái niệm | Định nghĩa ngắn |
|-----------|-----------------|
| MCP Host | Ứng dụng AI điều phối clients và LLM |
| MCP Client | Kết nối 1:1 với một server |
| MCP Server | Expose context (tools/resources/prompts) |
| Data layer | JSON-RPC, lifecycle, primitives |
| Transport layer | Stdio hoặc Streamable HTTP |

### Ba server primitives

| Primitive | Method discovery | Method action |
|-----------|------------------|---------------|
| Tools | `tools/list` | `tools/call` |
| Resources | `resources/list` | `resources/read` |
| Prompts | `prompts/list` | `prompts/get` |

### Lifecycle

```
initialize (request/response)
    → notifications/initialized
    → discovery & execution
    → (optional) notifications
```

---

## Câu hỏi tự kiểm tra

### Mức cơ bản

1. MCP giải quyết vấn đề gì so với viết integration riêng cho từng AI app?
2. Phân biệt MCP Host, Client và Server — ai tạo ai?
3. Ba server primitives là gì? Khi nào dùng Resource thay vì Tool?
4. Tại sao MCP gọi là transport-agnostic?
5. Stdio transport: quy tắc về stdout vs stderr?

### Mức hands-on

6. Decorator nào trong Python FastMCP đăng ký tool?
7. MCP Inspector dùng để làm gì? Chạy lệnh cơ bản?
8. Sau `ClientSession` tạo xong, bước bắt buộc tiếp theo là gì?
9. LLM trả `tool_use` — client làm gì tiếp theo?
10. `notifications/tools/list_changed` — client nên phản ứng thế nào?

### Mức ứng dụng

11. Thiết kế MCP server cho repo Git: nên expose tool gì, resource gì?
12. Tại sao tool `description` và `inputSchema` quan trọng với LLM?
13. Local server (Stdio) vs remote server (HTTP) — chọn theo tiêu chí nào?

---

## Đáp án gợi ý (tóm tắt)

| # | Ý chính |
|---|---------|
| 1 | Chuẩn mở — build once, integrate mọi MCP client |
| 2 | Host tạo Client; mỗi Client ↔ một Server |
| 3 | Tools=action, Resources=read data, Prompts=templates |
| 4 | Cùng JSON-RPC trên nhiều transport; SDK abstract layer |
| 5 | stdout chỉ MCP JSON; stderr cho log tùy ý |
| 6 | `@mcp.tool()` |
| 7 | Debug JSON-RPC, list/call tools thủ công — `npx @modelcontextprotocol/inspector` |
| 8 | `await session.initialize()` |
| 9 | `session.call_tool()` → append result → gọi LLM lại |
| 10 | Re-fetch `tools/list`, refresh tool registry |
| 11 | Tools: commit, diff; Resources: README, config files |
| 12 | LLM chọn và điền arguments dựa trên metadata |
| 13 | Local=dev/desktop; Remote=multi-user, SaaS, OAuth |

---

## Mini project đánh giá

**Yêu cầu:** Xây MCP server + verify bằng Inspector + (tùy chọn) client chatbot.

### Server: "notes"

| Tool | Input | Output |
|------|-------|--------|
| `add_note` | `title`, `body` | ID note mới |
| `list_notes` | — | Danh sách notes |
| `get_note` | `id` | Nội dung note |

**Tiêu chí pass:**

- [ ] `initialize` thành công trong Inspector
- [ ] `tools/list` trả 3 tools với schema hợp lệ
- [ ] `tools/call` hoạt động end-to-end
- [ ] Không corrupt stdout (log → stderr)
- [ ] *(Bonus)* Client Python gọi LLM + tool loop

---

## Lộ trình sau khóa intro

| Chủ đề | Khóa tiếp theo |
|--------|----------------|
| Sampling, roots, progress, logging | **MCP Advanced Topics** |
| Stdio vs Streamable HTTP chi tiết | Advanced — Transports |
| Production scaling, progressive discovery | Advanced — Client best practices |
| OAuth, security | [Authorization](https://modelcontextprotocol.io/docs/tutorials/security/authorization) |
| Publish server | [MCP Registry](https://modelcontextprotocol.io/registry/about) |

---

## Giá trị cốt lõi — tóm tắt khóa intro

> **Introduction to MCP** trang bị nền tảng: hiểu protocol, build server với SDK, debug Inspector, implement client kết nối LLM — đủ để tích hợp thực tế với Claude Desktop, Cursor, hoặc custom host.

**Công thức end-to-end:**

```
Server (FastMCP + primitives)
    ↔ JSON-RPC (Inspector verify)
    ↔ Client (ClientSession + initialize)
    ↔ Host/LLM (tool calling loop)
```

**Mẹo ôn assessment:**

- Vẽ sơ đồ Host → Client → Server từ memory
- Giải thích một JSON-RPC message hoàn chỉnh (initialize hoặc tools/call)
- Demo Inspector live — nhanh hơn mô tả lý thuyết
