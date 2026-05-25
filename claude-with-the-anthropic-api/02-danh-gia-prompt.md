# Phần 2: Đánh giá prompt (Prompt evaluation)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Vì sao cần eval?

Prompt engineering “cảm giác đúng” không đủ cho production. **Prompt evaluation** đo chất lượng đầu ra trên tập test cố định trước khi deploy hoặc sau mỗi thay đổi model/prompt.

| Không có eval | Có eval |
|---------------|---------|
| Regression im lặng khi đổi model | Phát hiện % pass giảm |
| Tranh luận chủ quan | Metric có thể lặp lại |
| Fix một case, hỏng mười case | Dataset đa dạng bắt regression |

---

## Eval workflow điển hình

```
1. Định nghĩa tiêu chí thành công (rubric)
2. Tạo / thu thập test dataset (input + kỳ vọng)
3. Chạy prompt trên toàn dataset → lưu outputs
4. Grade (model-based và/hoặc code-based)
5. Phân tích failure → chỉnh prompt → lặp
```

**Artifact cần version control:** prompt template, dataset JSON/CSV, rubric, kết quả run (commit hash / model ID).

---

## Tạo test dataset

| Nguồn | Ưu điểm | Nhược điểm |
|-------|---------|------------|
| Log production (ẩn danh) | Realistic | Có thể thiếu edge case |
| Hand-crafted | Kiểm soát edge case | Tốn công |
| Synthetic (Claude sinh case) | Nhanh, đa dạng | Cần human review |

**Cấu trúc mỗi case gợi ý:**

```json
{
  "id": "meal-042",
  "input": {"user_message": "Ăn chay, không gluten, 2000 kcal"},
  "reference": "optional gold answer hoặc constraints",
  "tags": ["dietary", "edge-case"]
}
```

Cover: happy path, ambiguous input, adversarial / jailbreak nhẹ, đa ngôn ngữ nếu cần.

---

## Chạy eval (running the eval)

```python
results = []
for case in dataset:
    response = client.messages.create(
        model=model_id,
        max_tokens=1024,
        system=system_prompt,
        messages=[{"role": "user", "content": case["input"]}],
    )
    results.append({
        "id": case["id"],
        "output": response.content[0].text,
    })
```

- Cố định `temperature=0` khi so sánh prompt A/B  
- Ghi `model`, `prompt_version`, timestamp  
- Batch / parallel hóa cho dataset lớn (chú ý rate limit)

---

## Model-based grading

Dùng Claude (thường model rẻ/nhanh) làm **judge** theo rubric:

```text
Bạn là evaluator. Cho INPUT, OUTPUT, và TIÊU CHÍ.
Trả lời JSON: {"pass": true/false, "score": 1-5, "reason": "..."}
```

| Ưu | Nhược |
|----|-------|
| Đánh giá semantic, tone, hữu ích | Chi phí + variance |
| Linh hoạt tiêu chí mềm | Cần calibration với human |

**Best practice:** Judge model khác generation model; few-shot examples trong judge prompt; double-run nếu score sát ngưỡng.

---

## Code-based grading

Phù hợp khi output **có cấu trúc**:

- `json.loads()` thành công
- Schema validation (Pydantic, jsonschema)
- Regex / unit test trên field
- So khớp exact cho classification

```python
def grade(case, output):
    try:
        data = json.loads(output)
        assert "calories" in data
        assert 1500 <= data["calories"] <= 2500
        return True
    except Exception:
        return False
```

Kết hợp **code trước, model sau**: code loại format fail; model chấm chất lượng nội dung.

---

## Metric và ngưỡng deploy

| Metric | Ý nghĩa |
|--------|---------|
| Pass rate | % case đạt tiêu chí |
| Average score | Trung bình rubric 1–5 |
| Failure by tag | Nhóm lỗi theo `tags` |

Đặt **ngưỡng tối thiểu** (ví dụ ≥ 92% pass) trước khi merge prompt mới.

---

## Giá trị cốt lõi — tóm tắt

> **Prompt tốt = prompt đo được:** dataset đại diện + grading lặp lại + vòng lặch có chủ đích — giống unit test cho LLM layer.

**Anti-pattern:** Chỉ test 3 câu hỏi tay trên chat UI rồi ship production.
