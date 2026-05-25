# Phần 3: Mở rộng phạm vi (Expanding reach)

**Chứng chỉ:** Claude 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-101)

---

## Từ chat đơn lẻ đến hệ sinh thái

Phần trước tập trung tổ chức nội bộ (Projects, Artifacts, Skills). Phần này mở rộng Claude ra **công cụ và nguồn tri thức bên ngoài** — connectors, enterprise search, Research mode — để trả lời dựa trên dữ liệu thực của tổ chức và web.

---

## Connecting tools (Connectors & integrations)

**Connectors** cho phép Claude (với sự cho phép của bạn) tương tác dịch vụ bên third-party:

| Loại tích hợp | Ví dụ | Lợi ích |
|---------------|-------|---------|
| **Productivity** | Google Drive, Gmail, Calendar | Soạn email, tìm file, lên lịch |
| **Dev / PM** | GitHub, Linear, Jira | Issue, PR context trong chat |
| **Data** | Notion, Slack | Tra cứu wiki, tóm tắt channel |
| **Custom** | MCP servers (nâng cao) | Hệ thống nội bộ |

### Quy trình kết nối an toàn

1. **OAuth / admin approve** — enterprise thường kiểm soát connector được phép
2. **Scope tối thiểu** — chỉ bật integration cần thiết
3. **Xác nhận từng hành động** — đọc kỹ trước khi Claude gửi email / tạo ticket
4. **Không paste secret vào chat** — dùng connector thay vì copy API key

### Prompt khi dùng connector

```text
Tìm trong Google Drive file "Q1 roadmap" và tóm tắt 5 bullet thay đổi so với bản draft tháng 12.
Nếu không tìm thấy, liệt kê file tên gần giống.
```

→ Mục tiêu + nguồn + fallback rõ ràng.

---

## Enterprise search

Với gói **Team / Enterprise**, **enterprise search** cho Claude truy vấn corpus nội bộ đã được index (Confluence, SharePoint, Drive, Slack history, v.v. tùy cấu hình admin).

### Khác biệt với upload file thủ công

| Upload thủ công | Enterprise search |
|-----------------|-------------------|
| Snapshot tại thời điểm upload | Index cập nhật theo policy IT |
| Một project / chat | Toàn org (theo quyền user) |
| File bạn chọn | Hệ thống admin kết nối |

### Use case điển hình

- "Policy PTO mới nhất là gì?" — trích từ HR wiki
- "Ai owns service billing-api?" — từ org chart / runbook
- "Tóm tắt thread Slack #incident-0421" — với quyền truy cập channel

**Lưu ý:** Kết quả phụ thuộc quyền của bạn — Claude không vượt ACL.

---

## Research mode

**Research mode** (khi có trong gói của bạn) cho Claude **tìm kiếm web và tổng hợp** qua nhiều nguồn — phù hợp báo cáo, competitive analysis, literature review sơ bộ.

### Workflow Research mode

```
Câu hỏi mở rộng
    ↓
Claude lập kế hoạch tìm kiếm
    ↓
Thu thập nhiều nguồn (có trích dẫn)
    ↓
Tổng hợp báo cáo có cấu trúc
```

### Khi nào dùng Research vs chat thường

| Chat thường | Research mode |
|-------------|---------------|
| Kiến thức / reasoning nội bộ model | Cần thông tin cập nhật, đa nguồn |
| Task nhanh, một câu trả lời | Báo cáo dài, có bibliography |
| Không cần citation | Cần link nguồn để verify |

### Thực hành tốt

- Nêu **phạm vi thời gian** — "ưu tiên nguồn từ 2024–2026"
- Yêu cầu **bảng so sánh** competitors / options
- **Verify** số liệu quan trọng trước khi đưa vào slide executive

---

## Use cases theo vai trò

Khóa học map Claude theo role — pattern chung: **input có cấu trúc + output có format + ngữ cảnh project**.

| Vai trò | Use case | Gợi ý setup |
|---------|----------|-------------|
| **Product / PM** | PRD draft, user story, roadmap summary | Project "Product", connector Jira/Linear |
| **Engineering** | Spec review, doc API, debug reasoning | Project "Architecture", Code mode cho repo |
| **Marketing** | Copy variants, campaign brief, SEO outline | Project brand + style guide knowledge |
| **Sales** | Proposal, battlecard, follow-up email | Project per account + CRM notes (nếu connector) |
| **HR / Ops** | Policy Q&A, onboarding checklist | Enterprise search + policy docs |
| **Legal / Compliance** | First-pass contract summary | **Human review bắt buộc** — Claude không thay counsel |
| **Leadership** | Board memo, all-hands talking points | Research mode + internal metrics (connector) |

### Template prompt theo role (PM ví dụ)

```text
Context: [link hoặc paste user interview notes]
Task: Viết problem statement + 3 hypothesis testable
Format: Markdown, mỗi hypothesis có metric success
Constraint: Không đề xuất feature chưa có trong roadmap Q2
```

---

## Kết hợp ba lớp mở rộng

```
Enterprise search  →  tri thức nội bộ đã index
Connectors         →  h = hành động trên tool live
Research mode      →  thông tin bên ngoài org
        ↓
Projects + Skills  →  định hình cách dùng theo team/role
```

---

## Giá trị cốt lõi — tóm tắt

> **Mở rộng phạm vi biến Claude từ notepad thông minh thành interface vào stack công việc thực** — với điều kiện bạn kiểm soát quyền, scope connector và verify output quan trọng.

**Nguyên tắc an toàn:**

- Connector = quyền của bạn; tắt khi không dùng
- Enterprise search vẫn tuân ACL — không leak cross-team
- Research ≠ infallible — trích dẫn để kiểm chứng
