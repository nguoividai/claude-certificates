# Phần 3: Vòng Delegation–Diligence (Nonprofit)

**Chứng chỉ:** AI Fluency for Nonprofits  
**Nguồn:** [Anthropic Academy](https://anthropic.skilljar.com/ai-fluency-for-nonprofits)

---

## Vòng lặp trách nhiệm

```
Delegation (ai làm gì) → AI thực hiện → Diligence (verify, privacy, accountability) → Adjust delegation
```

Trọng tâm khóa học: **Privacy & data**, **Data analysis**, **Workflow augmentation**.

---

## Understanding privacy and data

### Rủi ro dữ liệu nonprofit

| Loại dữ liệu | Rủi ro khi dùng AI cloud |
|--------------|--------------------------|
| Donor records | Privacy violation, loss of trust |
| Beneficiary PII | Ethical harm, regulatory breach |
| Volunteer background | Legal liability |
| Unpublished strategy | Competitive/leak risk |

### Delegation rules cho data

```text
Public / anonymized data     → Có thể Augmentation (tool approved)
Internal aggregated stats  → Agency + org policy check
Identifiable individual data → Human-only hoặc enterprise tool với DPA
Crisis / vulnerable populations → Extra Diligence, often no AI
```

### Diligence checklist privacy

```text
□ Tool này approved bởi org? (IT/policy)
□ Data đã de-identify trước khi paste?
□ Retention policy của vendor — data có train model không?
□ Donor/beneficiary consent covers AI processing?
□ Có breach response plan?
```

---

## Data analysis with AI

### Use cases

| Task | Delegation | Discernment |
|------|------------|-------------|
| Survey open-ended coding | Augmentation | Spot-check categories |
| Spreadsheet formulas | Automation/Augmentation | Verify formula logic |
| Impact dashboard narrative | Augmentation | Numbers từ source of truth |
| Statistical inference | Agency | Human statistician review |

### Mô tả analysis prompt

- **Product:** Summary 3 insights từ bảng CSV đính kèm (aggregated, no names)
- **Process:** Chỉ describe patterns — không infer causation
- **Performance:** Plain language cho board report

→ **Never upload raw beneficiary lists** unless enterprise-compliant pipeline.

---

## Workflow augmentation

AI augment workflow **toàn tổ chức**, không chỉ một task:

| Workflow | AI touchpoint | Human checkpoint |
|----------|---------------|------------------|
| Grant cycle | Research, draft LOI | Program director sign-off |
| Campaign | Email variants, social calendar | Comms lead approve |
| Volunteer onboarding | FAQ chatbot draft | HR verify policy |
| Board reporting | Executive summary draft | CFO verify numbers |

### Delegation–Diligence trong workflow

1. Map workflow hiện tại
2. Identify bottleneck tasks **low-risk** cho AI
3. Insert **human checkpoint** trước external send
4. Document trong **AI use policy** nội bộ
5. Train staff — không shadow AI use

---

## Giá trị cốt lõi — tóm tắt

> **Nonprofit Delegation–Diligence = efficiency có guardrails** — privacy donor/beneficiary là non-negotiable.

**Công thức nhớ nhanh:**

```
Privacy = Classify data → Approved tools only → De-identify → Policy
Analysis = Aggregated data + Human verify numbers
Workflow = Map → Low-risk AI → Checkpoints → Document policy
```
