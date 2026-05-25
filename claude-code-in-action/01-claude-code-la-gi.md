# Phần 1: Claude Code là gì? (What is Claude Code)

**Chứng chỉ:** Claude Code in Action  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-in-action)

---

## Góc nhìn khóa In Action

**Claude Code in Action** đi sâu hơn **Claude Code 101** — không lặp lại nhập môn mà tập trung **kiến trúc coding assistant**, setup production-ready, và đường tới **hooks + SDK**. Phần này đặt nền tảng kỹ thuật để các phần sau thực hành trên repo thật.

---

## Kiến trúc coding assistant

```
┌─────────────────────────────────────────┐
│  User (developer)                       │
│  Prompt, approve/deny, steer            │
└─────────────────┬───────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Claude Code orchestrator               │
│  Planning, tool selection, memory         │
└─────────────────┬───────────────────────┘
                  ↓
    ┌─────────────┼─────────────┐
    ↓             ↓             ↓
 Built-in     MCP servers    Subagents
 tools        (external)      (isolated)
    ↓             ↓             ↓
┌─────────────────────────────────────────┐
│  Workspace: git repo, shell, filesystem │
└─────────────────────────────────────────┘
                  ↓
┌─────────────────────────────────────────┐
│  Hooks (policy layer)                   │
│  Pre/Post tool, session events          │
└─────────────────────────────────────────┘
```

### Các layer và trách nhiệm

| Layer | Vai trò |
|-------|---------|
| **Model + orchestrator** | Reasoning, chọn tool, multi-turn |
| **Built-in tools** | Read, Edit, Bash, Grep, Glob, Task, … |
| **MCP** | Bridge tới API nội bộ, DB, SaaS |
| **CLAUDE.md + skills** | Persistent instructions & workflows |
| **Hooks** | Deterministic guardrails quanh tool calls |
| **Git / CI** | Source of truth và verification bên ngoài agent |

---

## Agent trong codebase vs copilot inline

| Inline completion | Claude Code agent |
|-------------------|-------------------|
| Dòng / block tại cursor | Task scope cả feature/refactor |
| Không chạy test tự động | Bash test/lint trong loop |
| Context file hiện tại | Explore multi-file |
| Single shot | Iterative until done |

**Repo "agent-friendly":**

- Test nhanh, deterministic (`npm test -- path`)
- CLAUDE.md với commands chuẩn
- Cấu trúc module rõ, naming nhất quán
- CI mirror local commands

---

## Context architecture

Context session = tổng hợp:

1. **System** — capabilities, safety
2. **CLAUDE.md** — project memory (always-on)
3. **Skills metadata** — discovery; body on invoke
4. **Conversation** — user + assistant turns
5. **Tool results** — file content, bash output
6. **MCP tool schemas** — khi server connected

### Chiến lược context (preview Phần 2)

- `@` pin file thay vì "đọc cả repo"
- Subagent cho research rộng
- `/compact` giữa phase
- Skills thay vì paste doc dài vào chat

---

## Setup môi trường (production-ready)

### Checklist cài đặt

| Bước | Mục đích |
|------|----------|
| Install CLI + auth | Chạy session |
| Verify trong repo test | Smoke test Read/Bash |
| Thêm `.gitignore` cho local Claude cache nếu có | Không commit artifact local |
| `CLAUDE.md` ở root | Onboard agent |
| Document test/lint trong CLAUDE.md | Verification loop |
| (Team) Shared `.claude/settings.json` | Permissions defaults |

### Authentication modes

- Claude Pro / Team subscription
- Anthropic API key (automation / SDK)
- SSO enterprise (tùy org)

**Không** commit API keys — dùng env và secret manager.

---

## Permission model (tóm tắt nâng cao)

Ngoài ask/allow/deny per action, team có thể:

- Default deny một số Bash patterns qua hooks
- Read-only subagent cho audit
- Managed settings enterprise

In Action giả định bạn đã hiểu permissions từ 101 — focus thêm **policy-as-code qua hooks**.

---

## Vị trí khóa In Action trong lộ trình

```
Claude Code 101        → loop, first prompt, daily workflow, customize intro
Claude Code in Action  → architecture, hands-on depth, hooks, SDK
Agent Skills / Subagents → chuyên sâu từng cơ chế
```

---

## Giá trị cốt lõi — tóm tắt

> **In Action Part 1 = bản đồ kiến trúc:** biết layer nào làm gì trước khi cấu hình MCP, GitHub, hooks và SDK — tránh coi Claude Code như "chat có thêm terminal".

```
Assistant = Model + Tools + Workspace + Policy (hooks) + Memory (CLAUDE.md/skills)
Success   = repo testable + context discipline + human oversight
```
