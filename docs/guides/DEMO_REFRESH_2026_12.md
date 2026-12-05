# DigiDocs demo refresh

This release updates the hosted generic demo only. The demo's environment, data and branding must remain independent of every customer deployment.

## Included

| Source | Adaptation for the generic demo |
| --- | --- |
| DigiDocs | Make the existing role picker easier to find on the sign-in page, explain that the demo uses shared fictional records, and respect reduced-motion preferences. |
| SquiresApp | Add Excel exports for absence allowances and for monthly totals plus employee calendars, within the displayed employee scope and selected financial year. Fix overlapping requests so a stale load cannot replace the latest allowance results. |
| FFTS | Render only nearby pages in ordinary PDF previews; keep the full document available in signing mode. Defer PDF libraries until quote attachments are needed. |

No database migrations, reset, seed, storage changes, new mail paths or client data are included.

## Follow-up audit priorities

1. Validate that demo-only writes and outbound delivery are blocked or captured reliably before expanding the guided write walkthrough. Exercise each persona against a disposable synthetic copy.
2. Add Policies & Procedures on an isolated database copy first. Verify private storage, publication/versioning and permission checks before merging. Never use customer documents as fixtures.
3. Plan a separate finance and workflow parity tranche. Payroll/credit notes and job finance depend on different accounting rules and schema; do not present the client implementations as generic features. Evaluate authenticated reporting and quote/account onboarding with synthetic datasets first.
4. Reconcile the documented demo environment guardrails with actual deployment settings and retire or clearly label the legacy disconnected checkout separately. Do not import that checkout into the release.
