# Cloudain GitHub Actions cost policy

Approved 2026-12-07. This is the organization engineering standard, not an automatically enforced GitHub organization setting.

## Ordinary CI

For push and pull_request events, skip ordinary CI jobs when the authenticated triggering account is `ghoshalhub`. Other accounts retain their existing CI. Provide a manual `workflow_dispatch` escape hatch for authorized validation. The standard job condition is:

```yaml
if: github.event_name == 'workflow_dispatch' || github.actor != 'ghoshalhub'
```

For reusable workflows, preserve existing caller and release-gate semantics; do not blindly skip a reusable job based on the caller account. Keep deployment, security scans, production schedules and required release checks unless an explicitly approved replacement is verified. Skipped jobs are not evidence of passing tests. Agents must run equivalent local checks before pushing and record results or blockers; no manual CI or re-runs without approval. Do not restore removed workflows unless specifically authorized.

For standalone CI, cancel superseded runs with a concurrency key scoped by workflow, ref, event and owner/developer class. Do not cancel deployments or mandatory release runs by adopting this policy.

## Rollout scope

Default branches only. Repositories without workflows remain unchanged. Archived repositories are excluded. Existing working branches and PR heads must integrate the updated default branch before the policy reliably applies to them. Existing reusable workflow version tags remain unchanged. Vercel, scheduled tasks, mobile releases, AWS deployments and security controls are not disabled by this policy. CI rollout commits can use `[skip ci]` to avoid unnecessary push/PR workflows for configuration-only changes; do not use it to bypass mandatory checks for product changes.

Mandatory CI release-gate exceptions pending separate review: `web-corefinops`, `web-mindagain`, `web-traineraid`, `mono-homegosmart`. Security and release jobs retained in `old-app-securitain`, `console-cloudain`, `web-bondain`, `pmay-jagobharat`, `mobile-app-healthzee`, `corefinops-ai`.
