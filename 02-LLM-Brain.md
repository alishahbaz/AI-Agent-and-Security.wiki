# 2. LLM: The Brain

In a human, intelligence is closely tied to the brain.

In a modern AI system:

> The model is the brain.

More specifically, much of modern AI intelligence comes from a **large language model**, or **LLM**.

---

## What is an LLM?

A large language model is a type of AI model trained on massive amounts of text.

It learns patterns in language, such as:

- Grammar
- Facts
- Styles
- Arguments
- Code
- Instructions
- Summaries
- Explanations

It uses those patterns to predict what comes next in a sequence of text.

---

## Autocomplete on steroids

A simple way to think about an LLM is:

> It is like autocomplete, but much more powerful.

A phone predicts the next word.

An LLM can predict the next token, then the next token, then the next token, until it produces a full answer, paragraph, document, or code block.

---

## How generation works, simplified

```mermaid
flowchart LR
  I[Input text] --> T[Tokenize]
  T --> M[LLM]
  M --> P[Probability over next tokens]
  P --> S[Choose next token]
  S --> F{Finished?}
  F -- No --> M
  F -- Yes --> O[Final answer]
```

### Example

Prompt:

> Explain photosynthesis in simple terms.

The LLM does not know facts the way a human does. Instead, it predicts likely next pieces of text based on patterns learned during training.

It may generate:

> Photosynthesis is how plants use sunlight, water, and carbon dioxide to make food and oxygen.

---

## What LLMs are good at

LLMs can be very good at:

- Summarizing text
- Explaining concepts
- Translating languages
- Rewriting text
- Generating code
- Answering questions
- Brainstorming ideas
- Drafting documents
- Structuring information
- Following instructions

---

## What LLMs are not

An LLM is not:

- A perfect encyclopedia
- A real-time news source
- A guaranteed truth machine
- A replacement for human judgment
- Automatically safe from misuse
- Automatically capable of acting in the world

The LLM is powerful, but it needs training, external knowledge, tools, and rules to become a complete useful system.

---

## Key takeaway

The LLM is the brain of the AI system.

It provides the core ability to understand input, reason over language, and generate output.

---

[Back to Home](Home) · [Previous: Modern AI Basics](01-Modern-AI-Basics) · [Next: Training and Tuning](03-Training-Tuning)
