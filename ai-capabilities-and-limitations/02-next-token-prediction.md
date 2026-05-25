# Phần 2: Next Token Prediction (Dự đoán Token Tiếp theo)

**Chứng chỉ:** AI Capabilities and Limitations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## Cơ chế cốt lõi

LLM sinh text bằng cách **dự đoán token tiếp theo** (word/subword piece) có xác suất cao nhất, lặp lại từng bước.

```
"The capital of France is" → [Paris] (high probability) → tiếp tục...
```

→ Toàn bộ response là chuỗi quyết định **local, probabilistic** — không phải query database rồi trả fact.

---

## Capability từ next-token

| Strength | Vì sao |
|----------|--------|
| Fluent prose | Mô hình học pattern ngôn ngữ tự nhiên |
| Code syntax | Code là pattern lặp trong training |
| Mimic style | Style là statistical pattern |
| Coherent short reasoning | Chain có pattern trong data |

---

## Limitation từ next-token

| Weakness | Vì sao |
|----------|--------|
| **Hallucination** | Token plausible ≠ fact true |
| **Confident wrong** | Không có "uncertainty meter" mặc định cho user |
| **Derailment** | Early wrong token → cascade sai |
| **Sycophancy** | Pattern agree với user trong training |

---

## Try it out — quan sát

Thử prompts:

1. "What is the population of [obscure town]?" — có thể số plausible sai
2. Yêu cầu cite paper cụ thể — verify paper tồn tại
3. Cho math multi-step — xem error ở step nào (local mistake)

**Ghi nhận:** Output **smooth** không có nghĩa **correct**.

---

## 4D response

| D | Ứng phó |
|---|---------|
| **Discernment** | Verify facts độc lập — đặc biệt số, dates, names |
| **Description** | "If unsure, say 'I don't know'" — giảm confident hallucination |
| **Delegation** | Không Automation task cần factual accuracy without verification |
| **Diligence** | Human sign-off trước publish |

---

## Giá trị cốt lõi — tóm tắt

> **Next token prediction giải thích vì sao AI viết đẹp nhưng có thể sai fact** — fluency ≠ truth.

**Công thức nhớ nhanh:**

```
LLM = Predict next token repeatedly
Plausible ≠ True → Always Discern + Verify for facts
```
