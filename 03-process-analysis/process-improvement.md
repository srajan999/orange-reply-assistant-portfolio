# Process improvement analysis

The two workflows are compared on eight measures. Any actual before-and-after measurement must state sample size, measurement period, collection method and limitations.

| Measure | AS-IS | TO-BE | Evidence |
|---|---|---|---|
| Number of workflow steps | 9 | 10 | Counted from the workflows. TO-BE has **more** steps: verification, telemetry and management reporting are added. Fewer steps was never the goal |
| Manual information searches | Not counted | Not counted | Not measured (H1) |
| Context switches | Not counted | Not counted | Not measured |
| Response preparation time | Not measured | Not measured | Not measured (H2) |
| Quotation preparation time | Not measured | Not measured | Not measured (H3) |
| Rework frequency | Not measured | Not measured | Not measured |
| Reference-library utilisation | n/a | Defined as KPI | Framework only ([KPI framework](../05-data-and-analytics/KPI-framework.md)) |
| Feature adoption | n/a | Defined as KPI | Framework only; synthetic example |

## The one observed comparison

| | Before | After |
|---|---|---|
| Average booking-chat handling time | About 20 minutes | About 10 minutes |
| Sample size | Not recorded | About 100 chats |
| Agents | Not recorded | Several |
| Collection method | Informal estimate | Author's own records |
| Limitations | Not a measured baseline; chat mix, complexity and agent experience may differ; not controlled; not company-wide | |

It is consistent with the workflow change but does not prove the tool alone caused it. Method for doing it properly: [measurement methodology](../08-business-outcomes/measurement-methodology.md).

## Improvement recommendations

1. Make the package threshold and the roll-up rule explicit business settings, owned and reviewed by the process owner.
2. Measure handling time and quotation accuracy with a planned before-and-after design (same agents, similar chat mix).
3. Keep a documented list of rules that rely on reference data, and re-check it whenever the package list changes.
4. Add the numeric price guard and Groq-path masking to the production bot, through change control, if v5.11.0 is ever reopened.
5. Define the activity threshold and report it with its limits.
