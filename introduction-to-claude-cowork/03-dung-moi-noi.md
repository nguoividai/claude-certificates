# Phần 3: Dùng mọi nơi (Use everywhere)

**Chứng chỉ:** Introduction to Claude Cowork  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-claude-cowork)

---

## Cowork ngoài Desktop app

Khóa học mở rộng Cowork ra **trình duyệt** và **Microsoft 365** — nơi knowledge worker đã làm việc hàng ngày, không cần chuyển context liên tục về app desktop.

---

## Claude for Chrome

**Chrome extension** đưa Claude (và khả năng agent/Cowork tùy phiên bản) vào **tab đang mở**.

### Use case

| Tình huống | Lợi ích |
|------------|---------|
| Research trang web | Tóm tắt, so sánh, trích xuất bảng |
| Form / app web | Hỗ trợ điền, draft nội dung |
| Internal wiki (đã login) | Hỏi đáp trên trang đang xem |
| E-commerce / docs | Giải thích UI, tìm section |

### Thực hành an toàn

- **Không** đưa credential vào prompt — dùng session login sẵn của browser
- Xác nhận trước khi extension **submit** form hoặc click destructive
- Trang banking / admin — cân nhắc tắt extension hoặc dùng profile riêng

### Prompt trên trang web

```text
Trên trang pricing này: tạo bảng so sánh 3 gói (tên, giá, limit users).
Output markdown, lưu vào clipboard-ready format.
```

---

## Microsoft 365 integration

Tích hợp **M365** (Outlook, Teams, Word, Excel, SharePoint — tùy gói và cấu hình admin) cho phép Cowork/Claude:

- Đọc context email / calendar (theo quyền)
- Soạn draft trong Word
- Tham chiếu file SharePoint
- Tóm tắt thread Teams

### Workflow ví dụ

```
Email thread dài về contract renewal
    ↓
Claude (M365): tóm tắt 5 bullet + open questions
    ↓
Draft reply trong Outlook — bạn edit & send
```

### Enterprise considerations

| Chủ đề | Ghi chú |
|--------|---------|
| **Admin consent** | IT bật integration org-wide |
| **Data residency** | Tuân policy Microsoft + Anthropic |
| **DLP** | Sensitive label vẫn áp dụng |
| **Audit** | Log theo chính sách compliance |

---

## Đồng bộ context giữa surfaces

| Surface | Context mang theo |
|---------|-------------------|
| Desktop Cowork | Projects, skills, folder access |
| Chrome | Trang hiện tại + account Claude |
| M365 | Mailbox/calendar/docs được authorize |

**Mẹo:** Dùng **cùng Project** khi chuyển surface cho cùng initiative — instructions và knowledge nhất quán.

---

## Ma trận chọn surface

| Bạn đang ở đâu | Task | Surface |
|----------------|------|---------|
| Desktop, nhiều file local | Tổ chức folder, tạo report | Cowork Desktop |
| Tab research | Đọc/so sánh web | Chrome |
| Email / calendar | Draft, tóm tắt meeting | M365 |
| Codebase | Fix bug, PR | Code — không Cowork |

---

## Kết hợp multi-surface trong một ngày

**Scenario: Chuẩn bị họp board**

1. **M365:** Tóm tắt email + calendar tuần qua
2. **Chrome:** Research benchmark 3 đối thủ từ trang public
3. **Desktop Cowork:** Gom vào `~/Board/deck-outline.md` + CSV metrics từ local exports
4. **Chat trong Project:** Polish narrative executive summary

---

## Giới hạn cần nhớ

- Integration phụ thuộc **gói đăng ký** và **admin enable**
- Không mọi hành động cross-app đều unattended — confirm vẫn cần
- Web content dynamic (SPA) đôi khi khó extract — thử chọn vùng hoặc copy snippet

---

## Giá trị cốt lõi — tóm tắt

> **Use everywhere = Cowork theo bạn tới browser và Office** — giảm context switching, giữ cùng Projects/Skills/instructions làm backbone.

```
Desktop Cowork  — file-heavy, multi-step local
Chrome          — web-in-context
M365            — comms & documents enterprise
        ↓
Shared: Projects + global instructions + skills
```
