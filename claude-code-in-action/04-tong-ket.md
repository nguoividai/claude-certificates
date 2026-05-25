# Phần 4: Tổng kết (Wrapping up)

**Chứng chỉ:** Claude Code in Action  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-in-action)

---

## Tóm tắt hành trình In Action

Khóa **Claude Code in Action** nối tiếp 101 bằng cách đi từ kiến trúc → thực hành GitHub/MCP/commands → hooks & SDK → tổng kết với lộ trình adoption team.

```
Part 1 — Architecture & setup
Part 2 — Context, slash commands, MCP, GitHub
Part 3 — Hooks implementation, SDK automation
Part 4 — Wrapping up (phần này)
```

---

## Bản đồ kỹ năng đạt được

| Kỹ năng | Artifact trong repo |
|---------|---------------------|
| Agent-friendly repo | `CLAUDE.md`, test commands |
| Repeatable workflows | `.claude/commands/` |
| External systems | `.mcp.json`, env docs |
| PR-native dev | `gh` + prompt templates |
| Team policy | `.claude/hooks/`, settings |
| Automation | SDK scripts, CI steps |

---

## Maturity model — Claude Code trên team

| Level | Đặc điểm |
|-------|----------|
| **L1 Individual** | Dev dùng CLI ad hoc, CLAUDE.md cá nhân |
| **L2 Shared context** | CLAUDE.md + commands trong repo |
| **L3 Integrated** | MCP GitHub/Jira, PR workflow chuẩn |
| **L4 Governed** | Hooks audit/block, permission defaults |
| **L5 Automated** | SDK trong CI, bot review/triage |

Khóa In Action trang bị bạn **L2 → L5** — tùy org readiness.

---

## Checklist adoption team (30 ngày)

### Tuần 1 — Foundation

- [ ] `CLAUDE.md` merged với setup, test, lint, branch naming
- [ ] Onboarding doc nội bộ: "First 3 prompts to try"
- [ ] Pilot 3–5 dev trên repo non-critical

### Tuần 2 — Workflow

- [ ] Slash commands: `/pr-ready`, `/fix-issue`
- [ ] MCP GitHub (nếu policy cho phép)
- [ ] Template PR description từ agent

### Tuần 3 — Policy

- [ ] PreToolUse: block force push main, `.env` edit
- [ ] PostToolUse: formatter hook
- [ ] Audit log (optional)

### Tuần 4 — Automation (optional)

- [ ] Một SDK job CI (doc drift, migration report)
- [ ] Retro: token cost, time saved, incident count

---

## Anti-patterns sau khóa

| Anti-pattern | Hậu quả |
|--------------|---------|
| Agent merge không review | Bug + security vào main |
| MCP token org-wide trong repo | Leak |
| Hook quá nặng (30s script) | Dev tắt hooks |
| SDK unlimited turns trong CI | Bill shock, hung job |
| CLAUDE.md 2000 dòng | Context bloat — tách skills |

---

## Lộ trình học tiếp

| Khóa / Doc | Tiếp theo khi |
|------------|---------------|
| [Introduction to Agent Skills](https://anthropic.skilljar.com/introduction-to-agent-skills) | Workflow phức tạp, multi-file skills |
| [Introduction to subagents](https://anthropic.skilljar.com/introduction-to-subagents) | Delegate research/review |
| [Hooks reference](https://code.claude.com/docs/en/hooks) | Mở rộng policy |
| [Claude Code SDK](https://code.claude.com/docs/en/sdk) | Production automation |

---

## Bài capstone đề xuất

Trong repo open-source hoặc side project:

1. Viết `CLAUDE.md` production-quality
2. Thêm 2 slash commands + 1 hook PreToolUse + 1 PostToolUse
3. Hoàn thành 1 feature qua issue → PR với MCP/`gh`
4. (Optional) SDK script chạy local mô phỏng CI check

Ghi **retro 1 trang**: điều gì agent làm tốt, bạn vẫn phải can thiệp ở đâu.

---

## Giá trị cốt lõi — tóm tắt

> **Claude Code in Action kết thúc ở chỗ agent trở thành infrastructure:** không phải toy terminal chat, mà **một layer** trong git workflow — có memory, commands, integrations, hooks và SDK — vẫn đặt human review và team policy ở trung tâm.

**Một câu nhớ:**

```
Architecture → Hands-on GitHub/MCP → Hooks/SDK → Team maturity
```

**Chúc mừng hoàn thành khóa — quay lại Skilljar làm assessment và chứng chỉ completion.**
