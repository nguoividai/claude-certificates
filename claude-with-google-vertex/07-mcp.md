# Phần 7: Model Context Protocol trên Vertex (MCP)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## MCP architecture trên GCP

```
Claude Code / Custom agent
       ↕ MCP
MCP Server (Cloud Run)
       ↕ Google APIs
GCS, BigQuery, Cloud Logging, Secret Manager
```

Vertex Claude invoke nằm trong client; MCP server expose GCP operations chuẩn hóa.

---

## Project setup

- Python/TS MCP SDK  
- Deploy server Cloud Run với **service account** least privilege  
- Client config trỏ URL SSE hoặc stdio local dev  

---

## Defining tools, resources, prompts

| Primitive | GCP example |
|-----------|-------------|
| Tools | `list_gcs_prefix`, `run_bq_query_readonly` |
| Resources | `gcs://bucket/runbooks/` listing |
| Prompts | `/analyze-log`, `/draft-incident` |

**Server inspector:** debug trước khi model autonomous gọi production project.

---

## Implementing client

Client list_tools → map sang Bedrock/Vertex `tools` nếu build unified agent — hoặc Claude Code consume MCP trực tiếp.

---

## MCP review

- Tools write (delete bucket) cần approval human  
- VPC-SC perimeter cho server  
- Audit log every tool invocation  

Quiz khóa xác nhận hiểu server/client/tools/resources/prompts.

---

## Giá trị cốt lõi — tóm tắt

> **MCP = lớp tích hợp GCP tái sử dụng** — một Cloud Run MCP server phục vụ Claude Code, internal chatbot Vertex, và automation CI.
