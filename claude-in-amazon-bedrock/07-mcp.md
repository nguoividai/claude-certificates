# Phần 7: Model Context Protocol trên Bedrock (MCP)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## MCP trong kiến trúc AWS

MCP tách **integration code** khỏi **Bedrock invoke loop**:

```
Claude Code / Custom client (MCP)
        ↕ MCP (stdio/SSE)
   MCP Server (ECS, local)
        ↕ AWS SDK
   DynamoDB, S3, Secrets Manager
```

Bedrock vẫn là **brain**; MCP server là **hands** vào dịch vụ AWS.

---

## MCP clients & project setup

Khóa học: Python MCP server + client test — pattern deploy server container trên ECS/Fargate, client trên developer laptop hoặc CI.

Environment variables cho AWS credentials qua **IAM task role**, không static keys trong image.

---

## Defining tools with MCP

```python
Tool(
    name="get_incident",
    description="Lấy incident PagerDuty theo ID",
    inputSchema={"type": "object", "properties": {"id": {"type": "string"}}, "required": ["id"]},
)
```

Client map MCP tool → Bedrock `tools` array khi build agent tự custom — hoặc Claude Code gọi trực tiếp MCP không qua Bedrock (tùy app).

---

## Server inspector

Debug server độc lập: list/call tools, xem latency — trước khi gắn vào agent có quyền production AWS.

---

## Resources & prompts

| Primitive | AWS use case |
|-----------|--------------|
| **Resources** | Expose S3 prefix listing, runbook URIs |
| **Prompts** | Template `/triage-incident`, `/summarize-cw-log` |

User chọn prompt → client inject vào session → có thể kết hợp Bedrock invoke cho generation step.

---

## MCP review trên enterprise

- Audit tools có thể **write** (delete S3, update DynamoDB)  
- Network: MCP server trong private subnet  
- Bedrock **Guardrails** (nếu bật) áp trên output sau tool loop  

---

## Giá trị cốt lõi — tóm tắt

> **MCP chuẩn hóa tích hợp AWS cho Claude agents** — một server phục vụ IDE, chatbot nội bộ, và Lambda orchestrator; Bedrock giữ vai trò inference.
