# Phần 2: Thực hành (Getting hands on)

**Chứng chỉ:** Claude Code in Action  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-in-action)

---

## Mục tiêu phần thực hành

Phần **Getting hands on** đưa kiến trúc vào **repo thật**: quản lý context có chủ đích, **custom slash commands**, **MCP**, và **GitHub integration** — bốn trụ cột workflow team production.

---

## Setup session thực hành

```bash
cd /path/to/your-repo
git status                    # biết trạng thái ban đầu
claude                        # start session
```

**CLAUDE.md tối thiểu cho lab:**

```markdown
## Verify
- Unit tests: `npm test`
- Lint: `npm run lint`
- Typecheck: `npm run typecheck`

## PR
- Branch: feature/<ticket>-short-name
- Ask before push
```

---

## Quản lý context nâng cao

### Kỹ thuật pin context

| Kỹ thuật | Khi dùng |
|----------|----------|
| `@path/to/file` | Task sửa một module |
| `@src/` (folder) | Refactor trong package |
| Explicit "do not read" | `node_modules`, `dist/` |
| Subagent Explore | Map codebase >20 files |

### Session phasing

```text
Phase 1 (explore): read-only — /compact sau khi có map
Phase 2 (plan): approve plan — /compact giữ plan summary
Phase 3 (implement): edits + test
Phase 4 (PR): gh commands — /clear nếu sang ticket khác
```

### `/context` đọc như thế nào

- Phần lớn token thường từ: **file reads lặp lại**, **bash output dài**, **chat history**
- Fix: redirect verbose output (`npm test 2>&1 | tail -20`), tránh cat file lớn không cần

---

## Custom slash commands

**Slash commands** = prompt template lưu sẵn — gõ `/tên` thay vì paste dài.

### Vị trí

- Project: `.claude/commands/<name>.md`
- Personal: `~/.claude/commands/<name>.md`

### Ví dụ: `/pr-ready`

File `.claude/commands/pr-ready.md`:

```markdown
Review git diff against main. Checklist:
- [ ] Tests pass (`npm test`)
- [ ] Lint clean (`npm run lint`)
- [ ] No debug console.log
- [ ] CHANGELOG updated if user-facing

Output: Ready / Not ready with blockers.
Do not commit unless I say so.
```

### Ví dụ: `/fix-issue`

```markdown
Fix GitHub issue: $ARGUMENTS

1. Fetch issue context (gh issue view)
2. Explore related code — read only first
3. Plan — wait approval
4. Implement + test
```

`$ARGUMENTS` — phần user gõ sau command name.

### Command vs Skill

| Slash command | Skill |
|---------------|-------|
| User-initiated `/foo` | Claude có thể auto-invoke |
| Prompt template | Có thể multi-file + scripts |
| Nhanh cho dev daily | Quy trình phức tạp, progressive disclosure |

---

## MCP — hands-on

### Use case phổ biến In Action

| MCP server | Dev workflow |
|------------|--------------|
| **GitHub** | Issues, PRs, comments |
| **Filesystem** (scoped) | Docs outside repo |
| **Postgres** (read-only) | Debug data shape |
| **Sentry** | Error context for bug fix |

### Cấu hình ví dụ (conceptual)

Project `.mcp.json` hoặc Claude settings:

```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@modelcontextprotocol/server-github"],
      "env": {
        "GITHUB_PERSONAL_ACCESS_TOKEN": "${GITHUB_TOKEN}"
      }
    }
  }
}
```

### Prompt dùng MCP

```text
Using GitHub: list open issues labeled "good-first-issue" in this repo.
Summarize top 3 by comment activity. No code changes.
```

### MCP hygiene

- Token scope: `repo`, `read:org` — tối thiểu cần thiết
- Không log token trong bash output
- Review third-party MCP như dependency supply chain

---

## GitHub integration

Claude Code + `gh` CLI + MCP GitHub = workflow PR-centric.

### Flow: issue → branch → PR

```text
1. gh issue view 128 — read acceptance criteria
2. Create branch feature/128-short-name
3. Implement with tests
4. gh pr create --fill
5. Address review comments in follow-up commits
```

### Prompt PR review (local)

```text
Compare current branch to main. Produce PR description:
- Summary
- Test plan
- Risk / rollback notes
Format markdown for gh pr create body.
```

### GitHub Actions awareness

Thêm vào CLAUDE.md:

```markdown
CI runs on push: lint, test, build (see .github/workflows/ci.yml).
Before declaring done, run equivalent locally.
```

Agent có thể đọc workflow YAML để mirror CI locally.

---

## Lab scenario — end-to-end

**Ticket:** Add rate limiting to POST /api/login

| Bước | Hành động |
|------|-----------|
| 1 | `/fix-issue 128` hoặc prompt explore + gh issue |
| 2 | Plan approval |
| 3 | Implement + `npm test -- auth` |
| 4 | `/pr-ready` |
| 5 | `gh pr create` sau khi bạn OK |

---

## Troubleshooting thực hành

| Vấn đề | Cách xử lý |
|--------|------------|
| MCP không connect | Check token env, restart session, validate JSON |
| Agent đọc quá nhiều file | Thu hẹp scope trong prompt + @path |
| gh auth fail | `gh auth status`, re-login |
| Test flaky | Yêu cầu agent chạy 3 lần hoặc fix flake |

---

## Giá trị cốt lõi — tóm tắt

> **Getting hands on = wiring Claude Code vào git + GitHub + MCP + commands** — context có phase, verification mirror CI, PR workflow là output mặc định của professional dev agent.

```
@files + phased session  → context control
Slash commands           → repeatability
MCP + gh                 → issue/PR native
CLAUDE.md verify section → done means tested
```
