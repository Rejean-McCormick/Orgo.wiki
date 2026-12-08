# Semantic Charters

Orgo's **Semantic Charters** provide a reusable vocabulary layer for describing organizational concepts across different domains.

They are not another workflow engine and they do not replace Cases, Tasks or labels.

## Why Charters exist

Different organizations often use different words for similar concepts. Orgo's charter model helps keep domain vocabulary interoperable without forcing every organization into exactly the same terminology.

The charter system can align selected concepts with **Wikidata-compatible identifiers** while keeping Orgo's own organizational relationships focused on workflow needs.

## Three levels

The current charter model is layered:

```text
General
   ↓
Family
   ↓
Domain specialization
```

Examples of families include:

- care;
- programs;
- operations;
- groups;
- incidents.

Domain specializations can refine these families for contexts such as hospitals, schools, social services, manufacturing, transport/logistics, facilities, sports groups, associations or IT help desks.

## What gets reused

Orgo can reuse selected public identifiers for concepts and properties where they already fit.

It can also define its own refinements when organizational workflow needs a more precise relation.

The public principle is:

> **Reuse shared meaning where it fits; specialize only where Orgo needs a clearer operational relation.**

## Offline-friendly by design

The charter concept is compatible with a filtered local subset of public semantic data. Orgo does not need to import the entire Wikidata graph just to use common identifiers.

This keeps semantic assistance useful in local/offline environments while preserving Orgo's own workflow model.

## Référence propriétaire — snapshot du 7 décembre 2026

Domain vocabulary reference; no runtime qualification implied.

### Scope

Orgo charters provide a semantic vocabulary/reference layer using selected Wikidata QIDs/properties plus Orgo refinements. They **do not replace** the canonical Task/Case/workflow model, do not create a second lifecycle, and do not give external Wikidata state write authority over Orgo.

Charter composition is a classification/semantic concern; operational work still enters the Orgo core through explicit signals, Cases, Tasks and workflow rules.

---

### 10) Naming/numbering summary (the “hard rules”)

* **P**: `P####` (Wikidata property IDs)
* **R**: `R####NNN` where `####` = base P number, `NNN` = 001..999
* **S**:

  * `S####NNN` if based on `P####`
  * `S0000NNN` if `based_on = null`
* Domain/family/general are **file-level**, not encoded in the ID.

Source du dépôt : `docs/Technical-Reference/Semantic-Charters.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
