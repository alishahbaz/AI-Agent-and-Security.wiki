# 7. System Prompts and Guardrails

Humans learn rules from:

- Parents
- Teachers
- Friends
- Society
- Experience

AI does not have decades of life experience.

It can be useful, but it can also be surprisingly naive.

That is why AI systems need clear guiding principles.

One important source of those principles is:

> The system prompt

---

## What is a system prompt?

A system prompt is a set of instructions given to the model that shapes its behavior.

It can define:

- The AI's role
- Its tone
- Its goals
- Its restrictions
- What it should do
- What it should refuse
- How to handle sensitive topics
- How to use tools safely

A system prompt is like the angel on the shoulder that helps guide the AI's behavior.

---

## Why system prompts matter

A model may be capable of doing many things.

But capability alone is not enough.

We also need control.

System prompts help answer:

- What should the AI help with?
- What should it avoid?
- How should it handle uncertainty?
- How should it respond to unsafe requests?
- How should it use tools?
- What should it never do?

---

## Prompt injection

A prompt injection is an attack where someone tries to trick the AI into ignoring its normal instructions.

It is similar to social engineering.

Social engineering tricks humans by exploiting trust, curiosity, urgency, or authority.

Prompt injection tries to trick the model using carefully crafted input.

---

## Defense diagram

```mermaid
flowchart TD
  U[User prompt] --> C[Model input]
  S[System prompt and guardrails] --> C
  M[Malicious injection] --> C
  C --> LLM[LLM]
  LLM --> H{Follows guardrails?}
  H -- Yes --> Safe[Safe answer]
  H -- No --> Risk[Block or escalate]
```

---

## How protection works

Modern AI systems use multiple layers:

1. **Training**  
   The model is trained to be helpful and safe.

2. **System prompt**  
   The current application gives the model specific rules.

3. **Tool permissions**  
   The AI may only access certain tools.

4. **Output filtering**  
   Dangerous outputs can be blocked.

5. **Monitoring**  
   Teams can detect unusual behavior.

6. **Updates**  
   Rules are improved as new attack methods appear.

---

## Important rule

System prompts help, but they are not enough by themselves.

> The system itself must enforce security boundaries.

If a control only works because the model is being nice, it is not strong enough.

---

## Key takeaway

System prompts provide guiding principles.

They help tell the AI what it should do, what it should avoid, and how to behave safely in the world.

But real security comes from system-level controls.

---

[Back to Home](Home) · [Previous: MCP](06-MCP) · [Next: Agent Skills Overview](08-Agent-Skills-Overview)
