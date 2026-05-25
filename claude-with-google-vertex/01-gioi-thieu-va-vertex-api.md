# Phần 1: Giới thiệu và Vertex API (Accessing Claude with the API)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Claude trên Vertex AI

Google Cloud **Vertex AI** host Claude models — inference trong perimeter GCP, tích hợp IAM, VPC Service Controls, Cloud Logging.

| Lợi ích GCP | Chi tiết |
|-------------|----------|
| Unified billing | Cùng invoice GCP |
| Security | Workload Identity, SA keysless |
| Data | GCS, BigQuery, AlloyDB cho RAG |

---

## Vertex AI Setup

1. **Enable APIs:** Vertex AI API trong project GCP  
2. **Region:** Chọn region có Claude (ví dụ `us-east5` — kiểm tra docs hiện tại)  
3. **IAM:** Role `roles/aiplatform.user` cho service account runtime  
4. **Quota:** Request quota model Claude nếu cần  

```bash
export GOOGLE_CLOUD_PROJECT="my-project"
export CLOUD_ML_REGION="us-east5"
export ANTHROPIC_VERTEX_PROJECT_ID=$GOOGLE_CLOUD_PROJECT
```

Auth: Application Default Credentials (`gcloud auth application-default login` dev; Workload Identity prod).

---

## Making a request — AnthropicVertex

```python
from anthropic import AnthropicVertex

client = AnthropicVertex(region="us-east5", project_id="my-project")

message = client.messages.create(
    model="claude-sonnet-4@20250514",  # Vertex model ID format
    max_tokens=1024,
    messages=[{"role": "user", "content": "Xin chào!"}],
)
print(message.content[0].text)
```

Cùng **Messages API** với api.anthropic.com — params `model`, `messages`, `system`, `tools` tương thích.

---

## Multi-turn conversations

Stateless — lưu history phía app (Firestore, Redis, session store):

```python
messages.append({"role": "user", "content": user_text})
response = client.messages.create(model=MODEL, max_tokens=1024, messages=messages)
messages.append({"role": "assistant", "content": response.content})
```

---

## System prompts & temperature

```python
client.messages.create(
    model=MODEL,
    max_tokens=512,
    system="Bạn là assistant GCP. Trả lời súc tích.",
    temperature=0.3,
    messages=[...],
)
```

---

## Response streaming

```python
with client.messages.stream(model=MODEL, max_tokens=1024, messages=messages) as stream:
    for text in stream.text_stream:
        print(text, end="")
```

Deploy behind Cloud Run với SSE — giảm perceived latency chatbot nội bộ.

---

## Controlling model output & structured data

Khóa Vertex thêm **controlling output** rõ hơn API course:

| Kỹ thuật | Mục đích |
|----------|----------|
| System format rules | JSON/XML only |
| Assistant prefill | Bắt đầu `{` hoặc `[` |
| `stop_sequences` | Cắt prose thừa |
| Tool schema (phần 4) | Production structured extraction |

Exercise structured data: parse JSON validate Pydantic trước ghi BigQuery.

---

## Giá trị cốt lõi — tóm tắt

> **Vertex = Messages API + GCP auth** — setup project/region/IAM đúng quan trọng bằng prompt; mọi module sau reuse cùng AnthropicVertex client.
