# Phần 6: Kỹ thuật Prompting nâng cao (Deep Dive: Effective Prompting)

**Chứng chỉ:** AI Fluency: Framework & Foundations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-framework-foundations)

---

## Prompting trong khung 4D

Prompting là **công cụ thực hành của Description** — không phải mục đích riêng. Prompt tốt phục vụ Delegation (đúng task) và chuẩn bị cho Discernment (output dễ đánh giá).

---

## Cấu trúc prompt hiệu quả

### 1. Context (Ngữ cảnh)

Cung cấp thông tin nền AI cần:

- Vai trò của bạn và mục tiêu
- Tài liệu đính kèm hoặc paste nội dung liên quan
- Ràng buộc tổ chức (policy, brand voice)

### 2. Task (Nhiệm vụ)

Một câu rõ ràng: *"Tôi cần bạn làm X"*

### 3. Format & Constraints

- Định dạng đầu ra mong muốn
- Giới hạn (độ dài, số lượng, ngôn ngữ)
- Điều **không** được làm

### 4. Examples (Tùy chọn)

Few-shot examples giúp AI hiểu pattern mong muốn — đặc biệt hữu ích cho format phức tạp.

---

## Kỹ thuật nâng cao

| Kỹ thuật | Khi dùng | Ví dụ |
|----------|----------|-------|
| **Zero-shot** | Task đơn giản, rõ ràng | "Tóm tắt đoạn văn sau thành 3 bullet" |
| **Few-shot** | Format/output cụ thể | Cho 2 ví dụ Q&A → yêu cầu câu thứ 3 |
| **Chain-of-thought** | Reasoning, toán, logic | "Giải từng bước, show work" |
| **Role prompting** | Cần perspective chuyên gia | "Bạn là senior UX researcher..." |
| **Iterative refinement** | Output chưa đủ | "Giữ phần 1–2, viết lại phần 3 ngắn hơn" |
| **Decomposition** | Task phức tạp | Chia thành nhiều prompt tuần tự |

---

## Prompting vs. "prompt magic"

| Hiểu lầm | Thực tế |
|----------|---------|
| Có câu thần chú hoàn hảo | Prompt là **giao tiếp lặp** — iterate |
| Prompt dài = tốt hơn | Prompt **đủ và có cấu trúc** > prompt dài lan man |
| AI đọc ý định | AI đọc **text bạn gửi** — mơ hồ → output mơ hồ |

---

## Checklist prompt trước khi gửi

```text
□ Product: Output và format đã rõ?
□ Process: AI biết làm theo bước nào?
□ Performance: Tone/style đã nêu?
□ Context: Đủ thông tin nền?
□ Constraints: Giới hạn và "don'ts" đã liệt kê?
□ Discernment-ready: Output dễ kiểm tra? (số liệu, nguồn, structure)
```

---

## Liên kết với vòng Description–Discernment

```
Prompt v1 → Output → Discernment (thiếu gì? sai gì?)
    ↓
Prompt v2 (chỉnh Description) → Output tốt hơn → ...
```

Mỗi vòng lặp **cụ thể hóa** Description dựa trên phản hồi Discernment — không phải viết lại từ đầu mù quáng.

---

## Giá trị cốt lõi — tóm tắt

> **Prompting hiệu quả = Description có cấu trúc + iteration có Discernment** — không phải một lần viết là xong.

**Công thức nhớ nhanh:**

```
Prompt = Context + Task + Format/Constraints + (Examples)
Nâng cao = CoT, Role, Decomposition, Iterative refinement
Luôn lặp: Description ↔ Discernment
```
