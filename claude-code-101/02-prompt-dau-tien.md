# Phần 2: Prompt đầu tiên (Your first prompt)

**Chứng chỉ:** Claude Code 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-101)

---

## Chuẩn bị session

Trước prompt đầu tiên:

1. `cd` vào **root repo** (nơi có `.git`)
2. Đảm bảo branch sạch hoặc biết trạng thái dirty (`git status`)
3. (Tùy chọn) Tạo `CLAUDE.md` một đoạn: stack, lệnh test, convention

---

## Prompt khám phá an toàn

Prompt đầu tiên nên **read-only** — quen agent loop mà không sửa code:

```text
Explore cấu trúc repo này. Tóm tắt:
- Tech stack chính
- Entry point ứng dụng
- Cách chạy test
Không sửa file nào.
```

**Kỳ vọng:** Claude dùng Glob/Read/Grep, có thể `package.json`, `README`, v.v.

---

## Prompt có mục tiêu rõ (small change)

Sau khi quen, thử task nhỏ có phạm vi:

```text
Thêm unit test cho hàm formatCurrency trong src/utils/money.ts.
Chạy test liên quan và báo pass/fail.
Không refactor ngoài phạm vi.
```

### Cấu trúc prompt hiệu quả

| Thành phần | Ví dụ |
|------------|-------|
| **Goal** | "Fix bug #142: null pointer when user missing email" |
| **Scope** | "Chỉ sửa src/auth/validate.ts và test tương ứng" |
| **Constraints** | "Giữ API public không đổi" |
| **Verification** | "Chạy npm test -- auth" |
| **Non-goals** | "Không thêm dependency mới" |

---

## Quy trình explore → plan → code → commit

Khóa học nhấn mạnh **không nhảy thẳng vào code** cho task không t trivial:

### Bước 1 — Explore

```text
Explore codebase để tìm nơi xử lý retry HTTP.
Liệt kê file và function liên quan. Chưa sửa gì.
```

### Bước 2 — Plan

```text
Đề xuất plan ngắn để thêm exponential backoff cho client API.
Liệt kê file sẽ đụng và rủi ro. Chờ tôi approve trước khi code.
```

### Bước 3 — Code

```text
Implement plan đã approve. Chạy test package api-client.
```

### Bước 4 — Commit

```text
Tóm tắt thay đổi, đề xuất commit message conventional commits.
Hỏi trước khi git commit.
```

**Lợi ích:** Giảm diff lan man, dễ review, align với team workflow.

---

## Làm việc với file cụ thể

Dùng `@` để pin context:

```text
@src/components/LoginForm.tsx
Review component này về accessibility (labels, keyboard, aria).
```

Hoặc drag file vào terminal (tùy client).

---

## Permission trong prompt đầu tiên

- Lần đầu **Bash** / **Edit** → đọc kỹ dialog
- **Deny** nếu lệnh không liên qu task
- **Allow** read-only commands (`git status`, `npm test`) hợp lý cho session

---

## Lỗi thường gặp — prompt đầu tiên

| Lỗi | Cách sửa |
|-----|----------|
| "Fix bug" không mô tả | Mô tả expected vs actual + repro steps |
| Task quá lớn một shot | Chia explore / plan / implement |
| Không yêu cầu chạy test | Luôn thêm verification command |
| Session cũ đầy context | `/clear` trước task mới |

---

## Giá trị cốt lõi — tóm tắt

> **Prompt đầu tiên thành công = scope nhỏ + explore trước + verification rõ** — thói quen này quan trọng hơn mọi trick prompt nâng cao.

**Template copy-paste:**

```text
1. Explore [area] — read only, list files/functions
2. Plan — files to change, risks — wait for approval
3. Implement — run [test command]
4. Summarize — suggest commit message, ask before commit
```
