# Phần 2: Tạo Skill đầu tiên (Creating your first skill)

**Chứng chỉ:** Introduction to Agent Skills  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-agent-skills)

---

## Quy trình 4 bước

### Bước 1 — Tạo thư mục skill

```bash
mkdir -p ~/.claude/skills/summarize-changes
```

Personal skill (`~/.claude/skills/`) dùng được trên mọi project.

### Bước 2 — Viết SKILL.md

Mỗi `SKILL.md` gồm **hai phần**:

1. **YAML frontmatter** (giữa `---`) — metadata, khi nào dùng
2. **Markdown body** — hướng dẫn Claude thực hiện

**Ví dụ tối thiểu:**

```yaml
---
description: Tóm tắt thay đổi chưa commit và cảnh báo rủi ro. Dùng khi hỏi "đã thay đổi gì", cần commit message, hoặc review diff.
---

## Thay đổi hiện tại

!`git diff HEAD`

## Hướng dẫn

Tóm tắt thay đổi trên trong 2–3 bullet, liệt kê rủi ro (thiếu xử lý lỗi, hardcode, test cần cập nhật). Nếu diff rỗng, báo không có thay đổi chưa commit.
```

- **Tên thư mục** → lệnh `/summarize-changes`
- **`description`** → Claude quyết định có tự load hay không
- **`!`git diff HEAD``** → dynamic context injection (chạy lệnh trước, chèn output vào prompt)

### Bước 3 — Kiểm thử

Hai cách test:

```text
# Tự động — câu khớp description
What did I change?

# Thủ công — gọi trực tiếp
/summarize-changes
```

### Bước 4 — Lặp và tinh chỉnh

- Mô tả chưa khớp → bổ sung từ khóa trigger
- Output chưa đúng → làm rõ hướng dẫn trong body
- Quá dài → tách sang file reference

---

## Viết description hiệu quả

`description` là **yếu tố quan trọng nhất** để skill được kích hoạt đúng lúc.

### Nguyên tắc

| Nguyên tắc | Ví dụ tốt | Ví dụ tránh |
|------------|-----------|-------------|
| **Ngôi thứ ba** | "Xử lý file PDF, trích xuất bảng" | "Tôi có thể giúp bạn..." |
| **WHAT + WHEN** | "Review PR theo chuẩn team. Dùng khi review pull request." | "Giúp review code" |
| **Từ khóa trigger** | "PDF, forms, document extraction" | Mô tả mơ hồ |

### Giới hạn kỹ thuật

- `name`: tối đa 64 ký tự, chữ thường, số, dấu gạch ngang
- `description`: tối đa 1024 ký tự; phần listing có thể cắt ở **1.536 ký tự** (description + when_to_use)

---

## Metadata bắt buộc / khuyến nghị

| Trường | Bắt buộc | Mục đích |
|--------|----------|----------|
| `name` | Không (mặc định = tên thư mục) | Định danh hiển thị |
| `description` | **Khuyến nghị mạnh** | Trigger tự động + discovery |

---

## Nguyên tắc viết nội dung body

1. **Ngắn gọn** — Agent đã thông minh; chỉ thêm kiến thức agent chưa có
2. **Dưới 500 dòng** — Chi tiết đưa sang file phụ
3. **Hành động, không giải thích dài** — Mỗi dòng trong body = chi phí token lặp lại sau khi load
4. **Một cấp reference** — Link trực tiếp từ SKILL.md sang file phụ, tránh lồng sâu

---

## Giá trị cốt lõi — tóm tắt

> **Skill đầu tiên chứng minh mô hình "dạy một lần":** một file markdown + mô tả trigger tốt = quy trình tái sử dụng, có thể test ngay bằng chat tự nhiên hoặc `/tên-skill`.

**Checklist hoàn thành phần này:**

- [ ] Tạo thư mục skill đúng vị trí (personal/project)
- [ ] Viết frontmatter với `description` WHAT + WHEN
- [ ] Body ngắn, có thể dùng dynamic context (`!`command``)
- [ ] Test cả auto-invoke và manual `/skill-name`
- [ ] SKILL.md dưới 500 dòng
