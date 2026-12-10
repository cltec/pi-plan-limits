# GitHub Copilot AI Credits Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Display automatically reported monthly GitHub Copilot AI credits used out of the total in the Pi footer and `/plan-limits`.

**Architecture:** Extend the shared meter formatter to show an optional used/total quantity and let a provider opt into `N/A` when its data is unusable. Add a Pi-independent `github-copilot` adapter; the Pi entry point supplies the stored OAuth credential and passes the display policy through.

**Tech Stack:** TypeScript, Node.js ≥22.19 for the pinned Pi development dependencies, native Fetch and `node:test`.

**Spec:** [`docs/superpowers/specs/2026-12-10-github-copilot-credits-design.md`](../specs/2026-12-10-github-copilot-credits-design.md)

## Global Constraints

- Use `credits_used` over `entitlement` from the token-billed `premium_interactions` bucket; don't substitute remaining balance or premium requests.
- When the API doesn't supply valid values, show `N/A` with no reason, guessed values, or alternate lookup. Also show `N/A` when a fetch fails or the known reset passes without fresh values.
- Read existing Pi OAuth credentials without writing or refreshing them. Fetch only `https://api.github.com/copilot_internal/user` with redirects disabled; no custom enterprise host, manual settings, new permissions, or dependencies.
- Preserve `/usage` and the existing display, caching and alert behavior of other providers.

## Review Focus

- A zero usage count is valid; absent, negative, or non-finite usage is not (Task 2).
- A valid previous month's figure must not survive its reset as a fabricated `0 / total` (Task 1).
- A failed refresh must not display a cached Copilot ratio or an error reason; other adapters retain their stale meters (Task 1).
- A billing mode using legacy requests or a zero/unlimited entitlement must not emit a ratio (Task 2).
- A custom enterprise OAuth login must not send its token to the public endpoint (Task 2).

---

### Task 1: Format counted meters and `N/A`

**Files:** Modify `src/core/types.ts`, `src/core/format.ts`; test `test/core.test.ts`.

**Interfaces:** Add optional `PlanWindow.quantity?: { used: number; total: number; unit: string }`. Add optional `showUnavailableMeter?: boolean` to `PlanLimitsAdapter`, `StatusOptions`, and `ReportEntry`. Widen `formatStatus(snap: PlanSnapshot | undefined, opts?: StatusOptions): string`.

- [ ] **Write the failing tests.** Use a meter with `quantity: { used: 2084, total: 8000, unit: "AI credits" }`, `usedPct: 26.05`, and a known reset. Pin these assertions (using `bars: false` to isolate the footer copy):

  ```ts
  assert.match(formatStatus(snapshot, { name: "GitHub Copilot", now, bars: false }), /2,084 \/ 8,000 AI credits used/);
  assert.match(formatReport([{ name: "GitHub Copilot", snapshot }], now), /2,084 \/ 8,000 AI credits used/);
  for (const [value, at, stale] of [[undefined, now, false], [emptySnapshot, now, false], [snapshot, reset, false], [snapshot, now, true]] as const) {
    assert.equal(formatStatus(value, { name: "GitHub Copilot", now: at, stale, showUnavailableMeter: true }), "GitHub Copilot N/A");
    const report = formatReport([{ name: "GitHub Copilot", snapshot: value, stale, showUnavailableMeter: true, note: "a reason" }], at);
    assert.match(report, /N\/A/);
    assert.doesNotMatch(report, /2,084|0%|a reason/);
  }
  ```

- [ ] **Confirm red:** `node --test test/core.test.ts` fails on counted/absent output, not on unrelated tests.
- [ ] **Implement the interfaces and rendering.** Replace the percentage text with `<used> / <total> <unit> used` for counted windows, formatting numbers in `en-US`; keep the percentage as the bar, color and alert input. Use a single private availability predicate for the opted-in footer/report paths. A missing, empty, stale, or expired counted meter shows `N/A` and no bar, reset, error reason, or stale data. Preserve existing behavior without the option.
- [ ] **Confirm green:** `node --test test/core.test.ts` passes, including exact existing footer assertions. Commit this task if Git author identity is configured.

### Task 2: Fetch GitHub Copilot credits and connect the Pi UI

**Files:** Create `src/adapters/copilot.ts`, `test/copilot.test.ts`; modify `src/core/types.ts`, `src/index.ts`, `test/core.test.ts`, and `README.md`.

**Interfaces:** Add `AdapterEnv.getPiCopilotOAuth?(): Promise<{ token: string; enterpriseUrl?: string } | undefined>`. Export `parseCopilotUsage(body: unknown, fetchedAt?: Date): PlanSnapshot` and `copilotAdapter: PlanLimitsAdapter` (`id: "copilot"`, `displayName: "GitHub Copilot"`, `piProviders: ["github-copilot"]`, `showUnavailableMeter: true`). Consume Task 1's quantity and availability interfaces.

- [ ] **Write the failing tests.** Pin the returned quantity and reset from a synthetic token-billed bucket, with a different value in `quota_remaining` to catch accidental subtraction:

  ```ts
  assert.deepEqual(window.quantity, { used: 2084, total: 8000, unit: "AI credits" });
  assert.equal(window.usedPct, 26.05);
  assert.equal(window.resetsAt?.toISOString(), "2027-01-01T00:00:00.000Z");
  assert.equal(parseCopilotUsage(zeroUsage).windows[0]?.quantity?.used, 0);
  assert.equal(parseCopilotUsage(fractionalUsage).windows[0]?.quantity?.used, 12.5);
  assert.equal(parseCopilotUsage(atEntitlement).windows[0]?.usedPct, 100);
  for (const body of [legacyRequests, unlimited, zeroEntitlement, missingEntitlement, missingUsage, negativeUsage, nonFiniteUsage, null]) {
    assert.deepEqual(parseCopilotUsage(body).windows, []);
  }
  ```

  Mock `globalThis.fetch` to prove the registered adapter makes exactly one GET to the fixed URL with a synthetic GitHub bearer and `redirect: "error"`. Assert zero requests without a supported OAuth credential or for a custom enterprise login; assert a mocked HTTP 429 remains an `HttpError` for the shared backoff. Update the adapter discovery expectation to `['claude', 'codex', 'cursor', 'copilot']` and assert `adapterForProvider(all, 'github-copilot')?.id === 'copilot'`.
- [ ] **Confirm red:** `node --test test/copilot.test.ts test/core.test.ts` fails because the module and provider don't exist yet.
- [ ] **Implement the adapter.** Require `token_based_billing === true` (bucket field, falling back only to the same field on the response). Reject an explicitly unlimited bucket, invalid usage, or a nonpositive total. Return an empty `windows` array for unusable quota data and one `monthly` window otherwise; use the top-level `quota_reset_date` if valid and clamp meter fill at 100%, without changing the displayed amount. Use `fetchJson` and forward HTTP errors so shared backoff still runs. Accept the stored GitHub OAuth token (`gho_` or `ghu_`) only for the public host (absent `enterpriseUrl` or `github.com`).
- [ ] **Connect Pi and document support.** In `src/index.ts`, call Pi's `readStoredCredential("github-copilot")` (export verified in 1.8.0), mapping OAuth `refresh` and the validated optional `enterpriseUrl` to the host interface. Forward the opt-in flag in the footer and report, including on a failed refresh with no snapshot. For the opted-in provider, skip stale-snapshot alerts and let the formatter show `N/A`, not a reason, for failed or empty data. Keep discovery and visibility rules intact. Add a README provider row documenting automatic OAuth-based credits and the `N/A` state.
- [ ] **Confirm green:** Run `node --test test/copilot.test.ts test/core.test.ts`, then `npm run check` (install pinned development dependencies with `npm ci` in the execution workspace first). Expect both typechecking and the full test suite to pass. Check `git diff --check`. Commit if Git author identity is configured.
