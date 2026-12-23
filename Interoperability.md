# Interoperability

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** keenKonnect owns source projects/tasks; Orgo owns transferred tasks. The stable keenkonnect.orgo-work-source/1 provenance includes universe, World/release, project and source task IDs; replay preserves the Orgo work identity, not a content hash alone. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Tandem review is not operational interop admission

The P2 planner binds the exact Akor intent bytes and declared tenant/World/release; P3 adds independently injected authority lookups, and P5 adds a signed challenge-bound World witness. Even the synthetic dry-run returns the six authority flags false. The actual Worlds repository was unavailable in V11; simulated reports can demonstrate planner compatibility but cannot establish authority. See [Tandem FakePlant and Operational Evidence](Tandem-FakePlant-and-Operational-Evidence).

## Authority-preserving integration map

| Partner | Exchange / boundary | Prohibited shortcut |
|---|---|---|
| Konnaxion | Explicit IK requests/receipts, governed Orgo work admission | Civic source state or advisory lens becomes a Task automatically |
| Kristal / DaaT | Knowledge input/projection under adopted contracts | Assertion/status is direct authority to execute |
| SemantiK Architect | Typed communication of selected operational meaning | Generated prose mutates Work or policy |
| Koali Spaces | Authorized shell composition | Host takes over domain RBAC, tenant or workflow state |
| kOA-Linux | Runtime/lifecycle hosting | Runtime host becomes business owner |

Orgo retains durable effects, Work, Cases, Tasks, Signals, business authorization and UI. A foreign provider must have its own native contract and qualification; the existing ACL and operation service are not proof of every provider integration. Tandem P4/P5 preflight and P6–P12 synthetic rehearsal do not replace real runtime admission or acceptance.

**Source basis (7 December snapshot):** `Orgo/docs/Technical-Reference/BOUNDARIES_AND_OWNERSHIP.md`; `Orgo/docs/Technical-Reference/ARCHITECTURE_TO_CODE.md`; `Orgo/apps/api/src/orgo/modules/integrations/operations.service.ts`. Source inspection only; no fresh test run.

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Checked-in profile descriptor, not proof of deployment, runtime admission or granted permission.

**Snapshot references:** `apps/api/src/orgo/integrations/interaction-kernel/profiles/orgo.work.status.submit/1.1.0/payload.schema.json`.


## Tandem P4/P5: evidence gates before operational authority

P4 requires the existing `IdentityService.authenticate(token,{organization})`, an active user session and explicit `education:admit` permission. The token and three readers must come from trusted server code. P5 adds Ed25519 World scope evidence bound to the session actor, tenant, World, release and exact scenario SHA-256 using an administrator-pinned key and fresh challenge. Neither step wires a Nest controller or real approval/grant store. The offline chain test uses simulated sessions, approval, grants and World store; outputs remain dry-run with authorization and child publication false. P6–P12 is also described as synthetic rehearsal. See [Tandem FakePlant and Operational Evidence](Tandem-FakePlant-and-Operational-Evidence).

**Snapshot references:** `docs/Technical-Reference/TANDEM_EDUCATION_P4_SESSION_BOUND_PREVIEW.md`, `docs/Technical-Reference/TANDEM_EDUCATION_P5_SIGNED_WORLD_PREFLIGHT.md`, `README_TANDEM_P6_P12.md`.


Orgo is designed to coordinate work **with** other systems rather than absorb them.

This matters in the wider kOA Digital Ecosystem, where different systems have different responsibilities.

## The basic rule

```text
Orgo owns workflow state.
The other system owns its own domain state.
```

An Orgo Task can request an operation, track its progress and record a receipt without becoming the source of truth for the external object.

## Konnaxion

Konnaxion owns its civic/public domain.

Orgo has a generic provider-bridge pattern for coordinating external operations and retaining references/receipts. A native Interaction Kernel Konnaxion adapter is not claimed by the current implementation snapshot. When Orgo coordinates work related to a consultation, deliberation or civic process, the ownership boundary remains:

```text
Orgo Case ≠ Konnaxion Topic
Orgo Task ≠ Konnaxion Consultation
```

## Kristal

Kristal owns epistemic artifacts and their semantics.

Orgo's generic provider bridge can coordinate external operations while retaining opaque references and receipts, but a native Interaction Kernel / Da’at Kristal adapter is not claimed by the current implementation snapshot. Completing an Orgo Task does not automatically mean a Kristal assertion has been validated or recognized.

## SemantiK Architect

SemantiK Architect owns language-generation planning and realization.

Orgo can request generated output as part of a workflow, but generated language is not the same thing as Orgo workflow state.

## kOA-Linux

When Orgo runs within kOA-Linux, Orgo keeps ownership of its Cases, Tasks and workflows. kOA-Linux owns the local platform boundary: host resources, service lifecycle, privilege mediation, recovery and other operating-system responsibilities.

## Why this separation matters

It prevents one integration from turning into a shared database where nobody knows which system is authoritative.

A healthy integration looks more like:

```text
Orgo requests
→ external system validates and acts
→ result / event / receipt returns
→ Orgo reconciles its own workflow
```

The same principle applies to other external tools and services.
