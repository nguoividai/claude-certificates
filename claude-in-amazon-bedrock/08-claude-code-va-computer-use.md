# Phần 8: Claude Code và Computer Use (Agents module)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Agents overview

Module **Agents** Bedrock course gom Claude Code, MCP, Computer Use — không tách “workflows” riêng như khóa API trực tiếp.

Agent = model + tools + environment loop cho task phức tạp (debug, QA UI, refactor).

---

## Claude Code setup

1. Cài CLI [Claude Code](https://code.claude.com/docs)  
2. Auth Anthropic (có thể dùng Bedrock backend tùy cấu hình org)  
3. Trong repo service AWS: mô tả task infrastructure-as-code  

**CLAUDE.md:** Ghi convention AWS (CDK layout, region, naming).

---

## Claude Code in action

Vòng lặp: đọc code → sửa → `cdk synth` / `pytest` → fix lỗi.

Khóa học demo automated development trên codebase thật — human review trước merge PR.

---

## Enhancements with MCP servers

Gắn MCP AWS (custom hoặc community):

- Read CloudWatch logs  
- Query cost explorer  
- Tạo ticket Jira  

Config `mcpServers` — agent gọi tool như native (phần 7).

---

## Parallelizing Claude Code

Chạy **nhiều instance** Claude Code song song trên feature branches khác nhau:

```
Terminal 1: feature/auth
Terminal 2: feature/billing
Terminal 3: refactor/shared-lib
```

Merge coordination vẫn cần human — tránh conflict trên cùng file.

---

## Automated debugging

Claude Code + test output + stack trace → propose patch → re-run tests.

Pattern mạnh cho **flaky test** và **regression sau upgrade dependency** trên dịch vụ Lambda.

---

## Computer Use

Claude điều khiển UI qua screenshot + actions (click, type):

```
Loop: screenshot → model → computer tool → environment
```

**How Computer Use works:**

- Viewport image base64  
- Tool trả coordinate + action  
- Sandbox hoặc VM isolated  

Use case khóa: smoke test console AWS (với account sandbox), form internal admin.

| Rủi ro | Mitigation |
|--------|------------|
| Click nhầm prod | Account sandbox only |
| UI thay đổi | Không thay Selenium CI core |

---

## Giá trị cốt lõi — tóm tắt

> **Claude Code + MCP = agent dev trên AWS codebase; Computer Use = agent GUI** — song song hóa dev, debug tự động, nhưng governance IAM và sandbox bắt buộc.
