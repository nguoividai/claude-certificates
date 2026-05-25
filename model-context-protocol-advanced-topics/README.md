# Model Context Protocol — Advanced Topics — Tổng quan chứng chỉ

**Nguồn:** [Model Context Protocol: Advanced Topics](https://anthropic.skilljar.com/model-context-protocol-advanced-topics) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Đi sâu vào **client primitives**, **notifications**, **transports**, và **patterns scale production** cho MCP host applications.

**Điều kiện:** Hoàn thành [Introduction to MCP](../introduction-to-model-context-protocol/README.md) hoặc tương đương.

**Tài liệu chính thức:** [modelcontextprotocol.io](https://modelcontextprotocol.io/)

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Sampling — LLM qua client** | Server agentic mà không cần API key; client kiểm soát model và policy |
| 2 | **Roots — sandbox filesystem** | Client định nghĩa ranh giới file server được phép truy cập |
| 3 | **Progress & logging** | UX và observability cho operation dài / debug production |
| 4 | **JSON-RPC message types** | Request, response, notification — nền debug và implement đúng spec |
| 5 | **Stdio vs Streamable HTTP** | Chọn transport theo deployment: local dev vs remote multi-tenant |
| 6 | **Production scaling** | Progressive discovery, programmatic tool calling — tránh tràn context |

---

## Curriculum — 4 phần

| # | Phần | File tóm tắt |
|---|------|--------------|
| 1 | Introduction | [01-gioi-thieu-nang-cao.md](./01-gioi-thieu-nang-cao.md) |
| 2 | Core MCP features | [02-tinh-nang-core-nang-cao.md](./02-tinh-nang-core-nang-cao.md) |
| 3 | Transports | [03-transports.md](./03-transports.md) |
| 4 | Assessment | [04-production-scaling-va-danh-gia.md](./04-production-scaling-va-danh-gia.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Implement và bảo vệ **sampling** với human-in-the-loop
- Cấu hình **roots** và xử lý `list_changed` notifications
- Dùng **progress** và **logging** cho long-running operations
- Phân biệt JSON-RPC request / response / notification
- Triển khai **Stdio** (local) và **Streamable HTTP** (remote) đúng spec
- Áp dụng **progressive discovery** và **programmatic tool calling** khi scale host

---

## Tài liệu tham khảo chính thức

- [Sampling](https://modelcontextprotocol.io/specification/2025-11-25/client/sampling)
- [Roots](https://modelcontextprotocol.io/specification/2025-11-25/client/roots)
- [Progress](https://modelcontextprotocol.io/specification/2025-11-25/basic/utilities/progress)
- [Logging](https://modelcontextprotocol.io/specification/2025-11-25/server/utilities/logging)
- [Transports](https://modelcontextprotocol.io/specification/2025-11-25/basic/transports)
- [Client Best Practices](https://modelcontextprotocol.io/docs/develop/clients/client-best-practices)
- [Security Best Practices](https://modelcontextprotocol.io/docs/tutorials/security/security_best_practices)
