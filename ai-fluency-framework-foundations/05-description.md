# Phần 5: Description (Mô tả)

**Chứng chỉ:** AI Fluency: Framework & Foundations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-framework-foundations)

---

## Description là gì?

**Description** là năng lực **mô tả rõ ràng** những gì bạn muốn AI làm — bao gồm sản phẩm mong muốn, quy trình thực hiện và phong cách hành vi.

Prompt hiệu quả không phải "thần chú bí mật" — mà là **giao tiếp có cấu trúc** với hệ thống xác suất.

---

## Ba chiều Description: 3P Framework

| P | Tiếng Anh | Tiếng Việt | Câu hỏi |
|---|-----------|------------|---------|
| **Product** | Product | Sản phẩm | *Output là gì? Format, độ dài, đối tượng?* |
| **Process** | Process | Quy trình | *AI làm theo bước nào? Cần suy nghĩ/suy luận thế nào?* |
| **Performance** | Performance | Phong cách | *Giọng điệu, tone, mức chi tiết, persona?* |

---

## Product — Mô tả sản phẩm

Xác định **đầu ra cụ thể**:

- **Loại:** email, báo cáo, bảng, code, danh sách bullet
- **Format:** Markdown, JSON, số từ, số mục
- **Đối tượng:** sinh viên, CEO, khách hàng kỹ thuật
- **Ràng buộc:** không quá 500 từ, phải có 3 ví dụ, v.v.

**Ví dụ yếu:** "Viết về biến đổi khí hậu"  
**Ví dụ mạnh:** "Viết email 150 từ cho phụ huynh học sinh lớp 5, giải thích buổi dã ngoại bị hủy vì thời tiết, tone ấm áp, kết thúc bằng ngày dự kiến mới"

---

## Process — Mô tả quy trình

Hướng dẫn **cách AI tiếp cận** bài toán:

| Kỹ thuật | Mô tả |
|----------|-------|
| **Chain-of-thought** | "Suy nghĩ từng bước trước khi trả lời" |
| **Step-by-step** | Liệt kê các bước bắt buộc |
| **Role assignment** | "Bạn là luật sư / editor / data analyst..." |
| **Constraints** | "Chỉ dùng thông tin trong tài liệu đính kèm" |
| **Examples (few-shot)** | Cho 1–2 ví dụ input/output mẫu |

Process quan trọng khi task cần **reasoning** hoặc **tuân thủ quy trình** (phân tích pháp lý, review code).

---

## Performance — Mô tả phong cách

Điều chỉnh **cách AI "cư xử"**:

- **Tone:** trang trọng, thân thiện, trung lập, thuyết phục
- **Độ chi tiết:** tóm tắt vs. deep dive
- **Perspective:** first person, third person, passive
- **Ngôn ngữ:** tiếng Việt, thuật ngữ chuyên ngành, tránh jargon

---

## Mẫu Description tổng hợp

```text
[Product] Tạo bảng so sánh 3 công cụ PM (Notion, Asana, Trello)
          — 5 tiêu chí, mỗi ô 1 câu, output" markdown table

[Process] Đọc mô tả tôi cung cấp, không bịa thêm tính năng.
          Nếu thiếu thông tin, ghi "Không rõ" thay vì đoán.

[Performance] Tone trung lập, phù hợp blog chuyên nghiệp.
              Ưu tiên góc nhìn team nhỏ (<10 người).
```

---

## Giá trị cốt lõi — tóm tắt

> **Description biến ý định mơ hồ thành brief rõ ràng** — Product cho *cái gì*, Process cho *làm sao*, Performance cho *cảm giác thế nào*.

**Công thức nhớ nhanh:**

```
Description = Product + Process + Performance (3P)
Prompt tốt = Đủ 3P + Context + Ràng buộc cụ thể
```
