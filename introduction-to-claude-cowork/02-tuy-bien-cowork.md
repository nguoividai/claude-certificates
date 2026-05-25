# Phần 2: Tùy biến Cowork (Make yours)

**Chứng chỉ:** Introduction to Claude Cowork  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-claude-cowork)

---

## Global instructions — hướng dẫn toàn cục

**Global instructions** áp dụng cho **mọi** tương tác Claude (Chat, Cowork, tùy cấu hình) — định hình personality, ngôn ngữ, quy tắc mặc định.

### Nên đặt trong global instructions

| Loại | Ví dụ |
|------|-------|
| **Ngôn ngữ** | "Trả lời tiếng Việt trừ khi tôi yêu cầu English" |
| **Tone** | "Ngắn gọn, bullet-first, tránh fluff" |
| **Safety** | "Không xóa file; hỏi trước khi ghi đè" |
| **Format** | "Ngày tháng dd/mm/yyyy" |

### Không nên đặt

- Chi tiết một project cụ thể → **Project**
- Quy trình 15 bước deploy → **Skill**
- Secrets, internal URLs có token

---

## Projects — ngữ cảnh theo initiative

**Project** gom conversation + **project knowledge** + instructions riêng.

### Setup Project cho Cowork

1. Tạo project theo initiative ("Client Acme", "Board prep Q2")
2. Upload template, brand guide, data mẫu
3. Project instructions: audience, output folder convention

```text
Project instruction ví dụ:
Mọi báo cáo Cowork lưu vào ~/Work/Acme/outputs/.
Dùng template từ uploaded brand-guide.pdf cho heading style.
```

### Cowork + Project workflow

```
Mở Project → Cowork task trong project context
    → Claude có sẵn knowledge, không paste lại
    → Output nhất quán theo template team
```

---

## Skills — quy trình tái sử dụng

Trong Cowork/Desktop, **Skills** đóng gói workflow lặp:

- Weekly report structure
- Invoice processing checklist
- Research brief format

| Skill trigger | Ví dụ |
|---------------|-------|
| Tự động | Description khớp "tóm tắt expense CSV" |
| Thủ công | Gõ `/weekly-report` |

**Progressive disclosure:** metadata skill luôn visible; body chỉ load khi invoke — tiết kiệm context.

Khóa Agent Skills (Claude Code) đi sâu kỹ thuật `SKILL.md`; trên Cowork, focus vào **mô tả trigger WHAT + WHEN**.

---

## Plugins — mở rộng Cowork

**Plugins** bundle:

- Connectors (Drive, Slack, …)
- Skills có sẵn
- Slash commands / workflows

### Cài plugin

1. Browse catalog (trong app / marketplace tổ chức)
2. Review **permissions** plugin yêu cầu
3. Enable và test task nhỏ
4. Rollout team sau khi validate (Phần 4)

### Khi nào plugin vs skill tự viết?

| Plugin | Skill tự viết |
|--------|---------------|
| Connector phổ biến đã packaged | Quy trình nội bộ độc quyền |
| Nhanh time-to-value | Cần kiểm soát chi tiết từng bước |
| Trust vendor / Anthropic curated | Không có plugin tương đương |

---

## Stack tùy biến Cowork

```
Global instructions     → personality & rules mọi nơi
        ↓
Projects                → context initiative + knowledge
        ↓
Skills                  → repeatable workflows
        ↓
Plugins                 → connectors + packaged capabilities
        ↓
Cowork task prompt      → outcome cụ thể session
```

---

## Mẹo thực hành

- **Global ngắn** — <30 dòng rules thực sự cần mọi lúc
- **Project = một khách hàng / một initiative** — tránh mega-project
- **Skill description** viết ngôi thứ ba + từ khóa trigger
- **Plugin tối thiểu** — mỗi connector = thêm attack surface

---

## Giá trị cốt lõi — tóm tắt

> **Make yours = xây "hệ điều hành cá nhân" cho Cowork:** global cho defaults, project cho context, skills cho quy trình, plugins cho kết nối thế giới bên ngoài.

**Checklist:**

- [ ] Global instructions đã set
- [ ] ≥1 Project với knowledge files
- [ ] ≥1 Skill hoặc plugin cho workflow lặp nhất
- [ ] Test Cowork task trong project context
