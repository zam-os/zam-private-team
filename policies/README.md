# Team Policies

Team-specific rules that ZAM enforces. These extend company policies — they may be stricter but never weaker.

## Structure

Same format as company policies:

```yaml
---
title: Agent Review with Multiple Models
scope: this-team
severity: blocking
created: 2026-01-01
---
```

## Relationship to company policies

This team inherits all policies from the company instance referenced in `.zam/config.yaml` → `employer.url`. Team policies add to that baseline:

- Company says "2 human approvals" → team can require "2 human + 2 agent approvals"
- Company says "Bloom 2 for Draft PR" → team can require "Bloom 3 for Draft PR"
- Team cannot reduce any company requirement

## Example policies

- `agent-review.md` — Require 2+ agent reviewers with different models
- `incident-debriefs.md` — Mandatory ZAM learning session within 48h of an incident
- `onboarding-gates.md` — New members must reach Bloom level 2 on core services before solo work
