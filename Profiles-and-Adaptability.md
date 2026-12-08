# Profiles and Adaptability

Orgo is designed to serve organizations with very different operating rhythms without forking the core system for each one.

The main mechanism is the **Organization Profile**.

## What a Profile changes

A Profile can tune defaults such as:

- expected reactivity;
- transparency and visibility defaults;
- escalation behavior;
- sensitivity to recurring patterns;
- retention behavior;
- automation and review cadence.

A fast-response environment can therefore behave differently from a volunteer association while both still use the same Task and Case model.

## What a Profile does not change

A Profile does not create a new Orgo schema or a separate Task lifecycle.

```text
same core model
+ different profile
= different operating behavior
```

This is one reason Orgo can be adapted across domains without becoming a collection of unrelated applications.

## Profiles and domain modules

Profiles tune organizational behavior. Domain modules add specialized context.

They solve different problems:

```text
Profile       → how this Organization operates
Domain module → what this kind of work means
```

## Référence propriétaire — snapshot du 7 décembre 2026

ESCO reference integration, not an expertise grant.

### Orgo — ESCO references for roles and tasks

**Contract:** `orgo.esco-work-references/1` (proposed owner implementation, 2026-12-07). This is a small annotation convention, not a new taxonomy, a Kristal format, a qualification of ESCO concepts or a certification service.

### Qualification status

Implementation prepared against `SmartDump_20261206_195125.zip` Orgo snapshot generated 2026-12-06 19:51:31. Git HEAD on operator machine not yet checked. Added three focused unit tests and two integration scenarios, plus scoped role negative checks in the existing integration test. Architecture checker and TS syntax transpilation executed in preparation; full typecheck, Prisma generation, migration, unit/integration runtime, build and real World tests are pending. npm registry DNS unavailable and dependencies absent in preparation. Follow owner-local validation; PGlite is disposable but not native PostgreSQL/World proof. No production migration or commit/push. See implementation status ledger.

Source du dépôt : `docs/Technical-Reference/ESCO_WORK_REFERENCES.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
