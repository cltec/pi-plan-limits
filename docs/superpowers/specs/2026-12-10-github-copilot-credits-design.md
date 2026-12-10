# GitHub Copilot monthly AI credits

## Goal

Show **monthly AI credits used out of the included total** for Pi's `github-copilot` provider. Use the existing footer and `/plan-limits` report. The display follows the used-first convention of other providers and matches how GitHub presents the allowance on its billing page.

## Approaches

- **Automatic only (selected).** Reuse the existing Pi Copilot login and display a ratio when GitHub supplies both the used amount and a finite positive entitlement. Some accounts won't get a meter, but nobody needs to configure an allowance or grant more permissions.
- **Automatic with a manually entered total.** This would cover some accounts whose API response omits the denominator, but the total could drift and would need maintenance. Out of scope.

Do not infer a total from plan pricing, report premium requests as AI credits, or add paid overage, organization billing, or `/usage` features.

## Behavior

- The active Copilot footer and its `/plan-limits` row show a value such as `260 / 1,000 AI credits used`, plus the reset time when GitHub supplies one. The existing bar, colors, and alerts reflect the **percentage used**.
- Read the token-billed `premium_interactions` bucket from `GET https://api.github.com/copilot_internal/user`. Use `credits_used` as the numerator and `entitlement` as the denominator. Derive percentage used from the same pair. Don't subtract `quota_remaining`: GitHub's billing page displays `credits_used`, which can differ slightly from that calculation. A read-only check with the existing Pi login confirmed both fields on a Copilot Enterprise plan hosted on `github.com`.
- When the Copilot API doesn't supply valid values for the meter, show `N/A` in the active Copilot footer and in its `/plan-limits` entry. Do not guess or display a reason, infer a value, or try another method to retrieve it. Also show `N/A` after a failed fetch or when a known reset has passed without fresh values. Reuse the extension's cache and retry policy without displaying last month's or last known values as a current Copilot meter.

## Credentials and verification

Use the GitHub OAuth credential from Pi's active profile, not the short-lived Copilot inference token. Read it without modifying or refreshing credentials; send it only to the fixed GitHub API origin, with redirects disabled. Custom enterprise hosts, additional tokens, and browser cookies are out of scope.

Keep the adapter Pi-independent, with credential access provided through the host boundary. Test the parser with synthetic responses for zero and fractional usage, exhaustion, unsupported billing modes, and missing numerator or denominator. Test `N/A` rendering, reset behavior, and unchanged output for other adapters. Mock the authenticated request so tests need no account or network.

Reference: [Copilot Business responses that omit the total](https://github.com/steipete/CodexBar/issues/2593).
