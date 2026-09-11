# 1. Modern AI Basics

Modern AI can feel overwhelming because there are many terms: AI, machine learning, deep learning, LLMs, generative AI, agents, MCP, RAG, and guardrails.

This page gives the simplest starting point.

---

## Simple definition

Artificial intelligence is:

> A field of computer science focused on making computers perform tasks that usually require human intelligence.

In plain language:

> Make a computer helpful, adaptive, and intelligent for specific tasks.

---

## Simple AI loop

At the most basic level, AI works like this:

```mermaid
flowchart LR
  U[User] --> P[Prompt or input]
  P --> AI[AI system]
  AI --> O[Output]
  O --> U
```

Example:

| Step | What happens |
|---|---|
| User | Asks a question |
| AI | Processes the input and generates a response |
| User | Receives the answer |

---

## Common terms in plain language

| Term | Simple meaning |
|---|---|
| AI | Making computers perform tasks that usually need human intelligence |
| Machine learning | Teaching computers to learn patterns from data |
| Deep learning | A type of machine learning using layered neural networks |
| LLM | A large AI model trained to understand and generate language |
| Generative AI | AI that can create new content such as text, code, or images |
| RAG | A method for giving the model access to external documents |
| Agent | An AI system that can use tools to take actions |
| MCP | A protocol for connecting models to tools and data |
| System prompt | High-level instructions that guide model behavior |
| Guardrails | Controls that constrain what the system can do |

---

## What AI can do

AI can:

- Recognize patterns
- Generate text
- Summarize information
- Translate languages
- Write code
- Answer questions
- Help plan tasks
- Use tools when connected to a system

---

## What AI cannot do by itself

A model by itself cannot:

- Know what is true unless it learned or retrieved that knowledge
- Understand the real world exactly like a human
- Automatically avoid being tricked
- Replace all human judgment
- Act in the world without tools and permissions

---

## Key takeaway

AI is the broad idea.

Modern AI systems, especially large language models, are one of the most visible and useful forms of AI today.

But a useful AI system needs more than a model. It needs knowledge, tools, rules, and security controls.

---

[Back to Home](Home) · [Next: LLM Brain](02-LLM-Brain)