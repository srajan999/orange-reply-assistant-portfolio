# Synthetic dataset

**All data here is invented.** No real agent, customer or event is included. `environment = synthetic` on every record.

| File | Content |
|---|---|
| `agents.csv` | 10 registered agents (AG-001 to AG-010) |
| `events.csv` | 30 events across 9 sessions on 2026-01-14 and 2026-01-15 |

The dataset was designed so that the expected result of every metric can be worked out by hand and compared with a dashboard (UAT-011).

## Designed cases

| Case | Where |
|---|---|
| Active by a wide margin | AG-006, AG-010, AG-001 |
| 59 minutes before the reference time: Active | AG-002 |
| Exactly 60 minutes: Active (open item A-6) | AG-004 |
| 61 minutes: Inactive | AG-003 |
| Session ended cleanly, then time passed | AG-005 |
| Rejected event does not count | AG-009, event E-0025 |
| Activity from the previous day, outside the period | AG-008 |
| Registered but never reported | AG-007 |

## Expected results

Reference time **2026-01-15 12:00 UTC**; period 2026-01-15 00:00 to 12:00 UTC.

| Metric | Expected |
|---|---|
| Registered agents | 10 |
| Agents with recorded usage | 8 |
| Active / Inactive / No telemetry (agents) | 5 / 4 / 1 |
| Active / Inactive sessions | 5 / 4 (9 sessions with qualifying events) |
| Feature events | 18 |
| Adoption: AI, library, voice, quotation, package | 40%, 40%, 30%, 30%, 20% |
| Records qualifying | 29 of 30 |

Definitions: [metric definitions](../metric-definitions.md).

## Recompute

```bash
python3 - <<'EOF'
import csv
from datetime import datetime, timezone
P = lambda s: datetime.strptime(s, '%Y-%m-%dT%H:%M:%SZ').replace(tzinfo=timezone.utc)
REF = P('2026-01-15T12:00:00Z')
rows = [e for e in csv.DictReader(open('events.csv')) if e['event_status'] == 'recorded']
last = {}
for e in rows:
    t = P(e['event_timestamp']); last[e['agent_id']] = max(last.get(e['agent_id'], t), t)
for a in [r['agent_id'] for r in csv.DictReader(open('agents.csv'))]:
    if a not in last: print(a, 'No telemetry'); continue
    m = (REF - last[a]).total_seconds() / 60
    print(a, round(m), 'Active' if m <= 60 else 'Inactive')
EOF
```
