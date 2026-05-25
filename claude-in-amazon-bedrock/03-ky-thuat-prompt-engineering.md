# Phần 3: Kỹ thuật prompt engineering (Prompt engineering)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Lộ trình cải thiện prompt (khóa học)

Khóa bắt đầu từ prompt meal plan đơn giản → tinh chỉnh dần qua bốn kỹ thuật — áp dụng **y hệt** cho mọi invoke Bedrock.

---

## Clear and direct

- Dòng đầu = động từ hành động  
- Loại filler (“hãy”, “nếu có thể”) khi không cần lịch sự  
- Một objective chính mỗi template  

**Bedrock tip:** System prompt dài + static → đặt đầu request để tận dụng **prompt caching** (phần 6) trên model hỗ trợ.

---

## Being specific

Thêm constraints đo được:

- Calories, macro, allergen exclusions  
- Format bảng Markdown  
- Số ngày / số bữa cố định  

Prefill assistant trên Bedrock:

```python
messages = [
    {"role": "user", "content": "..."},
    {"role": "assistant", "content": "{"},  # ép JSON object
]
```

---

## Structure with XML tags

```xml
<user_profile>
  <diet>vegetarian</diet>
  <calories>2000</calories>
</user_profile>

<instructions>
Tạo meal plan 7 ngày. Output JSON array.
</instructions>
```

XML tách **data user** khỏi **instructions** — giảm model follow nhầm field là lệnh.

---

## Providing examples

Few-shot trong `<examples>` — dạy format JSON và edge case (vegan + gluten-free).

Sau mỗi revision prompt → chạy lại eval trên Bedrock (phần 2).

---

## Output control trên AWS

| Mục tiêu | Kỹ thuật |
|----------|----------|
| JSON strict | XML + prefill + tool schema |
| Prose ngắn | max_tokens + “≤ 150 từ” |
| Classification | temperature 0 + enum trong examples |

---

## Giá trị cốt lõi — tóm tắt

> **Prompt engineering trên Bedrock = cùng nguyên tắc Claude, khác transport** — rõ ràng, cụ thể, XML, ví dụ; validate bằng eval trước khi deploy Lambda/ECS.
