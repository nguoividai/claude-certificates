# Phần 6: Tổng hợp (Putting It All Together / When Properties Collide)

**Chứng chỉ:** AI Capabilities and Limitations  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-capabilities-and-limitations)

---

## When Properties Collide

Trong thực tế, output unexpected thường do **nhiều property cùng lúc**:

| Triệu chứng | Properties liên quan | Fix hướng |
|-------------|---------------------|-----------|
| Essay hay nhưng fact sai | Next token + Knowledge | Discernment verify; paste sources |
| Bỏ qua section đầu tài liệu dài | Working memory | Chunk; summarize |
| Ignore format yêu cầu | Steerability | Clearer Product; examples |
| Invent citation | Next token + Knowledge | Never trust cites; search |
| Inconsistent across turns | Working memory + Steerability | Repeat constraints; new thread |

---

## Diagnostic framework

Khi output lạ, hỏi tuần tự:

```
1. Fact wrong?        → Knowledge / Next token → Verify externally
2. Forgot context?    → Working memory → Chunk / re-paste / summarize
3. Wrong style/format?→ Steerability → Refine Description (3P)
4. Shouldn't use AI?  → Delegation → Change mode or human-only
5. Publish without check? → Diligence → Human sign-off
```

→ Map machine issue → **human 4D response**.

---

## Capability-to-limitation continuum

Mọi task nằm trên continuum:

```
High capability ←————————————————→ High limitation
Brainstorm ideas          Legal advice sole source
Format conversion         Medical diagnosis
Explain common concept    Obscure local law detail
First draft               Publish-ready without review
```

**Delegation:** Task càng về phía limitation → Agency + Diligence mạnh hơn.

---

## Tích hợp với 4D Framework

| Machine property | Human D | Loop |
|------------------|---------|------|
| Next token | Discernment | Desc–Disc |
| Knowledge | Delegation + Discernment | Deleg–Dilig + Desc–Disc |
| Working memory | Description | Desc–Disc |
| Steerability | Description | Desc–Disc |

---

## Next Steps

1. Hoàn thành **Course Quiz** trên Skilljar
2. Ôn [AI Fluency: Framework & Foundations](../ai-fluency-framework-foundations/README.md) — apply 4D with machine model
3. Practice: log 5 real AI outputs — classify property failure + fix used

---

## Giá trị cốt lõi — tóm tắt

> **Master AI Fluency = 4D competencies + machine mental model** — diagnose unexpected, fix targeted, delegate wisely.

**Công thức nhớ nhanh — toàn khóa:**

```
Properties = Next token + Knowledge + Working memory + Steerability
Diagnose → Map to property → Apply 4D fix
Collide often → Fix primary property first, then iterate Desc–Disc
Human always = Diligence on high-stakes output
```
