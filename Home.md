# Orgo Wiki

Internal wiki page for the Orgo repository.
This is a conceptual and technical overview that goes deeper than the README without repeating it line‑by‑line.

https://administrative-efficienc-0u6vhrh.gamma.site/

---

## Table of contents

* [[Conceptual overview](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#conceptual-overview)](#conceptual-overview)
* [[Core concepts](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#core-concepts)](#core-concepts)

  * [[Organizations, users, persons](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#organizations-users-persons)](#organizations-users-persons)
  * [[Signals → Cases → Tasks](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#signals--cases--tasks)](#signals--cases--tasks)
  * [[Labels and routing](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#labels-and-routing)](#labels-and-routing)
  * [[Profiles and parameters](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#profiles-and-parameters)](#profiles-and-parameters)
* [[Architecture overview](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#architecture-overview)](#architecture-overview)

  * [[Core services](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#core-services)](#core-services)
  * [[Domain modules](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#domain-modules)](#domain-modules)
  * [[Insights module](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#insights-module)](#insights-module)
* [[Data contracts: Case & Task](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#data-contracts-case--task)](#data-contracts-case--task)
* [[Cyclic review & pattern detection](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#cyclic-review--pattern-detection)](#cyclic-review--pattern-detection)
* [[Configuration model](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#configuration-model)](#configuration-model)
* [[Extending Orgo](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#extending-orgo)](#extending-orgo)
* [[Example profiles & use cases](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#example-profiles--use-cases)](#example-profiles--use-cases)
* [[Status and scope](https://chatgpt.com/c/691df168-0cc8-832f-9f5a-47fc912d1ac1#status-and-scope)](#status-and-scope)

---

## Conceptual overview

Orgo is a multi‑tenant “nervous system” for organizations:

* It listens to signals (emails, API calls, forms, offline imports).
* It turns those signals into structured **Cases** and **Tasks**.
* It routes work using a standardized **label** and **role** system.
* It tracks **escalation**, **visibility**, and **review** across time.
* It feeds everything into an **Insights** layer for pattern detection and cyclic reviews. 

The key idea: instead of each department inventing its own tickets, spreadsheets, and inbox rules, Orgo provides a shared schema and flow engine that all domains plug into.

---

## Core concepts

### Organizations, users, persons

Multi‑tenant is first‑class:

* **Organization**
  A tenant with its own `organization_id`, timezone, policies, and configuration.

* **User**
  A login account that can access Orgo for one or more organizations (staff, volunteers, admins).

* **Person**
  A profile for the people *about whom* things happen: students, employees, players, patients, community members, etc. Many persons never log in.

Everything in Orgo (emails, tasks, cases, logs, insights rows) is scoped by `organization_id` and governed by role‑based access control.

---

### Signals → Cases → Tasks

Orgo’s mental model is:

> **Messy signal in → structured Case + Tasks out**

**Signals**

Typical inputs:

* Incoming email (IMAP/SMTP; with threads, attachments, spam/sensitivity flags).
* API requests from other systems.
* UI actions inside Orgo.
* Offline imports (e.g. `.pst`/`.mbox` processed on a node, synced later).

**Transformation**

Signals pass through:

* An **Email Gateway / Parser** (for email‑based flows).
* A **Workflow Engine** that applies label rules, domain rules, and org profile parameters.

The engine decides:

* Do we open a **Case**?
* Do we create one or more **Tasks**?
* Which domain/role should work on it?
* What priority / severity / visibility / reactivity time does it get?

**Tasks**

* Atomic unit of work.
* Always follow a canonical lifecycle:

  * `pending → in_progress → blocked/completed/canceled`
* Carry:

  * `type` (domain), `metadata.subtype`
  * `severity`, `priority`
  * `reactivity_time` (SLA)
  * `assigned_to_user_id` or `assigned_to_role`
  * links to `case_id`, files, external systems

**Cases**

* Long‑lived containers for situations, incidents, patterns, or audits.
* Group tasks, tags, location, participants, and severity into a single narrative.
* Participate in weekly/monthly/yearly reviews and pattern detection. 

---

### Labels and routing

Labels encode “what is this” and “who should see it” in one structured string:

```text
<BASE>.<CATEGORY><SUBCATEGORY>.<HORIZONTAL_ROLE?>
```

Examples:

* `1001.91.Operations.Safety`
  Staff‑level, crisis & emergency, request, Ops/Safety context.
* `11.51.HR.Recruitment`
  Department head, training & development, request, HR/Recruitment.
* `100.74.Finance.Reporting`
  Broadcast to department heads, financial report, Finance/Reporting.

Key parts:

* **Base (vertical axis)**
  Level / broadcast scope:

  * `1` – CEO
  * `2` – C‑level
  * `11` – Department head
  * `101` – Team lead
  * `1001` – Staff
  * `10/100/1000` – Special broadcast levels

* **Category (first decimal)**
  Type of information (operations, strategy, compliance, customer, training, comms, finance, tech, crisis).

* **Subcategory (second decimal)**
  Intent: request / update / decision / report / distribution.

* **Horizontal role**
  Functional area, e.g. `IT.Support`, `Ops.Maintenance`, `HR.Policy`.

**Broadcast bases (10 / 100 / 1000)**

* Used for mass information.
* **Non‑actionable by default**: they do not automatically create mandatory tasks unless a workflow rule explicitly opts in.

---

### Profiles and parameters

A **Profile** describes how “intense” and “strict” an organization is:

Example knobs (implemented via config, not per‑record):

* **Reactivity time** ranges (how fast things must move before escalation).
* **Transparency vs privacy** (who can see what by default).
* **Escalation granularity** (how many steps vs “jump straight to the top”).
* **Review frequency** (real‑time vs weekly vs monthly vs yearly).
* **Notification scope** (assignee vs team vs department vs org‑wide).
* **Pattern sensitivity** (how easily repeated incidents become a pattern).
* **Logging depth & retention**.
* **Automation level** (manual, assisted, or highly automated).

Out of the box there are predefined profiles like “friend group”, “hospital”, “advocacy group”, “retail chain”, “military”, etc. These are just bundles of parameters; the underlying engine is the same.

---

## Architecture overview

At a high level, Orgo is split into:

* **Core services** – the engine.
* **Domain modules** – thin adapters for specific areas (maintenance, HR, education, etc.).
* **Insights** – analytics, reports, and pattern detection.
* **Infrastructure** – deployment, monitoring, backup, offline sync. 

### Core services

Typical core components (names may differ slightly from the actual code):

* `task_handler`
  Centralized application of task lifecycle, validation, and escalation.

* `email_parser` / email gateway
  Polls mailboxes, parses messages, normalizes content, attachments, spam/sensitivity flags.

* `workflow engine`
  Applies:

  * global flow rules,
  * org‑specific rules,
  * domain module rules,
    to decide routing, escalation, and task creation.

* `notifier_service`
  Sends notifications via email / other channels based on workflow events.

* `logger_service`
  Writes normalized logs (workflow, system, security, email) with retention governed by config.

* DB connectors and config loader
  Handle PostgreSQL/SQLite connections, config merging (global ↔ org ↔ environment).

### Domain modules

Domain modules **do not own their own task tables**. Instead, they:

* Declare what they care about via config:

  * label patterns
  * task types / subtypes
  * default severities, visibilities, routes
* Provide optional hooks, e.g.:

  * `on_task_create`
  * `on_task_update`
  * `on_escalation`

Typical layout per domain:

* `domain_modules/<domain>/templates/…`
  Email / notification / report templates.

* `domain_modules/<domain>/rules/*.yaml`
  Domain‑specific overrides for routing and escalation.

The same case/task engine can power:

* maintenance workflows,
* HR complaints,
* education incidents,
* NGO campaigns,
* sports teams,
* small mutual‑aid / wellbeing groups.

### Insights module

The Insights layer is the read‑optimized side:

* Star schema (`insights.dim_*` and `insights.fact_*` tables).
* ETL jobs/DAGs to hydrate the warehouse from operational tables.
* Reporting API and/or dashboards on top.

It’s where you answer questions like:

* “How many critical safety incidents in site X in the last 90 days?”
* “Which departments accumulate the longest unresolved tasks?”
* “Are harassment complaints clustering around certain teams or locations?” 

Insights are also what drive the cyclic review system (next section).

---

## Data contracts: Case & Task

Orgo treats the JSON shape for Cases and Tasks as a **locked external contract** (even if the DB schema evolves underneath). 

### Case (simplified)

Key ideas:

* Stable external ID (`case_id`).
* Source channel (`email`, `manual`, `api`, `import`).
* Label + severity + reactivity time.
* Origin level and role to know where it started in the organization.
* Flexible `metadata` and `links` for domain‑specific details.

Example sketch:

```jsonc
{
  "case_id": "uuid",
  "source_type": "email",
  "source_reference": "<message-id>",
  "label": "1001.91.Operations.Safety",
  "title": "Wet floor near main entrance",
  "description": "Reported by staff member",
  "status": "active",
  "severity": "medium",
  "reactivity_time": "PT2H",
  "origin_vertical_level": 1001,
  "origin_role": "Operations.Safety",
  "tags": ["slip-risk", "building-A"],
  "location": { "site": "Main campus", "area": "Lobby" },
  "metadata": { "incident_type": "near-miss" },
  "links": { "tasks": ["…"], "files": ["…"] }
}
```

### Task (simplified)

Key ideas:

* Each task is either linked to a `case_id` or is standalone.
* Has a constrained `status` state machine:
  `pending`, `in_progress`, `blocked`, `completed`, `canceled`.
* Carries `reactivity_time` and `severity` for escalation.

Example sketch:

```jsonc
{
  "task_id": "uuid",
  "case_id": "uuid",
  "type": "maintenance",
  "label": "101.11.Ops.Maintenance",
  "title": "Clean wet floor in lobby",
  "status": "pending",
  "severity": "medium",
  "reactivity_time": "PT1H",
  "created_by_user_id": "uuid",
  "requester_person_id": "uuid",
  "assigned_to_role": "Ops.Maintenance",
  "assigned_to_user_id": null,
  "due_at": "2025-11-20T12:00:00Z",
  "tags": ["cleaning"],
  "metadata": { "subtype": "cleaning", "source": "case" },
  "links": {}
}
```

All services that mutate `status` are expected to enforce the official state machines and reject invalid transitions.

---

## Cyclic review & pattern detection

Beyond day‑to‑day operations, Orgo continuously reviews cases to surface **patterns and systemic risks**. 

Typical review loops:

* **Weekly**

  * Focus: unresolved or critical cases.
  * Input: all `critical` + any `new`/`active`.

* **Monthly**

  * Focus: trends by location, department, category.
  * Input: all cases from last month, aggregated.

* **Yearly**

  * Focus: systemic issues.
  * Input: all cases for the year, resolved or not.

Threshold logic (configurable per org) might say things like:

* “If we see ≥5 similar incidents of type X in 6 months, open an audit case.”
* “If two departments have the same recurring safety issue, escalate to leadership.”

Crucially:

* Crossing a threshold creates **new Cases** (e.g. audits, reviews), not just dashboard entries.
* Cyclic reviews feed back into the same task/case machinery, so patterns become work, not just charts.

---

## Configuration model

Configuration is mostly YAML‑driven and split into layers. 

Rough taxonomy:

* **Global / base config**

  * Timezone, language, default reactivity windows.
  * Global logging and retention defaults.
* **Environment overrides**

  * dev/staging/prod switches (debug flags, endpoints, credentials holders).
* **Organization config**

  * Profile selection and overrides (privacy, escalation aggressiveness, notification scope).
  * Organization‑specific routing rules and label ranges.
* **Domain module config**

  * Domain‑specific workflow rules (e.g. maintenance vs HR).
  * Template mappings and default parameters.

Recommended conventions:

* Snake_case keys.
* `<ALL_CAPS>` placeholders for secrets (kept in separate, secured files or environment variables).
* Validation scripts for:

  * presence of required keys,
  * correct data types,
  * environment‑specific overrides.

---

## Extending Orgo

This section is about *how to add new “behavior”* without editing the whole engine.

### Add / adjust a domain workflow

Typical steps:

1. **Define labels and types**

   * Decide which label patterns the domain cares about, e.g. `1001.41.Customer.Support`.
   * Decide valid `type` / `metadata.subtype` values for tasks.

2. **Create domain config**

   * Add rules under `domain_modules/<domain>/rules/*.yaml`, specifying:

     * label matches,
     * default severity / reactivity_time,
     * assignment rules,
     * optional `auto_create_tasks` for certain broadcasts.

3. **Hook into core services (only if needed)**

   * Implement domain callbacks like `on_task_create` or `on_task_update` to enrich metadata, trigger custom notifications, etc.

4. **Add templates**

   * Put email / report templates under `domain_modules/<domain>/templates/`.

5. **Test**

   * Unit tests for rule matching and Task/Case creation.
   * Integration tests for end‑to‑end flows (signal → task → escalation → resolution).

### Add a new profile

1. Start from a reference profile (e.g. “friend group” or “hospital”).
2. Override:

   * reactivity windows,
   * privacy defaults,
   * notification scope,
   * logging depth and retention,
   * pattern sensitivity.
3. Attach the profile to an organization via org config.

---

## Example profiles & use cases

A few example “shapes” Orgo can take, using the same engine with different profiles and configs:

* **Friend group / collective**

  * Relaxed reactivity times (days or weeks).
  * High transparency, minimal logging.
  * Automation kept low; mostly reminders and light coordination.

* **Hospital incident system**

  * Immediate reactivity on critical tasks.
  * Restricted visibility with strict audit logs.
  * High automation for routing and escalation.
  * Long retention (compliance, investigations).

* **Advocacy NGO**

  * Medium‑fast reactivity.
  * High emphasis on pattern detection over months (campaigns, incidents).
  * Balanced transparency: enough visibility to coordinate, but privacy for sensitive cases.

* **Retail chain operations**

  * Moderate reactivity (hours / days).
  * Pattern detection focused on repeated store‑level issues (stockouts, safety, queues).
  * Dept‑level dashboards and scheduled reviews.

* **Small community organizations**

  * Same building blocks can support:

    * sports teams,
    * mental health peer groups,
    * immigrant communities,
      with appropriate privacy, tone, and automation settings.

---

## Status and scope

* Orgo is **not**:

  * a CRM/ERP/accounting suite,
  * a generic kanban toy.

* Orgo **is**:

  * a unified, schema‑driven **case & task platform**,
  * designed for **routing, escalation, review, and pattern detection** across many domains,
  * with multi‑tenant safety, offline options, and strong configuration as core concerns.

Use this wiki as the conceptual map; the more detailed technical docs (database schema, module specs, insights config, blueprint sections, etc.) live in the repository documentation and internal spec files.