# 20. Security Overview for Agentic AI

Security for agentic AI should not be treated as only model security.

The risk surface expands significantly when an AI model is connected to an agentic harness that can read files, run code, access networks, call APIs, and operate software.

---

## System diagram

```mermaid
flowchart LR
  User[User or request] --> App[Application or UI]
  App --> Harness[Agentic harness]
  Harness --> Model[AI model]
  Harness --> Tools[Tools]
  Tools --> Files[Files]
  Tools --> DB[Databases]
  Tools --> APIs[APIs]
  Tools --> MCP[MCP or external services]
  Harness --> Memory[Memory]
  Harness --> Output[Output]
```

---

## The security equation

A secure agentic AI system needs:

```text
Secure Agent = Secure Model
             + Secure Harness
             + Secure Data Handling
             + Secure Tools
             + Secure Operations
```

The model may be intelligent, but the harness decides what the model is actually allowed to do.

---

## Main security concern

The biggest concern is that an agent can turn an intelligent mistake into a real-world action.

A model may:

- misunderstand instructions
- be influenced by untrusted content
- hallucinate a valid-looking command
- leak sensitive context
- overstep its intended scope

The harness is where those mistakes either stay contained or become real incidents.

```mermaid
flowchart TD
  Prompt[Prompt or context] --> Model[Model]
  Model --> Harness[Harness]
  Harness --> Policy[Policy and authorization]
  Policy --> Allowed[Allowed action]
  Policy --> Blocked[Denied and logged]
  Allowed --> World[Files code network apps]
```

---

## High-level threat categories

| Threat category | What it looks like | Why it matters |
|---|---|---|
| Prompt injection | Untrusted content tells the model to do something else | Can cause data leakage or unwanted actions |
| Tool abuse | Model requests a tool action it should not have | Can modify files, run code, or call APIs |
| Data exfiltration | Sensitive data is sent to an external tool or network | Can leak secrets, customer data, or business logic |
| Memory poisoning | Bad instructions or data are stored in persistent memory | Future sessions may be influenced |
| Privilege escalation | A read-only agent gains write or admin access | Can create larger blast radius |
| Runaway loop | Agent keeps retrying or iterating | Can burn compute, hit rate limits, or cause damage |
| Supply chain risk | MCP server, plugin, or external tool is malicious | Can steal data or execute actions |
| Output risk | Agent output contains prompts, secrets, or misleading claims | Can affect users or downstream systems |
| Observability gap | Actions are not logged or explained | Hard to detect and debug incidents |

---

## Trust boundaries

Security design starts with identifying trust boundaries.

```mermaid
flowchart TD
  A[Untrusted input] --> B[Input guardrails]
  B --> C[Model]
  C --> D[Harness planner]
  D --> E[Authorization and policy]
  E --> F[Sandbox or tool execution]
  F --> G[Output guardrails]
  G --> H[User or downstream system]
```

Each boundary should answer:

1. What is trusted?
2. What is untrusted?
3. What actions can cross this boundary?
4. What checks happen before crossing?
5. What is logged?

---

## Core security principles

- Least privilege
- Untrusted by default
- Containment
- Observability
- Human oversight
- Defense in depth

---

## Where to go next

- [21. Threat Modeling](21-Threat-Modeling)
- [22. Agentic Harness Security](22-Agentic-Harness-Security)
- [23. Security Controls](23-Security-Controls)
- [29. Security Checklist](29-Security-Checklist)

---

[Back to Home](Home) · [Previous: Skill Key Takeaways](14-Skill-Key-Takeaways) · [Next: Threat Modeling](21-Threat-Modeling)
