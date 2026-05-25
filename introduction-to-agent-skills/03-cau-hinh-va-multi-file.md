# Phần 3: Cấu hình và Skill nhiều file (Configuration and multi-file skills)

**Chứng chỉ:** Introduction to Agent Skills  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-agent-skills)

---

## Frontmatter — bảng cấu hình chính

```yaml
---
name: my-skill
description: Mô tả WHAT + WHEN
when_to_use: Trigger bổ sung (nối vào description)
disable-model-invocation: true    # Chỉ user gọi /skill
user-invocable: false             # Chỉ Claude gọi, ẩn khỏi menu /
allowed-tools: Read Grep Glob     # Pre-approve tools khi skill active
context: fork                     # Chạy trong subagent cô lập
agent: Explore                    # Loại subagent khi context: fork
argument-hint: "[issue-number]"
paths: "**/*.tsx"                 # Auto-load khi làm việc file khớp pattern
---
```

---

## Kiểm soát ai invoke skill

| Cấu hình | Bạn gọi `/skill` | Claude tự gọi | Description trong context |
|----------|------------------|---------------|---------------------------|
| (mặc định) | Có | Có | Luôn có |
| `disable-model-invocation: true` | Có | **Không** | **Không** (tiết kiệm token) |
| `user-invocable: false` | **Không** | Có | Luôn có |

**Khi nào dùng `disable-model-invocation: true`:** Deploy, commit, gửi Slack — workflow có side effect, không muốn Claude tự quyết.

**Khi nào dùng `user-invocable: false`:** Kiến thức nền (legacy system context) — Claude cần biết nhưng user không cần lệnh `/`.

---

## allowed-tools — pre-approve công cụ

```yaml
---
name: safe-file-reader
description: Đọc file read-only. Dùng khi cần xem nội dung không sửa.
allowed-tools: Read, Grep, Glob
---
```

- **Cấp quyền** cho tools liệt kê khi skill đang active — không hỏi từng lần
- **Không giới hạn** tools khác — mọi tool vẫn gọi được theo permission settings
- **Cảnh báo bảo mật:** Skill trong repo project có thể tự cấp quyền rộng → review trước khi trust workspace

---

## Skill nhiều file (multi-file)

### Cấu trúc mở rộng

```
my-skill/
├── SKILL.md              # Entry point — tổng quan + điều hướng
├── reference.md          # API docs chi tiết — load khi cần
├── examples.md           # Ví dụ output
├── assets/
│   └── template.md       # Template đầu ra (LaTeX, Markdown, ...)
└── scripts/
    ├── visualize.py      # Thực thi — không cần load vào context
    └── validate.sh
```

### Progressive disclosure trong multi-file

Trong `SKILL.md`:

```markdown
## Tài nguyên bổ sung

- Chi tiết API: [reference.md](reference.md)
- Ví dụ: [examples.md](examples.md)
- Chạy validation: `python scripts/validate.py output/`
```

**Scripts vs references:**

| Loại | Cách dùng | Lợi ích |
|------|-----------|---------|
| **Script** | Agent **execute** | Deterministic, tiết kiệm token, nhất quán |
| **Reference** | Agent **read** khi cần | Kiến thức sâu không chiếm context ban đầu |
| **Asset/Template** | Agent **read + fill** | Format output chuẩn hóa |

---

## Dynamic context injection

Chèn dữ liệu thực vào prompt **trước** khi Claude đọc skill:

```yaml
## PR context
- Diff: !`gh pr diff`
- Files: !`gh pr diff --name-only`
```

- Inline: `!`command`` ở đầu dòng hoặc sau whitespace
- Multi-line: fenced block ` ```! `
- Biến thay thế: `$ARGUMENTS`, `$0`, `$1`, `${CLAUDE_SKILL_DIR}`, `${CLAUDE_SESSION_ID}`

---

## Chạy skill trong subagent

```yaml
---
name: deep-research
description: Nghiên cứu chủ đề kỹ lưỡng
context: fork
agent: Explore
---

Research $ARGUMENTS:
1. Tìm file bằng Glob/Grep
2. Đọc và phân tích
3. Tóm tắt kèm đường dẫn file cụ thể
```

| Hướng tích hợp | Task đến từ | Context |
|----------------|-------------|---------|
| Skill + `context: fork` | Nội dung SKILL.md | Subagent cô lập |
| Subagent + field `skills` | Message delegate | Preload skills + CLAUDE.md |

---

## Hai loại nội dung skill

| Loại | Mục đích | Invocation gợi ý |
|------|----------|------------------|
| **Reference** | Convention, style guide, domain knowledge | Auto (Claude load khi relevant) |
| **Task** | Deploy, commit, codegen workflow | Manual (`disable-model-invocation: true`) |

---

## Skill content lifecycle

- Nội dung skill sau invoke **ở lại context** suốt session
- Auto-compaction giữ lại ~5.000 token đầu/skill, tổng budget 25.000 token
- Nếu skill "mất tác dụng" sau vài turn → mô tả/instruction yếu, hoặc cần re-invoke sau compaction

---

## Giá trị cốt lõi — tóm tắt

> **Cấu hình nâng cao biến skill từ "ghi chú" thành workflow sản xuất:** kiểm soát ai gọi, pre-approve tools, script deterministic, subagent cô lập — tất cả vẫn giữ nguyên tắc progressive disclosure.

**Pattern quan trọng nhất:**

```
SKILL.md (ngắn, điều hướng)
    ↓ khi cần
reference.md / assets / examples
    ↓ khi cần thực thi
scripts/ (chạy trực tiếp, không load body vào context)
```
