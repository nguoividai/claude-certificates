# Phần 3: Generative AI — Phần 1 (Deep Dive: What is Generative AI?)

**Chứng chỉ:** AI Fluency: Framework & Foundations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-framework-foundations)

---

## Generative AI là gì?

**Generative AI** (AI sinh) là hệ thống AI có thể **tạo nội dung mới** — văn bản, hình ảnh, code, âm thanh — dựa trên mẫu đã học từ dữ liệu huấn luyện.

Khác với AI phân loại (phân loại email spam/không spam), Gen AI **sinh ra** output mới cho mỗi lần yêu cầu.

---

## Cách Gen AI "suy nghĩ" (mental model cơ bản)

Mô hình ngôn ngữ lớn (LLM) như Claude hoạt động chủ yếu bằng **dự đoán token tiếp theo** — chọn từ/cụm từ có khả năng cao nhất tiếp theo dựa trên ngữ cảnh.

→ Output **có vẻ hợp lý** nhưng không phải lúc nào cũng **đúng sự thật**.

| Đặc điểm | Ý nghĩa thực tế |
|----------|-----------------|
| Xác suất, không phải cơ sở dữ liệu | Có thể "bịa" thông tin nghe có vẻ đúng (hallucination) |
| Huấn luyện trên dữ liệu cũ | Kiến thức có giới hạn thời gian (knowledge cutoff) |
| Phụ thuộc prompt | Cùng model, prompt khác → kết quả khác hẳn |

*Chi tiết sâu hơn:* xem khóa [AI Capabilities and Limitations](../ai-capabilities-and-limitations/README.md).

---

## Khả năng (Capabilities)

Gen AI mạnh ở:

| Lĩnh vực | Ví dụ |
|----------|-------|
| **Tổng hợp & diễn giải** | Tóm tắt tài liệu dài, giải thích khái niệm |
| **Soạn thảo & biên tập** | Email, báo cáo, outline, đa ngôn ngữ |
| **Brainstorm & khám phá** | Ý tưởng, phương án, góc nhìn thay thế |
| **Code & logic cơ bản** | Viết script, debug, giải thích code |
| **Định dạng & cấu trúc** | Chuyển bullet → bảng, JSON → prose |

---

## Giới hạn (Limitations)

| Giới hạn | Hệ quả |
|----------|--------|
| **Hallucination** | Thông tin sai nhưng tự tin — cần Discernment + xác minh |
| **Không có trải nghiệm thực** | Không "hiểu" thế giới như con người |
| **Context window** | Không nhớ vô hạn — tài liệu quá dài cần chia nhỏ |
| **Không cập nhật real-time** (trừ khi có công cụ) | Cần kiểm tra thông tin thời sự |
| **Thiếu phán đoán đạo đức/ngữ cảnh** | Con người phải quyết định cuối cùng |

---

## Tại sao phần này quan trọng cho 4D?

- **Delegation:** Biết AI giỏi/kém việc gì → phân công đúng
- **Description:** Hiểu cơ chế → mô tả phù hợp với cách AI hoạt động
- **Discernment:** Nhận biết loại lỗi điển hình → đánh giá có mục tiêu
- **Diligence:** Không tin mù quáng → xác minh trước khi dùng

---

## Giá trị cốt lõi — tóm tắt

> **Gen AI là công cụ sinh nội dung mạnh nhưng không infallible** — AI Fluency bắt đầu từ việc hiểu nó *làm được gì* và *không làm được gì*.

**Công thức nhớ nhanh:**

```
Gen AI = Dự đoán token + Mẫu từ dữ liệu huấn luyện
Mạnh = Tổng hợp, soạn thảo, brainstorm, code cơ bản
Yếu = Sự thật tuyệt đối, kinh nghiệm thực, phán đoán cuối cùng
```
