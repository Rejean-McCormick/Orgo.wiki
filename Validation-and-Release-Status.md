# Validation and Release Status

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** Current IK receive/replay checks legacy/v2 decision references, provenance, permissions and historical locking; divergent operations require owner reconciliation. Receiver-first deployment and a guarded readback are explicitly bounded. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Offline Tandem test scope — 2026-12-08

33 Node tests from five Tandem modules passed, and a separate review-plan harness accepted seven Akor intents / 63 steps with a simulated Worlds scope report. The actual Worlds checkout was not supplied; P5/P6–P12 cross-repository invocation, database/runtime, teacher and grant authorities, network and VPS remain unqualified. See [Tandem FakePlant and Operational Evidence](Tandem-FakePlant-and-Operational-Evidence).

> **December 7, 2026 update:** Tandem P6–P12 is a synthetic rehearsal, FakePlant corrections are guarded source paths, and December 3 Docker recovery is infrastructure evidence only. See [Tandem FakePlant and Operational Evidence](Tandem-FakePlant-and-Operational-Evidence). Dated evidence below retains its original scope.

## October 27, 2026 — source-verified update

The older sections below are retained for context; read the current code-backed checkpoint: [Source-verified code status — October 27, 2026](Code-Status-2026-10-27).

**The full acceptance evidence is historical (September 17) and the Kristal v6 migration was checked with a narrower campaign; operational authority remains with Orgo.**


This page preserves the **September 17, 2026 historical full-acceptance campaign**. It is not evidence of a renewed full acceptance run on the October 27 source snapshot. Consult [Source-verified code status — October 27, 2026](Code-Status-2026-10-27) for the later, narrower Kristal-v6 checks and current source scope.

## Full acceptance — historical checkpoint (September 17, 2026)

The Orgo development tree tested on **2026-09-17** passed the complete local automated validation chain available in LevelUpDiag:

| Campaign | Result | What it establishes |
| --- | --- | --- |
| `database` | PASS | Native PostgreSQL migration and database integration validation |
| `deep` | PASS | Architecture, types, tests, production builds, dependency audit and related repository checks |
| `browser` | PASS | Required Chromium journeys against a real local Orgo API and PostgreSQL runtime |
| `acceptance` | PASS | Backup/restore plus an isolated production-like Docker deployment and browser acceptance |

The successful acceptance run completed **9/9 required levels** with no warnings, failures, errors or blocked levels.

## Production-like acceptance evidence

The automated acceptance path validated:

- repository-shipped PostgreSQL backup and restore procedures;
- restoration of **70/70 expected tables**;
- restoration of the expected Prisma migration history (**1/1 migration record** in the acceptance database);
- startup of an isolated Docker Compose stack containing PostgreSQL, API, web and worker services;
- API, web and worker health checks;
- disposable account/seed preparation;
- **24/24 Chromium browser journeys** against that isolated stack;
- automatic cleanup of the temporary containers, network and volume;
- dependency audit reporting **0 vulnerabilities** for the validated dependency state.

Dynamic loopback ports are used by the acceptance harness so the production-like stack does not require the normal development ports to be free.

## Release baseline

The published tagged baseline remains:

- **`v0.1.0-rc.1`**

That tag is an immutable historical release-candidate baseline. The newer 2026-09-17 acceptance evidence applies to the later development tree and does **not** by itself move, replace or promote the RC1 tag.

A future RC or production release should be cut intentionally from an identified clean commit with its validation evidence retained for that exact state.

## What is not claimed

The green local acceptance chain is strong production-like evidence, but it is not the same as a real production deployment.

This status does not claim live interoperability with deployment-specific external providers that were not configured during acceptance, including for example:

- SMTP or SMS providers;
- external webhooks;
- a real OIDC Identity Provider;
- Konnaxion / kOA ecosystem services;
- Kristal / Da’at integrations;
- other provider-specific credentials or hosted infrastructure.

Those remain separate acceptance boundaries when a deployment enables them.

## Practical interpretation

The development tree validated on **2026-09-17** was **locally production-acceptance green** for the automated scope above. This historical result must not be attributed to a different commit or the October 27 snapshot without rerunning the full chain.

The next release step is not another generic local test pass; it is to identify the exact release commit, retain its evidence, and then intentionally decide whether to cut a new release candidate or production release.
