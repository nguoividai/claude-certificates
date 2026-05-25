# Phần 3: Kỹ thuật prompt engineering (Prompt engineering techniques)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Nguyên tắc nền: rõ ràng và trực tiếp (clear and direct)

- **Câu đầu = hành động:** “Tạo…”, “Phân loại…”, “Trích xuất…” — không lời dẫn dài
- **Một nhiệm vụ chính** mỗi prompt; tách task phức tạp thành chuỗi bước
- Tránh mơ hồ: “tốt hơn”, “ngắn” → thay bằng số từ, format, ví dụ

**Trước:** *Hãy giúp tôi với bữa ăn.*  
**Sau:** *Tạo thực đơn 7 ngày cho người ăn chay, mỗi ngày 3 bữa, kèm calories ước tính.*

---

## Cụ thể hóa (being specific)

Thêm ràng buộc có thể kiểm tra:

| Lớp ràng buộc | Ví dụ |
|---------------|-------|
| Đối tượng | “Người mới tập gym, không dụng cụ” |
| Format | “Markdown table, cột: Ngày | Bữa | Món | Cal” |
| Giới hạn | “Không quá 150 từ mỗi ngày” |
| Quy trình | “Bước 1: liệt kê protein. Bước 2: …” |

**Prefill assistant:** Bắt đầu turn assistant với `{` hoặc `<json>` để ép format (kết hợp Messages API `assistant` message cuối trước khi model sinh tiếp).

---

## Cấu trúc bằng XML tags

Claude được train ưu tiên phân tách ngữ cảnh bằng XML:

```xml
<documents>
  <document index="1">
    <source>policy.pdf</source>
    <document_content>{{chunk}}</document_content>
  </document>
</documents>

<instructions>
Trả lời chỉ dựa trên documents. Nếu không đủ thông tin, nói "không có trong tài liệu".
</instructions>

<question>{{user_question}}</question>
```

| Tag thường dùng | Mục đích |
|-----------------|----------|
| `<instructions>` | Nhiệm vụ chính |
| `<context>` / `<documents>` | RAG, nhiều nguồn |
| `<example>` | Few-shot |
| `<thinking>` | (Tùy workflow) suy luận tách khỏi đáp án |

**Lợi ích:** Giảm nhầm lẫn giữa data và lệnh; dễ cache block system/instructions.

---

## Ví dụ (providing examples)

**Zero-shot:** Chỉ mô tả task.  
**Few-shot:** 1–3 cặp input/output mẫu trong `<example>`.

```xml
<examples>
  <example>
    <input>Refund trong 7 ngày</input>
    <output>{"intent": "refund", "eligible": true}</output>
  </example>
  <example>
    <input>Muốn đổi size</input>
    <output>{"intent": "exchange", "eligible": true}</output>
  </example>
</examples>

Classify: {{user_message}}
```

Examples dạy **format**, **tone**, và **edge case** hiệu quả hơn mô tả dài.

---

## Ma trận kỹ thuật theo use case

| Use case | Kỹ thuật ưu tiên |
|----------|------------------|
| Classification | Few-shot + JSON + temperature 0 |
| Summarization | Role system + giới hạn độ dài |
| RAG Q&A | XML documents + “chỉ từ context” |
| Code gen | Spec + ví dụ I/O + language version |

---

## Liên kết với eval (phần 2)

Mỗi thay đổi prompt engineering nên chạy lại eval dataset:

1. Baseline pass rate  
2. Thêm XML / examples → đo delta  
3. Giữ thay đổi chỉ khi metric cải thiện hoặc không regression trên tag quan trọng

---

## Giá trị cốt lõi — tóm tắt

> **Prompt engineering với Claude = giảm ambiguity:** câu lệnh trực tiếp, ràng buộc đo được, XML tách lớp, ví dụ minh họa format — sau đó **đo bằng eval**, không đo bằng cảm giác.
