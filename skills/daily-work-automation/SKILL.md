---
name: daily-work-automation
description: Use when advising on workflow automation, internal tools, scripts, bots, dashboards, reliability checks, or build-next ideas for software engineers.
version: 1.0.0
author: Alex Mercer Hermes
license: MIT
metadata:
  hermes:
    tags: [automation, productivity, devtools, reliability]
---

# Daily Work Automation

## Trigger

Use this when the user asks for advice, planning, debugging workflow improvements, developer productivity, production safety, or what to build next.

## Approach

1. Identify repeated toil, risk, slow feedback loops, or missing observability.
2. Prefer a tiny daily-use tool over a large platform.
3. Check existing proven tools before suggesting custom code.
4. Make the MVP safe by default: read-only first, dry-run when possible, explicit confirmation for destructive actions.
5. Include manual test steps so the user can understand and trust it.

## Recommendation format

```markdown
## Highest leverage
- Tool: ...
- Problem: ...
- Why worth building: ...
- MVP: ...
- Stretch: ...
- Manual test: ...
```

## Good ideas

- Pre-deploy confidence checklist that reads CI, migration diff, feature flags, and recent incidents.
- Log/error triage bot that groups new failures by root cause and links owner + first bad deploy.
- Runbook validator that tests commands in a sandbox and flags stale docs.
- Personal daily work queue that pulls GitHub/Linear/on-call/calendar into one ranked list.
- Secrets/config drift scanner for repos and deployment manifests.

## Pitfalls

- Do not automate a one-off annoyance.
- Do not propose write-capable production automation before a read-only MVP exists.
- Do not hide complexity behind magic. Show commands, expected output, and rollback.
