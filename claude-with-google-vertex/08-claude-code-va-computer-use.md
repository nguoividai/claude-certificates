# Phần 8: Claude Code và Computer Use

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Claude Code setup

CLI agent cho development — auth Anthropic; team GCP có thể dùng song song Vertex cho app runtime và Claude Code cho dev loop.

**CLAUDE.md** trong repo: convention Terraform/GKE, link runbook MCP.

---

## Claude Code in action

Task mẫu khóa: implement feature → test → fix — tool loop Read/Edit/Bash.

Deploy target có thể là Cloud Run service trong cùng repo.

---

## Enhancements with MCP servers

MCP kết nối GCP:

```json
{
  "mcpServers": {
    "gcp-logs": { "command": "...", "args": ["..."] }
  }
}
```

Agent pull Cloud Logging without custom prompt hacking.

---

## Parallelizing Claude Code

Nhiều terminal / worktree — parallel features:

```
Worktree A: API handler
Worktree B: Terraform module
Worktree C: Integration tests
```

Giảm wall-clock cho sprint; cần merge discipline.

---

## Automated debugging

Feed test failure + stack trace → Claude Code propose patch → re-run `pytest` / `go test`.

Pattern mạnh trên monorepo GCP microservices.

---

## Computer use

**How computer use works:**

1. Capture screenshot viewport  
2. Model returns `computer` tool actions  
3. Environment executes click/type  
4. Repeat until task done  

Use case: QA internal admin UI hosted on Cloud Run — **chỉ staging project**.

| Risk | Mitigation |
|------|------------|
| Destructive click | Sandbox account |
| Flaky UI | Không thay Playwright CI core |

Vertex course có module riêng Computer Use sau Claude Code — cùng paradigm tool loop API.

---

## Giá trị cốt lõi — tóm tắt

> **Claude Code + MCP = dev agent trên GCP repos; Computer Use = GUI agent staging** — parallelize dev, automate debug, giữ production an toàn.
