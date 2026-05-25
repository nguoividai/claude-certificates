# Phần 3: Hooks và SDK (Hooks and SDK)

**Chứng chỉ:** Claude Code in Action  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-in-action)

---

## Hooks — policy-as-code

**Hooks** chạy script **deterministic** tại các **sự kiện** trong vòng đời Claude Code — bổ sung cho permissions (model-driven) bằng rules lập trình được (team-driven).

### Vì sao hooks trong khóa In Action?

| Permissions | Hooks |
|-------------|-------|
| User click Allow/Deny | Tự động theo rule |
| Per action ad hoc | Consistent team policy |
| Khó audit hàng loạt | Log, block, transform tập trung |

---

## Hook events chính

| Event | Thời điểm | Use case |
|-------|-----------|----------|
| **SessionStart** | Bắt đầu session | Inject reminder, check env |
| **PreToolUse** | Trước khi tool chạy | Block path, secret scan |
| **PostToolUse** | Sau tool thành công | Auto format, lint |
| **Notification** | Claude cần input | Slack ping (advanced) |
| **Stop** | Agent dừng | Metrics, cleanup |

(Exact event list — xem [Hooks reference](https://code.claude.com/docs/en/hooks) phiên bản hiện tại.)

---

## Cấu hình hooks

Thường trong `.claude/settings.json` hoặc `.claude/hooks/`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "command": ".claude/hooks/pre-bash.sh"
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "command": ".claude/hooks/post-edit-format.sh"
      }
    ]
  }
}
```

**Matcher** lọc tool type hoặc pattern — tránh chạy hook mọi event.

---

## Triển khai hook — ví dụ PreToolUse

`.claude/hooks/pre-bash.sh`:

```bash
#!/usr/bin/env bash
# stdin: JSON payload với tool input
INPUT=$(cat)

# Block force push main
if echo "$INPUT" | grep -qE 'git push.*(-f|--force).*main'; then
  echo '{"decision": "block", "reason": "Force push to main is blocked by team policy"}'
  exit 0
fi

# Block .env writes
if echo "$INPUT" | grep -q '\.env'; then
  echo '{"decision": "block", "reason": "Editing .env files is not allowed"}'
  exit 0
fi

echo '{"decision": "approve"}'
```

**PostToolUse — auto Prettier** sau Edit:

```bash
#!/usr/bin/env bash
INPUT=$(cat)
FILE=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
if [[ "$FILE" == *.ts || "$FILE" == *.tsx ]]; then
  npx prettier --write "$FILE" 2>/dev/null || true
fi
exit 0
```

### Nguyên tắc hook script

- **Nhanh** — timeout vài giây; hook chậm = UX tệ
- **Idempotent** — chạy lại an toàn
- **Exit code rõ** — block vs allow theo contract doc
- **Version control** — hook trong repo = review như code

---

## Hook patterns team

| Pattern | Event | Mô tả |
|---------|-------|-------|
| **Secret guard** | PreToolUse Edit | Block nội dung giống API key pattern |
| **Protected paths** | PreToolUse | `infra/prod/`, `.github/` cần extra confirm |
| **Format on save** | PostToolUse Edit | prettier, gofmt, black |
| **Audit log** | PostToolUse * | Append JSON line vào `.claude/audit.log` (gitignore) |
| **Test gate** | Stop | Nhắc nếu chưa chạy test (soft) |

---

## Claude Code SDK

**SDK** cho phép **gọi Claude Code programmatically** — ngoài terminal interactive: CI bot, internal tool, batch refactor script.

### Khi nào dùng SDK vs CLI?

| CLI interactive | SDK |
|-----------------|-----|
| Dev hàng ngày pair programming | Automation, pipeline |
| Human approve permissions | Pre-configured allowlists |
| Exploratory | Deterministic job input/output |

### Use case SDK

- **PR bot** — comment review trên opened PR
- **Migration worker** — batch codemod với report
- **On-call assistant** — triage Sentry → draft fix branch
- **Custom IDE plugin** — embed agent

### Khái niệm API (theo doc SDK)

```typescript
// Pseudocode — API surface thay đổi theo version SDK
import { query } from "@anthropic-ai/claude-code";

const result = await query({
  prompt: "Run npm test and summarize failures",
  cwd: "/path/to/repo",
  allowedTools: ["Bash", "Read", "Grep"],
  maxTurns: 10,
});

console.log(result.finalMessage);
```

**Tham số thường gặp:**

- `cwd` — workspace root
- `prompt` / messages
- `allowedTools` / permission mode
- `maxTurns` — budget agent loop
- `systemPrompt` / append CLAUDE.md

### SDK + hooks

Hooks cấu hình trong repo **vẫn áp dụng** khi SDK chạy trong workspace đó — policy nhất quán local và CI.

---

## SDK trong CI/CD (pattern)

```yaml
# Conceptual GitHub Actions step
- name: Agent doc sync check
  env:
    ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
  run: |
    node scripts/claude-check-docs.js
```

`claude-check-docs.js` dùng SDK:

1. Prompt: "So sánh README với src/cli.ts flags; liệt kê mismatch"
2. Exit 1 nếu có drift — block merge

**Cảnh báo:** Agent trong CI tốn token + cần secret management; dùng cho check có giá trị cao, không thay mọi lint.

---

## Bảo mật SDK deployment

- API key trong secret store — rotate định kỳ
- `allowedTools` tối thiểu trong automation
- Không chạy SDK trên fork PR với secret (GitHub Actions standard risk)
- Rate limit và maxTurns chống runaway loop

---

## Lab hooks + SDK

1. Thêm PreToolUse block `rm -rf /`
2. Thêm PostToolUse format cho `*.md` edited
3. (Nếu có API access) Script SDK 1 turn: "List TODO comments in src/"

---

## Giá trị cốt lõi — tóm tắt

> **Hooks = guardrails deterministic; SDK = Claude Code như service** — together đưa agent từ máy dev cá nhân vào pipeline có kiểm soát org.

```
Interactive CLI  → human oversight
Hooks            → team policy envelope
SDK              → automation with scoped tools + budget
```
