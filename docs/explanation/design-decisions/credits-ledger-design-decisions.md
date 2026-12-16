---
title: Credits and ledger — design decisions
doc_status: unreviewed
tags:
  - workspaces
last_reviewed:
reviewed_by:
review_notes: "Migrated from the standalone accounting and billing repository; not yet reviewed in the guide. Updated 2026-10-21 against shipped code, and 2026-12-16 for the credit status work (T16)."
---
# Credits and ledger — design decisions

This note records the design decisions taken for the credits, ledger, and budget features in `accounting-service`, and what each one changes in the task list held in [Credits ledger scoping](credits-ledger-scoping.md). It covers metering of a workspace's own platform usage (compute, storage, object-store calls and transfer). The commercial-data purchasing rearchitecture is a separate piece of work and is not affected.

Decisions are numbered for reference. Each states what was decided and why, because the reasons constrain later choices more than the decisions themselves do.

## 1. Credit pools belong to workspaces

A credit pool belongs to a workspace, and the workspace's member users share it.

A workspace is an organisation or a department. An `account` in `eodhp-workspace-services` is a user's billing registration, not an organisation, so it is the wrong home for a shared pool. Membership of a workspace is a flat Keycloak group whose name is the workspace name (`eodhp-workspace-services/api/services/workspaces.go:218`).

Four authorisation tiers exist now that PR 53 on `eodhp-workspace-services` has merged. The credit features reuse them and add no roles of their own:

| Tier | How it is established | Credit permissions |
|---|---|---|
| `hub_admin` | Keycloak realm role, short-circuits all checks (`api/services/utils.go:68`) | Grant credits, issue reversals, re-price history, set a workspace's category |
| Workspace owner | The `workspaces-owned` JWT claim, which `accounting-service` already reads (`app/authz.py:58-73`). The Go service derives the same fact from account ownership (`IsUserAccountOwner`, `api/services/utils.go:88`) | Configure the workspace's own budget, once that feature exists (D5) |
| Workspace admin | The `workspace_admins` table in `eodhp-workspace-services`, reaching this service as a `workspaces-admin` JWT claim (D11) | Undecided. See D11 |
| Member | In the workspace's Keycloak group | Read balance and usage |

Before PR 53, a workspace admin was inferred from account ownership, so a second admin, or an admin who was not the account owner, could not be expressed at all. PR 53 records admin status explicitly in a `workspace_admins` table and generalises `isUserWorkspaceAuthorized` to accept admins as well as owners. Admins gain member management and linked-account management. The account owner stays an implicit, permanent admin, and admin status is revoked automatically when a user's workspace membership is removed.

## 2. Credits are separate from money

Credits are an internal quota unit. Nothing in this work moves real money, and the payment and invoicing system stays a separate future piece of work.

The ledger stays money-agnostic so the payment work can attach later without reshaping it. Credit grants are an administrative action by a `hub_admin`: a user asks, and the admin adds credits to the balance. Nothing in this service converts money into credits, in either direction.

**Revised 2026-09-08: there is no exchange rate.** This decision originally kept a versioned credit-to-currency rate as a reporting and calibration value, to answer "this workspace's usage was worth £Y" while the rates were being set. It never acquired a reader. The gap-finding table in the [scoping doc](credits-ledger-scoping.md) recorded that the exchange rate had no consumer and answered it by nominating T11 — and T11 now serves credits, so the finding stands.

Setting a credit rate is done by whoever writes the configuration document. The document records the outcome, and the rate used to reach it does not need storing. Whatever invoicing arrives later brings its own rates, VAT and discounts, and its own versioning, so this service should not assert a money value it has no authority over.

What this gives up: there is no way to ask retrospectively what a workspace's usage was worth in pounds under the policy that priced it, because only a stored, versioned rate could answer that and it cannot be reconstructed later. Nobody has asked for it. If it is ever wanted, a nullable column on a table that already carries versions and dates is a cheap addition.

## 3. A pricing policy is a single versioned bundle

A pricing policy is one versioned record covering every rate at once: the per-resource-type credit consumption rates and the per-category multipliers. It replaces the earlier per-SKU approach, where each `BillingItemPrice` row carried its own `valid_from`/`valid_until`. That table was dropped in revision `30ac7fce87ae`.

Rates will be re-tuned repeatedly. A re-tuning pass changes many rates together, so the set of numbers in force at a given time is the thing worth versioning. Under the per-SKU model, "what was in force last March" means reconstructing it from many independent date ranges that only coincidentally align, and nothing enforces that they do.

The config loader gains a matching job: each load either matches the current policy or mints a new version.

This collapses three task-list items into one mechanism: tasks 3, 7, and 8 become operations on a single version identifier.

## 4. Enforcement is eventually consistent, and warns only

When a workspace's credit status changes, `accounting-service` publishes a credit status transition to Pulsar. Nothing is blocked. No caller waits on `accounting-service` before starting work.

A workspace has one of three credit statuses (eodhp-sparkgeo-pm#219):

| Status | Balance |
|---|---|
| `in_credit` | 0 or more |
| `in_allowance` | Below 0, but not below minus the allowance (D5) |
| `overdrawn` | Below minus the allowance |

Zero is the warning point, and the allowance is the buffer. A user hears that they are in allowance while there is still room to top up.

The primary users are academics spending against grant budgets, not anonymous members of the public, so the goal is to help someone avoid overspending rather than to prevent abuse. Two details of the original requirements point the same way: a *negative*-balance limit accepts overshoot by construction, and the pre-execution cost estimate (task 10) is advisory. Integrity effort belongs on metering accuracy, not on fraud prevention.

A synchronous gate was rejected because it makes `accounting-service` a hard dependency of all compute provisioning, with an unattractive choice when it is unavailable: fail open and overspend, or fail closed and halt the platform.

**Amended 2026-12: a future block reads status over HTTP, not from Pulsar.** This decision first expected a block to consume the Pulsar message. The suspension design (eodhp-sparkgeo-pm#247) instead has OPAL poll an endpoint for each workspace's status. That endpoint reads the latest recorded transition, so the database, not the topic, is the source of truth for enforcement. The topic is for notifications. [ADR 0002 in `accounting-service`](https://github.com/EO-DataHub/accounting-service/blob/main/docs/adr/0002-credit-status-transitions-via-outbox.md) records the outbox that writes and publishes the transitions.

## 5. One allowance per workspace, set by a hub admin

**Amended 2026-12 by [ADR 0001 in `accounting-service`](https://github.com/EO-DataHub/accounting-service/blob/main/docs/adr/0001-allowance-is-platform-credit-not-owner-budget.md).** This section first gave each workspace an owner-configured budget with per-user thresholds. What was built is an *allowance*: how far below zero a workspace's balance may go before it is overdrawn. It is platform credit that a `hub_admin` grants, not a spending limit an owner sets.

- A default allowance applies to every workspace. A migration seeded it at 100 credits.
- A `hub_admin` can give one workspace an override: an amount, or unlimited. An unlimited workspace is never overdrawn, but it is still in allowance below zero.
- Every change needs a reason and records who made it. The history is append-only, so a removed override stays on record.

An owner's own budget, and per-user thresholds, are deferred to a separate budget feature. A threshold above zero belongs to that feature, not to the credit status (D4).

**Per-type limits stay superseded.** An earlier decision held limits per resource type, to keep the information-preserving direction open. The frontend design settled on a single workspace figure, so the collapse was made in the direction that was deliberately kept cheap. Every SKU draws on the same pool.

Per-type *attribution* survives regardless, because ledger rows carry `sku`. Per-type reporting and filtering (task 12) are unaffected. What is given up is per-type *limits*, and with them the ability to warn that one resource class is consuming a budget intended for another.

## 6. Category multipliers are policy; category assignment is operational fact

The multiplier for each category lives in the versioned pricing policy. As built, categories are whatever the configuration names; the deployed policies define `standard` and `academic`, with `standard` as the default. The assignment of a workspace to a category comes from `eodhp-workspace-services` over the existing `workspace-settings` Pulsar channel, with a default for newly created workspaces, which are self-service and so exist before anyone categorises them.

The two change for different reasons. Re-tuning the academic multiplier is a calibration pass that should apply to every academic workspace from that point. Recategorising one department says nothing about pricing and must not mint a policy version, because that would imply every rate changed.

**Each ledger transaction records the resolved category alongside the policy version.** A row reading "priced under policy v7, category=academic" stays explainable after the workspace's category changes, with no category-history table and no question about re-pricing. Without it, explaining an old charge means reading today's category and computing a different, wrong number.

Category changes are expected to be rare — spinning up a new workspace is more likely than converting one — but the capability is retained deliberately. It is available to `hub_admin` only and is not exposed on the workspace-admin API surface.

Assignment is always a manual `hub_admin` action, taken case by case once the workspace exists. A workspace therefore has no category for however long that takes, and usage in that window is priced under the policy's `default_category`. This is accepted rather than prevented. Credits carry no financial consequence yet (D2), and if such a window ever matters, each row records the category it was priced under, so the re-pricing machinery in D8 can correct it retroactively.

As built, the `workspace-settings` path does not carry the category to this service yet (see the schema drift under *Defects found in existing code*), so `billing-admin set-category` is the only way a workspace gets one here today.

## 7. Corrections are append-only, and support bulk

A wrong charge is undone by a new compensating row, never by editing or deleting a ledger row. A reversal is a typed transaction that references the original transaction's UUID and carries a correction-batch identifier.

The expected common case is a metering bug affecting thousands of rows at once, not a single disputed job. Without a batch identifier, such a correction becomes thousands of unlinked rows and no way to answer what was fixed or when.

A reversal reuses the **original** policy version. Fixing a wrong quantity is not re-pricing, and picking up current rates would silently merge a correction with a calibration change.

Only a `hub_admin` may issue a reversal.

## 8. Historical re-pricing is in scope

Correcting a policy and re-pricing the usage already charged under it is supported, though expected to be rare. This needs a "corrected by" relationship between policy versions and a re-price runner over a date range.

It reuses decision 7's correction-batch machinery: for each affected row, read its quantity and category, apply the corrected policy, then write a reversal and a fresh charge in one batch.

This is possible only because of decisions 3 and 6. Re-pricing needs quantity, category, and policy version on every row. Had the ledger stored the computed credit amount alone, historical re-pricing would be impossible. Task 8's requirement for "a reference, not a computed cost" protects exactly this.

## 9. Notification delivery is out of scope

`accounting-service` publishes facts, not notifications. Each message is a `WorkspaceCreditStatusTransition` (`eodhp-utils` v0.1.16) on the `workspace-credit-status-transitions` topic, keyed by workspace:

| Field | Value |
|---|---|
| `uuid` | The transition's ID. A resend repeats it |
| `workspace` | The workspace name |
| `status`, `previous_status` | The status entered and the status left |
| `balance` | The balance at the transition, an unrounded decimal string |
| `allowance` | The allowance in force, a decimal string, or null when unlimited |
| `at` | When the transition was recorded, ISO 8601 in UTC |

Delivery is at least once and ordered per workspace. The message does not send email and names no recipients. The [plan in `accounting-service`](https://github.com/EO-DataHub/accounting-service/blob/main/docs/plans/credit-status-transitions.md) is the full contract, with its guarantees.

**Amended 2026-12.** The message first carried a resource type and a threshold. D5 removed per-type limits, so the resource type is gone, and `previous_status` lets a consumer tell "just went below zero" from "partly topped up" without keeping its own state. A consumer is being built by another developer. It was undesigned when this section was first written.

Recipient resolution belongs to the consumer. `accounting-service` holds no user identities or email addresses; Keycloak and `eodhp-workspace-services` do. `eodhp-workspace-services` already sends email through AWS SES for account approval and denial (`api/services/accounts.go:314-406`), which is the nearest existing precedent.

This made `accounting-service` a Pulsar producer for the first time. A relay thread in the ingester sends each transition after the transaction that recorded it commits, so a crash cannot lose one. The API and `billing-admin` hold no producer: their transitions wait for the relay's next tick.

## 10. Usage with no applicable policy is priced under the earliest policy

When a `BillingEvent` carries an `occurred_at` that no policy's validity range covers, it is priced under the policy with the earliest `valid_from`.

This arises when an event is backfilled from before the first policy existed. The alternatives are to skip the event, which loses a charge silently, or to park it for retry, which needs a queue and a way to notice that queue filling up. Pricing under the earliest policy keeps the ledger complete, and the resulting row records which policy it used like every other row.

The case is expected to be rare. It is specified because the pricing engine needs defined behaviour for it, and an unspecified branch tends to become a silent skip.

## 11. Authorisation is expressed as ordered tiers

Endpoint authorisation names a minimum tier, not a boolean. The order is member, then admin, then owner, with `hub_admin` overriding all three.

`accounting-service` already carried most of this: `workspace_authz` (then in `app/app.py`, now `app/authz.py`) read `workspaces` and `workspaces-owned` from the JWT, checked `hub_admin` in realm roles, and took a `require_owner` flag. The flag was the part to replace, because a boolean cannot express "owner or admin". As built: `workspace_authz` takes a `MinTier`, and `hub_admin` passes every tier check (`app/authz.py:82-94`).

The admin tier is real, not a placeholder. PR 53 on `eodhp-workspace-services` records it, and the tier reaches this service as a `workspaces-admin` JWT claim.

### How the admin claim is produced

Admin status lives in a Postgres table inside `eodhp-workspace-services`. It is not a Keycloak group, so it does not arrive in a token by itself.

Neither does workspace ownership. The `workspaces-owned` claim comes from an `oidc-api-claims-protocol-mapper` in the Keycloak realm, which calls the workspace service's own REST API when a token is issued and plucks one field from each object in the response:

```yaml
claim.name: workspaces-owned
apiUrl: http://workspace-services.workspaces:80/api/workspaces?owned
objectFieldPath: name
```

The same pattern produces `workspaces` and `billing-accounts`, so a fourth claim follows a path used three times already. The admin claim needs a client scope in `eodhp-argocd-deployment/apps/keycloak/base/realms.yaml` and an entry in the oauth2-proxy scope list (`apps/oauth2-proxy/base/values.yaml:6`).

It also needs an endpoint that does not exist in PR 53. The PR adds `GET /workspaces/{workspace-id}/admins`, which answers "who administers this workspace" and returns usernames. A claim describes the user, and the token is minted before any workspace is known, so the mapper needs the inverse: "which workspaces does this user administer", returning workspace names. The mapper takes a single URL and one field path, with no way to loop over workspaces or filter by caller, so `GET /api/workspaces?admin` mirroring the existing `?owned` filter is the shape required. As built: PR 54 added it, and it has merged. The client scope and oauth2-proxy entry have not been added yet.

That endpoint should mirror `isUserWorkspaceAuthorized`'s own semantics and include workspaces the caller owns, because PR 53 treats the account owner as an implicit admin. Tier ordering means an owner would pass an admin-tier check anyway, but keeping the claim's meaning identical to the Go service's avoids a gap that would appear only for account owners.

Because the mapper reads the API at token issue, revoking admin takes effect on the next token refresh. A cached copy fed over Pulsar, which is how this service receives its other cross-service data, would hold stale authorisation for as long as the message lagged. Stale authorisation is a worse failure than stale pricing, so the claim is the right mechanism here even though it breaks the pattern used elsewhere in the service.

**Whether the credit endpoints admit the admin tier is an open decision.** PR 53 gives admins linked-account management, which is billing-adjacent and argues for letting them configure the future owner budget (D5). The allowance writes do not need the answer: only a `hub_admin` can change an allowance. Nothing in the credit design depends on the answer: each endpoint names a minimum tier, so the change is one constant per endpoint.

Reads of the pricing policy require a valid token and no workspace membership check, since the policy is platform-wide. `/accounting/skus` and `/accounting/prices` took no token at all when this was written, so the values derived from the policy were publicly reachable. As built: both now require a token through the `require_token` dependency, as every endpoint does, and `/accounting/prices` serves credits rather than pounds.

## 12. Usage reads show net charges only

The usage and ledger read endpoints return net credits: a reversal reduces the figure rather than appearing as its own row.

This needs no filtering logic. The read is `SUM(credits)` grouped by the dimension requested — period, user, or SKU — so a reversal nets against the charge it reverses automatically. Two details follow. A fully reversed charge nets to zero and is hidden rather than shown as a zero row. And individual reversal rows never appear in these endpoints, which makes the audit surface (task 9) the only place a correction is visible as an event in its own right.

As built, this differs in two ways. The ledger list endpoint (T22) shows every row as stored, reversals included, because it answers a different question from a usage total. And the usage reads keep a zero-credit row rather than hiding it, so that unpriced usage stays visible. See *Credits on the usage reads* in the [scoping note](credits-ledger-scoping.md).

## Changes to the task list

The sizings in [Credits ledger scoping](credits-ledger-scoping.md) predate these decisions and predate two findings in the current code. The affected rows:

| Task | Was | Now | Reason |
|---|---|---|---|
| 1 — usage to credits with category multiplier | L | M | The cross-repo integration already exists. `accounting-service` consumes `workspace-settings` (`ingester/__main__.py:43`) and keeps a `WorkspaceAccount` cache table (`models.py:92`). Adding category is one message field, one column, and a fix to `record_mapping`. |
| 6 — periodic storage charging | L, size unclear | M | Periodic windowing already exists. `ConsumptionSampleRateIngesterMessager` converts rate samples into `BillingEvent`s in one-hour windows (`ingester/messager.py:158`). Storage is rate-shaped, so this extends an existing mechanism. The earlier claim that no scheduler exists was wrong. |
| 0, 3, 7, 8 — policy version items | M, S, M, S | One mechanism | Decision 3 merges these into the versioned policy bundle and operations on its identifier. |
| 11 — budget and threshold model | L, size unclear | M | Decision 4 settles the enforcement question that made the size unclear. The model is per type, but a breach only publishes a message. |

Two items change status rather than size:

- **Alerting is no longer a gap; it is the enforcement mechanism.** Decision 4 makes the breach message the entire control, so publishing it is a core task rather than a nice-to-have. Its consumer remains out of scope per decision 9.
- **Historical re-pricing is a new task, sized M.** See decision 8.

One caveat on the message-paced windowing behind task 6: generation runs up to the start of the hour containing each arriving message, so it stalls when samples stop arriving. It is not clock-driven.

## Defects found in existing code

Neither of these is caused by this work, and both affect it.

**Unmetered final hour after resource deletion.** When a resource is deleted, part of its last hour goes uncharged. Collectors are supposed to emit a zero-rate message at deletion and an hour later; none do. Recorded in a code comment at `accounting_service/ingester/messager.py:175-178`, which notes "deletion is currently rare."

**The `workspace-settings` schema has already drifted between producer and consumer.** The Python record declares `member_group` and `last_update` (`eodhp-utils/eodhp_utils/pulsar/messages.py:151-158`); the Go producer sends `Owner` and `LastUpdated` (`eodhp-workspace-manager/models/workspace_settings.go`). This does not bite today only because `accounting-service` reads `name` and `account` alone. Decision 6 adds a field to this contract, so the Go and Python sides must change together, and the existing drift is worth fixing in the same pass. As built: the Go side now sends `category` (`eodhp-workspace-manager` PR #9). The Python record has not gained it, and the drift is not fixed.

A third item was not a defect but a gap: the config loader was a bare `yaml.safe_load` into a dict with no schema validation. Decision 3 gives the loader more to do, which is the point at which validation earned its place. Closed by T2 — see *The configuration document* in the [schema note](credits-ledger-schema.md).

## Still open

- The storage-billing decision referenced by task 6. Decision 4 and the windowing finding reduce its scope, but the charging cycle and proration rules are still undecided.
- Reconciliation and backfill for missed billing events. Deduplication on event UUID prevents double-charging, but nothing detects gaps from ingester downtime, consumer lag, or a dropped message. The unmetered-deletion defect above is one instance of the same class.
- Whether reading a balance is available to every member of a workspace or to the workspace admin alone. Answered in code as `MinTier.MEMBER`: any member can read the balance, the ledger and usage.
- Which credit endpoints admit the workspace admin tier now that PR 53 makes it real. The future owner budget (D5) is the likeliest candidate. See D11.
- How often a calibration pass is expected to run. This affects how much tooling the policy-version mechanism deserves, not whether it is correct.
