# Introduction to Subagents — Tổng quan chứng chỉ

**Nguồn:** [Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Học cách sử dụng và tạo **sub-agents** trong Claude Code để quản lý context, ủy quyền tác vụ, và xây dựng workflow chuyên biệt — giữ cuộc hội thoại chính sạch và tập trung.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Context isolation** | Tác vụ phụ chạy trong cửa sổ context riêng; main conversation chỉ nhận tóm tắt |
| 2 | **Delegation có chủ đích** | Claude (hoặc bạn) chọn subagent phù hợp qua `description` |
| 3 | **Ràng buộc công cụ** | Giới hạn tools/permissions cho từng vai trò (reviewer read-only, v.v.) |
| 4 | **Output có cấu trúc** | Subagent báo cáo rõ ràng, kèm obstacle reporting |
| 5 | **Biết khi nào delegate** | Tránh anti-pattern: delegate mọi thứ hoặc task cần back-and-forth |
| 6 | **Tái sử dụng cấu hình** | Personal / project / plugin / enterprise — cùng pattern với skills |

---

## Curriculum — 4 phần

| # | Phần | File tóm tắt |
|---|------|--------------|
| 1 | What are subagents? | [01-subagents-la-gi.md](./01-subagents-la-gi.md) |
| 2 | Creating a subagent | [02-tao-subagent.md](./02-tao-subagent.md) |
| 3 | Designing effective subagents | [03-thiet-ke-subagent-hieu-qua.md](./03-thiet-ke-subagent-hieu-qua.md) |
| 4 | Using subagents effectively | [04-su-dung-subagents-hieu-qua.md](./04-su-dung-subagents-hieu-qua.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Giải thích luồng input → subagent context → summary trả về main conversation
- Tạo custom subagent qua `/agents` hoặc file markdown
- Thiết kế subagent đáng tin (structured output, giới hạn tools, obstacle reporting)
- Quyết định khi nào delegate và tránh anti-patterns phổ biến

---

## Tài liệu tham khảo chính thức

- [Create custom subagents](https://code.claude.com/docs/en/sub-agents)
- [Context window visualization](https://code.claude.com/docs/en/context-window)
- [Background agents](https://code.claude.com/docs/en/agent-view)
- [Skills — run in subagent](https://code.claude.com/docs/en/skills#run-skills-in-a-subagent)
