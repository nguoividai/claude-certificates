# Introduction to Model Context Protocol — Tổng quan chứng chỉ

**Nguồn:** [Introduction to Model Context Protocol](https://anthropic.skilljar.com/introduction-to-model-context-protocol) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Học cách xây dựng và kết nối **MCP servers** — giao thức mở chuẩn hóa việc AI applications truy cập dữ liệu, tools và workflows bên ngoài.

**Tài liệu chính thức:** [modelcontextprotocol.io](https://modelcontextprotocol.io/)

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Chuẩn mở, build once — integrate everywhere** | Một MCP server dùng được trên Claude, Cursor, VS Code, ChatGPT và hàng chục client khác |
| 2 | **Client-server tách biệt** | Server cung cấp context; host (AI app) điều phối LLM — MCP không quy định cách dùng model |
| 3 | **Ba primitives server** | Tools (hành động), Resources (dữ liệu), Prompts (template) — discovery động qua `*/list` |
| 4 | **Transport-agnostic** | Cùng JSON-RPC data layer trên Stdio hoặc Streamable HTTP |
| 5 | **SDK + Inspector** | Python/TS SDK và MCP Inspector giảm thời gian debug và triển khai |
| 6 | **Capability negotiation** | Khởi tạo session thương lượng phiên bản protocol và tính năng hai chiều |

---

## Curriculum — 4 phần

| # | Phần | File tóm tắt |
|---|------|--------------|
| 1 | Introduction | [01-gioi-thieu-mcp.md](./01-gioi-thieu-mcp.md) |
| 2 | Hands-on MCP servers | [02-xay-dung-mcp-server.md](./02-xay-dung-mcp-server.md) |
| 3 | Connecting clients | [03-ket-noi-client.md](./03-ket-noi-client.md) |
| 4 | Assessment | [04-tong-ket-va-danh-gia.md](./04-tong-ket-va-danh-gia.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Giải thích kiến trúc MCP: Host → Client → Server và hai lớp Data / Transport
- Mô tả ba server primitives và luồng discovery → execution
- Xây MCP server bằng Python SDK (`FastMCP`) và debug bằng MCP Inspector
- Hiểu transport-agnostic design và chọn Stdio vs HTTP phù hợp
- Xây MCP client cơ bản: kết nối server, list tools, gọi tool qua LLM

---

## Tài liệu tham khảo chính thức

- [What is MCP?](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Architecture overview](https://modelcontextprotocol.io/docs/learn/architecture)
- [Build an MCP server](https://modelcontextprotocol.io/docs/develop/build-server)
- [Build an MCP client](https://modelcontextprotocol.io/docs/develop/build-client)
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
- [Official SDKs](https://modelcontextprotocol.io/docs/sdk)
