# Phần 5: Chia sẻ Skills (Sharing skills)

**Chứng chỉ:** Introduction to Agent Skills  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-agent-skills)

---

## Ba cấp phân phối

| Cấp | Cách triển khai | Đối tượng | Ưu điểm |
|-----|-----------------|-----------|---------|
| **Project** | Commit `.claude/skills/` vào Git | Team trong repo | Version control, review PR, đồng bộ quy trình |
| **Plugin** | Thư mục `skills/` trong plugin | Cộng đồng / nhiều repo | Bundle skills + MCP + agents |
| **Enterprise Managed** | Managed settings tổ chức | Toàn doanh nghiệp | Kiểm soát tập trung, policy compliance |

---

## 1. Chia sẻ qua Git (Project skills)

### Quy trình khuyến nghị

1. Tạo skill trong `.claude/skills/<tên-skill>/`
2. Review `allowed-tools` và nội dung script — **rủi ro bảo mật**
3. Commit + PR như code thông thường
4. Teammate clone repo → skill tự discover khi mở Claude Code

### Auto-discovery trong monorepo

- Skills load từ `.claude/skills/` ở **thư mục hiện tại** và **mọi thư mục cha** đến repo root
- Skills **lồng nhau** trong subdirectory được discover on-demand
- Thay đổi file skill → có hiệu lực **trong session** (không cần restart), trừ khi tạo thư mục skills mới lúc session đã chạy

### Checklist trước khi commit

- [ ] `description` rõ ràng, không trigger nhầm
- [ ] Không hardcode secret/API key
- [ ] `allowed-tools` tối thiểu cần thiết
- [ ] Scripts có dependency documented
- [ ] SKILL.md < 500 dòng

---

## 2. Phân phối qua Plugin

Plugin cho phép đóng gói skill cùng các extension khác:

```
my-plugin/
├── skills/
│   └── my-skill/
│       └── SKILL.md
├── agents/
├── hooks/
└── (MCP config)
```

- Cài qua `/plugin` trong Claude Code
- Namespace: `plugin-name:skill-name` — tránh conflict
- Phù hợp: skill tái sử dụng cross-project, open source, marketplace nội bộ

**Tài liệu:** [Claude Code Plugins](https://code.claude.com/docs/en/plugins)

---

## 3. Triển khai Enterprise (Managed settings)

- Admin deploy skill organization-wide qua **managed settings**
- Ưu tiên cao nhất khi trùng tên: **Enterprise > Personal > Project**
- Phù hợp: coding standards công ty, compliance workflow, security review templates

---

## Personal skills — phạm vi cá nhân

```
~/.claude/skills/<skill-name>/SKILL.md
```

- Dùng across **mọi project** của bạn
- Không share qua Git — sync thủ công hoặc dotfiles
- Override bởi enterprise policy nếu có

---

## Kết hợp Skills với Subagents (team workflow)

**Pattern team chuyên gia:**

```yaml
# .claude/agents/code-reviewer.md
---
name: code-reviewer
skills:
  - security-review
  - api-conventions
---
Bạn là reviewer chuyên sâu...
```

Subagent preload full skill content → delegation nhất quán cho cả team.

**Pattern research cô lập:**

```yaml
# Skill với context: fork + agent: Explore
```

Task nặng không làm bẩn main conversation.

---

## Kiểm soát visibility khi share

### skillOverrides (settings)

Quản lý skill mà không sửa SKILL.md gốc:

```json
{
  "skillOverrides": {
    "legacy-context": "name-only",
    "deploy": "off"
  }
}
```

| Giá trị | Claude thấy | Menu `/` |
|---------|-------------|----------|
| `"on"` | Name + description | Có |
| `"name-only"` | Chỉ name | Có |
| `"user-invocable-only"` | Ẩn | Có |
| `"off"` | Ẩn hoàn toàn | Ẩn |

### Permission rules

```text
# Chỉ cho phép skill cụ thể
Skill(commit)
Skill(review-pr *)

# Cấm skill nguy hiểm
Skill(deploy *)
```

---

## Pattern: Skill + Script cho output visual

Skill có thể bundle script Python/JS tạo HTML, chart, report — Claude orchestrate, script thực thi deterministic.

**Lợi ích khi share:**

- Output nhất quán cho cả team
- Script review được trong PR
- Không cần paste code dài vào chat

---

## Giá trị cốt lõi — tóm tắt

> **Chia sẻ skill = chuẩn hóa cách team "dạy" Claude một lần.** Git cho collaboration hàng ngày, Plugin cho scale, Enterprise cho governance — cùng một định dạng SKILL.md.

**Lộ trình triển khai team:**

```
1. Pilot personal skill → validate workflow
2. Promote lên .claude/skills/ → PR review
3. (Tuỳ quy mô) Đóng gói plugin hoặc enterprise deploy
4. Gắn subagents preload skills cho delegation chuẩn
5. Dùng skillOverrides + permissions để governance
```
