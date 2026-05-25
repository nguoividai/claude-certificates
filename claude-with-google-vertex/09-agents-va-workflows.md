# Phần 9: Agents và Workflows (Agents and workflows)

**Chứng chỉ:** Claude with Google Vertex AI  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-with-google-vertex)

---

## Workflow vs Agent

| | Workflow | Agent |
|---|----------|-------|
| Control | Graph/code-defined | Model-planned steps |
| Predictability | Cao | Thấp hơn |
| GCP fit | Workflows, Cloud Composer, Pub/Sub chain | Cloud Run agent + tools |

Bắt đầu workflow; agent khi exploration cần thiết.

---

## Parallelization workflows

Map chunks → nhiều Vertex invoke song song → merge:

```
Long PDF → [Summary p1-10] ∥ [Summary p11-20] → Consolidator Claude call
```

Implement: Cloud Tasks fan-out, Pub/Sub subscribers, hoặc asyncio trên Cloud Run.

---

## Chaining workflows

Sequential pipeline:

```
Extract entities (Haiku) → BigQuery lookup (tool) → Draft email (Sonnet) → Safety check (rule)
```

Mỗi stage JSON contract + eval cases riêng.

---

## Routing workflows

Router classify intent → branch prompt/tool set:

```
Message → Router (Haiku Vertex) → {Sales | Support | Engineering}
```

Tiết kiệm cost — Opus chỉ cho nhánh phức tạp.

---

## Agents and tools

Full agent loop với Vertex + MCP + RAG tools:

```python
while not done and steps < MAX:
    resp = client.messages.create(..., tools=tools, messages=messages)
    if resp.stop_reason == "tool_use":
        execute_gcp_tools(resp)
    else:
        done = True
```

**Max iterations**, budget token, allowlist APIs.

---

## Environment inspection

Trước action: đọc repo, `kubectl logs`, MCP resource list — giảm sửa sai service prod.

Khóa nhấn inspection như prerequisite mọi agent step.

---

## Workflows vs agents — decision table

| Scenario | Pattern |
|----------|---------|
| Monthly report generation | Chain + parallel summarize |
| Dynamic incident triage | Agent + MCP logs |
| FAQ with KB | RAG workflow, no autonomy |
| Multi-file refactor | Claude Code agent |

---

## Final assessment

Quiz tổng hợp Vertex setup → eval → tools → RAG → MCP → apps → orchestration.

---

## Giá trị cốt lõi — tóm tắt

> **Trên GCP, orchestrate bằng workflow native (Pub/Sub, Workflows) và đặt Vertex Claude ở từng bước** — agent chỉ nơi cần autonomy; mọi nhánh đi qua eval gate trước deploy.
