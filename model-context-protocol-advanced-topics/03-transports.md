# Phần 3: Transports (Stdio & Streamable HTTP)

**Chứng chỉ:** Model Context Protocol — Advanced Topics  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/model-context-protocol-advanced-topics)

---

## Tổng quan transports

MCP encode messages bằng **JSON-RPC**, **UTF-8**. Transport layer quyết định **cách bytes di chuyển** — data layer giữ nguyên.

| Transport | Deployment | Clients typical |
|-----------|------------|-----------------|
| **Stdio** | Subprocess local | 1 client / server process |
| **Streamable HTTP** | Independent process, remote | Nhiều clients / server |
| **Custom** | Tùy implementer | Phải preserve JSON-RPC + lifecycle |

Client **SHOULD** support Stdio whenever possible. Custom transport được phép nếu giữ message format và lifecycle.

---

## Stdio transport

### Cơ chế

```
Client spawn subprocess
    → Server đọc stdin, ghi stdout
    → Client ghi stdin server, đọc stdout
    → Server log optional → stderr
```

```mermaid
sequenceDiagram
    participant Client
    participant Server Process
    Client->>+Server Process: Launch subprocess
    loop Message Exchange
        Client->>Server Process: stdin (JSON-RPC)
        Server Process->>Client: stdout (JSON-RPC)
        Server Process--)Client: stderr (logs)
    end
    Client->>Server Process: Close stdin, terminate
```

### Quy tắc spec (phải tuân)

| Rule | Lý do |
|------|-------|
| Mỗi message = một dòng JSON | Framing — newline delimiter |
| JSON **không** chứa embedded newline | Parser break |
| Server **MUST NOT** ghi non-MCP ra stdout | Corrupt protocol |
| Client **MUST NOT** ghi non-MCP vào stdin | Corrupt protocol |
| stderr = log tùy ý | Client có thể ignore |

### Khi dùng Stdio

| ✓ Phù hợp | ✗ Không phù hợp |
|-----------|-----------------|
| Claude Desktop, Cursor config | Multi-tenant SaaS remote |
| Dev local, single user | Cần OAuth qua HTTP |
| Zero network overhead | Horizontal scale nhiều client |
| CI script spawn server | Browser-only client |

### Config ví dụ

```json
{
  "mcpServers": {
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-filesystem", "/allowed/path"]
    }
  }
}
```

### Pitfalls

| Lỗi | Triệu chứng |
|-----|-------------|
| `print("debug")` stdout | Client parse fail |
| Logging library → stdout | Interleaved garbage |
| Quên newline delimiter | Hang / partial read |
| Server không exit khi stdin close | Zombie process |

**Fix:** Chỉ `logging` → stderr; dùng SDK transport wrapper.

---

## Streamable HTTP transport

Thay thế **HTTP+SSE transport** (spec `2024-11-05`). Server là **process độc lập** — POST + GET tới **một MCP endpoint** (e.g. `https://api.example.com/mcp`).

### POST — client → server

Mọi JSON-RPC message từ client = **HTTP POST mới**:

| Requirement | Chi tiết |
|-------------|--------------|
| Header `Accept` | `application/json` **và** `text/event-stream` |
| Body | Single JSON-RPC request/notification/response |
| Response notification | HTTP **202 Accepted**, empty body |
| Response request | `Content-Type: application/json` **hoặc** `text/event-stream` (SSE) |

### SSE streaming

Khi server trả SSE:

- Có thể gửi JSON-RPC requests/notifications **trước** response chính
- Response cuối trong stream → terminate SSE
- Server có thể **đóng connection** sớm — client **poll** reconnect
- Field `retry` trong SSE → client chờ ms trước reconnect
- Disconnect **≠** cancel — dùng `CancelledNotification` explicit

### GET — server → client (push)

Client **MAY** GET endpoint để mở SSE stream **không cần POST trước**:

- Server push JSON-RPC requests/notifications (sampling, v.v.)
- Server **MUST NOT** gửi response trên stream trừ resume case
- HTTP 405 nếu server không hỗ trợ GET stream

### Session management

```
POST initialize
    ← InitializeResult + header MCP-Session-Id: <uuid>

Mọi request sau:
    Header MCP-Session-Id: <uuid>
    Header MCP-Protocol-Version: 2025-11-25
```

| Event | Hành vi |
|-------|---------|
| Session expired | HTTP 404 → client re-initialize |
| Client done | HTTP DELETE + Session-Id (optional) |
| Missing Session-Id | HTTP 400 (server require session) |

Session ID: visible ASCII, cryptographically secure (UUID/JWT).

### Resumability

SSE events có `id` field:

- Client reconnect GET + `Last-Event-ID`
- Server replay messages missed **trên cùng stream**
- Không replay message stream khác

→ Chống mất message khi network flaky.

### Security (bắt buộc đọc)

| Requirement | Mục đích |
|-------------|----------|
| Validate `Origin` header | Chống DNS rebinding → 403 |
| Bind localhost only khi local | Không `0.0.0.0` dev |
| Authentication mọi connection | Bearer, API key, OAuth |
| Secure Session-Id handling | Chống session hijacking |

**Không implement → attacker remote có thể gọi local MCP server.**

### Protocol version header

```
MCP-Protocol-Version: 2025-11-25
```

Thiếu header → server assume `2025-03-26` (backward compat). Invalid version → 400.

### Backwards compatibility với HTTP+SSE cũ

Client connect URL user cung cấp:

1. POST `InitializeRequest` + Accept headers
2. Success → Streamable HTTP mới
3. Fail 400/404/405 → GET expecting SSE `endpoint` event → old transport

Server muốn support cũ: giữ **cả** old endpoints **và** MCP endpoint mới.

---

## So sánh Stdio vs Streamable HTTP

| Tiêu chí | Stdio | Streamable HTTP |
|----------|-------|-----------------|
| **Latency local** | Tốt nhất | Network overhead |
| **Multi-client** | 1 process / client spawn | Native |
| **Auth** | Process boundary | OAuth, API keys, mTLS |
| **Deploy** | Desktop, CLI | Cloud, K8s, serverless* |
| **Server push** | Chỉ qua existing connection | GET SSE dedicated |
| **Debug** | Inspector, stderr | HTTP logs, proxy |
| **Security model** | OS user permissions | HTTP + OAuth layers |

*\*Serverless cần design session/state cẩn thận.*

---

## Chọn transport — decision guide

```
Bước 1: User chạy server trên máy mình?
    YES → Stdio (default)
    NO  → Bước 2

Bước 2: Cần nhiều client đồng thời?
    YES → Streamable HTTP
    NO  → Stdio vẫn OK (hoặc HTTP nếu cần remote admin)

Bước 3: Cần OAuth / enterprise IdP?
    YES → Streamable HTTP + [Authorization](https://modelcontextprotocol.io/docs/tutorials/security/authorization)

Bước 4: Server cần push sampling request async?
    YES → HTTP GET SSE stream
```

---

## Custom transports

Spec cho phép custom nếu:

- Preserve JSON-RPC message format
- Implement lifecycle (`initialize`, …)
- Document connection establishment pattern

Ví dụ thực tế: WebSocket wrapper, message queue — hiếm hơn Stdio/HTTP.

SDK abstract transport → implement `Transport` interface thay vì fork protocol.

---

## Triển khai production checklist

### Stdio

- [ ] No stdout pollution
- [ ] Subprocess lifecycle (timeout kill)
- [ ] stderr aggregated for support
- [ ] Env vars secrets — không hardcode config

### Streamable HTTP

- [ ] Origin validation
- [ ] OAuth 2.1 / token refresh
- [ ] Session store (Redis, etc.) nếu multi-instance
- [ ] TLS termination
- [ ] Rate limiting per session
- [ ] Health check endpoint (ngoài MCP spec)
- [ ] Graceful session expiry

---

## Giá trị cốt lõi — tóm tắt

> **Transport là lớp ngoài — chọn theo deployment, không theo business logic.** Stdio cho local/desktop; Streamable HTTP cho remote, auth, scale.

**Công thức:**

```
Dev/Desktop     → Stdio subprocess
SaaS/Remote     → Streamable HTTP + OAuth + Session-Id
Same handlers   → SDK transport-agnostic
```

**Mẹo thực hành:**

- Dev Stdio, staging HTTP — cùng codebase, đổi `mcp.run(transport=...)`
- Test HTTP bằng curl POST `initialize` trước khi gắn client phức tạp
- Đọc [Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices) trước expose HTTP public
- Inspector hỗ trợ cả URL remote — dùng để debug HTTP server
