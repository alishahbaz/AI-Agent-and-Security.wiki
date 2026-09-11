# 8. Agent Skills Overview

Agent skills are a practical way to teach an agent how to perform a specific task.

> **TL;DR:**  
> The description decides whether a skill runs.  
> The body should contain only what the model cannot infer.  
> Use deterministic scripts for fragile steps.  
> Vet third-party skills before running them.

---

## What is an agent skill?

An agent skill is a small package that teaches an agent how to perform a specific task.

A minimal skill folder looks like this:

```text
my-skill/
├── skill.md
├── references/
│   └── style-guide.md
└── scripts/
    └── calculate_totals.py
```

The `skill.md` file starts with YAML frontmatter:

```yaml
---
name: compliance-report
description: Generates the monthly compliance report from internal data. Use when asked for the compliance report, monthly filing, or regulatory summary.
---
```

---

## How skills are loaded

At startup, the agent cannot load every full skill without consuming too much context.

It first loads only the `name` and `description` of each skill.

When a skill is selected, the agent then reads the rest of the `skill.md` body.

```mermaid
flowchart LR
  A[User request] --> B[Agent startup]
  B --> C[Load names and descriptions]
  C --> D{Description matches?}
  D -- No --> E[No skill selected]
  D -- Yes --> F[Load full skill body]
  F --> G{Need extra info?}
  G -- Yes --> H[Open references when needed]
  F --> I{Need exact logic?}
  I -- Yes --> J[Run scripts when needed]
  H --> K[Produce output]
  J --> K
```

---

## The five best practices

| # | Best practice | Why it matters | Page |
|---|---|---|---|
| 1 | Write descriptions that trigger the skill | The agent only sees the description before running the skill | [09. Skill Description Trigger](09-Skill-Description-Trigger) |
| 2 | Build from real expertise | Generic instructions produce generic results | [10. Skill Real Expertise](10-Skill-Real-Expertise) |
| 3 | Spend context wisely | The body consumes context window space | [11. Skill Context Wisely](11-Skill-Context-Wisely) |
| 4 | Use deterministic scripts | Some steps must not be guessed | [12. Skill Deterministic Scripts](12-Skill-Deterministic-Scripts) |
| 5 | Vet before running | Skills can execute code and access secrets | [13. Skill Vet Before Running](13-Skill-Vet-Before-Running) |

---

## Quick checklist

- [ ] Name is specific and under 64 characters
- [ ] Description says what the skill does and when to use it
- [ ] Description is under 1024 characters
- [ ] Body includes gotchas from real use
- [ ] Body is lean
- [ ] Large background material lives in `references/`
- [ ] Fragile steps are implemented in `scripts/`
- [ ] Third-party skill has been read and tested safely

---

[Back to Home](Home) · [Previous: System Prompts and Guardrails](07-System-Prompts-Guardrails) · [Next: Skill Description Trigger](09-Skill-Description-Trigger)
