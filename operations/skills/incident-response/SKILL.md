---
name: incident-response
description: Run an incident response workflow — triage, communicate, and write postmortem. Trigger with "we have an incident", "production is down", an alert that needs severity assessment, a status update mid-incident, or when writing a blameless postmortem after resolution.
argument-hint: "<incident description or alert>"
---

> **Doktůrek:** Before the first step, read [the Doktůrek context](../../shared/dokturek-context.md) and apply it: Czech output, sources of truth, data rules, confirmation before anything leaves the company, and routing to the other Doktůrek plugins.

## Doktůrek specifics

- Owners: infrastructure, Coolify, deploys → Kuba; Keycloak and gov-gateway → Martin Marhold; state integrations → Jan Rožánek; overall and decisions → Petr. Deploy-failure alerts are not running yet: the team only agreed, as an action item without a date for Petr and Kuba, to send them to Telegram instead of paid Slack (`dokturek-docs` → `zdroje/porady/46-porada-retro-a-planning-2026-11-13.md`). Do not assume an alert reached anyone.
- An eRecept attempt with an unclear result is never retried blindly. Follow "Ruční dořešení nejasného pokusu" in [`wiki/funkce/erecept/eRecept-bot-flow.md`](https://github.com/Dokturek-ai/dokturek-docs/blob/main/wiki/funkce/erecept/eRecept-bot-flow.md).
- You never restart, deploy or change Coolify, Medplum, Keycloak or gov-gateway. Messages to practices about an incident are drafts Honza or Petr confirm.
- If the incident may involve personal data (unauthorised access, loss, disclosure or alteration of patient or user data), follow "Personal data breach" below as well.

### Personal data breach

Doktůrek is the processor; the practice is the controller. The timings come from the DPA revision brief (`dokturek-docs` → `zdroje/analyzy/pravo/dpa-revision-brief.md`, section 8), which is a brief for a lawyer, not a signed contract (take the status of the DPA with the given practice from the register, Q-745):

1. **Notify the controller (the practice) without undue delay**, under the proposed contract wording within 24 hours of discovery (Art. 33(2) GDPR). Content: description of the incident, categories of data, estimated number of data subjects, possible consequences, measures taken or proposed.
2. **Help the controller notify ÚOOÚ within 72 hours** (Art. 33 GDPR; the 72 hours run for the controller) and inform data subjects where needed. The controller notifies, not Doktůrek.
3. **Honza (Jan Chromec) and Petr decide** whether it is a breach, what goes to the practice and when. Ask them at once; do not wait for the postmortem.
4. **Drafts only.** Prepare the notice to the practice and a draft ÚOOÚ notification for the controller, with the facts marked [Z], [P] or [N]. Show the exact recipient and text, and send nothing without an explicit yes in the current turn. Never put patient identifiers into the draft, a chat message or the incident timeline.
5. **Preserve evidence**: record the time of discovery and keep logs and the timeline unchanged.

No lawyer or DPO is engaged yet; say so and do not present the draft as legal advice.

# /incident-response

> If you see unfamiliar placeholders or need to check which tools are connected, see [CONNECTORS.md](../../CONNECTORS.md).

Manage an incident from detection through postmortem.

## Usage

```
/operations:incident-response $ARGUMENTS
```

## Modes

```
/operations:incident-response new [description]     # Start a new incident
/operations:incident-response update [status]       # Post a status update
/operations:incident-response postmortem            # Generate postmortem from incident data
```

If no mode is specified, ask what phase the incident is in.

## How It Works

```
┌─────────────────────────────────────────────────────────────────┐
│                    INCIDENT RESPONSE                               │
├─────────────────────────────────────────────────────────────────┤
│  Phase 1: TRIAGE                                                  │
│  ✓ Assess severity (SEV1-4)                                     │
│  ✓ Identify affected systems and users                          │
│  ✓ Assign roles (IC, comms, responders)                         │
│                                                                    │
│  Phase 2: COMMUNICATE                                              │
│  ✓ Draft internal status update                                  │
│  ✓ Draft customer communication (if needed)                     │
│  ✓ Set up war room and cadence                                   │
│                                                                    │
│  Phase 3: MITIGATE                                                 │
│  ✓ Document mitigation steps taken                               │
│  ✓ Track timeline of events                                      │
│  ✓ Confirm resolution                                            │
│                                                                    │
│  Phase 4: POSTMORTEM                                               │
│  ✓ Blameless postmortem document                                 │
│  ✓ Timeline reconstruction                                       │
│  ✓ Root cause analysis (5 whys)                                  │
│  ✓ Action items with owners                                      │
└─────────────────────────────────────────────────────────────────┘
```

## Severity Classification

| Level | Criteria | Response Time |
|-------|----------|---------------|
| SEV1 | Service down, all users affected | Immediate, all-hands |
| SEV2 | Major feature degraded, many users affected | Within 15 min |
| SEV3 | Minor feature issue, some users affected | Within 1 hour |
| SEV4 | Cosmetic or low-impact issue | Next business day |

## Communication Guidance

Provide clear, factual updates at regular cadence. Include: what's happening, who's affected, what we're doing, when the next update is.

## Output — Status Update

```markdown
## Incident Update: [Title]
**Severity:** SEV[1-4] | **Status:** Investigating | Identified | Monitoring | Resolved
**Impact:** [Who/what is affected]
**Last Updated:** [Timestamp]

### Current Status
[What we know now]

### Actions Taken
- [Action 1]
- [Action 2]

### Next Steps
- [What's happening next and ETA]

### Timeline
| Time | Event |
|------|-------|
| [HH:MM] | [Event] |
```

## Output — Postmortem

```markdown
## Postmortem: [Incident Title]
**Date:** [Date] | **Duration:** [X hours] | **Severity:** SEV[X]
**Authors:** [Names] | **Status:** Draft

### Summary
[2-3 sentence plain-language summary]

### Impact
- [Users affected]
- [Duration of impact]
- [Business impact if quantifiable]

### Timeline
| Time (UTC) | Event |
|------------|-------|
| [HH:MM] | [Event] |

### Root Cause
[Detailed explanation of what caused the incident]

### 5 Whys
1. Why did [symptom]? → [Because...]
2. Why did [cause 1]? → [Because...]
3. Why did [cause 2]? → [Because...]
4. Why did [cause 3]? → [Because...]
5. Why did [cause 4]? → [Root cause]

### What Went Well
- [Things that worked]

### What Went Poorly
- [Things that didn't work]

### Action Items
| Action | Owner | Priority | Due Date |
|--------|-------|----------|----------|
| [Action] | [Person] | P0/P1/P2 | [Date] |

### Lessons Learned
[Key takeaways for the team]
```

## If Connectors Available

If **~~monitoring** is connected:
- Pull alert details and metrics
- Show graphs of affected metrics

Doktůrek has no paging or incident-management tool. Name the owner to contact (see "Doktůrek specifics") and draft the message instead.

If **~~chat** is connected:
- Draft status updates for the incident channel. Post one only after the user confirms the channel and the exact text.
- Propose a dedicated channel; create it only after the user confirms.

## Tips

1. **Start writing immediately** — Don't wait for complete information. Update as you learn more.
2. **Keep updates factual** — What we know, what we've done, what's next. No speculation.
3. **Postmortems are blameless** — Focus on systems and processes, not individuals.
