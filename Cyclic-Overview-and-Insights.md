# Cyclic Overview and Insights

Orgo is designed not only to track individual tasks, but also to help an organization **see its own operational patterns over time**.

## Insights

The Insights layer summarizes and analyzes operational state.

It can support views such as:

- work volume;
- unresolved or escalating work;
- reactivity/SLA pressure;
- recurring categories;
- organizational or profile-level patterns.

These are **read models**: they help people understand what is happening without becoming a second source of operational truth.

## Cyclic Overview

A **Cyclic Overview** is a recurring review of operational activity.

The exact cadence depends on the Organization Profile, but the principle is stable:

```text
do work
→ observe outcomes
→ review patterns
→ decide whether action is needed
→ create governed work
```

The public idea is broader than a dashboard. It is a feedback loop between execution and organizational learning.

## Patterns become work explicitly

Suppose the same type of incident repeatedly occurs in the same place.

Insights may detect the pattern, but it should not silently mutate operational state.

Instead:

```text
pattern detected
→ proposed follow-up
→ explicit Case / Task
→ normal routing and accountability
```

That keeps analysis and action connected without confusing them.

## Référence propriétaire — snapshot du 7 décembre 2026

v3 specification, separate from deployment and access qualification.

### 5. Current web surface

The current Next.js web entrypoint routes `/` to `InsightsOverviewPage`. The supplied snapshot does not contain a mature route tree for all Orgo functions; documentation must not present unimplemented pages as active routes.

### 6. Current data-access implementation

The current `AppModule` configures a TypeORM datasource for Insights using `INSIGHTS_WAREHOUSE_URL` with `DATABASE_URL` fallback, while operational core persistence is Prisma-based. This is a current implementation choice, not a required architectural split.

Source du dépôt : `docs/Technical-Reference/v3/6-Orgo v3 - Insights and Analytics.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
