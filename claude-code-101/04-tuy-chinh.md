# Phần 4: Tùy chỉnh Claude Code (Customizing Claude Code)

**Chứng chỉ:** Claude Code 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-101)

---

## Tại sao tùy chỉnh?

Repo mặc định không nói với Claude:

- Lệnh test/lint chuẩn team
- Convention đặt tên, kiến trúc module
- Quy trình deploy, branch naming
- Tool nội bộ qua MCP

Tùy chỉnh biến Claude Code từ **generic assistant** thành **teammate đã onboard**.

---

## CLAUDE.md — bộ nhớ project

**CLAUDE.md** (hoặc `.claude/CLAUDE.md`) nạp vào **mọi session** trong repo.

### Nên ghi gì?

| Nội dung | Ví dụ |
|----------|-------|
| **Setup** | `pnpm install`, `pnpm dev` |
| **Test** | `pnpm test`, `pnpm test --filter api` |
| **Architecture** | "src/domain pure, src/adapters IO" |
| **Conventions** | Conventional commits, no default exports |
| **Gotchas** | "Auth middleware order matters in server.ts" |

### Không nên ghi gì?

- Quy trình dài nhiều bước → chuyển sang **Skill**
- Tài liệu API 50 trang → file riêng, link từ CLAUDE.md
- Secrets, API keys — **never**

### Ví dụ tối thiểu

```markdown
# Project

Monorepo TypeScript. Package chính: `apps/web`, `packages/api`.

## Commands
- Install: `pnpm install`
- Test all: `pnpm test`
- Lint: `pnpm lint`

## Rules
- Prefer editing existing patterns over new abstractions
- Ask before git push
```

---

## Subagents

**Subagents** là agent con chạy trong **context riêng**, trả **summary** về conversation chính.

| Lợi ích | Use case |
|---------|----------|
| Context isolation | Research codebase rộng |
| Tool restriction | Reviewer read-only |
| Specialization | Explore agent chỉ Glob/Grep/Read |

### Tạo nhanh

- Lệnh `/agents` trong Claude Code
- Hoặc file `.claude/agents/<name>.md` với frontmatter `description`, `tools`

```markdown
---
name: code-reviewer
description: Review diff for bugs and missing tests. Use after implementation.
tools: Read, Grep, Glob, Bash
---

Review focus: correctness, tests, security. Output: Critical / Suggestion / Nice.
```

Khóa **Introduction to subagents** đi sâu thiết kế và anti-patterns.

---

## Skills

**Skills** = thư mục có `SKILL.md` — quy trình markdown, **progressive disclosure** (chỉ load khi cần).

| CLAUDE.md | Skills |
|-----------|--------|
| Facts + conventions luôn nạp | Workflow load khi trigger |
| Ngắn | Có thể nhiều file + scripts |

**Ví dụ skill:** `/summarize-changes`, deploy checklist, PR description generator.

Vị trí:

- Personal: `~/.claude/skills/`
- Project: `.claude/skills/`

Khóa **Introduction to Agent Skills** là tài liệu đầy đủ.

---

## MCP (Model Context Protocol)

**MCP** kết nối Claude Code với **dịch vụ bên ngoài** — database read-only, Jira, Slack, docs nội bộ.

### Cấu hình (khái niệm)

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": { "GITHUB_TOKEN": "..." }
    }
  }
}
```

(Đường dẫn config thực tế: `.mcp.json` hoặc settings Claude Code — xem doc hiện hành.)

### Nguyên tắc MCP

- Token qua **env**, không hardcode trong repo public
- Scope token tối thiểu
- Review tool list MCP server trước khi trust workspace

---

## Hooks

**Hooks** chạy script **trước/sau** sự kiện (tool call, session start, v.v.) — format, audit, block.

| Hook event (ví dụ) | Use case |
|--------------------|----------|
| PreToolUse | Chặn `rm -rf`, secret trong path |
| PostToolUse | Auto `prettier` sau Edit |
| SessionStart | Inject team reminder |

Cấu hình trong `.claude/settings.json` hoặc `hooks/` — chi tiết khóa **Claude Code in Action**.

---

## Bảng so sánh cơ chế tùy chỉnh

| Cơ chế | Mục đích | Ai load / khi nào |
|--------|----------|-------------------|
| **CLAUDE.md** | Facts, commands, rules | Mọi session |
| **Skills** | Workflow, checklist | Khi trigger / `/skill` |
| **Subagents** | Delegate task cô lập | Claude hoặc `/agent` |
| **MCP** | External tools/data | Khi server bật |
| **Hooks** | Policy automation | Event-driven |
| **Slash commands** | Prompt template nhanh | User gõ `/command` |

---

## Lộ trình triển khai team

1. **Tuần 1:** CLAUDE.md chung (setup, test, conventions)
2. **Tuần 2:** 1–2 skills cho workflow lặp (release, PR template)
3. **Tuần 3:** MCP cho GitHub/Jira nếu cần
4. **Tuần 4:** Subagent reviewer + hooks format cơ bản

---

## Giá trị cốt lõi — tóm tắt

> **Tùy chỉnh = đầu tư một lần cho cả team:** CLAUDE.md cho nền, Skills cho quy trình, subagents cho delegation, MCP cho hệ thống, hooks cho guardrails.

```
CLAUDE.md (always on)
    + Skills (on demand)
    + Subagents (isolated heavy work)
    + MCP (external world)
    + Hooks (enforce policy)
```
