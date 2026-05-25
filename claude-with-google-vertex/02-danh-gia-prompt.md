# Phần 2: Đánh giá prompt (Prompt evaluation)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Eval workflow trên GCP

Pipeline giống khóa API — client là `AnthropicVertex`:

```
GCS dataset.jsonl → Cloud Run job / Vertex Pipeline
    → invoke Claude mỗi case → GCS results/
    → grading → BigQuery metrics table
```

Cố định `model`, `temperature=0`, `prompt_version` git SHA.

---

## Typical eval workflow

1. **Define success** — rubric có thể chấm tự động  
2. **Dataset** — cover edge cases domain GCP (IAM wording, quota errors)  
3. **Run** — parallel với rate limit aware backoff  
4. **Grade** — model-based + code-based  
5. **Iterate** — PR gate nếu pass rate giảm  

---

## Generating test datasets

- Export ticket support (ẩn danh) → GCS  
- Synthetic: Sonnet trên Vertex sinh Q&A → human review sample  
- Tag: `billing`, `gke`, `ambiguous`  

---

## Model-based grading

Judge prompt trả JSON scores — chạy Haiku/Sonnet Vertex làm evaluator rẻ hơn Opus generation.

Tránh **same prompt leak** — judge không thấy chain-of-thought generation nếu không cần.

---

## Code-based grading

```python
def grade(output: str) -> bool:
    data = json.loads(strip_markdown_fence(output))
    return "region" in data and data["region"] in VALID_REGIONS
```

Unit test grader cùng repo với prompt template (Cloud Build step).

---

## Exercise & quiz

Khóa có hands-on eval exercise + quiz — nhấn metric objective trước prompt tweak.

---

## Giá trị cốt lõi — tóm tắt

> **Trên Vertex, eval là CI gate** — lưu dataset/result trên GCS + BigQuery để team ML ops audit regression model upgrade.
