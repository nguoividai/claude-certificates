# Phần 9: Agents và Workflows (Agents and workflows)

**Chứng chỉ:** Building with the Claude API  
**Nguồn:** [Anthropic Skilljar](https://anthropic.skilljar.com/claude-with-the-anthropic-api)

---

## Workflow vs Agent

| | **Workflow** | **Agent** |
|---|--------------|-----------|
| Luồng | Định sẵn / graph | Model tự quyết bước tiếp |
| Dự đoán | Cao | Thấp hơn |
| Debug | Dễ | Khó hơn |
| Phù hợp | Pipeline rõ ràng | Task mở, cần khám phá |

Khóa học nhấn: **bắt đầu workflow**; chỉ nâng agent khi routing/tool loop thực sự cần autonomy.

---

## Parallelization workflows

Chia task độc lập, chạy **song song** nhiều Claude call, aggregate:

```
Input doc dài → [Summary chunk 1] ∥ [Summary chunk 2] ∥ [Summary chunk 3] → Merge
```

| Ưu | Nhược |
|----|-------|
| Giảm wall-clock time | Chi phí token tăng |
| Map-reduce pattern | Cần bước merge chất lượng |

Implement: `asyncio.gather`, queue workers, hoặc orchestration (Temporal, LangGraph).

---

## Chaining workflows

Output bước N → input bước N+1 **tuần tự**:

```
Extract entities → Lookup DB → Draft email → Style check
```

Mỗi bước prompt/tool riêng — dễ test từng stage với eval (phần 2).

**Contract giữa bước:** JSON schema cố định; fail fast nếu parse lỗi.

---

## Routing workflows

**Router** (rule, classifier nhỏ, hoặc Haiku) chọn nhánh:

```
User message → Router → {Support FAQ | Billing | Technical deep}
                              ↓              ↓            ↓
                           prompt A       prompt B     tools+C
```

Giảm cost — chỉ nhánh phức tạp mới gọi Opus/tools nặng.

---

## Agents and tools

**Agent** = vòng lặp:

```
while not done:
  observation → Claude (tools) → action → environment update
```

Tools: search, code exec, MCP, computer use. Cần:

- **Max iterations** / budget token
- **Stop conditions** (tool trả `complete`, user approve)
- **Environment inspection** — agent đọc state trước khi act (log, file tree, screenshot)

---

## Environment inspection

Trước khi sửa production, agent nên **gather context**:

- `Read` / `Grep` repo
- List open files / test output
- Screenshot (computer use)

Khóa học: thiếu inspection → action sai, retry tốn kém.

---

## Workflows vs agents — quyết định

| Tình huống | Chọn |
|------------|------|
| ETL summarization cố định | Parallel + chain |
| Ticket classification | Routing |
| “Fix bug trong repo không rõ” | Agent (Claude Code) |
| Compliance Q&A có KB | RAG workflow, không agent tự do |

---

## Kiến trúc tổng hợp (khóa học)

```
                    ┌──────────────┐
                    │   Router     │
                    └──────┬───────┘
           ┌───────────────┼───────────────┐
           ▼               ▼               ▼
    Parallel map      Chain steps      Full agent
    (summaries)       (ETL)            (tools + MCP)
           │               │               │
           └───────────────┴───────────────┘
                           ▼
                  Anthropic Messages API
                  (+ caching, eval gate)
```

---

## Giá trị cốt lõi — tóm tắt

> **Orchestration thắng monolith prompt:** parallelize phần độc lập, chain phần phụ thuộc, route theo intent — agent chỉ ở lớp cần khám phá; mọi nhánh đều nên có eval trước deploy.

**Final assessment (khóa):** Tích hợp API + prompt eval + ít nhất một pattern tool/RAG/workflow — chứng minh hiểu tradeoff cost, latency, reliability.
