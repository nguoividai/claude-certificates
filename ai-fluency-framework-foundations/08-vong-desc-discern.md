# Phần 8: Vòng Description–Discernment (The Description–Discernment Loop)

**Chứng chỉ:** AI Fluency: Framework & Foundations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-framework-foundations)

---

## Vòng lặp là gì?

**Description–Discernment loop** là chu trình lặp:

```
Description (mô tả) → AI thực hiện → Discernment (đánh giá) → Cải thiện Description → ...
```

Đây là cơ chế **cải thiện chất lượng output** — thay vì hy vọng prompt đầu tiên hoàn hảo.

---

## Tại sao cần vòng lặp?

| Thực tế | Hệ quả |
|---------|--------|
| Prompt đầu hiếm khi hoàn hảo | Cần iteration có chủ đích |
| AI không đọc ý định | Phải **diễn đạt lại** bằng text cụ thể |
| Discernment phát hiện gap | Gap → input cho Description tiếp theo |

→ Vòng lặp biến "thử prompt" thành **quy trình sản xuất**.

---

## Quy trình thực hành

### Bước 1 — Description ban đầu

Viết prompt với 3P (Product, Process, Performance) — đủ tốt để có output **đánh giá được**, không cần hoàn hảo.

### Bước 2 — Nhận output & Discernment

Đánh giá theo ba trục: Quality, Reasoning, Appropriateness. **Ghi cụ thể** thiếu/sai gì — không chỉ "không ổn".

### Bước 3 — Refine Description

Prompt tiếp theo **chỉ sửa phần cần** — ví dụ:

```text
"Giữ cấu trúc 5 phần. Sửa phần 3: thêm số liệu từ báo cáo đính kèm.
 Tone phần 4 formal hơn — bỏ slang."
```

### Bước 4 — Lặp hoặc dừng

Dừng khi output đạt ngưỡng chấp nhận **theo mức rủi ro** của task.

---

## Mẹo vòng lặp hiệu quả

| Mẹo | Lý do |
|-----|-------|
| **Discernment cụ thể** | "Phần 2 quá dài" > "không hay" |
| **Incremental change** | Sửa từng khía cạnh — tránh rewrite toàn bộ mỗi lần |
| **Giữ context** | Trong cùng conversation, AI nhớ output trước |
| **Biết khi dừng** | Perfectionism tốn thời gian — align với Delegation |

---

## Ví dụ vòng lặp — Email marketing

| Vòng | Description | Discernment | Hành động |
|------|-------------|-------------|-----------|
| 1 | "Viết email quảng bá webinar" | Quá dài, thiếu CTA rõ | Thêm constraint độ dài + CTA |
| 2 | "...150 từ, CTA đăng ký cuối email" | CTA tốt, tone quá salesy | Chỉnh Performance |
| 3 | "...tone consultative, không hype" | Đạt yêu cầu | Dừng, human review cuối |

---

## Liên kết với Delegation–Diligence

- Vòng Desc–Disc tối ưu **chất lượng sản phẩm**
- Vòng Deleg–Dilig đảm bảo **ai chịu trách nhiệm** và **có được dùng output nexus**
- Hai vòng chạy **song song** trong project thực tế

---

## Giá trị cốt lõi — tóm tắt

> **Description–Discernment loop là engine cải thiện output** — iterate có phản hồi cụ thể, dừng có tiêu chí.

**Công thức nhớ nhanh:**

```
Loop = Describe → Generate → Discern → Refine Description → (repeat)
Discernment cụ thể → Description targeted → Ít vòng hơn
Dừng khi đạt ngưỡng theo rủi ro task
```
