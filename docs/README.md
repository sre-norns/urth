# Urth documentation

This directory holds design documentation that should remain useful independently of a
particular implementation or release.

## Interactive guide

[Network perspectives](./network.html) compares simulated probes to the same
production API from the internet, the internal network, production, and staging.
Switch to **Worker reports** to compare a failed check with a missing report.
Open the file locally or serve it as static HTML. It needs no build or external assets.

## Architecture decision records

Architecture decision records (ADRs) explain the context behind a significant decision,
the decision itself, and its consequences. They are historical records: when a decision
changes, add a new ADR that supersedes the old one instead of rewriting the old context.

| ADR | Status | Decision |
|---|---|---|
| [0001](./adr/0001-resource-oriented-monitoring-platform.md) | Accepted | Model Urth as a resource-oriented monitoring platform with CRD-like resources and distributed probing vantage points. |
| [0002](./adr/0002-worker-authentication.md) | Accepted | Authenticate workers through Runner enrollment, Worker sessions, and Result-scoped run capabilities. |
| [0003](./adr/0003-runner-worker-model.md) | Accepted | Schedule jobs to logical Runner channels and execute them on physical Worker processes. |
| [0004](./adr/0004-nats-communication-backbone.md) | Accepted | Use NATS and JetStream for durable Runner jobs, resource events, and internal communication without making messaging the source of truth. |
| [0005](./adr/0005-local-scenario-execution.md) | Accepted | Keep local CLI execution separate from managed Results, Runner placement, and Worker authority. |
| [0006](./adr/0006-control-loop-placement.md) | Accepted | Run control loops in every API server replica by default, composed from `pkg/controllers` so extraction to a separate process stays a configuration change. |
| [0007](./adr/0007-runner-queue-addressing.md) | Accepted | Address a Runner's queue by its immutable name so a recreated Runner reattaches to it, keep entitlement to execute a run keyed by UID in Postgres, and garbage-collect queues whose Runner is gone. Supersedes ADR 0004 §3 on addressing only. |

## Portfolio unification

[M8 canonical adoption](./m8-canonical-adoption.md) records the released dependencies,
Urth/identity boundaries, token operation and coordinated client cutover.

[M9 release validation](./m9-release-validation.md) records the current evidence
matrix, fresh-install checklist and outstanding release risks.

## Implementation review backlog

[`review-backlog/`](./review-backlog/README.md) turns the NATS Worker implementation
review into agent-ready tasks. It records dependencies, likely file conflicts, evidence,
required outcomes, tests, and completion records. Use it instead of adding duplicate flat
NATS migration bullets to `TODO.md`.
