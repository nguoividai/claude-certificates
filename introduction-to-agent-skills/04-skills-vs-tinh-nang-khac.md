# Phần 4: Skills vs. các tính năng Claude Code khác

**Chứng chỉ:** Introduction to Agent Skills  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-agent-skills)

---

## Bảng so sánh tổng quan

| Tính năng | Vai trò chính | Khi nào load | Đặc điểm |
|-----------|---------------|--------------|----------|
| **Skills** | Quy trình / kiến thức chuyên biệt tái sử dụng | Metadata luôn; body khi invoke | Progressive disclosure, `/skill-name` |
| **CLAUDE.md** | Context dự án liên tục (facts, conventions) | **Luôn** vào session | Memory persistent, mọi turn |
| **Hooks** | Tự động hóa theo sự kiện tool | Khi event xảy ra | Deterministic, event-driven |
| **Subagents** | Ủy quyền task, context cô lập | Khi delegate | Agent con với tools/permissions riêng |
| **MCP** | Kết nối dịch vụ / dữ liệu bên ngoài | Theo server MCP | Tools, resources, prompts external |
| **Commands** (legacy) | Lệnh slash đơn file | Khi invoke | Đã merge vào skills; `.claude/commands/` vẫn hoạt động |
| **Plugins** | Đóng gói và phân phối mở rộng | Khi plugin enabled | Skills + MCP + hooks + agents |

---

## Skills vs CLAUDE.md

| Tiêu chí | CLAUDE.md | Skills |
|----------|-----------|--------|
| **Mục đích** | Sự thật, convention, context dự án | Quy trình, checklist, tài liệu chuyên sâu |
| **Chi phí context** | Luôn chiếm token | Body chỉ khi cần |
| **Trigger** | Tự động mọi session | Theo description hoặc `/skill` |
| **Chia sẻ** | Commit vào repo | `.claude/skills/` hoặc personal |

**Quy tắc chuyển đổi:** Nếu đoạn CLAUDE.md đã thành **procedure lặp lại** → tách thành Skill.

---

## Skills vs Hooks

| | Skills | Hooks |
|---|--------|-------|
| **Bản chất** | Hướng dẫn cho model | Script/event handler deterministic |
| **Linh hoạt** | Model used judgment | Cố định theo trigger |
| **Use case** | "Làm thế nào để review PR" | "Sau mỗi Edit, chạy formatter" |

**Kết hợp:** Skill có thể khai báo `hooks` scoped lifecycle; hoặc dùng hooks khi skill "mất ảnh hưởng" sau compaction.

---

## Skills vs Subagents

Hai hướng tích hợp:

### 1. Skill chạy trong subagent (`context: fork`)

- SKILL.md = **prompt task** cho subagent
- Context cô lập, không thấy lịch sử chat chính
- Chọn `agent: Explore | Plan | general-purpose | custom`

### 2. Subagent preload skills (`skills` field)

- Subagent nhận **full skill content** lúc startup
- Phù hợp agent chuyên gia (code review, research)

```
Main conversation
    ├── Skill inline (reference knowledge)
    ├── Skill + context: fork → Subagent thực thi
    └── Subagent + preloaded skills → Expert delegation
```

---

## Skills vs MCP

| | Skills | MCP |
|---|--------|-----|
| **Cung cấp** | *Biết làm gì* (instructions) | *Truy cập gì* (API, DB, Slack...) |
| **Định dạng** | SKILL.md markdown | MCP server protocol |
| **Chuẩn** | Agent Skills open standard | Model Context Protocol |

**Workflow mẫu:**

```
MCP lấy dữ liệu từ Jira/DB
    → Skill biết cách phân tích / format báo cáo
    → Subagent xử lý batch trong context riêng
```

Skills **không thay thế** MCP — chúng **bổ sung** cho nhau.

---

## Skills vs Commands (legacy)

- `.claude/commands/deploy.md` ≈ `.claude/skills/deploy/SKILL.md` → cùng tạo `/deploy`
- Skills **ưu tiên** nếu trùng tên
- Skills thêm: thư mục phụ, frontmatter invocation control, auto-discovery

Custom commands đã **merge vào skills** — nên dùng skills cho project mới.

---

## Skills vs Plugins

Plugin = **gói phân phối** gồm skills, MCP servers, hooks, subagents.

```
Plugin
├── skills/
├── .mcp.json (hoặc tương đương)
├── agents/
└── hooks/
```

Skill có thể standalone (Git repo) hoặc nằm trong plugin để distribute rộng hơn.

---

## Ma trận quyết định — chọn công cụ nào?

| Nhu cầu | Chọn |
|---------|------|
| Convention coding luôn áp dụng | CLAUDE.md |
| Checklist deploy 5 bước | Skill + `disable-model-invocation: true` |
| Format file sau mỗi save | Hook |
| Explore codebase 50 file | Subagent Explore hoặc Skill `context: fork` |
| Query database production | MCP |
| Chia sẻ bộ tool cho cộng đồng | Plugin |
| Quy trình phân tích PDF phức tạp | Skill multi-file + scripts |

---

## Giá trị cốt lõi — tóm tắt

> **Skills là một lớp trong stack tùy biến Claude Code — không phải silver bullet.** Hiểu ranh giới với CLAUDE.md, hooks, subagents và MCP giúp thiết kế workflow **context-efficient**, **deterministic khi cần**, và **mở rộng được**.

**Nguyên tắc thiết kế:**

```
Facts & conventions     → CLAUDE.md
Procedures & expertise  → Skills
External data/actions   → MCP
Isolation & delegation  → Subagents
Deterministic automation → Hooks
Distribution at scale   → Plugins / Enterprise settings
```
