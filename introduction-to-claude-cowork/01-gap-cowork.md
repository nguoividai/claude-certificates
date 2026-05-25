# Phần 1: Gặp Cowork (Meet Cowork)

**Chứng chỉ:** Introduction to Claude Cowork  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-claude-cowork)

---

## Cowork là gì?

**Claude Cowork** là chế độ **agent trên Claude Desktop** — Claude không chỉ trả lời trong chat mà **thực hiện chuỗi bước** trên máy bạn: đọc/ghi file trong phạm vi được phép, tổ chức thư mục, tạo tài liệu, duyệt web (khi bật), v.v. — với **sự giám sát và xác nhận** của bạn.

### Cowork vs Chat

| Chat | Cowork |
|------|--------|
| Hội thoại, soạn thảo, phân tích | **Thực thi** task đa bước |
| Bạn copy output thủ công | Agent tạo/sửa file trực tiếp |
| Phù hợp Q&A, draft nhanh | Phù hợp "hoàn thành việc này giúp tôi" |

### Cowork vs Code

| Cowork | Code (Claude Code) |
|--------|-------------------|
| Desktop, task đa dạng (file, web, docs) | Terminal/IDE, **tập trung repo & dev** |
| Người dùng knowledge worker | Developer workflow git/test |

---

## Cowork task loop — vòng lặp tác vụ

```
Bạn mô tả outcome mong muốn
        ↓
Cowork lập kế hoạch các bước
        ↓
Thực hiện từng bước (file, app, browser…)
        ↓
Báo cáo tiến độ / xin confirm khi cần
        ↓
Hoàn thành hoặc iterate theo feedback
```

### Ví dụ task phù hợp Cowork

- "Tổ chức folder Downloads: ảnh vào Photos, PDF vào Documents"
- "Tạo bảng tính tóm tắt expense từ các file CSV trong folder X"
- "Soạn slide outline từ notes trong file meeting.md và lưu vào Desktop/Reports"
- "Research competitor pricing và lưu báo cáo markdown"

### Ví dụ **không** ưu tiên Cowork

- Debug production codebase phức tạp → **Code**
- Câu hỏi ngắn không cần thao tác file → **Chat**

---

## Bắt đầu task Cowork hiệu quả

### Cấu trúc prompt outcome-based

```text
Outcome: Folder ~/Projects/Q1-Report chứa 3 file:
- summary.md (executive summary, tiếng Việt)
- data.csv (tổng hợp từ ~/Downloads/sales-*.csv)
- chart-notes.md (mô tả biểu đồ cần vẽ sau)

Constraints:
- Không xóa file gốc trong Downloads
- Hỏi tôi trước khi ghi đè file đã tồn tại

Bước đầu: liệt kê file sales-*.csv bạn tìm thấy, chờ confirm.
```

| Thành phần | Vai trò |
|------------|---------|
| **Outcome** | Định nghĩa "xong" là gì |
| **Constraints** | Ranh giới an toàn |
| **Checkpoint** | Điểm dừng chờ approve |

---

## Quyền truy cập và giám sát

Cowork cần quyền truy cập **file system** (và có thể app khác) — bạn cấp phạm vi folder:

- **Chỉ folder task** — an toàn hơn toàn máy
- **Review từng hành động nhạy cảm** — xóa, ghi đè, gửi email
- **Interrupt** khi agent đi lệch hướng

---

## Khi nào chuyển sang Chat hoặc Code?

```
Cần brainstorm / chỉnh văn bản ngắn     → Chat
Cần deliverable file + nhiều bước       → Cowork
Cần sửa repo, test, git                 → Code
```

---

## Giá trị cốt lõi — tóm tắt

> **Cowork = agent desktop cho knowledge work** — task loop rõ outcome, checkpoint và phạm vi folder là ba trụ cột an toàn + hiệu quả.

**Công thức nhớ:**

```
Cowork prompt = Outcome + Constraints + Checkpoint đầu tiên
Task loop = plan → act → report → (confirm) → done
```
