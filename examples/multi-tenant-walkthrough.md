# Worked Example: Multi-Tenant Access Control

This walkthrough illustrates how `project-orchestrator` coordinates a multi-part feature without flooding subprojects with full conversation transcripts.

## Request

> Add multi-tenant access control to this application. First decide the data and API contract, then split independent implementation and test work, and reserve the strongest review for migration safety and final integration.

---

## 1. Short Orchestration Plan

- **Outcome:** Enforce tenant isolation across database queries, API auth middleware, and integration tests without breaking existing single-tenant fixtures during rollout.
- **Centralized decisions (retained by orchestrator):** Tenant identifier schema (`tenant_id` UUID column + composite indexes), JWT claim format (`org_id`), migration rollout order, and final integration acceptance.
- **Mode:** **Staged -> Parallel**
  1. **Stage 1 (High tier, centralized):** Finalize data schema, migration strategy, and auth-context contract. *(Pause for user confirmation if backward-compatibility requirements for existing tokens are ambiguous.)*
  2. **Stage 2 (Parallel, disjoint write scopes):**
     - `ws-db`: Add migration and tenant-scoped repository helpers (`db/migrations/`, `src/db/tenantScope.ts`).
     - `ws-api`: Enforce tenant context in auth middleware and route handlers (`src/middleware/auth.ts`, `src/routes/projects.ts`).
     - `ws-tests`: Author cross-tenant isolation test suite against the locked contract (`tests/integration/tenant-isolation.test.ts`).
  3. **Stage 3 (High tier, integration owner):** Merge/reconcile handoffs, inspect migration & auth diffs directly, and run full integration + rollback verification.

---

## 2. Sample Task Brief (`ws-api`)

```markdown
## Outcome
Enforce tenant context extraction and authorization checks on all `/api/projects/*` endpoints.

## Scope
Writable: `src/middleware/auth.ts`, `src/routes/projects.ts`
Read-only: `docs/contracts/tenant-v1.md`, `src/db/tenantScope.ts` (interface signature only)

## Inputs and decisions
- Contract `tenant-v1`: authenticated requests carry `req.auth.tenantId` sourced from JWT claim `org_id`.
- Missing or mismatched `tenant_id` must return `403 Forbidden` without leaking whether a resource exists in another tenant.

## Non-goals
Do not modify database migrations, `package.json`, or unrelated billing routes.

## Capability route
Medium (recommended if host cannot switch models): bounded implementation against a locked interface contract with local unit tests.

## Acceptance checks
- `npm test -- auth.test.ts projects.route.test.ts` passes.
- Unauthorized cross-tenant access returns `403` with a uniform error body.

## Escalation trigger
Return `blocked` immediately if existing middleware relies on an undocumented session format or requires editing shared router registration files.

## Handoff target
Integration owner; unblocks Stage 3 end-to-end tenant-isolation validation.
```

---

## 3. Sample Handoff (`ws-api`)

```markdown
## Result
Completed: enforced `req.auth.tenantId` extraction and project-route tenant checks per `tenant-v1`.

## Changes or findings
- Updated `src/middleware/auth.ts` to validate `org_id` JWT claim and attach `req.auth.tenantId`.
- Updated `src/routes/projects.ts` to pass `tenantId` to repository calls and return uniform `403` responses on mismatch.

## Validation
- Ran `npm test -- auth.test.ts projects.route.test.ts`: 14 passed, 0 failed.
- Full end-to-end DB suite was not run in this workstream (depends on `ws-db` migration).

## Contract impact
none (conforms to `tenant-v1`).

## Risks and follow-ups
Legacy API keys without `org_id` currently fail closed with `403`; integration owner should verify rollout flag behavior in Stage 3.
```

---

## 4. Integration Gate Summary (Stage 3)

- **Reconciliation:** Verified all three handoffs against briefs; confirmed zero overlapping file edits and no unauthorized contract drift.
- **Direct high-risk review:** Inspected SQL migration (`NOT NULL` backfill safety + rollback script) and `auth.ts` fail-closed behavior directly.
- **Validation run:** Executed migration up/down test + full integration suite (`tests/integration/tenant-isolation.test.ts`) — all passed.
- **Deferred decision surfaced to user:** Legacy API keys fail closed unless a temporary fallback flag is enabled during client rollout.
