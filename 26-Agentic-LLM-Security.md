# 26. Agentic LLM Security

An agentic LLM system is one where the model does not only answer questions, but can:

- take actions
- use tools
- browse the web
- query databases
- execute code
- operate software

This makes the system more powerful, but also more dangerous.

---

## Why agentic systems are higher risk

A normal chatbot may only produce text.

An agent can:

- read private data
- send messages
- modify records
- purchase items
- execute commands
- access APIs

That means a compromised or manipulated agent can cause real-world impact.

---

## Major agentic threats

| Threat | Description |
|---|---|
| Tool abuse | Agent calls a tool it should not use |
| Excessive permissions | Agent has more access than necessary |
| Data exfiltration | Agent sends private data externally |
| Unsafe code execution | Agent runs malicious or harmful code |
| Web manipulation | Malicious web content influences the agent |
| Instruction override | Hidden instructions change agent goals |
| Runaway behavior | Agent loops or repeats expensive actions |
| Human impersonation | Agent acts without proper approval |

---

## Secure agent architecture

```mermaid
sequenceDiagram
  participant A as LLM Agent
  participant G as Guardrail or Policy Engine
  participant H as Human Reviewer
  participant T as Tool Gateway
  participant E as External System

  A->>G: Propose action
  G->>G: Check policy and permissions
  alt Low-risk action
      G->>T: Allow action
  else High-risk action
      G->>H: Request approval
      H->>G: Approve or deny
  end
  G->>T: Execute approved action
  T->>E: Call external system
  E-->>T: Return result
  T-->>A: Return observed result
  A->>G: Propose next action
```

---

## Key security controls

### 1. Least privilege

The agent should only have:

- the tools it needs
- the data it needs
- the actions it needs

If the agent only answers customer support questions, it should not have:

- write access to production databases
- payment permissions
- admin access

### 2. Tool allowlists

Only permit:

- approved tools
- approved functions
- approved parameters

Everything else should be denied by default.

### 3. Action classification

| Risk level | Examples | Control |
|---|---|---|
| Low | Read-only search | Automated |
| Medium | Drafting messages | Review or confirm |
| High | Sending email, modifying records | Human approval |
| Critical | Payments, deletions, admin actions | Strong approval and audit |

### 4. Human-in-the-loop

For sensitive actions:

- show the proposed action
- show the reason
- require explicit approval

This is especially important for:

- external communications
- financial transactions
- data deletion
- system configuration changes

### 5. Sandboxing

If the agent can execute code:

- run it in a sandbox
- restrict network access
- limit filesystem access
- use time and resource limits

### 6. Egress control

If the agent can access the web or external APIs:

- restrict destinations
- block data exfiltration channels
- log all outbound calls

### 7. Step and budget limits

Agents can loop or become expensive.

Use:

- maximum number of steps
- maximum tool calls
- maximum time
- maximum cost
- automatic stop conditions

### 8. Observability

Log:

- proposed actions
- approvals
- tool calls
- parameters
- results
- failures
- budget usage

---

## Example: customer support agent

Allowed actions:

- search knowledge base
- read user's own tickets
- summarize issue

Restricted actions:

- modify orders
- issue refunds
- access other users' tickets

High-risk action:

- send email to customer

This should require:

- confirmation
- or human approval

---

## Example: code agent

Allowed actions:

- run tests in sandbox
- read repository files
- propose diffs

Restricted actions:

- push directly to main
- access secrets
- deploy to production

Required controls:

- sandboxed execution
- network restrictions
- human review before merge

---

## Common mistakes

| Mistake | Risk |
|---|---|
| Giving the agent broad API access | Data breach or abuse |
| No action allowlist | Tool abuse |
| No human approval for sensitive actions | Unauthorized impact |
| No budget limits | Cost or runaway loops |
| No egress control | Data exfiltration |
| Treating web content as trusted | Indirect manipulation |

---

## Design rule

An agent should be given the minimum ability needed to complete the task.

If an action is sensitive, it should not be model-discretionary.

It should be system-controlled.

---

## Key takeaway

Agentic LLMs are powerful, but they multiply risk.

Secure agent systems require:

- least privilege
- allowlists
- approval gates
- sandboxing
- strict logging
- budget and step controls

---

[Back to Home](Home) · [Previous: Output Guardrails](25-Output-Guardrails) · [Next: Red Teaming and Evaluation](27-Red-Teaming-Evaluation)
