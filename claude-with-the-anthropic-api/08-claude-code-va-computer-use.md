# Phần 8: Claude Code và Computer Use

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Anthropic apps trong ecosystem

Ngoài API trực tiếp, Anthropic cung cấp **ứng dụng agent** tích hợp sẵn tools:

| App | Môi trường | Mục tiêu |
|-----|------------|---------|
| **Claude Code** | Terminal / IDE | Phát triển phần mềm |
| **Computer Use** | Desktop/browser automation | Tương tác UI như người dùng |

Cả hai có thể mở rộng qua **MCP servers** (phần 7).

---

## Claude Code — setup

1. Cài CLI theo [Claude Code docs](https://code.claude.com/docs)
2. Xác thực Anthropic account / API
3. Trong repo project: `claude` khởi động session agent

**Context mặc định:** đọc file, grep, edit, bash (theo permission), git — tối ưu cho vòng lặp code.

---

## Claude Code in action

Workflow điển hình khóa học:

```
Mô tả task → Claude đọc codebase → lập plan → sửa file → chạy test → iterate
```

Khác chat API thuần:

- **Tool loop** sâu (Read, Edit, Bash)
- **CLAUDE.md** — project memory/instructions
- **Subagents / skills** — tách task lớn (khóa học khác Academy)

---

## Enhancements with MCP servers

Ví dụ cấu hình MCP trong Claude Code:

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

Agent gọi `create_issue`, `search_code` như native tools — không cần custom wrapper trong app.

---

## Computer Use

**Computer use** = Claude nhận screenshot + tọa độ UI, trả **actions** (click, type, scroll):

```
Screenshot → Model → tool: computer (action, coordinate, text)
→ Environment execute → New screenshot → ...
```

| Thành phần | Vai trò |
|------------|---------|
| Display / viewport | Ảnh màn hình base64 |
| Tool `computer` | click, type, key, scroll |
| Safety | Human confirm, allowlist domain |

Use case khóa học: QA web app, fill form, regression UI — **không** thay thế test automation ổn định cho CI nếu chưa có guardrail.

---

## Computer Use vs Claude Code

| | Claude Code | Computer Use |
|---|-------------|--------------|
| Input chính | Source files | Pixel UI |
| Độ ổn định | Cao cho code | Phụ thuộc UI/layout |
| Rủi ro | Shell/file | Click nhầm production |

---

## Giá trị cốt lõi — tóm tắt

> **Claude Code = agent dev trong repo; Computer Use = agent trên GUI** — cùng paradigm tool loop với API, nhưng environment và safety model khác nhau.

**Production tip:** API tự build khi cần kiểm soát; Claude Code/Computer Use khi tăng tốc dev nội bộ có human oversight.
