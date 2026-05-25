# Phần 2: Đánh giá prompt (Prompt evaluations)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Eval trên môi trường Bedrock

Khi prompt chạy qua Bedrock, eval pipeline **giống** Anthropic API — chỉ thay client invoke:

```python
def invoke_bedrock(messages, system="", temperature=0):
    body = {
        "anthropic_version": "bedrock-2023-05-31",
        "max_tokens": 1024,
        "system": system,
        "temperature": temperature,
        "messages": messages,
    }
    resp = bedrock.invoke_model(modelId=MODEL_ID, body=json.dumps(body))
    return json.loads(resp["body"].read())
```

**Lưu ý AWS:** Rate limit theo account/region; dùng backoff (boto3 retry) khi chạy dataset lớn trên Lambda.

---

## Evaluation workflow

1. **Rubric** — tiêu chí pass/fail có thể kiểm tra  
2. **Dataset** — input đa dạng, tag theo loại lỗi  
3. **Run** — cố định model ID + version Bedrock  
4. **Grade** — model-based và/hoặc code-based  
5. **Iterate** — chỉ promote prompt khi pass rate ≥ ngưỡng  

Version **model ID Bedrock** trong metadata eval — upgrade model Anthropic trên Bedrock có thể đổi behavior im lặng.

---

## Generating test datasets

| Kỹ thuật | Ứng dụng Bedrock |
|----------|------------------|
| Log S3 (ẩn danh) | Replay production queries |
| Synthetic | Haiku/Sonnet trên Bedrock sinh case |
| Golden set | Compliance, support macros |

Export JSON lên S3; Step Functions map invoke từng case — pattern serverless eval.

---

## Model-based grading

Judge chạy trên **cùng Bedrock** hoặc model rẻ hơn:

```text
Đánh giá OUTPUT theo RUBRIC. Trả JSON {"pass": bool, "score": 1-5, "reason": "..."}
```

Calibration: sample 50 case judge vs human trước khi tin metric tự động.

---

## Code-based grading

Phù hợp output có cấu trúc (JSON billing, ticket classification):

```python
def grade(output):
    data = json.loads(extract_json(output))
    assert data["category"] in ALLOWED
    return True
```

Kết hợp: code gate format → model gate chất lượng nội dung.

---

## Iterative improvement trên AWS

```
S3 dataset → Lambda/ECS eval runner → DynamoDB results
         → QuickSight dashboard pass rate by tag
         → PR gate (CI fail nếu regression)
```

Khóa học nhấn **đo trước khi tinh chỉnh prompt** — đặc biệt khi team nhiều người share prompt template trên Parameter Store.

---

## Giá trị cốt lõi — tóm tắt

> **Bedrock không thay thế eval** — nếu không có dataset + grading, đổi region/model/version AWS vẫn có thể phá production prompt.
