# Phần 4: Sử dụng Subagents hiệu quả (Using subagents effectively)

**Chứng chỉ:** Introduction to Subagents  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-subagents)

---

## Khi nào dùng subagents (và khi nào không)

### Dùng subagents khi

| Tình huống | Ví dụ |
|------------|-------|
| Output verbose không cần ở main chat | Chạy full test suite, chỉ cần danh sách test fail |
| Cần giới hạn tools/permissions | Reviewer read-only, DB reader SELECT-only |
| Task tự chứa, trả summary | "Research auth module và tóm tắt architecture" |
| Parallel research độc lập | 3 subagent research auth, DB, API song song |
| Chi phí — route sang Haiku | Explore codebase |

### Không dùng subagents khi

| Tình huống | Thay bằng |
|------------|-----------|
| Cần back-and-forth liên tục | Main conversation |
| Planning → implement → test chia sẻ context | Main conversation |
| Thay đổi nhỏ, targeted | Main conversation |
| Latency quan trọng, context đã có sẵn | Main conversation hoặc `/btw` |
| Cần nested delegation | Chain từ main hoặc Skills |

### So với Skills

| | Subagents | Skills |
|---|-----------|--------|
| Context | Riêng biệt | Main (trừ `context: fork`) |
| Phù hợp | Exploration verbose, isolation | Reusable prompts/workflows inline |
| Nested | Không spawn subagent | `context: fork` chạy trong subagent |

---

## Cách invoke subagents

### 1. Automatic delegation

Claude tự delegate dựa trên:

- Task description trong request
- `description` field của subagent
- Context hiện tại

**Mẹo:** Thêm "use proactively" trong description.

```text
What are the failing tests?
```
→ Claude có thể delegate Explore hoặc test-runner agent.

### 2. Natural language

```text
Use the test-runner subagent to fix failing tests
Have the code-reviewer subagent look at my recent changes
```

Claude quyết định có delegate hay không.

### 3. @-mention (đảm bảo chạy)

```text
@"code-reviewer (agent)" look at the auth changes
```

- **Đảm bảo** subagent đó chạy
- Full message vẫn đến Claude — Claude viết task prompt cho subagent
- Plugin agents: `@agent-my-plugin:code-reviewer`

### 4. Session-wide (`--agent`)

```bash
claude --agent code-reviewer
```

Toàn session dùng system prompt + tools + model của subagent đó.

Project default:

```json
{
  "agent": "code-reviewer"
}
```

---

## Foreground vs Background

| Mode | Hành vi |
|------|---------|
| **Foreground** | Block main chat đến khi xong; permission prompts qua bạn |
| **Background** | Chạy song song; auto-deny prompts; Ctrl+B để background task |

- Claude quyết định foreground/background theo task
- Yêu cầu: "run this in the background"
- `background: true` trong frontmatter → luôn background
- Fork mode: mọi spawn chạy background

Nếu background fail vì thiếu permission → retry foreground.

---

## Patterns sử dụng hiệu quả

### Isolate high-volume operations

```text
Use a subagent to run the test suite and report only the failing
tests with their error messages
```

Log/output verbose ở subagent → main chỉ nhận summary.

### Parallel research

```text
Research the authentication, database, and API modules in parallel
using separate subagents
```

**Lưu ý:** Nhiều subagent trả detailed results → vẫn tốn main context khi synthesize. Task lớn hơn → cân nhắc [agent teams](https://code.claude.com/docs/en/agent-teams).

### Chain subagents

```text
Use the code-reviewer subagent to find performance issues,
then use the optimizer subagent to fix them
```

Mỗi agent hoàn thành → Claude truyền context relevant sang agent tiếp theo (từ **main**, không nested).

---

## Quản lý context subagent

### Explore / Plan đặc biệt

- **Bỏ qua** CLAUDE.md và git status → research nhanh, rẻ
- Main conversation đọc kết quả **với** CLAUDE.md đầy đủ
- Rule quan trọng (vd. "ignore vendor/") → **nhắc lại** khi delegate nếu subagent cần biết

### Resume subagent

Mỗi invoke = instance mới. Để tiếp tục:

```text
Continue that code review and now analyze the authorization logic
```

- Retain full history (tool calls, results, reasoning)
- Transcript: `~/.claude/projects/.../subagents/agent-{id}.jsonl`
- Agent teams: `SendMessage` với agent ID

### Auto-compaction

Subagent compact ~95% capacity (điều chỉnh `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`). Transcript subagent **tách** khỏi main compaction.

---

## Fork mode (experimental)

Bật: `CLAUDE_CODE_FORK_SUBAGENT=1` (v2.1.117+)

| | Fork | Named subagent |
|---|------|----------------|
| Context | **Kế thừa** full conversation | Fresh + delegation prompt |
| System prompt/tools | Giống main session | Từ definition file |
| Model | Giống main | Từ `model` field |
| Cache | Shared với parent | Riêng |

```text
/fork draft unit tests for the parser changes so far
```

- Fork chạy background, panel dưới prompt
- Tool calls fork **không** vào main history — chỉ kết quả cuối
- Fork **không** spawn fork thêm

**Dùng khi:** Named subagent cần quá nhiều background; thử nhiều hướng song song từ cùng điểm.

---

## Disable / kiểm soát subagents

```json
{
  "permissions": {
    "deny": ["Agent(Explore)", "Agent(my-custom-agent)"]
  }
}
```

```bash
claude --disallowedTools "Agent(Explore)"
```

---

## Anti-patterns sử dụng

| Anti-pattern | Hậu quả | Cách tránh |
|--------------|---------|------------|
| Delegate mọi task nhỏ | Latency, mất context đã có | Giữ ở main conversation |
| Quá nhiều parallel subagents | Main context tràn khi merge | Giới hạn parallelism; dùng agent teams |
| Không đọc summary | Miss critical issues | Yêu cầu structured output |
| Expect nested subagents | Fail silently / không spawn | Chain từ main |
| Fork cho task đơn giản | Overhead không cần | Named subagent hoặc main |

---

## Ma trận quyết định nhanh

```
Output lớn / verbose?          → Subagent
Cần hạn chế tools?             → Subagent
Task độc lập + summary?        → Subagent
Back-and-forth liên tục?       → Main conversation
Reusable prompt inline?        → Skill
Nhiều session song song?       → Background agents / agent teams
Cần full chat history?         → Fork (experimental)
```

---

## Giá trị cốt lõi — tóm tắt

> **Sử dụng subagents hiệu quả = biết khi delegate, chọn cách invoke phù hợp, và thiết kế workflow để main context chỉ nhận phần actionable.**

**Mindset vận hành:**

```
Delegate = trade latency + isolation  →  gain clean context + constraints
Không phải silver bullet — đúng task, đúng lúc, đúng format output
Kết hợp Skills (knowledge) + Subagents (execution isolation) + MCP (data)
```
