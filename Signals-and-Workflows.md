# Signals and Workflows

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 15 December report records nine verified links across the identified synthetic pilots; these are neither nine completed jobs nor automatic assignments. The 17 December Kristal Operations report is local authenticated restoration/readback evidence, not production admission. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


A major Orgo principle is that **an incoming signal is not automatically a task**.

## Durable effects and rejection semantics

A Signal is durably accepted before evaluation. A pure evaluator computes actions against the frozen workflow version. Internal changes remain transactional; external actions are queued and have operation/receipt boundaries. Process managers retain durable execution context across callbacks, timers and human review. A receipt or repeated request cannot be treated as a second authorization; mutations use idempotency and revision checks.

Identity and tenant scope are resolved through the owner identity service, not merely asserted in an ingress payload. Work access is checked by scoped grants. Offline replay and queued delivery preserve these same invariants. A failed operation, revoked actor or revision conflict is not a successful workflow completion. Review local verification for rollback, idempotency, lease fencing and provider-boundary tests before claiming qualification.

**Source basis (7 December snapshot):** `Orgo/docs/Technical-Reference/ARCHITECTURE_TO_CODE.md`; `Orgo/apps/api/src/orgo/modules/orchestration/evaluator.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/workflow.service.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/process-manager.service.ts`. Source inspection only; no fresh test run.

## Signals

A Signal is something Orgo receives that may require interpretation or action.

Examples include:

- a message or email;
- an API request;
- a form submission;
- a system-generated event;
- a timer;
- an offline/synchronized input.

Signals can carry structured context, but they do not decide their own operational outcome.

## Workflows

A **Workflow** evaluates a signal or existing operational context and determines which actions should follow.

Conceptually:

```text
Signal + Organization context
        ↓
Workflow rules
        ↓
resolved actions
        ↓
Tasks / Cases / routing / notification / metadata changes
```

Typical actions can include creating work, updating work, routing it, escalating it, attaching metadata or notifying someone.

## Why evaluation and execution are separate

Orgo distinguishes **deciding what should happen** from **performing the side effect**.

That matters because it allows a workflow to be simulated:

```text
same input + same rules
→ same resolved actions
→ no mutation in simulation mode
```

This makes workflows easier to inspect, test and explain.

## Workflows do not own everything they touch

If a workflow eventually calls another system, that system still decides whether the requested operation is valid in its own domain.

Orgo can coordinate the process and reconcile the result, but it does not gain direct write access to another system's internal data.
