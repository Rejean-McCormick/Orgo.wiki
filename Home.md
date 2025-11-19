````markdown
# Orgo Wiki

This wiki gives a deeper, more technical view of Orgo than the README:  
how it thinks about organizations, how information flows, and how the system is structured and customized.

---

## 1. Mental model: what Orgo actually is

At its core, Orgo is a **multi‑tenant case & task backbone** that sits behind whatever “front door” an organization already has (email, forms, APIs, offline sync).

Very simplified:

- Ingest signals (emails, API calls, imports, offline sync).
- Normalise them into a strict **Case** and **Task** schema.
- Route them using a **label system** (vertical hierarchy × horizontal role).
- Enforce consistent **lifecycles and escalation rules**.
- Feed everything into an **Insights + cyclic review** layer that looks for patterns and systemic risk.

The same engine can be “skinned” for a friend group, a hospital, an NGO, a school, a retail chain, etc., by configuration rather than forks.

---

## 2. Core data model

### 2.1 Organizations, users, persons

Orgo is multi‑tenant:

- **Organization**  
  - Identified by `organization_id`.  
  - Holds config (timezone, policies, profiles, retention, etc.).
- **User account**  
  - Someone who logs into Orgo (staff, volunteer, admin).
- **Person profile**  
  - The human the work is about (student, player, employee, citizen, patient, etc.).  
  - A person may or may not have a user account.

Everything in the system is scoped by `organization_id`.

### 2.2 Cases vs Tasks

Orgo separates *situation* from *work*:

- **Case**
  - Long‑lived container for a problem, incident, request, pattern, or theme.
  - Holds label, severity, origin, location, participants, tags, metadata.
  - Lifecycle: `new → active → monitoring → resolved → closed` (+ `rejected`).
  - Used for reviews (weekly / monthly / yearly), audits, patterns.

- **Task**
  - Unit of work that moves a Case (or independent work item) forward.
  - Has `type` (domain), `severity`, `reactivity_time`, optional `label`, `metadata`, assignee / role.
  - Lifecycle: `pending → in_progress → blocked → completed / canceled`.
  - Always tied to a Case or a parent task in non‑trivial flows.

Cases capture **context and history**, Tasks capture **action**.

---

## 3. The label system (how information is routed)

Labels encode where information belongs in the organization and how it should be treated.

Canonical structure:

```text
<BASE>.<CATEGORY><SUBCATEGORY>.<HORIZONTAL_ROLE?>
````

Examples:

* `1.32` – CEO, compliance update.
* `11.51.HR.Recruitment` – department head, training request, HR recruitment.
* `100.74.Finance.Reporting` – broadcast to department heads, financial report, finance reporting.

Key elements:

* **Base (vertical axis)**

  * Hierarchy / broadcast level (e.g. CEO, department head, team lead, staff, or reserved broadcast levels like `10/100/1000`).
* **Category (first decimal)**

  * Type of information (operations, strategy, compliance, customer, training, comms, financial, technical, crisis).
* **Subcategory (second decimal)**

  * Intent (request, update, decision, report, distribution).
* **Horizontal role**

  * Functional area: `IT.Support`, `HR.Policy`, `Ops.Maintenance`, `Finance.Audit`, etc.

**Broadcast bases (`10`, `100`, `1000`)**

* Represent informational broadcasts rather than work by default.
* Do **not** auto‑create mandatory tasks unless explicitly configured.

Labels drive:

* Routing (which queue / role).
* Visibility and sensitivity.
* Aggregation in Insights and cyclic reviews.

---

## 4. Information flow: signals → Cases + Tasks → review cycles

### 4.1 Ingest layer

Typical inputs:

* Email (IMAP/SMTP)

  * Stored with full message/thread metadata, attachments, parsing flags.
* APIs / web UIs

  * Endpoints that create or update Cases/Tasks directly.
* Offline sync

  * Imports from `.pst` / `.mbox` or local SQLite databases.

All inputs are normalised into internal events that hit:

* **Workflow engine** (rule evaluation).
* **Task handler** (canonical Task lifecycle).
* **Case handler** (Case creation / updates).

### 4.2 Workflow + routing

Routing is rule‑driven:

* Match on label, sender, subject, org profile, domain module hints.
* Decide:

  * whether to open a Case;
  * which Tasks to create;
  * which role or person should receive them;
  * which `reactivity_time` and severity to apply.

Escalation is **time‑based** and **role‑based**:

* Every Case/Task has a `reactivity_time`.
* If unresolved when the timer expires, it escalates up the vertical axis (staff → team lead → department head → leadership), with optional changes to severity/priority.

### 4.3 Cyclic overview & patterns

On top of the operational schema there is an **Insights** / analytics layer:

* Star schema (`dim_*` / `fact_*` tables) for Cases, Tasks, Persons, groups, wellbeing, etc.
* ETL pipeline populates this from the operational DB.
* Cyclic review rules:

  * weekly: unresolved + critical Cases;
  * monthly: patterns per department / category / location;
  * yearly: systemic risk and effectiveness of interventions.

Thresholds like:

* “5 similar incidents in 6 months”
* “N near‑misses in this location”
* “Wellbeing down X% in this cohort”

…can automatically open **new Cases** (e.g. audits, systemic reviews) instead of only appearing in dashboards.

---

## 5. Architecture overview

High‑level components:

* **Core services**

  * `task_handler`: central Task lifecycle, validation, escalation.
  * `email_parser` / gateway: ingest and normalise email.
  * `notifier_service`: send email / web / other notifications.
  * `escalation_manager`: shared escalation logic.
  * `logger_service`: structured logging across categories.

* **Domain modules**

  * Thin adapters around the core engine (e.g. maintenance, HR, education).
  * Provide:

    * templates (emails, reports, notifications),
    * domain‑specific rules (`<domain>_workflow_rules.yaml`),
    * optional handlers for domain‑specific hooks.

* **Configuration**

  * YAML files for:

    * workflow rules,
    * organization profiles,
    * database and email settings,
    * security and RBAC.

* **Interfaces**

  * API layer (e.g. FastAPI endpoints).
  * Admin dashboard (for ops and configuration).
  * Optional web UI for end‑users.

* **Storage**

  * PostgreSQL as primary operational DB.
  * SQLite for offline nodes.
  * Redis +/or RabbitMQ for queues and caching.
  * File storage for attachments if needed.

This structure is designed so that the **core engine is stable**, while domains, orgs and environments plug in via configuration.

---

## 6. Configuration, profiles, and customization

Orgo is heavily profile‑driven. A “profile” describes how intense, urgent, and private a given organization’s world is.

Parameters (per profile and/or per org):

* Reactivity and escalation timings.
* Transparency level (full / balanced / restricted / private).
* Review frequency (real‑time, weekly, monthly, yearly).
* Notification scope (user / team / department / org‑wide).
* Pattern sensitivity and time windows.
* Severity policy (what escalates immediately).
* Logging depth and retention.
* Automation level (manual vs auto‑driven).

Examples:

* **Friend group**

  * Relaxed reactivity, high transparency, low logging, soft automation.
* **Hospital**

  * Immediate reactivity, strict privacy, audit‑grade logging, high automation.
* **Advocacy group / NGO**

  * Medium reactivity, collaborative transparency, high pattern sensitivity for certain categories.
* **Retail chain**

  * Operational focus: moderate reactivity, strong pattern detection for recurrent issues.

Configuration is usually split across:

* `config/workflows/` – global routing/escalation logic.
* `config/organizations/` – profile and per‑org overrides.
* `config/database/`, `config/security/` – infrastructure & RBAC.

---

## 7. Domain modules

Domain modules reuse the same engine for different problem spaces.

Characteristics:

* They **do not** own their own task tables or lifecycles.
* They define:

  * **Rules**

    * e.g. `maintenance_workflow_rules.yaml`, `hr_workflow_rules.yaml`.
  * **Templates**

    * e.g. `maintenance_email_template.html`, `grievance_form_template.html`.
  * Optional metadata conventions for `Task.metadata`.

Examples of domains:

* Maintenance / operations (incidents, repairs, safety).
* HR (grievances, onboarding, offboarding, performance).
* Education (student incidents, parent communication, wellbeing).
* Healthcare, advocacy, municipal services, etc.

Adding a new domain usually means:

1. Add templates and rule files under `domain_modules/<domain>/`.
2. Define task types and label conventions.
3. Optionally add lightweight domain handlers to respond to hooks.

---

## 8. Logging, security, and compliance

Security and auditability are first‑class design constraints.

### 8.1 Visibility and privacy

* Visibility levels like `PUBLIC`, `INTERNAL`, `RESTRICTED`, `ANONYMISED` determine:

  * who can see what;
  * how data is exported;
  * how it appears in Insights.

* Sensitive workflows (e.g. harassment, HR, some health contexts) can:

  * pseudonymise reporters/subjects;
  * restrict views to specific roles;
  * keep full traceability for audits without exposing identities widely.

### 8.2 Logging

Logging is structured by category:

* Workflow logs (routing, creation, escalation, completion).
* Task logs (state changes, notifications).
* System logs (startup, configuration, performance).
* Security logs (access control, role changes, sensitive actions).
* Email logs (incoming/outgoing mail, errors).

Retention is configurable per category (e.g. 6 months vs multi‑year vs indefinite).

---

## 9. Example deployments (conceptual)

Orgo is intended to be re‑skinned via profiles and rules, not rewrites. Typical shapes:

* **Small tech team**

  * Use Orgo as a consolidated incident / ops / product board fed by shared mailboxes (`ops@`, `support@`, `security@`).
* **School basketball team**

  * Practices, games, parent comms, volunteer coordination as Tasks and Cases.
* **Mental health support group**

  * Anonymous requests, group sessions, resource follow‑up, with careful visibility and logging.
* **Buddhist immigrant community organization**

  * Ceremonies, integration support, legal aid, donation tracking, with high cultural and privacy constraints.

All of these share:

* the same Case/Task contract;
* the same label and escalation logic;
* different configuration and templates.

---

## 10. Repository layout (high‑level)

The actual repo layout may evolve, but the general pattern is:

* `core_services/` – task handler, email, notifications, logging, escalation.
* `config/` – workflows, organizations, database, security.
* `domain_modules/` – maintenance, HR, education, etc. (templates + rules).
* `interfaces/` – API endpoints, web/admin front‑ends, notification adapters.
* `logs/` – structured logs by category.
* `tests/` – unit, integration, performance, security tests.
* `infrastructure/` – deployment, monitoring, health checks.
* `database/` – schema, migrations, seeds.
* `documentation/` – deeper design docs beyond this wiki/README.

Refer to the repo’s `documentation/` directory and the design docs (`Orgo v2 Blueprint…`, “Universal Rules for Information Flow”, etc.) for detailed schemas and contracts.

---

## 11. Non‑goals

Orgo is intentionally **not**:

* A generic CRM, ERP, or accounting system.
* A kanban toy or generic project‑management clone.
* A BI dashboard product.

It is a **schema‑driven case & task platform** with strong routing, escalation, and pattern‑detection, meant to sit underneath many different organizational surfaces.

