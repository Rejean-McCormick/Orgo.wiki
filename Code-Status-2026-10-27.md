# Source-Verified Code Status — October 27, 2026

> **Scope:** local source snapshot dated October 27, 2026, compared with the supplied wiki pages. Tests were not rerun, and the live GitHub Wiki was not checked.

## Implementation versus release history

The source includes Orgo-owned work and orchestration services (`apps/api/src/orgo/modules/work/work.service.ts`, `apps/api/src/orgo/modules/orchestration/process-manager.service.ts`) and HTTP controllers for Case/Task/Signal/Workflow features. Orgo owns its domain state, authorization, assignments and work transitions; a host or integration service does **not** become the canonical Orgo workflow engine.

The tagged release baseline remains historical **`v0.1.0-rc.1`**. The full production-like acceptance campaign described in the wiki is dated **September 17, 2026**; do not infer that it was rerun against the October snapshot. The README describes current hosted CI/LevelUpDiag workflows and reports a **narrower** Kristal-v6 migration check, including architecture/transpile checks and 11/11 scenario-injector tests, *not* a new full database/browser acceptance run.

## External integrations

Integrated systems retain their domain authority: Orgo Work is not a Kontexte scenario definition, Ekole educational evidence or Orgo_Worlds WorldRelease. No synthetic P1/P2/P3 handoff should be described as an authorized Orgo task or teacher-approved student session until verified by the authoritative services.

## Source references

`README.md`, `docs/Technical-Reference/IMPLEMENTATION_STATUS.md`, `docs/Technical-Reference/API_IMPLEMENTED.md`, `docs/status/2026-10-01-kristal-v6-integration.md`, `apps/api/src/orgo/modules/work/work.service.ts`, `apps/api/src/orgo/modules/orchestration/process-manager.service.ts`.
