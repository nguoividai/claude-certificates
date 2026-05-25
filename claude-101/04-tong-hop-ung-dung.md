# Phần 4: Ghép lại tất cả (Putting together)

**Chứng chỉ:** Claude 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-101)

---

## Mục tiêu phần này

Phần **Putting together** không giới thiệu tính năng mới — mà **lắp ghép** Chat, Cowork, Code, Projects, Artifacts, Skills, connectors và Research thành **workflow end-to-end thực tế**. Khóa học thường dùng scenario xuyên suốt: một initiative (ví dụ launch sản phẩm, onboarding khách hàng, quarterly planning) đi qua nhiều giai đoạn.

---

## Framework STACK

| Chữ | Ý nghĩa | Thành phần khóa học |
|-----|---------|---------------------|
| **S** — Surface | Chọn mặt tiếp xúc đúng | Chat / Cowork / Code |
| **T** — Template | Ngữ cảnh tái sử dụng | Projects, Skills, global instructions |
| **A** — Artifacts | Deliverable có thể chỉnh | Documents, code, diagrams |
| **C** — Connect | Dữ liệu & hành động ngoài | Connectors, enterprise search |
| **K** — Knowledge check | Verify trước khi ship | Human review, citations |

---

## Scenario mẫu: Launch tính năng mới

### Giai đoạn 1 — Discovery (Chat + Research)

```text
Research mode: So sánh 3 đối thủ về tính năng X trong 12 tháng qua.
Output: Bảng feature parity + 5 insight cho positioning.
```

→ Lưu báo cáo vào **Project "Feature X Launch"** knowledge.

### Giai đoạn 2 — Planning (Chat + Project + Artifact)

- Chat trong project (có uploaded PRD draft + competitor report)
- Yêu cầu **Artifact**: timeline Gantt markdown, risk register

### Giai đoạn 3 — Execution collateral (Chat + Skills)

- Skill "Release notes format" — nhất quán mỗi sprint
- Skill "Support macro" — FAQ cho CS team

### Giai đoạn 4 — Cross-functional (Connectors)

- Connector Slack: draft announcement (#product-updates)
- Connector Google Docs: outline slide cho all-hands
- **Bạn approve** trước khi gửi/post

### Giai đoạn 5 — Engineering (Code mode)

- Chuyển sang Claude Code cho implementation detail
- CLAUDE.md / project context đã có spec từ bước 2

### Giai đoạn 6 — Cowork cho ops

- Cowork: tổ chức folder deliverables, rename file theo convention, tạo checklist launch

---

## Scenario mẫu: Knowledge worker hàng ngày

| Thời điểm | Workflow |
|----------|----------|
| **Sáng** | Chat trong Project "Today" — tóm tắt calendar + email priority (connector) |
| **Giữa ngày** | Artifact cho memo / slide; iterate 2–3 vòng |
| **Research task** | Research mode — báo cáo có nguồn |
| **Policy question** | Enterprise search — trích section chẳng hạn |
| **Cuối ngày** | Cowork — archive file, cập nhật task list |

---

## Ma trận chọn công cụ nhanh

| Nhu cầu | Công cụ ưu tiên |
|---------|-----------------|
| Viết / edit văn bản ngắn | Chat |
| Deliverable dài, có cấu trúc | Chat → Artifact |
| Ngữ cảnh lặp lại nhiều tuần | Project + knowledge |
| Quy trình checklist cố định | Skill |
| Thông tin nội bộ đã index | Enterprise search |
| Thông tin web cập nhật | Research mode |
| Sửa code trong repo | Code |
| Tác vụ file đa bước trên desktop | Cowork |
| Gửi email / tạo ticket | Connector (có confirm) |

---

## Anti-patterns cần tránh

| Anti-pattern | Hậu quả | Cách sửa |
|--------------|---------|----------|
| Một chat cho mọi chủ đề | Context nhiễu, câu trả lời lệch | Tách project / session |
| Paste lại cùng doc 10 lần | Mất thời gian, inconsistency | Upload vào project knowledge |
| Tin output Research 100% | Số liệu sai trong slide | Verify + citation |
| Bật mọi connector | Rủi ro leak / hành động ngoài ý | Scope tối thiểu |
| Không review trước khi gửi | Email/ticket sai | Human-in-the-loop |

---

## Checklist "production ready" cá nhân

- [ ] Global instructions đã set (tone, language preference)
- [ ] ≥1 Project cho công việc recurring chính
- [ ] Biết khi nào Artifact vs plain chat
- [ ] Connector cần thiết đã OAuth; không cần thì tắt
- [ ] Hiểu giới hạn enterprise search / Research theo gói org
- [ ] Workflow chuyển Chat → Code khi sang implementation

---

## Giá trị cốt lõi — tóm tắt

> **Putting together = orchestration:** không phải dùng mọi tính năng m/d mỗi task, mà **routing đúng** surface + context + nguồn tri thức cho từng giai đoạn công việc.

```
Initiative
  → Project (context bền)
  → Chat/Research (think)
  → Artifact (deliver)
  → Connectors/Cowork/Code (act)
  → Human verify (trust)
```
