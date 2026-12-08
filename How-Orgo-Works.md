# How Orgo Works

Orgo follows a simple operational loop:

```text
Listen → Understand → Organize → Route → Act → Review → Learn
```

## Operational architecture mapped to code

The conceptual loop below is implemented through separate authorities and durable boundaries in `apps/api/src/orgo/`.

| Step | Source module | Invariant |
|---|---|---|
| Accept | `modules/intake/intake.service.ts` | Persist Signal before effects |
| Evaluate | `modules/orchestration/evaluator.ts` | Pure evaluation, no direct external action |
| Select workflow | `modules/orchestration/workflow.service.ts` | Frozen runtime versions |
| Organize Work | `modules/work/work.service.ts` | Tenant, actor, revision and authorization checks |
| Execute / follow up | `modules/orchestration/actions.ts`, `process-manager.service.ts` | Internal transaction vs durable queued external operation |
| Audit evidence | `modules/work/evidence.service.ts` | Scoped evidence and relationship/history controls |
| Route / escalate | `modules/orchestration/routing.service.ts`, `escalation.service.ts` | Governed routing and canonical escalation |
| Integrate | `modules/integrations/operations.service.ts` | Explicit receipts and independent provider gates |

Source presence is not a new acceptance result. Hosted composition and external SSO do not change who owns Work, business RBAC or tenant scope. The owner architecture-to-code table documents local verification expectations; public/production acceptance remains a separate gate.

**Source basis (7 December snapshot):** `Orgo/docs/Technical-Reference/ARCHITECTURE_TO_CODE.md`; `Orgo/docs/Technical-Reference/BOUNDARIES_AND_OWNERSHIP.md`; `Orgo/apps/api/src/orgo/modules/intake/intake.service.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/evaluator.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/workflow.service.ts`; `Orgo/apps/api/src/orgo/modules/work/work.service.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/actions.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/process-manager.service.ts`; `Orgo/apps/api/src/orgo/modules/work/evidence.service.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/routing.service.ts`; `Orgo/apps/api/src/orgo/modules/orchestration/escalation.service.ts`; `Orgo/apps/api/src/orgo/modules/integrations/operations.service.ts`. Source inspection only; no fresh test run.

## 1. Listen

A **Signal** enters Orgo.

A signal may be a request, report, message, form submission, API call, system event, offline input or scheduled trigger.

A signal is only an input. Orgo does not assume every signal deserves a new Task.

## 2. Understand

Orgo evaluates the signal in the context of the Organization:

- What kind of situation is this?
- Does it belong to an existing Case?
- Does it require action?
- Which workflow rules apply?
- How urgent is it?
- Who or what area should receive it?

## 3. Organize

If durable context is needed, Orgo can use a **Case**.

If action is required, Orgo creates one or more **Tasks**.

```text
Case = the situation / continuing context
Task = a concrete unit of work
```

A Case may contain many Tasks over time.

## 4. Route

A Task can be classified and routed using an Orgo **Label**, organization roles and workflow rules.

Routing is deterministic enough to be understood and reviewed. It is not meant to be a mysterious recommendation layer.

## 5. Act

The Task follows the common Orgo lifecycle. It can be assigned, started, paused, escalated, completed, failed or cancelled according to the core rules.

Domain-specific information remains attached without replacing this common lifecycle.

## 6. Review

Orgo keeps the operational history needed to understand what happened:

- task events;
- assignments;
- comments;
- workflow transitions;
- audit/security information where applicable.

## 7. Learn

The **Insights** layer can detect trends, recurring issues and operational pressure.

A pattern is not automatically an instruction. When action is required, Orgo brings it back into the governed workflow:

```text
pattern
→ explicit work proposal
→ Case / Task
→ normal routing and lifecycle
```

This closes the loop between day-to-day work and organizational learning.
