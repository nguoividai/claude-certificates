# Phần 4: Production scaling & Đánh giá (Assessment)

**Chứng chỉ:** Model Context Protocol — Advanced Topics  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/model-context-protocol-advanced-topics)

---

## Vấn đề scale: context explosion

Host naive load **toàn bộ** `tools/list` vào LLM mỗi turn:

| Scale | Hậu quả |
|-------|---------|
| 10 tools | OK |
| 100 tools | Context đầy, latency tăng |
| 1000+ tools | Model chọn tool kém, cost cao |

Thêm: intermediate tool results qua LLM giữa chain → **token waste**.

Advanced patterns: **Progressive discovery** + **Programmatic tool calling**.

---

## Progressive tool discovery

### Nguyên tắc

1. Host fetch `tools/list` nhưng **defer** inject vào LLM context
2. Expose meta-tool `search_tools(query)` nhẹ
3. Chỉ load **full schema** tool cần dùng

### Ba layer (search-based pattern)

| Layer | Action | Token cost |
|-------|--------|------------|
| **Catalog** | `search_tools("salesforce update")` → tên + 1-line desc | Thấp |
| **Inspect** | `get_tool_details("salesforce_updateRecord")` → full schema | Trung bình |
| **Execute** | Gọi tool với schema đã biết | Theo call |

### Khi chuyển sang progressive discovery

Implement **threshold** — khi tool definitions > **1–5% context window** → switch mode.

Một số provider có built-in tool search (Anthropic, OpenAI) — ưu tiên platform nếu có; custom khi cần domain-specific ranking hoặc access control filter.

### Chiến lược search

| Strategy | Ưu | Nhược |
|----------|-----|-------|
| Keyword (BM25) | Đơn giản, tên tool rõ | Synonym kém |
| Embedding | Semantic match | Infra vector DB |
| Subagent (Haiku/Flash) | Chính xác | Cost cao hơn |
| Hybrid | Cân bằng | Phức tạp implement |

### Dynamic server management

Mở rộng progressive discovery lên **cả server**:

```
Registry servers (mô tả high-level)
    → Model: enable_server("salesforce") khi cần
    → Connect + tools/list
    → disable_server khi xong — free context
```

Kết hợp **Agent Skills**: skill file khai báo servers cần → host connect lazy khi skill invoke.

### Implementation guidelines

| Guideline | Rationale |
|-----------|-----------|
| Multiple detail levels | Model chọn name-only vs full schema |
| Cache definitions host-side | Re-inject không cần `tools/list` lại |
| Refresh on `list_changed` | Catalog luôn current |
| Group by server | Model reason theo capability cluster |

### Prompt caching interaction

Thêm/xóa tool mid-conversation **invalidate cache prefix** — có thể tốn token hơn tiết kiệm.

**Mitigation:**

- Append definitions sau cache breakpoint
- Hoặc single stable `call_tool({name, args})` meta-tool — `tools` array không đổi
- Disconnect server ở **conversation boundary**, không mỗi turn

---

## Programmatic tool calling (Code mode)

### Vấn đề

Direct tool calling: mỗi bước chain → full result qua LLM context.

Ví dụ: 1000 log entries → filter → create tickets — direct mode đốt token trên 1000 entries.

### Giải pháp

Model **viết code** gọi typed MCP stubs trong **sandbox** — chỉ summary (`console.log`) về LLM.

```typescript
// Generated stub trong sandbox
const logs = await logging_getLogs({ level: "error", since: Date.now() - 3600000 });
const unique = dedupe(logs.entries);
for (const err of unique) {
  await ticketing_createIssue({ title: err.message, priority: "high" });
}
console.log(`Filed ${unique.size} tickets`);
```

Data flow **server ↔ server qua host broker** — không qua model context.

### Kiến trúc 3 thành phần

```
LLM → writes code → Sandbox (no network)
              ↓ stubs
         Host broker → MCP Client → Servers
              ↓
         console output → LLM
```

- **Sandbox:** isolated, no direct network
- **Broker:** map stub → `tools/call`, giữ credentials
- **Model:** chỉ thấy console output / return value

### Sandbox options

| Language | Runtime | Notes |
|----------|---------|-------|
| JavaScript | Deno, isolated-vm | Fine-grained permissions |
| Python | Monty (experimental) | No I/O default |
| TypeScript | pctx | Early-stage |
| Any | Wasmtime | Capability-based security |

### Security checklist

| Control | Detail |
|---------|--------|
| Per-call authorization | Approve script ≠ approve mọi tool call runtime |
| Network isolation | Sandbox zero network — broker only |
| No credential exposure | Keys ở host, không inject sandbox |
| Resource limits | Timeout, memory cap |
| Output filtering | Truncate/validate console before LLM |
| Cross-server data | Tool results = untrusted input |

### Error handling

MCP tool error → `isError: true` (không phải transport fail). Wrapper nên **throw** để model `try/catch`. Uncaught → surface cho model self-correct.

---

## Kết hợp cả hai patterns

```
Progressive discovery → tìm đúng tools
    → Load schemas
    → Model viết script gọi nhiều tools
    → Sandbox execute một pass
    → Chỉ summary về context
```

→ Minimize cả **definition tokens** lẫn **result tokens**.

---

## Production host architecture (tổng hợp)

```
┌─────────────────────────────────────────────────┐
│ MCP Host                                        │
│  ├─ Server registry + lazy connect              │
│  ├─ Progressive discovery / tool search         │
│  ├─ Notification hub (progress, logging, list)  │
│  ├─ Sampling handler + HITL UI                       │
│  ├─ Roots manager + consent                     │
│  ├─ Optional: sandbox broker (code mode)        │
│  └─ LLM router (model prefs from sampling)      │
└─────────────────────────────────────────────────┘
         │ Stdio          │ Streamable HTTP
    Local servers     Remote servers (OAuth)
```

---

## Câu hỏi tự kiểm tra (Assessment)

### Core features

1. Sampling giải quyết gì? Tại sao cần human-in-the-loop?
2. `modelPreferences` khác `hints` thế nào?
3. Roots URI format? Ai gửi `list_changed`?
4. Progress token dùng ở đâu trong request?
5. Logging levels follow standard nào?

### Transports

6. Stdio: stdout vs stderr rules?
7. Streamable HTTP: POST vs GET SSE khác nhau thế nào?
8. `MCP-Session-Id` lifecycle?
9. Tại sao validate `Origin` header?
10. HTTP+SSE cũ vs Streamable HTTP — client detect thế nào?

### Production

11. Progressive discovery 3 layer là gì?
12. Threshold chuyển sang progressive discovery?
13. Programmatic tool calling vs direct — khi nào dùng?
14. Tại sao thêm tool mid-chat ảnh hưởng prompt caching?
15. Broker trong code mode giữ credentials thế nào?

---

## Đáp án gợi ý (tóm tắt)

| # | Ý chính |
|---|---------|
| 1 | Server dùng LLM client-side; user approve prompt/response |
| 2 | Priorities = abstract tradeoffs; hints = advisory model names |
| 3 | `file://` URI; client gửi roots/list_changed |
| 4 | `params._meta.progressToken` |
| 5 | RFC 5424 syslog severity |
| 6 | stdout chỉ MCP JSON; stderr log free-form |
| 7 | POST = client send; GET = server push stream |
| 8 | Initialize nhận ID → mọi request kèm ID → 404 re-init |
| 9 | DNS rebinding attack prevention |
| 10 | POST fail → GET SSE endpoint event |
| 11 | Catalog → Inspect → Execute |
| 12 | Tool defs > ~1–5% context |
| 13 | Chain nhiều tool, large intermediate data |
| 14 | Cache invalidation on tools array change |
| 15 | Stubs in sandbox; host adds auth on forward |

---

## Mini project đánh giá nâng cao

**Scenario:** Host kết nối 3 MCP servers (50+ tools mỗi server).

**Deliverables:**

- [ ] Progressive discovery với `search_tools` + threshold
- [ ] Handler `notifications/progress` hiển thị UI
- [ ] Handler `notifications/message` với log level filter
- [ ] Roots expose + server respect boundaries
- [ ] *(Bonus)* Sampling handler với approve UI
- [ ] *(Bonus)* Deploy một server Streamable HTTP local + OAuth mock

---

## Lộ trình tiếp theo

| Chủ đề | Tài liệu |
|--------|----------|
| OAuth 2.1 authorization | [Authorization tutorial](https://modelcontextprotocol.io/docs/tutorials/security/authorization) |
| Publish to registry | [MCP Registry quickstart](https://modelcontextprotocol.io/registry/quickstart) |
| MCP Apps (UI in host) | [MCP Apps overview](https://modelcontextprotocol.io/extensions/apps/overview) |
| Tasks extension | [Tasks](https://modelcontextprotocol.io/extensions/tasks/overview) |
| Debugging | [Debugging guide](https://modelcontextprotocol.io/docs/tools/debugging) |

---

## Giá trị cốt lõi — tóm tắt khóa advanced

> **Advanced MCP** trang bị triển khai production: features hai chiều (sampling, roots), observability (progress, logging), transports an toàn, và patterns scale host khi ecosystem MCP lớn.

**Công thức production:**

```
Correct protocol (JSON-RPC + capabilities)
+ Right transport (Stdio | HTTP + security)
+ Scale patterns (progressive discovery ± code mode)
+ Security (HITL, OAuth, roots, Origin)
= MCP host sẵn sàng enterprise
```

**Mẹo ôn assessment:**

- Trace một sampling-with-tools multi-turn trên giấy
- Vẽ HTTP session lifecycle từ initialize đến DELETE
- Tính token: 500 tools × avg schema size → justify progressive discovery
