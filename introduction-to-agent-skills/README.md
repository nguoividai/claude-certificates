# Introduction to Agent Skills — Tổng quan chứng chỉ

**Nguồn:** [Introduction to agent skills](https://anthropic.skilljar.com/introduction-to-agent-skills) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Học cách xây dựng, cấu hình và chia sẻ **Skills** trong Claude Code — các hướng dẫn markdown tái sử dụng mà Claude tự động áp dụng đúng lúc, đúng tác vụ.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Dạy một lần, dùng mãi** | Không lặp lại cùng một checklist/hướng dẫn trong chat; đóng gói thành Skill |
| 2 | **Progressive disclosure** | Chỉ tải metadata lúc khởi động; nội dung đầy đủ chỉ load khi cần → tiết kiệm context |
| 3 | **Chuẩn mở Agent Skills** | Skill viết một lần, dùng được trên nhiều công cụ agent tương thích |
| 4 | **Kiểm soát invocation** | Quyết định ai gọi Skill (bạn / Claude / cả hai) và khi nào |
| 5 | **Chia sẻ theo phạm vi** | Personal → Project → Plugin → Enterprise managed settings |
| 6 | **Kết hợp hệ sinh thái** | Skills bổ sung cho CLAUDE.md, hooks, subagents — không thay thế hoàn toàn |

---

## Curriculum — 6 phần

| # | Phần | File tóm tắt |
|---|------|--------------|
| 1 | What are skills? | [01-skills-la-gi.md](./01-skills-la-gi.md) |
| 2 | Creating your first skill | [02-tao-skill-dau-tien.md](./02-tao-skill-dau-tien.md) |
| 3 | Configuration and multi-file skills | [03-cau-hinh-va-multi-file.md](./03-cau-hinh-va-multi-file.md) |
| 4 | Skills vs. other Claude Code features | [04-skills-vs-tinh-nang-khac.md](./04-skills-vs-tinh-nang-khac.md) |
| 5 | Sharing skills | [05-chia-se-skills.md](./05-chia-se-skills.md) |
| 6 | Troubleshooting skills | [06-troubleshooting.md](./06-troubleshooting.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Tạo Skill từ đầu với `SKILL.md`, frontmatter YAML và mô tả kích hoạt hiệu quả
- Tổ chức thư mục skill nhiều file (scripts, references, assets)
- Cấu hình `allowed-tools`, dynamic context injection, subagent execution
- Chia sẻ skill qua Git, plugin và cài đặt doanh nghiệp
- Chẩn đoán và xử lý skill không trigger, xung đột ưu tiên, lỗi runtime

---

## Tài liệu tham khảo chính thức

- [Extend Claude with skills](https://code.claude.com/docs/en/skills)
- [Agent Skills open standard](https://agentskills.io/)
- [Subagents](https://code.claude.com/docs/en/sub-agents)
- [Plugins](https://code.claude.com/docs/en/plugins)
