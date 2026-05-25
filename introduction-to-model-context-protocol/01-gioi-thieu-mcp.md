# Phần 1: Giới thiệu MCP (Introduction)

**Chứng chỉ:** Introduction to Model Context Protocol  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-model-context-protocol)

---

## MCP là gì?

**Model Context Protocol (MCP)** là **chuẩn mở nguồn** để kết nối ứng dụng AI với hệ thống bên ngoài — database, file system, API, workflow chuyên biệt.

**Ẩn dụ phổ biến:** MCP giống **cổng USB-C cho AI** — một giao diện chuẩn thay vì mỗi integration viết adapter riêng.

| Đối tượng | Lợi ích |
|-----------|---------|
| **Developers** | Giảm thời gian và độ phức tạp khi tích hợp AI với data/tools |
| **AI applications** | Truy cập ecosystem servers — mở rộng khả năng end-user |
| **End-users** | Agent thông minh hơn, truy cập data và thực hiện hành động thay bạn |

---

## Phạm vi MCP (Scope)

MCP **chỉ định nghĩa protocol trao đổi context** — không quy định LLM nào dùng hay cách host quản lý context sau khi nhận.

| Thành phần | Mô tả |
|------------|-------|
| **MCP Specification** | Yêu cầu triển khai cho client và server |
| **MCP SDKs** | Python, TypeScript, Go, … — abstract transport và JSON-RPC |
| **MCP Inspector** | Công cụ debug/test server |
| **Reference servers** | [modelcontextprotocol/servers](https://github.com/modelcontextprotocol/servers) |

---

## Kiến trúc: Host — Client — Server

MCP theo mô hình **client-server**. Một **MCP Host** (ứng dụng AI) tạo **một MCP Client riêng** cho **mỗi MCP Server** kết nối.

```
MCP Host (Claude Desktop, Cursor, VS Code)
├── MCP Client 1 ──► MCP Server A (local, filesystem)
├── MCP Client 2 ──► MCP Server B (local, database)
└── MCP Client 3 ──► MCP Server C (remote, Sentry)
```

| Vai trò | Trách nhiệm |
|---------|-------------|
| **MCP Host** | Ứng dụng AI điều phối nhiều client, gọi LLM, hiển thị UI |
| **MCP Client** | Duy trì kết nối 1:1 với một server, lấy context cho host |
| **MCP Server** | Expose tools/resources/prompts cho client |

**Local vs Remote:**

- **Local:** Server chạy cùng máy, thường dùng **Stdio** (Claude Desktop launch filesystem server)
- **Remote:** Server trên internet, thường dùng **Streamable HTTP** (Sentry MCP)

---

## Hai lớp protocol

```
┌─────────────────────────────────────┐
│  Transport Layer (ngoài)            │  Stdio | Streamable HTTP
├─────────────────────────────────────┤
│  Data Layer (trong)                 │  JSON-RPC 2.0, lifecycle, primitives
└─────────────────────────────────────┘
```

### Data layer

- **Lifecycle:** `initialize` → capability negotiation → `notifications/initialized`
- **Server features:** tools, resources, prompts
- **Client features:** sampling, elicitation, logging (server gọi ngược client)
- **Utilities:** notifications, progress, cancellation, ping

### Transport layer

- Quản lý kênh truyền và authentication
- **Transport-agnostic:** cùng message JSON-RPC trên mọi transport
- Client **SHOULD** hỗ trợ Stdio khi có thể

---

## JSON-RPC 2.0 — nền tảng giao tiếp

Mọi tương tác MCP là **JSON-RPC 2.0**:

| Loại message | Có `id`? | Cần response? |
|--------------|----------|---------------|
| **Request** | Có | Có — server/client trả result hoặc error |
| **Response** | Khớp request | — |
| **Notification** | Không | Không — fire-and-forget |

**Ví dụ request:**

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/list"
}
```

---

## Lifecycle: Khởi tạo session

Bước đầu mọi kết nối MCP:

1. Client gửi `initialize` với `protocolVersion`, `capabilities`, `clientInfo`
2. Server trả `InitializeResult` với capabilities và `serverInfo`
3. Client gửi `notifications/initialized`
4. Session sẵn sàng — discovery và execution

**Capability negotiation** quyết định:

- Server có tools/resources/prompts không? Có gửi `list_changed` notification không?
- Client có hỗ trợ sampling, roots, elicitation không?

Nếu **không thương lượng được protocol version** tương thích → **terminate connection**.

---

## Ba server primitives (tổng quan)

| Primitive | Mục đích | Methods chính |
|-----------|----------|---------------|
| **Tools** | Hàm thực thi — AI gọi để **làm việc** | `tools/list`, `tools/call` |
| **Resources** | Nguồn dữ liệu — AI **đọc context** | `resources/list`, `resources/read` |
| **Prompts** | Template tương tác tái sử dụng | `prompts/list`, `prompts/get` |

Listing **động** — client luôn `*/list` trước khi dùng; server có thể thay đổi và notify client.

**Ví dụ server database:**

- Tool: `query_database`
- Resource: schema DB
- Prompt: few-shot examples cho query

---

## Client primitives (server gọi ngược)

| Primitive | Method | Use case |
|-----------|--------|----------|
| **Sampling** | `sampling/createMessage` | Server cần LLM nhưng không embed API key |
| **Elicitation** | `elicitation/create` | Server hỏi thêm input / xác nhận user |
| **Logging** | `notifications/message` | Server gửi log structured về client |

*(Chi tiết sampling, roots, logging — khóa Advanced Topics.)*

---

## Notifications — đồng bộ real-time

Server có thể **chủ động thông báo** khi danh sách thay đổi:

```json
{
  "jsonrpc": "2.0",
  "method": "notifications/tools/list_changed"
}
```

Client thường phản ứng bằng `tools/list` mới. Pattern tương tự cho resources và prompts.

---

## Ecosystem hỗ trợ rộng

MCP được hỗ trợ bởi Claude, ChatGPT, VS Code Copilot, Cursor, MCPJam và [nhiều client khác](https://modelcontextprotocol.io/clients).

→ **Build server một lần, tích hợp mọi nơi** — đây là giá trị cốt lõi của chuẩn mở.

---

## Giá trị cốt lõi — tóm tắt

> **MCP chuẩn hóa cách AI apps "cắm vào" thế giới bên ngoài** — qua kiến trúc host/client/server, JSON-RPC data layer, và transport linh hoạt.

**Công thức nhớ nhanh:**

```
MCP = JSON-RPC data layer + transport layer (Stdio | HTTP)
Host tạo Client ──1:1──► Server
Server expose: Tools | Resources | Prompts
Session bắt đầu: initialize → negotiate capabilities → initialized
```

**Mẹo thực hành:**

- Đọc [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture) trước khi code — hiểu lifecycle giúp debug Inspector dễ hơn
- Phân biệt **host** (app bạn dùng) vs **client** (component kết nối) vs **server** (bạn viết)
- Coi MCP như **API contract** — schema tool/resource quan trọng như REST OpenAPI
