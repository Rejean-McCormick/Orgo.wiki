# Routing and Labels

Orgo uses **Labels** as a compact routing and classification language.

A label can express three things:

1. a vertical or organizational scope;
2. a category and subcategory;
3. an optional horizontal role.

The general form is:

```text
<BASE>.<CATEGORY><SUBCATEGORY>[.<HORIZONTAL_ROLE>]
```

Example:

```text
100.94.Operations.Safety
```

The precise codes are configured and documented technically, but public users mainly need to understand the idea: **a label is an address for operational context**.

## Labels are not permissions

A label can help determine where work belongs, but it does not replace authorization.

Seeing a routing label does not automatically grant access to the underlying Case or Task.

## One canonical routing label

Orgo keeps one canonical routing label on the work object rather than trying to encode every possible taxonomy dimension into one string.

Additional classification can live in metadata, tags or domain-specific structures.

## Broadcast labels

Some label bases represent broadcasts.

A broadcast is informational by default:

```text
broadcast
≠ mandatory Task
```

If the information requires action, a workflow must explicitly create or assign that work.

This prevents announcements from silently becoming obligations.

## Référence propriétaire — snapshot du 7 décembre 2026

v3 model and routing rules; not authorization by label.

### 6. Cyclic overview

Cyclic overview is recurring analysis/review of Cases, Tasks and organizational patterns.

Correct operational feedback:

```text
analytics/pattern
→ threshold/rule
→ explicit Case/Task creation
→ normal routing/lifecycle
```

### 7. Charters

Semantic charters can classify domain concepts and relationships. They are orthogonal to Task/Case lifecycle.

See `../Semantic-Charters.md`.

Source du dépôt : `docs/Technical-Reference/v3/5-Orgo v3 - Labels Profiles and Cyclic Overview.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
