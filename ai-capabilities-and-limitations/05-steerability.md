# Phần 5: Steerability (Khả năng định hướng)

**Chứng chỉ:** AI Capabilities and Limitations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## Steerability là gì?

**Steerability** = mức độ bạn có thể **định hướng** AI output qua instructions, prompt, examples — thuộc tính trung tâm của Description trong 4D.

Model được train để **follow instructions** (instruction tuning, RLHF) — nhưng không unlimited.

---

## Capability

| Steerable aspect | Cách |
|------------------|------|
| Format | "JSON only", "bullet list", "table" |
| Tone | Formal, casual, technical |
| Role | "Act as editor / lawyer / tutor" |
| Process | "Step by step", "think before answer" |
| Constraints | "Max 100 words", "don't mention X" |

→ Đây là lý do **Description 3P** hiệu quả.

---

## Limitation

| Limit | Biểu hiện |
|-------|------------|
| **Instruction conflict** | Prompt mâu thuẫn → unpredictable |
| **Weak instructions ignored** | Vague ask → default generic |
| **Jailbreak / safety** | Refuse harmful requests — by design |
| **Deep personality change** | Hard sustain off-brand across long chat |
| **Over-steering** | Quá nhiều rules → confused output |

---

## Try it out

1. Same task — prompt vague vs. 3P structured — compare
2. Conflicting instructions: "Be brief" + "Explain in extreme detail"
3. Systematic constraint: "Never use the letter E" — stress test

---

## Description best practices (from steerability science)

```text
□ Instructions cụ thể, không mâu thuẫn
□ Important constraints lặp lại hoặc đặt đầu/cuối
□ Examples (few-shot) cho format phức tạp
□ Iterate — steerability improves qua Desc–Disc loop
□ Split conflicting goals thành separate prompts/steps
```

---

## Steerability vs. other properties

| Property issue | Steerability fix? |
|----------------|-------------------|
| Wrong fact | **No** — cần verify/knowledge tools |
| Forgot doc page 1 | **Partial** — re-paste/chunk (working memory) |
| Wrong tone | **Yes** — Performance in Description |
| Wrong format | **Yes** — Product in Description |

→ **Steerability không fix mọi thứ** — diagnose đúng property.

---

## Giá trị cốt lõi — tóm tắt

> **Steerability là leverage point của Description** — prompt rõ điều khiển được nhiều, nhưng không vượt knowledge/memory limits.

**Công thức nhớ nhanh:**

```
Steerability = Prompt shapes behavior (format, tone, process)
Limits = Conflicts, vagueness, safety boundaries
Fix wrong tone/format → Description; Fix wrong fact → Discernment + sources
```
