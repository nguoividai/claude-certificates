# Phần 1: Giới thiệu Advanced Topics (Introduction)

**Chứng chỉ:** Model Context Protocol — Advanced Topics  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/model-context-protocol-advanced-topics)

---

## Khóa intro đã cover — advanced bổ sung gì?

| Chủ đề | Intro | Advanced |
|--------|-------|----------|
| Kiến trúc Host/Client/Server | ✓ | Mở rộng production patterns |
| Server primitives (tools/resources/prompts) | ✓ | Metadata, pagination, outputSchema |
| Python SDK + Inspector | ✓ | HTTP deploy, session management |
| Basic client loop | ✓ | Sampling, roots, scaling |
| Stdio transport | Tổng quan | Chi tiết spec + security |
| Streamable HTTP | Nhắc qua | Full spec + OAuth |

**Advanced Topics** tập trung: **tương tác hai chiều phức tạp**, **transports production**, và **scale host** khi có hàng trăm/ngàn tools.

---

## Hai hướng "ngược" client ↔ server

Khóa intro chủ yếu **server → client** (expose context).

Advanced mở rộng **server gọi ngược client**:

```
Server ──► sampling/createMessage     (cần LLM)
Server ──► roots/list                 (cần biết filesystem boundary)
Server ──► elicitation/create         (cần input user)
Client ◄── notifications/message      (logging từ server)
Client ◄── notifications/progress     (tiến độ operation)
```

→ Host không chỉ "pass tools to LLM" — phải implement **client capabilities** và **notification handlers**.

---

## JSON message types — nền tảng advanced

Mọi tính năng advanced đều dựa trên đúng semantics JSON-RPC:

| Type | Có `id`? | `method` | Response |
|------|----------|----------|----------|
| **Request** | Bắt buộc | Có | Result hoặc Error |
| **Response** | Khớp request | Không | — |
| **Notification** | Không | Có | Không gửi |

**Quy tắc quan trọng:**

- Notification **không bao giờ** nhận response — đừng block chờ
- Request có thể kèm `_meta.progressToken` — trigger progress notifications
- Server có thể gửi request **tới client** (sampling, roots) — client đóng vai "server" tạm thời

---

## Stateful protocol

MCP là **stateful** sau `initialize`:

| State | Nội dung |
|-------|----------|
| Protocol version | Đã negotiate |
| Capabilities | Hai chiều — ai support gì |
| Session (HTTP) | `MCP-Session-Id` cho Streamable HTTP |
| Active progress tokens | Map token → in-flight request |

Terminate session → phải `initialize` lại (HTTP 404 trên session cũ).

---

## Notifications landscape

| Notification | Ai gửi | Khi nào |
|--------------|--------|---------|
| `notifications/initialized` | Client | Sau initialize |
| `notifications/tools/list_changed` | Server | Tool list thay đổi |
| `notifications/resources/list_changed` | Server | Resource list thay đổi |
| `notifications/prompts/list_changed` | Server | Prompt list thay đổi |
| `notifications/roots/list_changed` | Client | Workspace roots thay đổi |
| `notifications/progress` | Either | Long-running op |
| `notifications/message` | Server | Log message |

Host production cần **event loop** xử lý notifications không block main request flow.

---

## Transport decision tree

```
Server chạy local, single user?
    YES → Stdio (subprocess, Claude Desktop/Cursor)
    NO  → Streamable HTTP
            ├── Remote multi-client
            ├── OAuth / API key auth
            └── SSE streaming + session ID
```

Advanced Transports (phần 3) chi tiết hóa cây quyết định này.

---

## Production pain points advanced giải quyết

| Vấn đề | Nguyên nhân | Giải pháp (khóa này) |
|--------|-------------|----------------------|
| Context window đầy tools | Load mọi `tools/list` vào LLM | Progressive discovery |
| Latency tool chain | Mỗi bước qua LLM context | Programmatic tool calling |
| Server không biết path nào được phép | Không có boundary | Roots |
| Server cần LLM nhưng không có key | Embedded SDK trong server | Sampling |
| Debug production server | Chỉ stderr | MCP logging notifications |
| User không thấy tiến độ | Blocking call | Progress notifications |

---

## Security mindset (advanced)

MCP advanced nhấn mạnh:

- **Human-in-the-loop** cho sampling và tool execution nhạy cảm
- **Validate Origin** header (HTTP) — chống DNS rebinding
- **Roots** — không expose path ngoài consent user
- **Không log secrets** qua logging notification
- **OAuth 2.1** cho remote servers — [Authorization tutorial](https://modelcontextprotocol.io/docs/tutorials/security/authorization)

---

## Giá trị cốt lõi — tóm tắt

> **Advanced MCP = protocol đầy đủ hai chiều + transport production + patterns scale host** — không chỉ "plug server vào chat".

**Công thức nhớ:**

```
Intro: Server primitives → Client fetch → LLM tools
Advanced: + Client primitives + Notifications + Transports + Scale patterns
```

**Mẹo trước khi vào phần 2:**

- Đọc [Client concepts](https://modelcontextprotocol.io/docs/learn/client-concepts) và [Server concepts](https://modelcontextprotocol.io/docs/learn/server-concepts) song song
- In ra bảng capabilities từ spec — đánh dấu host bạn đang build support gì
- Chạy Inspector với reference server có `logging` + `listChanged` để thấy notifications live
