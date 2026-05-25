# Phần 1: Bắt đầu (Getting Started)

**Chứng chỉ:** AI Capabilities and Limitations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## Khóa học này dạy gì?

Khóa học xây dựng **working mental model** — không phải deep ML engineering — để bạn:

1. Hiểu **AI là gì** trong ngữ cảnh generative chat systems
2. Biết **tại sao** AI có character strengths và weaknesses nhất quán
3. **Chẩn đoán** output unexpected
4. **Sửa** bằng targeted intervention (thường qua Description hoặc Delegation)

---

## Companion to 4D Framework

| Khóa | Trọng tâm |
|------|-----------|
| **AI Fluency: Framework & Foundations** | Năng lực **con người** — 4D |
| **AI Capabilities and Limitations** | **Thuộc tính máy** — cơ chế AI |

→ Hai khóa **bổ sung**, không thay thế nhau. 4D nói *bạn nên làm gì*; khóa này nói *AI có thể/không thể vì sao*.

---

## What We Mean by AI (Trong khóa này)

"AI" ở đây chủ yếu là **large language models (LLM)** và chat interfaces xây trên chúng — Claude, ChatGPT, v.v.

**Không cover sâu:** computer vision production, robotics, traditional ML tabular — mặc dù một số property tương tự.

---

## How AI Gets Its Character

Character của AI output đến từ:

```
Training data (patterns) + Architecture (transformer) + Alignment function (next token prediction)
    + RLHF/alignment (behavior tuning) + Your prompt (steerability)
```

→ Không có "understanding" theo nghĩa triết học — có **statistical pattern matching** rất mạnh.

---

## Bốn property chính (preview)

Khóa đi sâu bốn property:

| Property | One-line |
|----------|----------|
| **Next Token Prediction** | Sinh từng token tiếp theo theo xác suất |
| **Knowledge** | Biết gì, không biết gì, có thể bịa gì |
| **Working Memory** | Context window — bao nhiêu "nhớ" được |
| **Steerability** | Prompt và instructions định hình output |

Mỗi phần có **Try it out** — thực hành quan sát property trên AI thật.

---

## Outcome khóa học

> Nhìn output lạ → hỏi: "Đây là failure mode nào?" → fix targeted thay vì random prompt tweaking.

---

## Giá trị cốt lõi — tóm tắt

> **Hiểu máy = hợp tác người tốt hơn** — 4D có nền tảng kỹ thuật thực tế.

**Công thức nhớ nhanh:**

```
This course = Machine properties (why AI behaves)
4D course = Human competencies (how you respond)
Together = Effective AI Fluency
```
