# Phần 4: Working Memory (Bộ nhớ làm việc / Context)

**Chứng chỉ:** AI Capabilities and Limitations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## Working Memory là gì?

**Working memory** (context window) là lượng text model **"nhìn thấy"** trong một conversation/request — prompt + history + attachments.

→ Không phải long-term memory giữa sessions (trừ features riêng). Mỗi chat mới = fresh context (thường).

---

## Capability

- Giữ coherence trong conversation dài **trong** window
- Reference documents pasted **nếu** fit window
- Multi-turn refinement (Desc–Disc loop) trong cùng thread

---

## Limitation

| Issue | Hệ quả |
|-------|--------|
| **Finite window** | Tài liệu quá dài → truncate hoặc "forget" đầu |
| **Lost in the middle** | Info ở giữa doc dài có thể bị ignore |
| **No true memory** | Session mới không nhớ session cũ |
| **Attention spread** | Quá nhiều topic → quality drop |

---

## Try it out

1. Paste doc dài — hỏi detail ở **đầu**, **giữa**, **cuối** file
2. Multi-turn 20+ exchanges — reference fact từ turn 2
3. Attach nhiều files vượt limit — observe degradation

---

## Mitigation (Description-heavy)

| Tactic | Chi tiết |
|--------|----------|
| **Chunk** | Chia doc, process từng phần |
| **Summarize first** | "Tóm tắt doc này, sau đó trả lời Q" |
| **Repeat critical facts** | Nhắc constraints ở prompt mới |
| **Structured extraction** | "List all dates mentioned" trước analysis |
| **New thread + summary** | Export summary sang chat mới |

---

## Delegation implication

Task cần **toàn bộ** 200-page contract review:

- Không Automation một shot prompt
- Augmentation với chunking strategy
- Hoặc tools chuyên document (RAG) — platform awareness

---

## Giá trị cốt lõi — tóm tắt

> **Context window là working memory — hữu hạn** — thiết kế workflow chunk/summarize, không expect infinite recall.

**Công thức nhớ nhanh:**

```
Working memory = Current context window only
Long doc → Chunk + Summarize + Repeat key constraints
Desc–Disc loop works best within manageable context
```
