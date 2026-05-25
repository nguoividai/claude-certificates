# Claude Code in Action — Tổng quan chứng chỉ

**Nguồn:** [Claude Code in Action](https://anthropic.skilljar.com/claude-code-in-action) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Khóa **thực hành nâng cao** Claude Code — kiến trúc trợ lý coding, setup môi trường, quản lý context, custom commands, MCP, tích hợp GitHub; triển khai **hooks** và lập trình với **Claude Code SDK** cho automation và CI/CD.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Kiến trúc agent-aware** | Hiểu cách Claude Code đọc repo, gọi tool và duy trì session — thiết kế repo “thân thiện agent” |
| 2 | **Context có chủ đích** | CLAUDE.md, @-mentions và compaction — giữ agent tập trung, tránh tràn context |
| 3 | **Mở rộng qua MCP & commands** | Custom slash commands và MCP servers kết nối hệ thống nội bộ |
| 4 | **GitHub là trung tâm workflow** | PR review, issue triage và branch workflow tích hợp sẵn |
| 5 | **Hooks = guardrails có thể lập trình** | Chặn/audit/format trước và sau mỗi tool call — policy-as-code |
| 6 | **SDK đưa agent ra ngoài terminal** | Tự động hóa pipeline, bot nội bộ và tooling tùy chỉnh qua API |

---

## Curriculum — 4 phần

| # | Phần | File tóm tắt |
|---|------|--------------|
| 1 | What is Claude Code | [01-claude-code-la-gi.md](./01-claude-code-la-gi.md) |
| 2 | Getting hands on | [02-thuc-hanh-tren-tay.md](./02-thuc-hanh-tren-tay.md) |
| 3 | Hooks and SDK | [03-hooks-va-sdk.md](./03-hooks-va-sdk.md) |
| 4 | Wrapping up | [04-tong-ket.md](./04-tong-ket.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Giải thích kiến trúc coding assistant và thiết lập môi trường Claude Code production-ready
- Quản lý context hiệu quả và tạo custom commands cho workflow team
- Cấu hình MCP servers và tích hợp GitHub (PR, issues, actions)
- Viết và triển khai hooks (PreToolUse, PostToolUse, v.v.) cho policy và formatting
- Dùng Claude Code SDK để nhúng agent vào script, service hoặc CI pipeline

---

## Tài liệu tham khảo chính thức

- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Setup & authentication](https://code.claude.com/docs/en/setup)
- [Custom slash commands](https://code.claude.com/docs/en/slash-commands)
- [MCP](https://code.claude.com/docs/en/mcp)
- [GitHub integration](https://code.claude.com/docs/en/github)
- [Hooks reference](https://code.claude.com/docs/en/hooks)
- [Claude Code SDK](https://code.claude.com/docs/en/sdk)
