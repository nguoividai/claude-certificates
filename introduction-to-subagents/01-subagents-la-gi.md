# Phần 1: Subagents là gì? (What are subagents?)

**Chứng chỉ:** Introduction to Subagents  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/introduction-to-subagents)

---

## Định nghĩa cốt lõi

**Subagent** là trợ lý AI chuyên biệt xử lý một loại tác vụ cụ thể. Mỗi subagent chạy trong **context window riêng** với system prompt, quyền truy cập tool và permissions độc lập.

Khi Claude gặp task khớp `description` của subagent, nó **ủy quyền (delegate)** — subagent làm việc độc lập và **chỉ trả kết quả tóm tắt** về cuộc hội thoại chính.

---

## Vấn đề subagents giải quyết

Trong session Claude Code dài, các tác vụ phụ tạo ra **output lớn** (log test, kết quả search, nội dung file) làm **tràn context** cuộc hội thoại chính.

```
Main conversation                    Subagent (context riêng)
─────────────────                    ─────────────────────────
"Bạn review auth module"      →      Đọc 50 file, chạy grep
                                     Phân tích chi tiết...
                              ←      Tóm tắt: 3 issue critical,
                                     2 warning + đường dẫn file
```

**Giá trị:** Main context giữ **sạch và tập trung**; chi tiết verbose ở subagent.

---

## Luồng hoạt động (How sub-agents work)

### 1. Spin up context riêng

Claude Code tạo **cửa sổ context mới** cho subagent — không thấy toàn bộ lịch sử chat chính (trừ **fork mode** — xem phần 4).

### 2. Input flows in

Claude compose **delegation message** — tóm tắt task từ yêu cầu của bạn.

Subagent nhận tại startup:

| Thành phần | Mô tả |
|------------|-------|
| **System prompt** | Body file agent hoặc built-in prompt |
| **Task message** | Delegation prompt Claude viết |
| **CLAUDE.md / memory** | Hầu hết subagent load (Explore/Plan **bỏ qua**) |
| **Git status** | Snapshot lúc session bắt đầu (Explore/Plan bỏ qua) |
| **Preloaded skills** | Nếu khai báo field `skills` |

### 3. Summaries come back

Subagent hoàn thành → kết quả (tóm tắt có cấu trúc) quay về main conversation.

Transcript đầy đủ lưu riêng: `~/.claude/projects/{project}/{sessionId}/subagents/agent-{id}.jsonl`

---

## Subagents built-in

| Agent | Model | Tools | Khi nào dùng |
|-------|-------|-------|--------------|
| **Explore** | Haiku | Read-only | Tìm kiếm, phân tích codebase không sửa file |
| **Plan** | Inherit | Read-only | Research trong plan mode |
| **general-purpose** | Inherit | Tất cả | Task phức tạp cần explore + modify |
| **statusline-setup** | Sonnet | — | Cấu hình status line |
| **claude-code-guide** | Haiku | — | Hỏi về tính năng Claude Code |

**Explore** có mức thoroughness: `quick` | `medium` | `very thorough`.

---

## Lợi ích chính

| Lợi ích | Chi tiết |
|---------|----------|
| **Preserve context** | Exploration/implementation không làm bẩn main chat |
| **Enforce constraints** | Giới hạn tools (read-only reviewer) |
| **Reuse configurations** | User-level agents dùng mọi project |
| **Specialize behavior** | System prompt tập trung domain |
| **Control costs** | Route sang Haiku cho task nhẹ |

---

## Giới hạn quan trọng

- Subagent **không thể spawn subagent khác** (không nested delegation)
- Hoạt động **trong một session** — khác background agents / agent teams
- Subagent **không persist `cd`** giữa các lệnh Bash

---

## Subagents vs các khái niệm liên quan

| Khái niệm | Khác subagents |
|-----------|----------------|
| **Skills** | Chạy trong main context (trừ `context: fork`); reusable instructions |
| **Background agents** | Nhiều session độc lập, monitor từ một nơi |
| **Agent teams** | Workers có context riêng, giao tiếp với nhau |
| **Fork** | Subagent kế thừa full conversation (experimental) |

---

## Giá trị cốt lõi — tóm tắt

> **Subagent = delegate sang worker có context riêng, nhận lại chỉ phần bạn cần.** Đây là cách thực tế nhất để kéo dài session Claude Code mà không bị "ngập" output.

**Công thức nhớ nhanh:**

```
Subagent = context riêng + system prompt chuyên biệt + tool restrictions
Trigger   = description khớp task HOẶC gọi explicit (@agent, /agents)
Kết quả   = summary về main chat, transcript chi tiết lưu riêng
```
