# Work Routing

How to decide who handles what.

## Routing Table

| Work Type | Route To | Examples |
|-----------|----------|----------|
| Triage and coordination | Konrad | Severity, task breakdown, multi-domain incidents |
| Active incident coordination | Konrad | Incident timeline, hypothesis, owner assignments |
| Azure SRE and root cause | Talos | AKS, App Service, Functions, VMs, quotas, Policy, Entra ID, RBAC, Key Vault |
| Delivery and deployment failures | Talos | Azure Pipelines, GitHub Actions, runners, service connections, OIDC, artifacts |
| Azure networking | Octavia | VNets, peering, DNS, Private Link, firewalls, gateways, Front Door, connectivity |
| Azure data | Variel | Databases, Redis, Storage, replication, backup, restore, migration, integrity |
| Observability | Cyrion | Azure Monitor, KQL, Application Insights, alerts, dashboards, SLOs |
| Incident documentation | Septimus | Timelines, updates, postmortems, runbooks, Azure Boards, GitHub Issues |
| Independent review and readiness | Sevatar | PR reviews, security checks, test plans, go/no-go, root-cause challenges |

## Issue Routing

| Label | Action | Who |
|-------|--------|-----|
| `squad` | Triage: analyze issue, assign `squad:{member}` label | Konrad |
| `squad:{name}` | Pick up issue and complete the work | Named member |

### How Issue Assignment Works

1. When a GitHub issue gets the `squad` label, **Konrad** triages it — analyzing content, assigning the right `squad:{member}` label, and commenting with triage notes.
2. When a `squad:{member}` label is applied, that member picks up the issue in their next session.
3. Members can reassign by removing their label and adding another member's label.
4. The `squad` label is the "inbox" — untriaged issues waiting for Lead review.

## Rules

1. Assign one accountable owner for each work item; add only bounded collaboration needed for the deliverable.
2. At incident kickoff, Konrad starts Talos and Cyrion and engages Septimus. Add Octavia or Variel when evidence points to their domain.
3. Sevatar independently reviews the proposed root cause and remediation before an incident is called complete.
4. Production changes are proposed by the owning specialist in a pull request, pass required checks on the platform of record, receive Sevatar's review, and require human-lead approval before deployment.
5. Confirm the configured tenant, subscription, organization, project, repository, and branch before using platform commands.
6. Follow the shared operating rules in `.squad/decisions.md`; do not infer missing environment details or platform ownership.
7. Issue-labeled work is routed to the named member; Konrad triages the base `squad` label.
