# Phần 1: Skills là gì? (What are skills?)

**Chứng chỉ:** Introduction to Agent Skills  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-agent-skills)

---

## Định nghĩa cốt lõi

**Agent Skill** là một **thư mục chứa hướng dẫn markdown** mở rộng khả năng của agent bằng kiến thức chuyên biệt. Mỗi skill bắt buộc có file `SKILL.md` — gồm metadata (YAML frontmatter) và nội dung hướng dẫn chính.

Skills tuân theo **[Agent Skills open standard](https://agentskills.io/)** — định dạng chuẩn hóa hoạt động trên nhiều sản phẩm agent tương thích, không chỉ Claude Code.

---

## Cách Skills hoạt động

### Progressive disclosure (tiết lộ dần)

Đây là cơ chế quan trọng nhất:

1. **Lúc khởi động:** Agent chỉ nạp **tên + mô tả** của mỗi skill vào context
2. **Khi yêu cầu khớp mô tả:** Agent mới tải **toàn bộ nội dung** `SKILL.md`
3. **Khi cần thêm:** Agent mới đọc file phụ (reference, template, script)

→ Skill dài không tốn token cho đến khi thực sự được dùng.

### Hai cách kích hoạt

| Cách | Mô tả |
|------|-------|
| **Tự động (model-invoked)** | Claude phát hiện yêu cầu khớp `description` và tự load skill |
| **Thủ công (user-invoked)** | Bạn gõ `/docs `/ten-skill` hoặc skill được cấu hình chỉ gọi thủ công |

---

## Cấu trúc thư mục cơ bản

```
my-skill/
├── SKILL.md           # Bắt buộc — hướng dẫn chính
├── reference.md       # Tùy chọn — tài liệu chi tiết
├── examples.md        # Tùy chọn — ví dụ đầu ra
└── scripts/           # Tùy chọn — script thực thi
    └── validate.py
```

---

## Vị trí lưu trữ

| Phạm vi | Đường dẫn | Ai dùng được |
|---------|-----------|--------------|
| **Personal** | `~/.claude/skills/<tên-skill>/SKILL.md` | Mọi project của bạn |
| **Project** | `.claude/skills/<tên-skill>/SKILL.md` | Mọi người trong repo |
| **Plugin** | `<plugin>/skills/<tên-skill>/SKILL.md` | Nơi plugin được bật |
| **Enterprise** | Managed settings | Toàn tổ chức |

Thứ tự ưu tiên khi trùng tên: **Enterprise > Personal > Project**. Plugin dùng namespace `plugin-name:skill-name`.

---

## Khi nào nên tạo Skill?

Tạo skill khi bạn:

- **Lặp lại** cùng checklist, quy trình nhiều bước trong chat
- Có đoạn trong `CLAUDE.md` đã phình thành **quy trình** thay vì **sự thật tĩnh**
- Cần **tài liệu tham khảo dài** nhưng không muốn luôn chiếm context

**Khác biệt với CLAUDE.md:** Nội dung CLAUDE.md luôn nạp vào session; body của skill chỉ load khi được invoke.

---

## Giá trị cốt lõi — tóm tắt

> **Skills biến agent đa năng thành chuyên gia theo nhu cầu** — kiến thức được đóng gói, khám phá tự động, và chỉ tiêu tốn context khi thực sự cần.

**Công thức nhớ nhanh:**

```
Skill = SKILL.md + (tùy chọn) scripts/references/assets
Kích hoạt = description khớp yêu cầu HOẶC /tên-skill
Hiệu quả = progressive disclosure + mô tả trigger rõ ràng
```
