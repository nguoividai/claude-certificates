# Phần 4: Delegation (Phân công)

**Chứng chỉ:** AI Fluency: Framework & Foundations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-framework-foundations)

---

## Delegation là gì?

**Delegation** là năng lực quyết định **việc nào giao cho AI**, **việc nào giữ lại**, và **ở mức độ tham gia nào** — dựa trên hiểu biết về bản thân, bài toán và nền tảng AI.

Delegation không phải "giao hết cho AI" hay "không dùng AI" — mà là **phân chia có chủ đích**.

---

## Ba chế độ Delegation

| Chế độ | Mô tả | Ví dụ |
|--------|-------|-------|
| **Automation** | AI thực hiện gần như toàn bộ; con người chỉ đặt mục tiêu ban đầu | Định dạng lại CSV, dịch đoạn văn chuẩn |
| **Augmentation** | AI hỗ trợ; con người dẫn dắt và hoàn thiện | Brainstorm ý tưởng → bạn chọn và phát triển |
| **Agency** | Con người giữ quyền quyết định; AI chỉ tư vấn/phản biện | Quyết định chiến lược, phán đoán đạo đức |

→ Hầu hết công việc chất lượng cao nằm ở **Augmentation** hoặc **Agency**, không phải Automation thuần.

---

## Problem awareness (Nhận thức bài toán)

Trước khi delegate, hỏi:

1. **Mục tiêu thực sự là gì?** (output cuối vs. quá trình học hỏi)
2. **Rủi ro nếu sai?** (thấp → có thể automation cao hơn; cao → giữ human-in-the-loop)
3. **Tôi có đủ domain knowledge để đánh giá output không?** (Discernment)
4. **Có yêu cầu minh bạch/pháp lý không?** (Diligence)

---

## Platform awareness (Nhận thức nền tảng)

Hiểu công cụ AI bạn dùng:

| Yếu tố | Ảnh hưởng đến Delegation |
|--------|--------------------------|
| Loại model / phiên bản | Khả năng reasoning, coding, đa modal |
| Context window | Độ dài tài liệu xử lý được |
| Công cụ tích hợp (tools, RAG, web) | Việc cần dữ liệu mới có thể delegate không |
| Chính sách privacy | Dữ liệu nhạy cảm có được gửi lên cloud không |

---

## Lập kế hoạch dự án với Delegation

Quy trình gợi ý cho dự án nhiều bước:

```
1. Liệt kê subtask
2. Gán mỗi subtask: Human / AI / Hybrid
3. Chọn chế độ: Automation | Augmentation | Agency
4. Xác định điểm kiểm tra (Discernment checkpoints)
5. Ghi nhận trách nhiệm cuối (Diligence)
```

**Ví dụ — viết báo cáo:**

| Subtask | Delegate | Chế độ |
|---------|----------|--------|
| Thu thập outline | AI | Augmentation |
| Nghiên cứu số liệu | Human + AI | Agency (AI gợi ý nguồn, human xác minh) |
| Viết draft | AI | Augmentation |
| Kiểm tra fact | Human | Agency |
| Chỉnh tone cuối | Human | Agency |

---

## Giá trị cốt lõi — tóm tắt

> **Delegation tốt = đúng việc, đúng mức, đúng lúc** — không phải maximize hay minimize việc dùng AI.

**Công thức nhớ nhanh:**

```
Delegation = Problem awareness + Platform awareness + Chế độ (Automation/Augmentation/Agency)
Rủi ro cao → Agency + Diligence mạnh
Rủi ro thấp, lặp lại → Automation có thể phù hợp
```
