# Your ZAM Team Instance

This is a ZAM private team instance. Use this template to create a **private** team-level ZAM space with team policies, shared beliefs, goals, and member tracking.

**IMPORTANT: The repository you create from this template must be PRIVATE.** It will contain team-internal data — member competence levels, learning progress, and team agreements — that must never be public.

## What lives here

- **`policies/`** — Team rules that ZAM enforces. May extend company policies but cannot weaken them.
- **`beliefs/`** — The team's shared principles about how they work.
- **`goals/`** — Team objectives that decompose into individual tasks and learning tokens.
- **`members/`** — Who belongs to this team and their role.
- **`.zam/config.yaml`** — Non-secret team configuration, including reference to the parent company instance.

## Getting started

### 1. Create your team repo from this template

Click **"Use this template"** on GitHub and create a new **private** repository, e.g. `CompanyName/zam-team-devops`.

```bash
git clone https://github.com/CompanyName/zam-team-devops
cd zam-team-devops
```

### 2. Edit `.zam/config.yaml`

```yaml
identity:
  team_id: devops
  type: private-team

employer:
  url: github:CompanyName/zam-company

connectors:
  ado:
    org_url: https://dev.azure.com/your-org
    project: DevOps-Project
```

### 3. Run `/setup` in Claude Code or Gemini CLI

```bash
claude  # or: gemini
# then: /setup
```

### 4. Add team members

Create a file in `members/` for each team member:

```yaml
---
user_id: jane
role: lead
joined: 2026-01-15
personal_repo: github:CompanyName/zam-jane
---

Jane leads the DevOps team. Focus areas: Kubernetes, observability, CI/CD.
```

### 5. Define team policies

Add team-specific rules in `policies/`. These extend company policies:

```markdown
---
title: Agent Code Review Required
scope: this-team
severity: blocking
---

All PRs must be reviewed by at least 2 agent reviewers using different models,
in addition to the company-wide 2-human-approval requirement.
```

## How it connects

### Hierarchy

```
Company instance (employer)
  └── This team instance
       └── Personal instances (team members)
```

### Policy cascade

1. ZAM loads company policies from the `employer.url` in config
2. ZAM loads team policies from this repo's `policies/`
3. Team policies may be **stricter** than company policies, never weaker
4. Personal instances inherit the combined policy stack

### How members connect

Team members add this team to their personal `.zam/config.yaml`:

```yaml
communities:
  - url: github:CompanyName/zam-team-devops
    role: developer
```

Then run `/setup` in their personal instance.

## Privacy boundaries

| Data | Visible to | Never visible to |
|------|-----------|-----------------|
| Team policies & beliefs | Team members + company | Public |
| Member competence (aggregate) | Team lead + company | Public |
| Individual learning details | The person + team lead | Public, other teams |

## Supported platforms

| Platform | Package manager |
|----------|----------------|
| macOS (Apple Silicon) | Homebrew (`brew`) |
| Windows 11 | WinGet (`winget`) / WSL |
