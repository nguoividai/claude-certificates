# Claude Code 101 — Tổng quan chứng chỉ

**Nguồn:** [Claude Code 101](https://anthropic.skilljar.com/claude-code-101) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Khóa nhập môn **Claude Code** — trợ lý agentic trong terminal và IDE: hiểu vòng lặp agent, context window, công cụ và quyền; cài đặt, prompt đầu tiên, workflow hàng ngày (explore → plan → code → commit), tùy chỉnh qua CLAUDE.md, subagents, skills, MCP và hooks.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Agentic loop** | Claude đọc code, lập kế hoạch, chạy lệnh, lặp cho đến khi hoàn thành — bạn giám sát |
| 2 | **Context là tài nguyên hữu hạn** | Hiểu context window và dùng `/compact`, `/clear`, `/context` để quản lý hiệu quả |
| 3 | **Quyền có kiểm soát** | Permissions cho phép/bỏ qua từng thao tác — an toàn khi agent tự chạy shell và sửa file |
| 4 | **Workflow có cấu trúc** | Explore → plan → code → commit giảm sai sót so với “sửa luôn không hỏi” |
| 5 | **Tùy biến theo repo** | CLAUDE.md, skills, subagents, MCP và hooks biến Claude Code thành teammate của team |
| 6 | **Review trước khi merge** | Code review trong session — phát hiện bug và style issue trước khi commit |

---

## Curriculum — 5 phần

| # | Phần | File tóm tắt |
|---|------|--------------|
| 1 | What is Claude Code | [01-claude-code-la-gi.md](./01-claude-code-la-gi.md) |
| 2 | Your first prompt | [02-prompt-dau-tien.md](./02-prompt-dau-tien.md) |
| 3 | Daily workflows | [03-quy-trinh-hang-ngay.md](./03-quy-trinh-hang-ngay.md) |
| 4 | Customizing Claude Code | [04-tuy-chinh.md](./04-tuy-chinh.md) |
| 5 | Quiz | [05-quiz.md](./05-quiz.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Giải thích kiến trúc agentic loop, tools và permission model của Claude Code
- Cài đặt và khởi chạy Claude Code trong project thực tế
- Áp dụng workflow explore → plan → code → commit cho tác vụ phát triển hàng ngày
- Quản lý context bằng `/compact`, `/clear` và `/context`
- Yêu cầu code review trong session và đọc feedback có cấu trúc
- Cấu hình CLAUDE.md, subagents, skills, MCP servers và hooks cơ bản

---

## Tài liệu tham khảo chính thức

- [Claude Code overview](https://code.claude.com/docs/en/overview)
- [Quickstart](https://code.claude.com/docs/en/quickstart)
- [Common workflows](https://code.claude.com/docs/en/common-workflows)
- [CLAUDE.md](https://code.claude.com/docs/en/memory)
- [Skills](https://code.claude.com/docs/en/skills)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [MCP](https://code.claude.com/docs/en/mcp)
- [Hooks](https://code.claude.com/docs/en/hooks)
