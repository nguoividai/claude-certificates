# Building with the Claude API — Tổng quan chứng chỉ

**Nguồn:** [Building with the Claude API](https://anthropic.skilljar.com/claude-with-the-anthropic-api) — Anthropic Academy (Skilljar)

**Mô tả khóa học:** Khóa video toàn diện dạy tích hợp Claude vào ứng dụng qua **Anthropic API** — từ request cơ bản, đánh giá prompt, tool use, RAG, tính năng nâng cao, MCP, đến kiến trúc agent và workflow.

**Điều kiện:** Thành thạo Python; hiểu cơ bản JSON.

---

## Giá trị cốt lõi của toàn khóa

| # | Giá trị | Ý nghĩa thực tế |
|---|---------|-----------------|
| 1 | **Messages API là trung tâm** | Mọi tương tác qua `messages` với `role`, `content` blocks — không “chat completion” kiểu legacy |
| 2 | **Đo trước khi tối ưu prompt** | Eval workflow + dataset + grading (model/code) trước khi chỉnh prompt production |
| 3 | **Tool use = vòng lặp agent tối thiểu** | Claude chọn tool → bạn chạy → `tool_result` → Claude tiếp tục — hiểu message blocks là bắt buộc |
| 4 | **RAG = retrieve + augment + generate** | Chunking, embedding, BM25, multi-index — không chỉ “nhét PDF vào prompt” |
| 5 | **Tối ưu chi phí/latency có chủ đích** | Prompt caching, streaming, extended thinking — biết tradeoff từng tính năng |
| 6 | **MCP chuẩn hóa tích hợp** | Server/client, tools, resources, prompts — tái sử dụng giữa Claude Desktop, Code, API |
| 7 | **Workflow ≠ Agent** | Chaining/routing/parallelization có kiểm soát; agent tự quyết khi task mở và rủi ro chấp nhận được |

---

## Curriculum — 9 phần

| # | Phần (Skilljar) | File tóm tắt |
|---|-----------------|--------------|
| 1 | Accessing Claude with the API | [01-gioi-thieu-va-truy-cap-api.md](./01-gioi-thieu-va-truy-cap-api.md) |
| 2 | Prompt evaluation | [02-danh-gia-prompt.md](./02-danh-gia-prompt.md) |
| 3 | Prompt engineering techniques | [03-ky-thuat-prompt-engineering.md](./03-ky-thuat-prompt-engineering.md) |
| 4 | Tool use with Claude | [04-tool-use.md](./04-tool-use.md) |
| 5 | RAG and Agentic Search | [05-rag.md](./05-rag.md) |
| 6 | Features of Claude | [06-tinh-nang-claude.md](./06-tinh-nang-claude.md) |
| 7 | Model Context Protocol | [07-mcp.md](./07-mcp.md) |
| 8 | Anthropic apps — Claude Code & Computer Use | [08-claude-code-va-computer-use.md](./08-claude-code-va-computer-use.md) |
| 9 | Agents and workflows | [09-agents-va-workflows.md](./09-agents-va-workflows.md) |

---

## Kết quả sau khi hoàn thành

Sau khóa học, bạn có thể:

- Gọi Anthropic API với API key, multi-turn, system prompt, temperature, streaming, structured output
- Thiết kế pipeline đánh giá prompt với dataset và grading tự động
- Viết prompt rõ ràng (XML tags, examples) và tích hợp custom tools + built-in tools
- Xây pipeline RAG (chunk → embed → retrieve → generate) kèm BM25 và multi-index
- Bật extended thinking, vision/PDF, citations, prompt caching, code execution, Files API
- Triển khai MCP server/client và phân biệt workflow có kiểm soát vs agent tự chủ

---

## Tài liệu tham khảo chính thức

- [Anthropic API Reference](https://docs.anthropic.com/en/api/messages)
- [Tool use](https://docs.anthropic.com/en/docs/build-with-claude/tool-use)
- [Prompt caching](https://docs.anthropic.com/en/docs/build-with-claude/prompt-caching)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Claude Code](https://code.claude.com/docs)
