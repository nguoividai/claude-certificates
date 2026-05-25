# Claude with Amazon Bedrock — Tổng quan chứng chỉ

**Nguồn:** [Claude with Amazon Bedrock](https://anthropic.skilljar.com/claude-in-amazon-bedrock) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Hướng dẫn triển khai Claude qua **Amazon Bedrock** trong hệ sinh thái AWS — API boto3, tool use, RAG nâng cao (reranking, contextual retrieval), MCP, Claude Code, Computer Use và thiết kế agent.

**Điều kiện:** Python; hiểu cơ bản AWS và Amazon Bedrock.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Bedrock = managed inference** | Không host model; IAM + model ID + region — tích hợp VPC, CloudWatch, billing AWS |
| 2 | **Messages format tương thích Claude** | Cùng mental model user/assistant, tool_use — khác transport (InvokeModel / Converse API) |
| 3 | **Eval trước production** | Dataset + model/code grading — đặc biệt khi đổi model version trên Bedrock |
| 4 | **Tool use + batch trên AWS** | JSON Schema tools; batch tool giảm round-trip cho tác vụ song song |
| 5 | **RAG hybrid trên Bedrock** | Chunk + embed (Bedrock hoặc external) + BM25 + **rerank + contextual retrieval** |
| 6 | **Tối ưu inference AWS-way** | Streaming Converse, prompt caching, extended thinking trong quota region |
| 7 | **MCP + Claude Code trong enterprise AWS** | Chuẩn hóa tool cho IDE agent; Computer Use cho QA — kèm IAM least privilege |

---

## Curriculum — 9 phần

| # | Phần (Skilljar) | File tóm tắt |
|---|-----------------|--------------|
| 1 | Working with the API | [01-gioi-thieu-va-bedrock-api.md](./01-gioi-thieu-va-bedrock-api.md) |
| 2 | Prompt evaluations | [02-danh-gia-prompt.md](./02-danh-gia-prompt.md) |
| 3 | Prompt engineering | [03-ky-thuat-prompt-engineering.md](./03-ky-thuat-prompt-engineering.md) |
| 4 | Tool use | [04-tool-use.md](./04-tool-use.md) |
| 5 | Retrieval Augmented Generation | [05-rag.md](./05-rag.md) |
| 6 | Features of Claude | [06-tinh-nang-claude.md](./06-tinh-nang-claude.md) |
| 7 | Model Context Protocol | [07-mcp.md](./07-mcp.md) |
| 8 | Claude Code & Computer Use | [08-claude-code-va-computer-use.md](./08-claude-code-va-computer-use.md) |
| 9 | Agents | [09-agents-va-thiet-ke.md](./09-agents-va-thiet-ke.md) |

---

## Kết quả sau khi hoàn thành

- Gọi Claude trên Bedrock (boto3, model ID, multi-turn, streaming, structured output)
- Đánh giá và tinh chỉnh prompt có metric
- Xây RAG với hybrid search, reranking, contextual retrieval
- Tích hợp tool use / batch tool; MCP server cho client nội bộ
- Vận hành Claude Code, Computer Use và hiểu **qualities of agents** trên AWS

---

## Tài liệu tham khảo

- [Claude on Amazon Bedrock](https://docs.anthropic.com/en/api/claude-on-amazon-bedrock)
- [Amazon Bedrock User Guide](https://docs.aws.amazon.com/bedrock/)
- [Bedrock Converse API](https://docs.aws.amazon.com/bedrock/latest/userguide/conversation-inference.html)
