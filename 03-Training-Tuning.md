# 3. Training and Tuning

A brain is not useful on its own.

You had to go to school.

For an AI system:

> Training and tuning is the process of sending the model to school.

---

## Why training matters

A raw model is not automatically good at being helpful.

Training teaches the model:

- How language works
- How to predict useful output
- How to answer questions
- How to follow instructions
- How to behave in expected ways
- How to avoid many obvious mistakes

Without training, the model would not be very useful.

---

## Main stages of model training

```mermaid
flowchart LR
  D[Large dataset] --> P[Pretraining]
  P --> B[Base model]
  B --> I[Instruction tuning]
  I --> F[Fine-tuning]
  F --> E[Evaluation and safety tuning]
  E --> F
```

---

## 1. Pretraining

The model learns from a huge amount of data.

This helps it learn:

- Language patterns
- World knowledge
- Facts
- Code
- Writing styles
- General reasoning patterns

---

## 2. Instruction tuning

The model learns how to respond to human instructions.

Example:

Instead of just predicting the next text, it learns to do things like:

- Summarize
- Translate
- Explain
- Classify
- Generate code
- Follow formatting rules

---

## 3. Fine-tuning

The model can be further trained for a specific job.

Examples:

- Customer support
- Medical documentation
- Legal analysis
- Software development
- Creative writing
- Scientific explanation

---

## 4. Evaluation and safety tuning

The model is tested and improved.

Teams check:

- Accuracy
- Helpfulness
- Safety
- Bias
- Refusals
- Instruction following
- Risk of harmful output

---

## What training is not

Training is not the same as giving the model real-time knowledge.

A model is only as current as its training data and the external knowledge given to it later.

That is why systems often use RAG.

---

## Key takeaway

Training is how the AI model learns basic intelligence and behavior.

Tuning is how it becomes better at specific tasks and safer to use.

---

[Back to Home](Home) · [Previous: LLM Brain](02-LLM-Brain) · [Next: RAG](04-RAG)
