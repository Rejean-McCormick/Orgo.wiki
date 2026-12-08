# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Checked-in profile descriptor, not proof of deployment, runtime admission or granted permission.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Interoperability) · [Home](Home)

## `apps/api/src/orgo/integrations/interaction-kernel/profiles/orgo.work.status.submit/1.1.0/payload.schema.json`

SHA-256: `7e3b0d2719b4123c57e16e733a6c344b6aa8855aeba9f630ddf1032daac02b25`

- `$id`: `"https://spec.koali.invalid/kor/profiles/payloads/work-status-submit/1.1.0.schema.json"`
- `title`: `"Submit human-reported progress or checkpoint information Payload"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schema_version` | yes | const="1.1.0" |
| `owner_ref` | no | type=["string","null"]; maxLength=500 |
| `human_context` | no | type=["object","null"] |
| `extensions` | no | type="object" |
| `work_ref` | yes | type="string"; minLength=1; maxLength=500 |
| `checkpoint_ref` | yes | type="string"; minLength=1; maxLength=500 |
| `reported_at` | yes | type="string"; format="date-time"; minLength=1 |
| `report` | yes | type="string"; minLength=1; maxLength=4000 |
