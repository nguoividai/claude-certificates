# Phần 2: Tổ chức công việc (Organizing work)

**Chứng chỉ:** Claude 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-101)

---

## Vì sao cần tổ chức?

Khi chỉ chat rời rạc, bạn phải **lặp lại ngữ cảnh** mỗi session: brand voice, template, tài liệu tham chiếu, quy trình team. Phần này dạy cách gom kiến thức vào **Projects**, tạo **Artifacts** tái sử dụng, và dùng **Skills** cho quy trình lặp lại.

---

## Projects — không gian làm việc theo chủ đề

**Project** là container gom:

- Cuộc hội thoại liên quan cùng một initiative
- **Project knowledge** — file PDF, doc, snippet bạn upload làm ngữ cảnh cố định
- Custom instructions riêng cho project (tone, audience, quy tắc)

### Khi nào tạo Project?

| Tình huống | Ví dụ Project |
|------------|---------------|
| Initiative dài hạn | "Q3 Product Launch", "Onboarding docs 2026" |
| Client / account riêng | "Acme Corp — support playbook" |
| Domain chuyên sâu | "HR policy assistant", "API design standards" |

### Thực hành hiệu quả

1. **Đặt tên và mô tả rõ** — team biết project này dùng cho gì
2. **Upload knowledge một lần** — style guide, FAQ, spec thay vì paste lại mỗi chat
3. **Project instructions ngắn, actionable** — "Luôn trích dẫn section trong uploaded doc khi trả lời policy"
4. **Tách project theo ranh giới** — tránh một project quá rộng (mất focus context)

---

## Artifacts — đầu ra sống, có thể chỉnh sửa

**Artifact** là panel bên cạnh chat chứa nội dung Claude tạo ra — code, document, diagram, spreadsheet preview — **chỉnh sửa trực tiếp** hoặc copy/export.

### Loại Artifact phổ biến

| Loại | Use case |
|------|----------|
| **Document / Markdown** | Báo cáo, memo, blog draft |
| **Code** | Script, component, SQL query |
| **SVG / diagram** | Flowchart, wireframe đơn giản |
| **React component** | Prototype UI tương tác (tùy model) |

### Workflow với Artifacts

```
Chat: yêu cầu draft
    ↓
Artifact xuất hiện bên phải
    ↓
Bạn edit inline hoặc yêu cầu "cập nhật section 2"
    ↓
Copy / download / paste vào tool khác
```

**Mẹo:** Yêu cầu Claude "tạo artifact" hoặc "xuất bảng trong artifact" khi cần đầu ra dài, có cấu trúc — dễ review hơn wall of text trong chat.

---

## Skills — quy trình đóng gói

**Skills** (trong hệ sinh thái Claude) là hướng dẫn markdown tái sử dụng — Claude tự áp dụng khi task khớp mô tả, hoặc bạn gọi thủ công.

### Skills vs Project instructions

| | Project instructions | Skills |
|---|---------------------|--------|
| **Phạm vi** | Một project | Cá nhân / team / plugin |
| **Nội dung** | Tone, facts, constraints tĩnh | Quy trình nhiều bước, checklist |
| **Kích hoạt** | Luôn trong project | Progressive — load khi cần |

**Ví dụ skill phù hợp:** "Weekly status report format", "Security review checklist", "Brand copy QA steps"

Khóa **Introduction to Agent Skills** đi sâu kỹ thuật Skills trong Claude Code; ở Claude 101, điểm mấu chốt là **đừng lặp lại cùng quy trình trong chat** — đóng gói thành skill hoặc project knowledge.

---

## Tổ chức theo layer

```
Layer 1 — Account / Global
    Global instructions (tone chung, preferences)
Layer 2 — Project
    Knowledge files + project-specific rules
Layer 3 — Conversation
    Task cụ thể trong session
Layer 4 — Artifact / Output
    Deliverable có thể export
```

---

## Mẹo thực hành

- **Một project = một mục tiêu rõ** — tránh "Everything work"
- **Version knowledge** — đặt tên file có ngày (`policy-v2026-03.pdf`)
- **Artifact cho deliverable, chat cho thảo luận** — tách thinking vs output
- **Review project knowledge định kỳ** — doc cũ → câu trả lời sai

---

## Giá trị cốt lõi — tóm tắt

> **Tổ chức công việc = giảm ma sát ngữ cảnh:** Projects giữ tri thức, Artifacts giữ deliverable, Skills giữ quy trình — bạn tập trung quyết định thay vì setup lặp lại.

**Checklist sau phần này:**

- [ ] Tạo ít nhất một Project với knowledge + instructions
- [ ] Tạo một Artifact và iterate ít nhất 2 vòng
- [ ] Xác định một quy trình lặp lại có thể chuyển thành Skill
