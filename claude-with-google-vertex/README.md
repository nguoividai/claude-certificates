# Claude with Google Vertex AI — Tổng quan chứng chỉ

**Nguồn:** [Claude with Google Cloud's Vertex AI](https://anthropic.skilljar.com/claude-with-google-vertex) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Triển khai Claude qua **Google Cloud Vertex AI** — setup GCP, Messages API trên Vertex, eval/prompt engineering, tool use, RAG (reranking, contextual retrieval), MCP, Claude Code, Computer Use, agents & workflows.

**Điều kiện:** Python; kinh nghiệm GCP; hiểu JSON.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Vertex = Claude trong GCP boundary** | IAM, VPC-SC, billing GCP, model trong region |
| 2 | **AnthropicVertex client** | SDK `anthropic[vertex]` — cùng Messages API, khác auth GCP |
| 3 | **Eval-driven prompt trên GCP** | Dataset trên GCS; grading trước deploy Cloud Run/GKE |
| 4 | **Tool use + batch tool** | Giảm round-trip; structured tools cho pipeline Dataflow |
| 5 | **RAG Vertex-native** | Chunk + embed (Vertex AI Embeddings) + BM25 + rerank + contextual retrieval |
| 6 | **Feature parity có kiểm tra** | Thinking, vision, PDF, citations, caching — theo model/region Vertex |
| 7 | **MCP + Claude Code + workflows** | Chuẩn tích hợp tool; orchestration parallel/chain/route trên GCP |

---

## Curriculum — 9 phần

| # | Phần (Skilljar) | File tóm tắt |
|---|-----------------|--------------|
| 1 | Accessing Claude with the API | [01-gioi-thieu-va-vertex-api.md](./01-gioi-thieu-va-vertex-api.md) |
| 2 | Prompt evaluation | [02-danh-gia-prompt.md](./02-danh-gia-prompt.md) |
| 3 | Prompt engineering techniques | [03-ky-thuat-prompt-engineering.md](./03-ky-thuat-prompt-engineering.md) |
| 4 | Tool use with Claude | [04-tool-use.md](./04-tool-use.md) |
| 5 | Retrieval Augmented Generation | [05-rag.md](./05-rag.md) |
| 6 | Features of Claude | [06-tinh-nang-claude.md](./06-tinh-nang-claude.md) |
| 7 | Model Context Protocol | [07-mcp.md](./07-mcp.md) |
| 8 | Claude Code & Computer Use | [08-claude-code-va-computer-use.md](./08-claude-code-va-computer-use.md) |
| 9 | Agents and workflows | [09-agents-va-workflows.md](./09-agents-va-workflows.md) |

---

## Kết quả sau khi hoàn thành

- Cấu hình Vertex AI và gọi Claude qua Anthropic Vertex SDK
- Xây pipeline eval, prompt engineering, tool use (kể batch tool)
- Triển khai RAG với reranking và contextual retrieval trên GCP
- Dùng MCP, Claude Code, Computer Use và thiết kế workflow/agent

---

## Tài liệu tham khảo

- [Claude on Vertex AI](https://docs.anthropic.com/en/api/claude-on-vertex-ai)
- [Vertex AI documentation](https://cloud.google.com/vertex-ai/docs)
- [Anthropic Vertex SDK](https://github.com/anthropics/anthropic-sdk-python)
