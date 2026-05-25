# Phần 3: Quy trình hàng ngày (Daily workflows)

**Chứng chỉ:** Claude Code 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-code-101)

---

## Workflow phát triển hàng ngày

Claude Code phù hợp mọi giai đoạn vòng đời feature — khi gắn với **git**, **test** và **review**:

| Giai đoạn | Prompt pattern |
|-----------|----------------|
| **Onboard repo mới** | "Summarize architecture, how to run locally and test" |
| **Bug fix** | Repro + expected + "fix minimal scope + run tests" |
| **Feature** | explore → plan → implement → test |
| **Refactor** | "Behavior unchanged; run full test suite after" |
| **Docs** | "Update README setup section to match package.json scripts" |
| **Dependency bump** | "Upgrade X to Y; fix breaking changes; run CI-equivalent tests" |

---

## Explore → plan → code → commit (chi tiết)

### Explore

- Mục tiêu: **shared mental model** trước khi diff
- Tools: Glob, Grep, Read — không Edit
- Output mong đợi: danh sách file, call graph sơ bộ, unknowns

### Plan

- Claude liệt kê **bước**, **file**, **test cần chạy**
- Bạn **approve / chỉnh plan** — điểm kiểm soát quan trọng nhất
- Task lớn: plan chia phase (MVP → polish)

### Code

- Implement theo plan đã duyệt
- Chạy test/lint sau mỗi chunk lớn
- Nếu lệch plan → dừng, update plan

### Commit

```text
Review git diff. Nếu OK, commit với message:
feat(api): add retry with exponential backoff

Hỏi tôi trước khi push.
```

**Team convention:** conventional commits, sign-off, no force push main — ghi trong `CLAUDE.md`.

---

## Quản lý context: `/compact`, `/clear`, `/context`

### `/context`

- Hiển thị **usage context** — file nào chiếm token, history dài cỡ nào
- Dùng khi session "lạ", Claude quên instruction

### `/compact`

- **Nén** lịch sử — giữ summary, bỏ chi tiết cũ
- Dùng giữa các phase dài (explore xong → implement mới)
- Không thay thế hoàn toàn `/clear` khi đổi task hẳn

### `/clear`

- **Xóa** conversation — fresh start
- Dùng khi: task mới không liên quan, context nhiễu, debug prompt sai hướng
- CLAUDE.md và skills vẫn load lại khi cần

| Lệnh | Khi dùng |
|------|----------|
| `/context` | Chẩn đoán context đầy |
| `/compact` | Cùng initiative, session quá dài |
| `/clear` | Initiative / bug khác hoàn toàn |

---

## Code review trong session

Claude Code hỗ trợ **review trước commit/PR**:

```text
Review thay đổi chưa commit (git diff).
Focus: bugs, edge cases, missing tests, security.
Format: Critical / Suggestion / Nice-to-have.
```

### Review PR (nếu có gh CLI)

```text
Review PR #42. Đọc diff và comment inline suggestions.
Không merge.
```

### Checklist review agent nên cover

- Logic bug và null/empty edge cases
- Error handling và logging
- Test coverage cho path mới
- Breaking API / migration
- Secrets hardcoded
- Performance obvious (N+1, unbounded loop)

**Lưu ý:** Agent review **bổ sung**, không thay human review trên PR quan trọng.

---

## Multi-file changes

```text
Rename UserDTO → UserResponse across codebase.
Update imports, tests, and OpenAPI spec.
Run typecheck and full test suite.
```

Agent dùng Grep → Edit nhiều file — bạn review diff tổng thể trước commit.

---

## Parallel work & subagents (preview)

Task research rộng (tìm mọi usage của deprecated API):

```text
Use a subagent to find all usages of legacyAuth() and summarize by directory.
Main thread: chờ summary rồi lập plan migration.
```

Chi tiết subagents → Phần 4 và khóa Introduction to subagents.

---

## Ritual cuối ngày

1. `git status` — không commit WIP nhầm
2. `/compact` hoặc `/clear` nếu session mai là task khác
3. Cập nhật `CLAUDE.md` nếu phát hiện convention mới ("always run make lint")

---

## Giá trị cốt lõi — tóm tắt

> **Daily workflow = explore/plan gates + test verification + context hygiene** — `/compact`/`/clear`/`/context` và code review in-session giữ velocity bền vững.

```
Morning: clear scope → explore
Mid: plan approval → implement → test
Before commit: agent review → human glance → commit
End: context command nếu cần
```
