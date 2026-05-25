# Phần 1: Giới thiệu và Bedrock API (Working with the API)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Claude trên AWS Bedrock

Amazon Bedrock cung cấp **inference managed** cho Claude — không tự host weight; billing qua AWS, tích hợp IAM, CloudTrail, VPC endpoints.

| Lợi ích AWS | Chi tiết |
|-------------|----------|
| Compliance | Data residency theo region Bedrock |
| Identity | IAM role thay vì API key file |
| Ecosystem | Lambda, Step Functions, OpenSearch, Kendra |

**Model ID** dạng: `anthropic.claude-3-5-sonnet-20241022-v2:0` (kiểm tra [model IDs](https://docs.aws.amazon.com/bedrock/latest/userguide/model-ids.html) theo region).

---

## Truy cập API — boto3

```python
import boto3
import json

bedrock = boto3.client("bedrock-runtime", region_name="us-east-1")

body = {
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 1024,
    "messages": [{"role": "user", "content": "Xin chào!"}],
}

response = bedrock.invoke_model(
    modelId="anthropic.claude-3-5-sonnet-20241022-v2:0",
    body=json.dumps(body),
)
result = json.loads(response["body"].read())
```

**Converse API** (`converse`, `converse_stream`) — abstraction thống nhất multi-model, khuyến nghị cho app mới trên Bedrock.

---

## IAM và bảo mật

- Policy `bedrock:InvokeModel` trên model ARN cụ thể
- Không hardcode credential; dùng **IAM role** trên EC2/Lambda/EKS
- Cross-account qua role assumption nếu cần

---

## Multi-turn conversations

Giống Anthropic API: append `messages` array mỗi request — Bedrock **stateless**.

```python
messages = [
    {"role": "user", "content": [{"type": "text", "text": "Tôi là dev Python."}]},
    {"role": "assistant", "content": [{"type": "text", "text": "Chào bạn!"}]},
    {"role": "user", "content": [{"type": "text", "text": "Gợi ý thư viện HTTP."}]},
]
```

Lưu ý: content có thể là string (legacy) hoặc mảng content blocks — thống nhất một format trong app.

---

## System prompts và temperature

```python
body = {
    "anthropic_version": "bedrock-2023-05-31",
    "max_tokens": 512,
    "system": "Bạn là assistant AWS. Trả lời ngắn.",
    "temperature": 0.2,
    "messages": [...],
}
```

**Controlling model output:** Kết hợp system + `temperature` thấp + **message prefill** (assistant partial) để ép JSON/format.

---

## Streaming

```python
response = bedrock.invoke_model_with_response_stream(
    modelId=model_id,
    body=json.dumps({..., "messages": messages}),
)
for event in response["body"]:
    chunk = json.loads(event["chunk"]["bytes"])
    # delta text trong chunk type content_block_delta
```

Hoặc `converse_stream` — giảm TTFB cho chat UI trên API Gateway WebSocket.

---

## Structured data

Khóa học dùng **stop sequences** và prompt ép output sạch (JSON only):

- System: “Chỉ trả JSON hợp lệ, không markdown”
- `stop_sequences`: ["}\n", "\n\n"] tùy schema
- Production: chuyển sang **tool use** với `input_schema` (phần 4)

---

## So sánh Bedrock vs Anthropic API trực tiếp

| | Bedrock | api.anthropic.com |
|---|---------|-------------------|
| Auth | IAM | API key |
| Billing | AWS | Anthropic Console |
| Feature parity | Theo region/model | Thường mới nhất trước |
| Mục tiêu khóa | Deploy trên AWS | SDK first-party |

Mental model **Messages + content blocks** giữ nguyên — skill chuyển giữa hai nền dễ.

---

## Giá trị cốt lõi — tóm tắt

> **Bedrock = Claude Messages API behind AWS IAM** — nắm boto3/Converse, stateless multi-turn, streaming và output control trước khi layer RAG/agent.
