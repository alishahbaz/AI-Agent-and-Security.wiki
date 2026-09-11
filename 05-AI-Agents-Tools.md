# 5. AI Agents and Tools

A human brain is powerful, but a brain in a jar cannot do much.

To interact with the world, you need:

- Hands
- Feet
- Tools
- Senses
- The ability to take action

For AI:

> Tools are the hands and feet.

They allow the AI to do things, not just talk.

---

## Why tools matter

A language model can:

- Reason
- Plan
- Explain
- Draft
- Suggest

But by itself, it cannot:

- Search the live web
- Read a private database
- Send an email
- Book a meeting
- Write to a file
- Run code
- Buy something
- Update a ticket
- Access internal systems

To do that, the model needs tools.

---

## What is an AI agent?

A simple definition:

> An AI agent is a model using tools in a loop to accomplish a goal.

It means the AI can:

1. Understand a goal
2. Make a plan
3. Choose a tool
4. Use the tool
5. Observe the result
6. Decide what to do next
7. Repeat until the goal is complete

---

## Agent loop

```mermaid
flowchart LR
  G[Goal] --> Plan[LLM plans]
  Plan --> C[Choose tool]
  C --> E[Execute tool]
  E --> O[Observe result]
  O --> D{Goal met?}
  D -- No --> Plan
  D -- Yes --> R[Final result]
```

---

## Example

Goal:

> Find a meeting time with Sarah and send an invitation.

An AI agent might:

1. Check the user's calendar
2. Check Sarah's availability
3. Choose a time
4. Draft the invitation
5. Send the calendar invite
6. Confirm the result

This is more than answering a question. It is completing a task.

---

## Examples of tools

| Tool type | What it can do |
|---|---|
| Web search | Find current information |
| Calculator | Perform math |
| Code interpreter | Run code and analyze data |
| Database tool | Query structured data |
| File system | Read or write files |
| Email tool | Send or read emails |
| Calendar tool | Create or check meetings |
| API tools | Interact with external systems |
| Browser tool | Navigate websites |
| Ticketing tool | Create or update support tickets |

---

## Agents are more powerful, but riskier

Giving an AI tools makes it more capable.

It also creates more risk.

Important questions include:

- Which tools can it access?
- Can it spend money?
- Can it delete data?
- Can it send messages?
- Can it access private information?
- What should it refuse to do?
- How do we audit its actions?

This is why agents need strong permissions, guardrails, and monitoring.

---

## Key takeaway

Tools turn an AI from a question-answerer into an action-taker.

But action-taking requires security.

---

[Back to Home](Home) · [Previous: RAG](04-RAG) · [Next: MCP](06-MCP)
