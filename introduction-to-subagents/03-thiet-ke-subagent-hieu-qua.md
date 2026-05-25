# Phần 3: Thiết kế Subagent hiệu quả (Designing effective subagents)

**Chứng chỉ:** Introduction to Subagents  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-subagents)

---

## Nguyên tắc thiết kế

### 1. Một subagent — một nhiệm vụ (focused)

| Tốt | Tránh |
|-----|-------|
| `code-reviewer` — chỉ review | `super-agent` — review + deploy + docs + test |
| `debugger` — root cause analysis | Agent làm mọi thứ với prompt dài mơ hồ |

Subagent tập trung → prompt rõ → output nhất quán → Claude delegate đúng.

### 2. Description chi tiết (trigger delegation)

Claude dùng `description` để quyết định delegate. Viết:

- **WHAT:** Agent làm gì
- **WHEN:** Trigger scenarios
- **Proactive cues:** "Use immediately after...", "Use proactively when..."

```yaml
description: Expert code review specialist. Proactively reviews code for
quality, security, and maintainability. Use immediately after writing
or modifying code.
```

### 3. Structured output format

System prompt nên chỉ định **định dạng báo cáo**:

```markdown
Provide feedback organized by priority:
- Critical issues (must fix)
- Warnings (should fix)
- Suggestions (consider improving)

Include specific examples of how to fix issues.
```

**Lợi ích:** Main conversation nhận summary có cấu trúc, dễ hành động.

### 4. Obstacle reporting

Hướng dẫn subagent **báo cáo trở ngại** thay vì im lặng fail:

```markdown
If you cannot complete the task:
1. State what blocked you
2. List what you tried
3. Suggest what the main agent or user should do next
```

Tránh subagent trả về "không tìm thấy gì" mà không giải thích đã search ở đâu.

### 5. Giới hạn tool access

#### Allowlist (`tools`)

```yaml
---
name: safe-researcher
description: Research agent with restricted capabilities
tools: Read, Grep, Glob, Bash
---
```

Chỉ được dùng tools liệt kê — không Edit, Write, MCP.

#### Denylist (`disallowedTools`)

```yaml
---
name: no-writes
description: Inherits every tool except file writes
disallowedTools: Write, Edit
---
```

Giữ MCP và tools khác, chỉ chặn ghi file.

#### Restrict spawn subagents

```yaml
tools: Agent(worker, researcher), Read, Bash
```

Chỉ coordinator spawn `worker` và `researcher` — allowlist agent types.

**Cảnh báo `bypassPermissions`:** Bỏ qua mọi prompt — dùng cẩn thận.

---

## Workflow trong system prompt

### Pattern: Checklist có bước

```markdown
When invoked:
1. Run git diff to see recent changes
2. Focus on modified files
3. Begin review immediately

Review checklist:
- Code is clear and readable
- No exposed secrets or API keys
- Proper error handling
...
```

### Pattern: Debugging có verification

```markdown
When invoked:
1. Capture error message and stack trace
2. Identify reproduction steps
3. Isolate the failure location
4. Implement minimal fix
5. Verify solution works
```

### Pattern: Domain-specific (data scientist)

```markdown
Key practices:
- Write optimized SQL queries with proper filters
- Format results for readability
- Provide data-driven recommendations
```

---

## Hooks cho validation động

Khi `tools` field không đủ chi tiết — dùng `PreToolUse`:

```yaml
---
name: db-reader
description: Execute read-only database queries
tools: Bash
hooks:
  PreToolUse:
    - matcher: "Bash"
      hooks:
        - type: command
          command: "./scripts/validate-readonly-query.sh"
---
```

Script đọc JSON stdin, chặn INSERT/UPDATE/DELETE (exit code 2).

---

## Chọn model phù hợp

| Model | Khi dùng |
|-------|----------|
| **Haiku** | Explore, search nhanh, chi phí thấp |
| **Sonnet** | Phân tích code, data analysis |
| **Opus** | Reasoning phức tạp |
| **inherit** | Giữ model main conversation |

Thứ tự resolve model khi invoke:

1. `CLAUDE_CODE_SUBAGENT_MODEL` env
2. Per-invocation `model` parameter
3. Frontmatter `model`
4. Main conversation model

---

## Permission modes

| Mode | Hành vi |
|------|---------|
| `default` | Prompt permission chuẩn |
| `acceptEdits` | Auto-accept edit trong working directory |
| `auto` | Classifier review commands |
| `dontAsk` | Auto-deny prompts |
| `bypassPermissions` | Không prompt (nguy hiểm) |
| `plan` | Read-only exploration |

Parent `bypassPermissions` / `acceptEdits` **không thể** bị subagent override.

---

## MCP scoped cho subagent

```yaml
---
name: browser-tester
description: Tests features in a real browser using Playwright
mcpServers:
  - playwright:
      type: stdio
      command: npx
      args: ["-y", "@playwright/mcp@latest"]
  - github
---
```

**Pattern:** MCP chỉ subagent cần → **không** làm bẩn tool descriptions ở main conversation.

---

## Git worktree isolation

```yaml
isolation: worktree
```

Subagent nhận bản sao repo tạm — edit không ảnh hưởng checkout chính; cleanup tự động nếu không có thay đổi.

---

## Ví dụ subagent mẫu (best practices)

### Code reviewer (read-only)

- Tools: `Read, Grep, Glob, Bash` — **không** Edit/Write
- Output theo priority: Critical / Warnings / Suggestions
- `model: inherit` hoặc Sonnet

### Debugger (có sửa)

- Tools: `Read, Edit, Bash, Grep, Glob`
- Workflow: diagnose → minimal fix → verify
- Focus root cause, không symptom

### Database reader (hooks)

- Chỉ Bash + PreToolUse validate SELECT-only

---

## Anti-patterns thiết kế

| Anti-pattern | Vấn đề | Cách sửa |
|--------------|--------|----------|
| Description mơ hồ | Không trigger hoặc trigger sai | WHAT + WHEN cụ thể |
| Quá nhiều tools | Agent lang mang, rủi ro bảo mật | Allowlist tối thiểu |
| Prompt dài lặp CLAUDE.md | Token lãng phí | Trust CLAUDE.md ở main; restate rule quan trọng khi delegate |
| Không format output | Summary khó dùng | Structured sections |
| `bypassPermissions` mặc định | Rủi ro cao | Chỉ khi automation tin cậy |

---

## Giá trị cốt lõi — tóm tắt

> **Subagent hiệu quả = focused role + description trigger tốt + output có cấu trúc + tools tối thiểu + báo cáo obstacle rõ ràng.**

**Công thức thiết kế:**

```
Description (WHEN) → Claude delegate đúng
System prompt (HOW)  → Subagent làm đúng + báo cáo đúng format
tools / hooks        → Ràng buộc an toàn
model                → Cân bằng chất lượng / chi phí
```
