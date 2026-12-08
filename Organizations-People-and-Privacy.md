# Organizations, People and Privacy

Orgo is multi-tenant. The **Organization** is the primary operational boundary.

## Organization

An Organization has its own:

- Cases and Tasks;
- profile and configuration;
- roles and permissions;
- people and user accounts;
- workflows and operational history;
- analytical views.

One organization's identifiers must not become a shortcut into another organization's data.

## User and Person are different

Orgo distinguishes a **User account** from a **Person profile**.

### User

A User is an actor who can authenticate and perform actions in Orgo.

### Person

A Person is a human subject represented in operational context.

A Person might be:

- an employee;
- a student;
- a patient or care recipient;
- a volunteer;
- a requester;
- another person involved in a Case.

That person may never log in to Orgo.

```text
User = actor/account
Person = subject/profile
```

This distinction is especially important in HR, care and education contexts.

## Visibility and authorization

Orgo can classify work by visibility and route it through labels, but those mechanisms are not substitutes for authorization.

Sensitive work should remain organization-scoped and role/permission-aware.

## External identities

When Orgo refers to an object or person owned by another system, the relationship should remain explicit. Orgo stores only the references and operational context it actually needs.

## Référence propriétaire — snapshot du 7 décembre 2026

Identity contract, no implicit permission grant.

### Current implementation

The Orgo identity layer provides:

- local email/password login;
- local account recovery and invitations;
- OIDC Authorization Code flow with PKCE and nonce;
- validation of issuer, audience/authorized party, signature and token time bounds;
- explicit `SsoIdentity` records mapping an organization + issuer + subject to an Orgo user;
- Orgo-local RBAC after authentication;
- local API/service tokens separate from human SSO sessions.

Linking the same configured `issuer + subject` twice to the same local user is idempotent. Linking it to another local user returns `SSO_IDENTITY_CONFLICT`.

### kOA contract

The ecosystem-level source of truth is intended to live in:

```text
kOA_Digital_Ecosystem/docs/2-Technical-Reference/40-integration/identity-oidc/
```

Normative ecosystem decision: `docs/2-Technical-Reference/90-reference/adr/adr-0006-common-identity-oidc.md`.

This document describes Orgo's implementation of that profile.

Source du dépôt : `docs/Technical-Reference/COMMON_IDENTITY.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
