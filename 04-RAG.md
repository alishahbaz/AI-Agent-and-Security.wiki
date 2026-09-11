# 4. RAG: Retrieval-Augmented Generation

If a human stopped learning the day they graduated from school, they would miss:

- Current events
- New research
- New products
- New documentation
- Company-specific knowledge

Humans solve this by reading current sources.

AI systems solve a similar problem with:

> RAG: Retrieval-Augmented Generation

---

## What is RAG?

RAG is a way of giving an AI model access to external knowledge before it generates an answer.

Instead of relying only on what the model learned during training, the system:

1. Takes the user's question
2. Searches a trusted knowledge source
3. Retrieves relevant information
4. Gives that information to the model
5. The model generates an answer based on the retrieved context

---

## RAG process

```mermaid
flowchart LR
  Q[Question] --> R[Retrieve relevant documents]
  K[(Knowledge base)] --> R
  R --> C[Relevant chunks]
  C --> L[LLM]
  L --> A[Grounded answer]
```

---

## RAG sequence

```mermaid
sequenceDiagram
  participant U as User
  participant A as App
  participant R as Retrieval
  participant L as LLM

  U->>A: Ask question
  A->>R: Search knowledge base
  R-->>A: Relevant chunks
  A->>L: Build prompt with chunks
  L-->>A: Answer
  A-->>U: Answer with sources
```

---

## Why RAG matters

RAG helps with two major problems.

### 1. Outdated knowledge

A model may have a knowledge cutoff.

RAG allows it to use newer information.

### 2. Hallucinations

A hallucination is when an AI confidently gives a wrong answer.

RAG helps reduce hallucinations by grounding the answer in retrieved evidence.

---

## Example

User asks:

> What is our company's current refund policy?

Without RAG, the model might guess or use outdated general knowledge.

With RAG, the system can:

1. Search the company documentation
2. Find the refund policy section
3. Give that text to the model
4. Generate an answer based on the official policy
5. Cite or reference the source

This makes the answer more accurate and trustworthy.

---

## Good uses for RAG

RAG is useful when the AI needs access to:

- Internal company documents
- Product manuals
- Support articles
- Legal contracts
- Medical guidelines
- Research papers
- Databases
- Knowledge bases
- Current news
- Customer-specific records

---

## RAG limitations

RAG is powerful, but it is not perfect.

It depends on:

- The quality of the documents
- The quality of the search
- The relevance of the retrieved chunks
- The model's ability to use the context correctly
- The freshness of the data

Bad documents can still lead to bad answers.

---

## Key takeaway

RAG gives the AI brain access to external knowledge.

It is like letting the AI read the latest documentation, research papers, or news reports before answering.

---

[Back to Home](Home) · [Previous: Training and Tuning](03-Training-Tuning) · [Next: AI Agents and Tools](05-AI-Agents-Tools)
