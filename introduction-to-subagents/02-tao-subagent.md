# Phần 2: Tạo Subagent (Creating a subagent)

**Chứng chỉ:** Introduction to Subagents  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-subagents)

---

## Hai cách tạo

| Cách | Khi dùng |
|------|----------|
| **`/agents` (khuyến nghị)** | UI hướng dẫn, Generate with Claude, chọn tools/model ngay |
| **File markdown thủ công** | Automation, version control chi tiết, CI |

---

## Quickstart với `/agents`

### Bước 1 — Mở giao diện

```text
/agents
```

Tabs: **Running** (subagent đang chạy) | **Library** (tất cả agents).

### Bước 2 — Chọn phạm vi (scope)

| Scope | Đường dẫn | Ai dùng |
|-------|-----------|---------|
| **Personal** | `~/.claude/agents/` | Mọi project của bạn |
| **Project** | `.claude/agents/` | Team trong repo (commit Git) |

**Ưu tiên khi trùng tên:** Managed > CLI `--agents` > Project > User > Plugin

### Bước 3 — Generate with Claude

Mô tả subagent bạn muốn, ví dụ:

```text
A code improvement agent that scans files and suggests improvements
for readability, performance, and best practices. It should explain
each issue, show the current code, and provide an improved version.
```

Claude tự sinh: identifier, description, system prompt.

### Bước 4 — Cấu hình

| Tùy chọn | Gợi ý cho code reviewer |
|----------|---------------------------|
| **Tools** | Chỉ Read-only (nếu chỉ review) |
| **Model** | Sonnet — cân bằng phân tích |
| **Color** | Nhận diện trong UI |
| **Memory** | `user` nếu muốn nhớ pattern cross-project; `None` nếu không |

### Bước 5 — Lưu và thử

```text
Use the code-improver agent to suggest improvements in this project
```

Subagent có hiệu lực **ngay** khi tạo qua `/agents` (không cần restart).

---

## Tạo file thủ công

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices
tools: Read, Glob, Grep
model: sonnet
---

You are a code reviewer. When invoked, analyze the code and provide
specific, actionable feedback on quality, security, and best practices.
```

- **Frontmatter** → metadata + config
- **Body** → system prompt (subagent **không** nhận full Claude Code system prompt)

**Lưu ý:** Sửa file trực tiếp trên disk → cần **restart session** để load.

---

## Frontmatter — các trường chính

| Trường | Bắt buộc | Mô tả |
|--------|----------|-------|
| `name` | **Có** | ID duy nhất: chữ thường, dấu gạch ngang |
| `description` | **Có** | Khi Claude nên delegate |
| `tools` | Không | Allowlist tools |
| `disallowedTools` | Không | Denylist (áp dụng trước, rồi resolve `tools`) |
| `model` | Không | `sonnet`, `opus`, `haiku`, full ID, `inherit` |
| `permissionMode` | Không | `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, `plan` |
| `maxTurns` | Không | Giới hạn số turn agentic |
| `skills` | Không | Preload full skill content lúc startup |
| `memory` | Không | `user` \| `project` \| `local` — persistent memory |
| `background` | Không | `true` = luôn chạy background |
| `isolation` | Không | `worktree` = git worktree tạm |
| `hooks` | Không | Lifecycle hooks scoped subagent |
| `mcpServers` | Không | MCP chỉ cho subagent này |
| `color` | Không | Màu hiển thị UI |

---

## Tạo qua CLI (session tạm)

```bash
claude --agents '{
  "code-reviewer": {
    "description": "Expert code reviewer. Use proactively after code changes.",
    "prompt": "You are a senior code reviewer...",
    "tools": ["Read", "Grep", "Glob", "Bash"],
    "model": "sonnet"
  }
}'
```

Chỉ tồn tại **session hiện tại** — phù hợp test nhanh, automation.

---

## Tổ chức thư mục

```
.claude/agents/
├── code-reviewer.md
├── review/
│   └── security.md      # name vẫn từ frontmatter, không từ path
└── research/
    └── explore-api.md
```

- Scan **đệ quy** — subfolder chỉ để organize
- **`name` phải unique** trong cùng scope — trùng tên → một file bị discard **không cảnh báo**
- Plugin: `agents/review/security.md` → scoped ID `my-plugin:review:security`

---

## Preload Skills vào subagent

```yaml
---
name: api-developer
description: Implement API endpoints following team conventions
skills:
  - api-conventions
  - error-handling-patterns
---

Implement API endpoints. Follow the conventions from preloaded skills.
```

- Full skill content inject lúc startup
- Subagent vẫn có thể invoke skill khác qua Skill tool
- Không preload skill có `disable-model-invocation: true`

---

## Persistent memory

```yaml
---
name: code-reviewer
description: Reviews code for quality and best practices
memory: project
---

You are a code reviewer. Update your agent memory with patterns
and recurring issues you discover.
```

| Scope | Vị trí | Khi nào |
|-------|--------|---------|
| `user` | `~/.claude/agent-memory/<name>/` | Cross-project |
| `project` | `.claude/agent-memory/<name>/` | Chia sẻ qua Git (khuyến nghị mặc định) |
| `local` | `.claude/agent-memory-local/<name>/` | Project-specific, không commit |

---

## Giá trị cốt lõi — tóm tắt

> **Tạo subagent = định nghĩa vai trò một lần qua `/agents` hoặc file markdown.** `name` + `description` quyết định discovery; `tools` + `model` quyết định hành vi và chi phí.

**Checklist hoàn thành phần này:**

- [ ] Tạo subagent qua `/agents` hoặc `.claude/agents/<name>.md`
- [ ] `description` rõ ràng (có thể thêm "use proactively")
- [ ] Chọn scope: personal vs project
- [ ] Giới hạn tools phù hợp vai trò
- [ ] Test: "Use the \<name\> agent to ..."
