# Phần 1: Claude Code là gì? (What is Claude Code)

**Chứng chỉ:** Claude Code 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-101)

---

## Định nghĩa

**Claude Code** là trợ lý **agentic** chạy trong terminal (và tích hợp IDE) — không chỉ gợi ý snippet mà **đọc codebase, chạy lệnh shell, sửa file, và lặp** cho đến khi hoàn thành task bạn giao. Bạn giám sát qua hội thoại và **permission prompts**.

Khác với chat web thuần:

| Chat web | Claude Code |
|----------|-------------|
| Không thấy repo local | Đọc/ghi file trong workspace |
| Không chạy lệnh | Bash, test, git, package manager |
| Copy-paste thủ công | Agent apply diff trực tiếp |
| Context do bạn paste | Tự explore bằng Read/Grep/Glob |

---

## Agentic loop — vòng lặp agent

Đây là trái tim của Claude Code:

```
User prompt
    ↓
Claude suy nghĩ + lập kế hoạch
    ↓
Gọi tool (Read, Edit, Bash, …)
    ↓
Quan sát kết quả
    ↓
Lặp hoặc trả lời user
```

**Implication cho developer:**

- Agent có thể **tự sửa sai** nếu test fail — nhưng cần test/lint rõ trong repo
- Agent có thể **đi lệch** nếu prompt mơ hồ — "explore trước, code sau"
- Bạn có thể **interrupt** (Esc) hoặc từ chối permission

---

## Context window

**Context window** là lượng token Claude "nhớ" trong một session — gồm:

- System instructions, CLAUDE.md
- Lịch sử chat
- Nội dung file đã đọc
- Output lệnh shell
- Tool definitions

### Tại sao quan trọng?

| Hiện tượng | Nguyên nhân thường gặp |
|------------|------------------------|
| Quên yêu cầu đầu session | Context đầy, phần cũ bị compact/roll off |
| Chậm / tốn credit | Đọc file lớn không cần thiết |
| Confuse giữa nhiều task | Một session làm quá nhiều việc |

**Quản lý (xem Phần 3):** `/compact`, `/clear`, `/context`, `@file` có chọn lọc.

---

## Tools — công cụ agent

Claude Code gọi **tools** thay vì chỉ in text:

| Tool (ví dụ) | Chức năng |
|----------------|-----------|
| **Read** | Đọc file |
| **Edit / Write** | Sửa hoặc tạo file |
| **Bash** | Chạy lệnh shell |
| **Grep / Glob** | Tìm pattern / file |
| **Task** | Delegate subagent |
| **WebFetch** | Lấy URL (khi bật) |

Tools mở rộng qua **MCP servers** (Phần 4).

---

## Permissions — mô hình quyền

Mỗi hành động có thể **side effect** đều hỏi hoặc tuân policy:

| Mức | Hành vi |
|-----|---------|
| **Ask** | Hỏi từng lần (mặc định an toàn) |
| **Allow session** | Cho phép loại action trong session |
| **Allow always** | Lưu rule (cẩn thận với Bash rộng) |
| **Deny** | Chặn action |

### Nguyên tắc an toàn

- **Deny** lệnh destructive không rõ (`rm -rf`, force push) trừ khi bạn chủ đích
- Review **Edit** diff trước approve — đặc biệt file config, auth
- Team repo: dùng **hooks** và CI (khóa nâng cao — Claude Code in Action)

---

## Cài đặt (Install)

Luồng cơ bản (chi tiết theo doc chính thức tại thời điểm bạn học):

1. Cài CLI theo hướng dẫn [Quickstart](https://code.claude.com/docs/en/quickstart)
2. Authenticate (Anthropic API / Claude Pro / Team tùy gói)
3. `cd` vào repo project
4. Chạy `claude` (hoặc lệnh tương đương theo phiên bản)
5. (Khuyến nghị) Thêm `CLAUDE.md` mô tả repo

**Kiểm tra setup:**

```bash
claude --version
# Trong repo:
claude "Liệt kê cấu trúc thư mục src/ top-level"
```

---

## Claude Code trong stack dev

```
IDE / Terminal  ←→  Claude Code session
        ↓
   Git repo + tests + CI
        ↓
   CLAUDE.md + skills + MCP
```

---

## Giá trị cốt lõi — tóm tắt

> **Claude Code = agent có tay chân trong repo:** hiểu agentic loop, context hữu hạn, tools và permissions là nền tảng trước prompt đầu tiên.

**Công thức nhớ:**

```
Agentic loop = plan → tool → observe → repeat
Context = tài nguyên scarce → quản lý chủ động
Permissions = human-in-the-loop mặc định
```
