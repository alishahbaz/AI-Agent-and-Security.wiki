# 6. MCP: Model Context Protocol

Your brain does not directly move every muscle in your body.

Your brain sends messages through your central nervous system.

For an AI agent:

> MCP is like the central nervous system.

MCP stands for:

> Model Context Protocol

---

## The connection problem

An AI model is powerful, but it needs to connect to:

- Tools
- Data sources
- APIs
- Files
- Databases
- Web services
- Internal systems

Without a good connection layer, every integration can become messy, custom, and hard to reuse.

MCP provides a standard way to connect models to context and tools.

---

## What MCP does

MCP helps coordinate the communication between:

- The AI model
- The application host
- Tool servers
- Data sources

It allows the model to request information and actions in a structured way.

The model reasons and plans.  
MCP helps orchestrate the connection to tools and data.

---

## Simplified MCP diagram

```mermaid
flowchart TB
  App[MCP host app] --> Client[MCP client]
  Client <--> FS[Files server]
  Client <--> DB[Database server]
  Client <--> Web[Web server]
  LLM[LLM] <--> App
```

---

## Why MCP matters

MCP helps make AI systems:

- More modular
- More reusable
- Easier to connect
- Easier to secure
- Easier to audit
- Less tightly coupled to one vendor or one tool

Instead of building every connection from scratch, systems can use a shared protocol.

---

## Simple analogy

| Human body | AI system |
|---|---|
| Brain | LLM |
| Nervous system | MCP |
| Hands and feet | Tools |
| Body parts | APIs, files, databases, services |
| Sensory feedback | Tool results and observations |

---

## Key takeaway

MCP is the coordination layer.

It helps connect the AI brain to the tools and data that let the system act in the world.

---

[Back to Home](Home) · [Previous: AI Agents and Tools](05-AI-Agents-Tools) · [Next: System Prompts and Guardrails](07-System-Prompts-Guardrails)
