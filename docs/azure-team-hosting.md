# Exploring Azure hosting for Kusto Slice Runner teams

**Status: design exploration, not a deployment guide or a service commitment.**
Kusto Slice Runner (KSR) remains a
[local, non-production tool](local-first-architecture.md). There is no hosted
edition or availability guarantee.

The leading idea is to **give each team a workspace, not an installation**. Run
one private website and agent API, ship updates centrally, and isolate the
identities that can write to Kusto. Keep the scheduler with the background
runner so a website outage does not interrupt published schedules.

The first decision is whether an existing, supported hosting platform can
provide networking, monitoring, releases, certificates and incident coverage.
The design has a small network exposure, a moderate Azure resource footprint and
substantial operating responsibilities. Building all the supporting
infrastructure from scratch would make it a poor fit for a single maintainer.

## What teams would share

Assume several teams in one Microsoft Entra directory. A **workspace** groups
jobs, permissions and history for one approved data-access boundary. It is
neither an Entra tenant nor a new Azure resource type. A team with two sets of
permissions that must never mix would need two workspaces.

| Component             | Proposed boundary                                                                                                                                                                                                                     |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Website and agent API | One private HTTPS address, with separate browser sign-in and API token validation. Both enforce workspace roles. Neither has direct Kusto permissions.                                                                                |
| Runner                | One background application per workspace, with no inbound HTTP endpoint. Its scheduler, worker pool and statistics collector use only that workspace's database and approved Kusto identity.                                          |
| State                 | One Azure SQL database per workspace, sharing a logical server and elastic pool where permitted. Store schedules, queue, leases, history, repairs and performance observations here. Query output stays in Azure Data Explorer (ADX). |
| Release               | One reviewed build and rollout process for all workspaces. Teams manage jobs and data permissions, not application upgrades.                                                                                                          |

A team would supply its owners, Entra groups, target functions, input data,
output tables and expected load. A standard deployment would provision the
runner and database. The data owner would approve grants and the cluster owner
would agree to a capacity budget before activation. Published jobs would survive
the departure of their author. Offboarding would stop new work, drain active
attempts, revoke grants and apply retention rules to history and backups.

The first version would keep dependencies within a workspace. It would need
interactive creation, editing, pause and resume; dependency-aware windows and
backfills; failed-chunk-only repair; historical health and performance views;
and agent-based job management. A shared sign-in page alone would not meet those
needs.

## One-region resource model

This example uses an internal, zone-redundant Azure Container Apps environment
and a zone-redundant Azure SQL elastic pool. Assume one workspace per team,
system-assigned runner identities and two warm replicas per runner app.

| Resource                                              | Two-team pilot | 20 teams |
| ----------------------------------------------------- | -------------: | -------: |
| Container Apps environment                            |              1 |        1 |
| Website/API container app                             |              1 |        1 |
| Background runner container apps                      |              2 |       20 |
| Azure SQL logical server                              |              1 |        1 |
| Azure SQL elastic pool                                |              1 |        1 |
| Azure SQL databases                                   |              2 |       20 |
| **Core Azure resources**                              |          **8** |   **44** |
| Runner managed identities (not counted separately)    |              2 |       20 |
| Minimum warm worker replicas (not separate resources) |              4 |       40 |

The core count is **four shared resources plus two per workspace**. Another job
on an approved target adds a schedule, not another Azure resource. At 20 teams
with 50 jobs each, that is 1,000 schedules. Each replica can handle multiple
concurrent executions. Two replicas are a starting point for testing zone loss,
not a capacity guarantee.

### What the total leaves out

| Supporting infrastructure         | What to inventory or reuse                                                                                                                                                                                                                                                   |
| --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Network and DNS                   | Approved virtual network, dedicated Container Apps subnet, address space for private endpoints, private DNS for the site, SQL and any private ADX targets, and approved outbound routing.                                                                                    |
| Platform-managed resources        | Container Apps creates a [managed resource group](https://learn.microsoft.com/azure/container-apps/custom-virtual-networks#managed-resources) in a custom network. Even an internal environment has load balancing and outbound IP infrastructure with associated costs.     |
| Private connectivity              | [SQL Private Link](https://learn.microsoft.com/azure/azure-sql/database/private-endpoint-overview?view=azuresql) applies to the logical server. One endpoint can serve all its databases on that network. Use Entra authentication and explicitly disable public SQL access. |
| Software delivery and credentials | Shared container registry, governed release pipeline, deployment identities, application registrations and certificate management. Determine whether a separate key vault is necessary.                                                                                      |
| Operations                        | Monitoring and logs, for example Azure Monitor and Log Analytics, plus an approved immutable security audit destination, alerts, paging and recovery procedures.                                                                                                             |

The
[database-per-workspace approach](https://learn.microsoft.com/azure/azure-sql/database/saas-tenancy-app-design-patterns?view=azuresql)
allows one workspace to be restored independently. Size the pool for the
combined peak.
[Elastic pooling](https://learn.microsoft.com/azure/azure-sql/database/elastic-pool-overview?view=azuresql)
helps most when databases peak at different times. Hourly schedules can do the
opposite. Include warm replicas, telemetry, backups, networking and any standby
region when comparing costs.

## Does every Kusto cluster need a network change?

**No. Check each distinct cluster from each approved runner network, not each
job.** In the initial scenario, ADX runs a function and appends its results
within the same cluster. KSR opens outbound HTTPS connections (TCP 443) to the
[cluster endpoint](https://learn.microsoft.com/kusto/api/rest/?view=azure-data-explorer)
for `.set-or-append` and statistics reads. ADX replies over those connections.
It does not call back to KSR. The cluster's
[outbound restrictions](https://learn.microsoft.com/azure/data-explorer/security-network-restrict-outbound-access)
concern calls initiated by ADX, such as a function reading an external source.

| Situation                                                                                                                                                            | Network work                                                                                                                                                                                                                      |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| The runner can reach the destination and the cluster admits its source                                                                                               | None. Fifty schedules on this path need no more rules than one.                                                                                                                                                                   |
| The runner's firewall restricts destinations                                                                                                                         | Approve the cluster hostname in the shared outbound policy. The cluster may need no change.                                                                                                                                       |
| The [public endpoint](https://learn.microsoft.com/azure/data-explorer/security-network-restrict-public-access) admits selected sources and the runner is not covered | Seek cluster-owner approval for a permitted source range or service tag, or use an approved private path. Do not open the cluster to all networks.                                                                                |
| Public access is disabled or private access is required                                                                                                              | Reuse a reachable [ADX private endpoint](https://learn.microsoft.com/azure/data-explorer/security-network-private-endpoint) and private DNS. A new connection needs cluster-owner approval and can consume multiple IP addresses. |

Workstation access does not prove that a hosted runner has the same DNS, route
or source address. Check primary and failover paths. A
[NAT gateway](https://learn.microsoft.com/azure/container-apps/custom-virtual-networks#azure-nat-gateway-integration)
can supply predictable public source addresses; it does not by itself enforce
destination policy, satisfy organizational IP requirements or isolate teams.
Confirm whether approved egress already exists or a firewall is needed.

The intent is **zero public-facing KSR endpoints**. Users and agents need an
approved route to the private site. An outbound public IP is not a public
listener. Network reachability and permission to execute the job are separate
checks.

## Who can cause a write?

The
[managed identity boundary](https://learn.microsoft.com/entra/identity/managed-identities-azure-resources/managed-identities-faq#what-is-the-security-boundary-of-managed-identities-for-azure-resources)
is the resource holding the identity. Attaching 20 identities to one runner and
selecting one in code would still give that runner access to all 20. Prefer one
identity per runner app. A dedicated user-assigned identity can preserve grants
across app replacement but adds a resource and lifecycle to manage.

- Check workspace and action on every read and mutation, including history,
  exports and imports. Authors can draft schedules; only approved publishers can
  activate them. Grant viewing and operational actions separately. A job GUID or
  workspace selector is not authorization.
- Publishing a schedule delegates use of a workload identity. Keep approved
  combinations of cluster, database, function, output table and parameter schema
  outside the editor. Validate at publication and again at execution, including
  retries and repairs. Review who can change the function itself. Precreate
  output tables and verify the minimum
  [write permissions](https://learn.microsoft.com/kusto/management/data-ingestion/ingest-from-query?view=azure-data-explorer#permissions)
  and access to the runner's own statistics. A job cannot choose its identity.
- Use a separately authenticated hosted agent contract. Intersect delegated
  access with the user's roles; require narrow, explicit grants for unattended
  agents. Preserve `ETag`/`If-Match`, workspace-bound cursors and repair
  previews tied to the exact versions and counts. No raw Kusto commands,
  cleanup, hard delete, whole-slice rerun or shutdown through agents.
- Keep passwords and personal tokens out of schedules. Treat settings, job
  names, errors, history and backups as sensitive metadata. Do not assume they
  can be shared across teams or sent to an AI service.

The website can still authorize work, and the release pipeline can change code
running under every team's identity. Protect both, separate approval from
deployment, audit the caller and client, and restrict emergency access.
[Separate apps in a shared environment](https://learn.microsoft.com/azure/architecture/guide/multitenant/service/container-apps)
provide logical separation, not independent networks or hardware.

| Owner                | Responsibilities to confirm                                                                                                                                  |
| -------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| KSR service operator | Web and API authorization, image patching, SQL access and recovery, deployments, scheduling reliability and incident response.                               |
| Hosting platform     | Network policy, certificates, monitoring, release controls and incident tooling **only where explicitly provided**. Assign everything else to a named owner. |
| Team and data owners | Membership, function changes, data classification, Kusto grants, output schemas, capacity and job-specific failures.                                         |
| Shared               | Identity lifecycle, privileged access reviews, audit coverage, retention and incident escalation.                                                            |

## What would have to change in KSR

The desktop process hosts the UI and background services together. Its
single-instance guard and
[SQLite write-ahead log](https://www.sqlite.org/wal.html) are not a distributed
coordination mechanism. Do not put SQLite on a network share or expose the
[loopback agent and control APIs](local-api.md) remotely. Reuse the
[schedule contract](schedule-json.md) and execution semantics, not the desktop
trust boundary.

1. **Separate management from execution.** Runners read committed schedules
   directly from durable state, without a website heartbeat. Bound reporting
   queries so they cannot starve dispatch. Collect command statistics in the
   background; performance pages read stored facts. Collector errors must not
   change job outcomes.
2. **Make concurrent scheduling safe.** Index due work and track gaps instead of
   rescanning all history. Enqueue unique work and advance scheduling state
   atomically. Claim with versioned leases, reject stale completions and enforce
   `maxParallelism` across replicas for all work sources. Pause stops new
   scheduling, claims and retries while in-flight work finishes.
3. **Preserve window and repair semantics.** A chunk consumes one execution
   slot. Dependencies wait for every chunk of every required upstream window.
   Repair only terminal failures without active retries; preserve successful
   siblings. Recover only expired leases. A whole-window rerun resets all chunks
   and affected downstream windows after manual cleanup acknowledgement.
4. **Reconcile uncertain writes.** SQL and ADX cannot commit together. Preserve
   permanent job IDs and stable `ingest-by` keys for each unchunked window or
   chunk, separate from queue keys and per-attempt request IDs. A lost reply
   does not prove the append failed. Reconcile before replay;
   [extent tags](https://learn.microsoft.com/kusto/management/extent-tags?view=azure-data-explorer)
   are not a permanent ledger. Never run desktop and hosted schedules as
   competing writers for the same work.

## What would 99.99% mean?

The proposed goal is **at least 99.99% of eligible scheduled windows starting on
time**, not website uptime or completed output. Compare one- and five-minute
deadlines before choosing one. Neither is a commitment.

- Start the clock at the later of window end plus configured delay and the last
  required upstream completion. Reconstruct expected windows from published
  schedules, pause history and dependencies, including windows the scheduler
  missed entirely. Queue time counts.
- Count a window once, when its first real ADX output command starts. A lease,
  authentication failure or throttle alone is not a start. Reconcile dispatch
  records with server `StartedOn` by attempt ID.
  [Command history](https://learn.microsoft.com/kusto/management/commands-and-queries?view=azure-data-explorer)
  is retrospective; alert independently on due work with no starts. Missing
  evidence is not success.
- Report per workspace and across the service. Track last-chunk delay,
  completion, blocked dependencies, retries, explicit backfills and repairs
  separately. Catching up later must not erase a missed live deadline.

If all 1,000 jobs run hourly, 30 days yield 720,000 eligible starts. At 99.99%,
at most **72** can be late across the service, or **three** out of 36,000 for
each team if measured separately. One late batch of 1,000 breaks the budget.

Accepting 1,000 windows together is different from running 1,000 commands at
once. Suppose each first command holds a slot for exactly 120 seconds, all slots
start free and there is no other work or overhead:

| Start deadline | Average starts needed | Starts per slot by deadline | Slots for 20 equal team budgets |
| -------------- | --------------------: | --------------------------: | ------------------------------: |
| 1 minute       |          16.67/second |                           1 |        50 per team, 1,000 total |
| 5 minutes      |           3.33/second |                           3 |          17 per team, 340 total |

These are optimistic examples, not sizing advice. A burst with 32 chunks per
window represents 32,000 execution units. Test actual durations, retries,
overlap, uneven cluster load and loss of capacity. Allocate fair team shares
within each target's budget, reserve capacity for live work and bound backfills
without starving them. Check
[ADX workload group limits](https://learn.microsoft.com/kusto/management/workload-groups?view=azure-data-explorer)
before assuming one group per team.

Zone redundancy does not handle loss of a region or an unavailable target
cluster.
[Forced SQL failover](https://learn.microsoft.com/azure/azure-sql/database/failover-group-sql-db?view=azuresql)
can lose recent changes, including pauses and leases. Before resuming, prevent
the previous writer from issuing work and reconcile uncertain commands. If safe
recovery misses a deadline, record the miss.

## How updates would reach teams

Deploy signed, immutable versions through one governed pipeline. Track the
desired and running versions per workspace. Start with an opt-in pilot, then use
[deployment rings](https://learn.microsoft.com/azure/architecture/guide/multitenant/considerations/updates).
Stop on late starts, authorization failures, queue growth, ambiguous writes or
missing performance coverage.

Keep old and new code compatible with additive schema changes. Stage web
features by workspace. HTTP traffic splitting does not control background
workers: explicitly control which revisions may claim work and drain retiring
workers. Roll back code without restoring stale job state. Reject incompatible
agent writes before mutation. The desktop update badge is not a rollout system.

If a team must operate its own installation, a
[Template Spec with a portal form](https://learn.microsoft.com/azure/azure-resource-manager/templates/template-specs-create-portal-forms)
could simplify installation without a custom Azure resource provider. It would
not update existing deployments. That needs either scoped central rollout rights
or a team-owned pipeline that consumes approved versions automatically.

## Alternatives worth revisiting

| Alternative                                                    | When it might win                                                | Trade-off                                                                                                                             |
| -------------------------------------------------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Generate Azure Data Factory (ADF) pipelines and use ADF Studio | Teams prefer a managed UI and simpler scheduling.                | ADF does not supply KSR's selective repair, history and agent safeguards as a set.                                                    |
| KSR website over ADF or a managed orchestrator                 | Measured scheduling or recovery costs justify another service.   | KSR still needs authorization, chunk state and metrics. Decide which system owns pause, retry and completion.                         |
| One shared SQL database                                        | Central storage is approved and per-database overhead dominates. | Enforce workspace keys and row-level read/write restrictions everywhere. Proving isolation and restoring one workspace become harder. |
| Separate installation per team                                 | Teams cannot share operators, metadata, networking or backups.   | Each deployment needs its own website, monitoring, recovery and compliance work, even with a common template.                         |

ADF is a useful comparison because it supports
[tumbling windows](https://learn.microsoft.com/azure/data-factory/how-to-create-tumbling-window-trigger),
[dependencies](https://learn.microsoft.com/azure/data-factory/tumbling-window-trigger-dependency)
and
[ADX commands](https://learn.microsoft.com/azure/data-explorer/data-factory-command-activity).
Its trigger concurrency counts windows, not chunks. The December 2026
[Microsoft Online Services SLA](https://www.microsoft.com/licensing/docs/view/Service-Level-Agreements-SLA-for-Online-Services?lang=1)
used a 99.9% threshold for attempted activities starting within four minutes of
their scheduled execution time once prerequisites were met. That does not cover
a window that was never attempted or prove when ADX started it.
[ADF reliability guidance](https://learn.microsoft.com/azure/reliability/reliability-data-factory)
also notes that a zone failure can lose tumbling-window trigger state.

Two other patterns worth comparing are
[Prefect work pools](https://www.prefect.io/docs/v3/concepts/work-pools), which
separate orchestration from the infrastructure running jobs, and
[GitHub Actions self-hosted runners](https://docs.github.com/en/actions/reference/runners/self-hosted-runners#runner-software-updates-on-self-hosted-runners),
which illustrate the difference between updating runner software and maintaining
the host.

The starting design needs no new Kubernetes cluster, operator-managed VMs,
Redis, Service Bus, public gateway or separate orchestrator. SQL can store work
and window state in the same transaction. Revisit that choice if the measured
load warrants it.

## How to pick this up again

1. **Find the host and owners first.** Which platform controls can the service
   inherit? Can teams share a website, operators and diagnostics? Which clusters
   need network approval? Who backs up the maintainer during an incident? Agents
   can assemble evidence, not provide accountable on-call coverage.
2. **Prove behavior offline.** Use two fictional workspaces with identical job
   names and disjoint permissions. In tests only, replace both the output
   executor and statistics reader. Exercise cross-workspace denials, stale
   edits, repair previews, a 1,000-window burst, website downtime, interrupted
   writes and mixed-version rollback.
3. **Treat a separately approved two-team pilot as a compliance experiment.**
   Compare the first and second onboarding. Record new versus reused resources,
   network approvals, identity grants, compliance findings by asset and owner,
   recurring reviews, cost and manual interventions. One common fix might still
   produce 20 separate findings.
4. **Decide whether to expand.** The second team should need a standard
   workspace definition, grants and capacity approval, not another website,
   release pipeline or bespoke network exception. Verify real start deadlines,
   restore behavior, regional recovery objectives and staffed escalation before
   making any production commitment. If those costs cannot be owned, keep the
   scope non-critical or reconsider a managed alternative.
