# Phần 9: Agents và thiết kế hiệu quả (Agents — Qualities of agents)

**Chứng chỉ:** Claude with Amazon Bedrock  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/claude-in-amazon-bedrock)

---

## Agent fundamentals

Agent trên Bedrock ecosystem = **Bedrock inference** (hoặc Claude Code) + **tool loop** + **environment**:

```
Observe → Plan → Act (tool) → Observe → ... → Done
```

Khác Step Functions workflow cố định: model chọn bước tiếp theo.

---

## Qualities of agents (khóa học)

| Phẩm chất | Ý nghĩa |
|-----------|---------|
| **Grounded** | Dựa tool/RAG, không bịa state AWS |
| **Bounded** | Max steps, budget, allowlist API |
| **Inspectable** | Log mọi tool call CloudWatch |
| **Recoverable** | Retry idempotent, human escalation |
| **Safe** | IAM least privilege, no prod delete mặc định |

Agent kém một trong các điểm trên → không deploy production.

---

## Khi nào agent vs workflow AWS

| Workflow (Step Functions) | Agent |
|---------------------------|-------|
| Luồng ETL cố định | Triage incident chưa biết root cause |
| Approval chain | Exploratory code fix |
| SLA predictable | Research nhiều nguồn |

**Pattern hybrid:** Step Functions orchestrate; bước “investigate” delegate agent có timeout.

---

## Agents and tools trên AWS

Tool examples:

- `bedrock:InvokeModel` (sub-call Haiku classify)  
- Lambda invoke internal API  
- SSM Parameter get  
- MCP wrapper unified  

**Environment inspection** trước act: đọc CDK diff, CloudFormation events, test log — khóa nhấn giảm action sai.

---

## Parallelization trong agent context

- MapReduce summarization (nhiều Bedrock invoke song song)  
- Parallel Claude Code trên modules độc lập (phần 8)  

Không nhầm với agent autonomy — parallelization là **pattern orchestration**, agent là **decision loop**.

---

## Final assessment & wrap-up

Khóa Bedrock kết thúc bằng quiz tổng hợp:

- Model families & Bedrock API  
- Prompt eval + engineering  
- Tool use + RAG (rerank, contextual)  
- MCP, Claude Code, Computer Use  
- **Critical evaluation** trước deploy AI trên AWS  

Future direction khóa: LLM orchestration + agentic workflow at scale trên cloud.

---

## Giá trị cốt lõi — tóm tắt

> **Agent production trên AWS = Bedrock + tools có IAM + qualities bounded/inspectable** — ưu tiên workflow khi có thể; agent khi exploration cần thiết và rủi ro được kiểm soát.
