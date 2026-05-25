# Phần 6: Xử lý sự cố Skills (Troubleshooting skills)

**Chứng chỉ:** Introduction to Agent Skills  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-agent-skills)

---

## Skill không được kích hoạt (not triggering)

### Triệu chứng

Claude không load skill khi bạn mong đợi — trả lời generic thay vì theo quy trình skill.

### Checklist chẩn đoán

| # | Kiểm tra | Cách xử lý |
|---|----------|------------|
| 1 | **Description thiếu từ khóa** | Bổ sung cụm user hay nói; WHAT + WHEN rõ ràng |
| 2 | **Skill có trong danh sách?** | Hỏi Claude: "What skills are available?" hoặc `/skills` |
| 3 | **Yêu cầu không khớp mô tả** | Diễn đạt lại gần với trigger terms trong description |
| 4 | **`disable-model-invocation: true`** | Chỉ gọi thủ công: `/ten-skill` |
| 5 | **Skill bị deny permission** | Kiểm tra `/permissions` — rule `Skill(...)` |
| 6 | **skillOverrides = "off"** | Kiểm tra `.claude/settings.local.json` |
| 7 | **Đường dẫn sai** | Xác nhận `.claude/skills (s)/` hoặc `~/.claude/skills/` |

### Thử nhanh

```text
/ten-skill          # Manual invoke
/doctor             # Kiểm tra skill listing budget
```

---

## Skill kích hoạt quá thường xuyên (triggers too often)

### Triệu chứng

Claude load skill không liên quan, làm lệch hướng conversation.

### Cách xử lý

1. **Thu hẹp `description`** — bớt từ khóa quá rộng
2. **`disable-model-invocation: true`** — chỉ bạn gọi khi cần
3. **Thêm `when_to_use`** cho context trigger cụ thể hơn
4. **Dùng `paths`** — chỉ auto-relevant khi edit file khớp pattern

```yaml
paths: "**/*.sql"
```

---

## Description bị cắt ngắn (listing budget overflow)

### Nguyên nhân

- Mọi skill name + description nạp vào context lúc startup
- Budget ≈ **1% context window** model (có thể tăng qua settings)
- Nhiều skill → description bị rút gọn → mất từ khóa trigger

### Triệu chứng

Skill ít dùng mất description; skill hay dùng giữ full text.

### Giải pháp

| Giải pháp | Chi tiết |
|-----------|----------|
| **Tăng budget** | Setting `skillListingBudgetFraction: 0.02` hoặc env `SLASH_COMMAND_TOOL_CHAR_BUDGET` |
| **skillOverrides "name-only"** | Skill ít quan trọng chỉ hiện tên |
| **Rút gọn description** | Đặt use case chính **ở đầu**; cap 1.536 ký tự/description |
| **Giảm số skill active** | Tắt plugin/skill không cần |
| **Chạy `/doctor`** | Xem skill nào bị ảnh hưởng budget |

---

## Xung đột ưu tiên (priority conflicts)

### Trùng tên skill

Thứ tự override: **Enterprise > Personal > Project**

Plugin dùng namespace `plugin-name:skill-name` — không conflict trực tiếp.

### Skill vs Command legacy

Nếu cùng tên → **Skill thắng** Command.

### Nhiều skill khớp một request

- Claude chọn skill **relevant nhất** theo description
- Làm description **phân biệt rõ** giữa các skill overlap
- Cân nhắc merge skill trùng lặp

---

## Lỗi runtime

### Dynamic context injection thất bại

| Vấn đề | Nguyên nhân | Fix |
|--------|-------------|-----|
| Lệnh không chạy | `!` không ở đầu dòng | Đặt `!`command`` đúng syntax |
| Output rỗng | Command fail silently | Test lệnh trong terminal |
| Bị block policy | `disableSkillShellExecution: true` | Admin settings (managed

### Script lỗi

- Kiểm tra dependency (`python3`, packages)
- Dùng `${CLAUDE_SKILL_DIR}` cho đường dẫn script trong skill
- Document requirements trong SKILL.md

### Skill "mất hiệu lực" sau vài turn

- Nội dung vẫn trong context nhưng model chọn approach khác
- **Fix:** Củng cố instruction; re-invoke sau compaction; dùng hooks deterministic

---

## Skill content lifecycle issues

Sau invoke, skill content **persist** trong session:

- Mỗi dòng body = **chi phí token lặp**
- Auto-compaction giữ ~5K token đầu/skill, shared budget 25K
- Skill lớn hoặc nhiều skill invoke → skill cũ có thể bị drop

**Khuyến nghị:**

- Giữ SKILL.md ngắn
- Chi tiết ở file phụ (progressive disclosure)
- Re-invoke skill quan trọng sau compaction dài

---

## Công cụ debug chính thức

| Công cụ | Mục đích |
|---------|----------|
| `/skills` | Xem, toggle visibility skill |
| `/doctor` | Skill listing budget, health check |
| `/permissions` | Allow/deny Skill tool và skill cụ thể |
| [Debug your configuration](https://code.claude.com/docs/en/debug-your-config) | Chẩn đoán config không load |

---

## Bảng tra nhanh — triệu chứng → hành động

| Triệu chứng | Hành động đầu tiên |
|-------------|-------------------|
| Không trigger | Kiểm tra description + thử `/skill-name` |
| Trigger quá nhiều | Thu hẹp description hoặc `disable-model-invocation: true` |
| Mất description | `/doctor` + giảm skill count hoặc tăng budget |
| Trùng behavior | Kiểm tra priority Enterprise/Personal/Project |
| Script fail | Test `${CLAUDE_SKILL_DIR}/scripts/...` thủ công |
| Mất effect sau compaction | Re-invoke skill hoặc dùng hooks |

---

## Giá trị cốt lõi — tóm tắt

> **Troubleshooting skill = debug hai lớp: discovery (description/budget) và execution (scripts/permissions/lifecycle).** Phần lớn vấn đề đến từ description mơ hồ hoặc quá nhiều skill trong listing budget — không phải lỗi Claude "quên" skill.

**Mindset debug:**

```
Discovery layer:  description → listing budget → permissions → overrides
Execution layer:  invoke path → dynamic context → scripts → context lifecycle
```
