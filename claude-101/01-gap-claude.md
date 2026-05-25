# Phần 1: Gặp Claude (Meet Claude)

**Chứng chỉ:** Claude 101  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-101)

---

## Claude là gì?

**Claude** là mô hình AI của Anthropic được thiết kế để **hỗ trợ suy nghĩ, soạn thảo và phân tích** — không chỉ trả lời câu hỏi ngắn. Bạn có thể dùng Claude để:

- Brainstorm ý tưởng và cấu trúc tài liệu
- Tóm tắt, so sánh và phân tích thông tin dài
- Viết và chỉnh sửa email, báo cáo, code, slide outline
- Học chủ đề mới qua hội thoại có ngữ cảnh

Claude hoạt động theo hướng **đối tác làm việc**: bạn đưa mục tiêu và ràng buộc; Claude đề xuất bản nháp; bạn quyết định và tinh chỉnh.

---

## Cuộc trò chuyện đầu tiên

### Cách bắt đầu

1. Truy cập [claude.ai](https://claude.ai) hoặc mở **Claude Desktop**
2. Chọn model phù hợp (nếu có nhiều tùy chọn theo gói đăng ký)
3. Gõ yêu cầu tự nhiên — không cần cú pháp đặc biệt

### Cấu trúc prompt cơ bản

| Thành phần | Ví dụ |
|------------|-------|
| **Mục tiêu** | "Viết email follow-up sau cuộc họp sales" |
| **Ngữ cảnh** | "Khách hàng quan tâm gói Enterprise, họ hỏi về bảo mật" |
| **Ràng buộc** | "Tối đa 150 từ, giọng chuyên nghiệp nhưng thân thiện" |
| **Định dạng đầu ra** | "Bullet 3 điểm chính + 1 CTA rõ ràng" |

### Mẹo thực hành

- **Một task một lần** — tách yêu cầu phức tạp thành các bước
- **Cho ví dụ** — "Viết giống tone email này: …" thường hiệu quả hơn mô tả trừu tượng
- **Yêu cầu Claude hỏi lại** — "Hỏi tôi 3 câu trước khi viết" khi thiếu thông tin
- **Iterate** — "Ngắn hơn", "Thêm số liệu", "Dịch sang tiếng Việt" là các follow-up hợp lệ

---

## Cải thiện kết quả (Getting better results)

### Nguyên tắc prompt engineering cơ bản

| Nguyên tắc | Mô tả |
|------------|-------|
| **Be specific** | Càng cụ thể về audience, độ dài, tone → càng ít chỉnh sửa |
| **Provide context** | Background, ràng buộc nghiệp vụ, stakeholder |
| **Assign a role** | "Bạn là technical writer senior…" định hình góc nhìn |
| **Request structure** | Outline, bảng, JSON, checklist — format rõ ràng |
| **Chain of thought (khi cần)** | "Suy nghĩ từng bước trước khi trả lời" cho bài toán phức tạp |

### Khi kết quả chưa đúng

1. **Chỉ rõ phần sai** — "Đoạn 2 quá kỹ thuật, viết lại cho PM đọc"
2. **Thêm negative constraint** — "Không dùng jargon, không quá 200 từ"
3. **Regenerate hoặc edit inline** — chọn cách nhanh nhất cho từng lần
4. **Tách session** — chủ đề mới nên chat mới để tránh nhiễu ngữ cảnh

### Giới hạn cần nhớ

- Claude không truy cập internet mặc định (trừ khi bật tính năng tìm kiếm / connector)
- Kiến thức có cutoff — xác minh số liệu, ngày tháng, quy định pháp lý quan trọng
- Bạn chịu trách nhiệm nội dung cuối — đặc biệt với dữ liệu khách hàng và quyết định chuyên môn

---

## Claude Desktop: Chat, Cowork, Code

Ứng dụng desktop gom ba chế độ làm việc:

| Chế độ | Mục đích | Khi nào dùng |
|--------|----------|--------------|
| **Chat** | Hội thoại, soạn thảo, phân tích | Brainstorm, viết, Q&A, review văn bản |
| **Cowork** | Agent thực hiện tác vụ đa bước trên máy | Tạo file, tổ chức thư mục, workflow tự động có giám sát |
| **Code** | Trợ lý lập trình agentic | Đọc/sửa repo, chạy lệnh, PR workflow (liên quan Claude Code) |

**Quy tắc chọn nhanh:**

```
Văn bản / ý tưởng     → Chat
Tác vụ file + nhiều bước trên desktop → Cowork
Code trong repo       → Code (terminal/IDE)
```

---

## Giá trị cốt lõi — tóm tắt

> **Claude 101 bắt đầu từ thói quen prompt tốt và chọn đúng chế độ desktop** — nền tảng cho mọi phần sau (Projects, Artifacts, tích hợp công cụ).

**Công thức nhớ nhanh:**

```
Prompt hiệu quả = Mục tiêu + Ngữ cảnh + Ràng buộc + (tùy chọn) Ví dụ
Desktop = Chat | Cowork | Code — chọn theo loại công việc
Kết quả tốt = iterate có chủ đích, không mong một shot perfect
```
