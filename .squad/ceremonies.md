# Ceremonies

> Team meetings that happen before or after work. Each squad configures their own.

## Design Review

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | before |
| **Condition** | multi-agent task involving 2+ agents modifying shared systems |
| **Facilitator** | lead |
| **Participants** | all-relevant |
| **Time budget** | focused |
| **Enabled** | ✅ yes |

**Agenda:**
1. Review the task and requirements
2. Agree on interfaces and contracts between components
3. Identify risks and edge cases
4. Assign action items

---

## Retrospective

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | after |
| **Condition** | build failure, test failure, or reviewer rejection |
| **Facilitator** | lead |
| **Participants** | all-involved |
| **Time budget** | focused |
| **Enabled** | ✅ yes |

**Agenda:**
1. What happened? (facts only)
2. Root cause analysis
3. What should change?
4. Action items for next iteration


---

## Retrospective with Enforcement

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | weekly |
| **Condition** | No *retrospective* log in .squad/log/ within the last 7 days |
| **Facilitator** | lead |
| **Participants** | all |
| **Time budget** | focused |
| **Enabled** | yes |
| **Enforcement skill** | retro-enforcement |

**Agenda:**
1. What shipped this week? (closed issues, merged PRs)
2. What did not ship? (open issues, blockers)
3. Root cause on any failures
4. Action items -- each MUST become a GitHub Issue labeled retro-action

**Coordinator integration:**
At round start, call Test-RetroOverdue (see skill retro-enforcement). If overdue, run this ceremony before the work queue.

**Why GitHub Issues, not markdown:**
Production data: 0% completion across 6 retros using markdown checklists, 100% after switching to GitHub Issues.

---

## Incident Kickoff

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | before |
| **Condition** | Active production or customer-impacting incident |
| **Facilitator** | Konrad |
| **Participants** | Talos, Cyrion, Septimus; Octavia or Variel based on evidence; Sevatar for independent review |
| **Time budget** | focused |
| **Enabled** | yes |

**Agenda:**
1. Establish severity, impact, UTC start time, affected services, subscriptions, regions, repositories, and customers.
2. Check Azure Service Health, recent deployments, pipeline and workflow runs, and merged pull requests.
3. Assign owners, establish a working hypothesis, and maintain one timeline and action list.
4. Keep investigation read-only until the human lead approves a production-changing action.

---

## Production Change Review

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | before |
| **Condition** | Proposed production-changing code or infrastructure change |
| **Facilitator** | Sevatar |
| **Participants** | Owning specialist, Sevatar, human lead |
| **Time budget** | focused |
| **Enabled** | yes |

**Agenda:**
1. Verify the pull request, platform of record, target subscription and environment, checks, approvals, and deployment artifact.
2. Challenge the evidence, blast radius, expected impact, verification plan, and rollback path.
3. Record Sevatar's verdict and unresolved risks.
4. Require the human lead's explicit approval before deployment; this review is not deployment authorization.

---

## Post-Incident Review

| Field | Value |
|-------|-------|
| **Trigger** | auto |
| **When** | after |
| **Condition** | Material incident is contained and service is stable |
| **Facilitator** | Septimus |
| **Participants** | Incident responders, Konrad, Sevatar, human lead |
| **Time budget** | focused |
| **Enabled** | yes |

**Agenda:**
1. Reconstruct the UTC timeline from confirmed evidence; distinguish facts, hypotheses, and unknowns.
2. Review detection, response, mitigation, recovery, and customer impact without blame.
3. Record the verified root cause, contributing factors, and evidence links.
4. Assign follow-up work in the configured work-tracking system without duplicating records across platforms.
5. Track any emergency change to its source-control reconciliation and close-out evidence.
