# Prioritisation (MoSCoW)

## Must Have

| Item | Requirements |
|---|---|
| Core response assistance | BR-001, BR-002 |
| Quotation assistance | BR-003 |
| Package guidance | BR-004 |
| Approved reference handling | BR-001, BR-006 |
| Essential usage analytics | BR-007, BR-008 |
| Privacy and security controls | BR-010 |

## Should Have

| Item | Requirements |
|---|---|
| Voice assistance | BR-005 |
| Feature-level adoption analysis | BR-009 |
| Advanced reporting | BR-009, dashboard filters and trends |

## Could Have

- Additional analytical views.
- Expanded reporting dimensions.
- Optional presentation enhancements.

## Won't Have in this baseline

- New product features.
- Production source-code publication.
- New integrations.
- Changes to v5.11.0.

## Why prioritisation matters here

v5.11.0 is frozen. Prioritisation therefore decides what the **documentation** must prove first, and what any later change request would have to beat. Quotation correctness and data protection (Must Have) come ahead of convenience features (Should Have).

## Priority of open items

| Item | Priority | Reason |
|---|---|---|
| Groq-path masking gap (R-011) | Must Have if ever reopened | Customer data |
| Price guard in production (R-002) | Must Have if ever reopened | Customer-facing numbers |
| Roll-up decision (R-012) | Must Have decision | Affects quote price |
| UAT execution | Must Have for evidence | Turns baseline claims into evidence |
| Screenshots | Could Have | Presentation only |

Change rules: [change control](change-control.md).
