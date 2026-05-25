# Phần 4: Chia sẻ và an toàn (Sharing and safety)

**Chứng chỉ:** Introduction to Claude Cowork  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-claude-cowork)

---

## Chia sẻ trong Cowork ecosystem

Cowork và Claude Desktop/Team cho phép chia sẻ theo nhiều lớp — mỗi lớp có **rủi ro và policy** khác nhau.

| Đối tượng chia sẻ | Nội dung | Ai nhận |
|-------------------|----------|---------|
| **Conversation / task output** | Báo cáo, file đã tạo | Đồng nghiệp (copy/export) |
| **Project** | Knowledge + instructions | Team có quyền project |
| **Skill** | SKILL.md workflow | Personal / project / plugin |
| **Plugin** | Connectors + bundled skills | Org catalog |

---

## Sharing tasks và deliverables

### Best practices

1. **Redact trước khi share** — PII, salary, token trong file Cowork tạo
2. **Export có kiểm soát** — PDF/markdown thay vì raw folder nếu external
3. **Version naming** — `report-v3-final.md` tránh nhầm
4. **Không share session có credential** trong chat history

### Template handoff

```text
Sau khi hoàn thành task, tạo README-handoff.md gồm:
- Mục tiêu task
- File đã tạo/sửa (đường dẫn)
- Assumptions và việc cần human review
- Bước tiếp theo đề xuất
```

---

## Safety — nguyên tắc cốt lõi

| Nguyên tắc | Thực hành |
|------------|-----------|
| **Least privilege** | Chỉ cấp folder/app cần cho task |
| **Human confirm** | Xóa, gửi, purchase, share external |
| **Data classification** | Không đưa restricted data vào plugin không approved |
| **Verify output** | Số liệu, legal, medical — human sign-off |

### Dữ liệu nhạy cảm

- **PII / PHI / PCI** — tuân policy org; có thể cấm Cowork trên máy cá nhân
- **Client confidential** — dùng project riêng, không mix với personal tasks
- **Screenshots** — cẩn thận leak trong shared screen recordings

---

## Validating plugins

Trước khi enable plugin team-wide, **validate**:

### Checklist plugin

- [ ] **Nguồn tin cậy** — official catalog / IT-approved vs unknown repo
- [ ] **Permissions** — connector truy cập gì? Có write không?
- [ ] **Data flow** — dữ liệu có rời tenant không?
- [ ] **Pilot nhỏ** — 2–3 user, task không critical, 1–2 tuần
- [ ] **Rollback** — cách disable nhanh nếu incident
- [ ] **Update policy** — plugin auto-update có review không?

### Red flags

- Yêu cầu quyền filesystem toàn máy không cần thiết
- Không có documentation maintainer
- Skill bên trong plugin tự gọi connector gửi data ra ngoài
- Trùng chức năng plugin khác → conflict permissions

---

## Sharing plugins và skills trong team

| Cấp | Cách |
|-----|------|
| **Team** | Admin publish plugin org catalog |
| **Project** | `.claude/skills/` trong repo (dev) hoặc shared project |
| **Documentation** | Internal wiki: "Approved plugins + use cases" |

**Governance model đề xuất:**

```
Employee request plugin
    → Security/IT review checklist
    → Pilot group
    → Approved list on intranet
    → Training (khóa Cowork + policy)
```

---

## Incident response (đơn giản)

Nếu Cowork làm việc không mong muốn:

1. **Stop / interrupt** task ngay
2. **Revert file** từ backup/git/Time Machine nếu có
3. **Revoke** plugin/connector access tạm thời
4. **Report** theo quy trình security org
5. **Cập nhật** global/project instructions để tránh lặp

---

## Compliance talking points (cho admin)

- Cowork actions auditable theo gói Enterprise
- Data handling theo [Anthropic privacy/commercial terms](https://www.anthropic.com/privacy)
- M365/Chrome thêm boundary Microsoft/Google
- **Không** dùng consumer Claude cho regulated data nếu contract không cho phép

---

## Giá trị cốt lõi — tóm tắt

> **Sharing/safety = scale Cowork không scale risk:** validate plugin như onboarding vendor, redact deliverable, least privilege folder, human confirm trên hành động irreversible.

```
Share deliverable → redact + README handoff
Share capability  → plugin governance + pilot
Every task        → constraints + confirm gates
```
