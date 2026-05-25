# Phần 3: Knowledge (Kiến thức)

**Chứng chỉ:** AI Capabilities and Limitations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## Knowledge trong LLM

"Knowledge" của LLM là **patterns compressed từ training data** — không phải database tra cứu có cấu trúc.

| Khía cạnh | Thực tế |
|-----------|---------|
| **Breadth** | Rộng — nhiều domain |
| **Depth** | Không đều — mạnh ở topic phổ biến trong data |
| **Recency** | Có **knowledge cutoff** — không biết events sau ngày train (trừ tools) |
| **Precision** | Yếu với obscure facts, exact stats, niche citations |

---

## Capability

- Giải thích khái niệm phổ biến
- Overview lịch sử, science well-documented
- So sánh approaches đã thấy nhiều trong training
- Tutor ở mức introductory–intermediate

---

## Limitation

| Limit type | Ví dụ |
|------------|-------|
| **Outdated** | CEO công ty, luật mới, sản phẩm launch |
| **Obscure** | Chi tiết local regulation, small org stats |
| **Fabricated** | Fake paper title, fake URL, fake quote |
| **Uneven expertise** | Confident sai ở niche field |

---

## Try it out

1. Hỏi event sau knowledge cutoff — xem model admit không biết hay bịa
2. Hỏi citation cụ thể — search verify
3. Hỏi cùng fact 2 lần — consistency check

---

## Mitigation strategies (4D-linked)

| Strategy | D |
|----------|---|
| Provide source docs in prompt | Description |
| Use web search / RAG tools | Delegation (platform) |
| Cross-check critical facts | Discernment |
| Don't rely on AI for sole source legal/medical | Delegation + Diligence |

---

## Knowledge vs. Working Memory

- **Knowledge** = what model learned during training (long-term, static)
- **Working Memory** = what you paste in current chat (short-term, dynamic)

→ Cần cả hai concepts — xem Phần 4.

---

## Giá trị cốt lõi — tóm tắt

> **Knowledge có boundary thời gian và độ sâu** — đừng delegate fact-finding critical mà không verify hoặc tools.

**Công thức nhớ nhanh:**

```
Knowledge = Training patterns, not live DB
Cutoff + Obscure + Fabrication risk → Discernment + External verify
Fix = Paste sources (Description) or use search (Delegation)
```
