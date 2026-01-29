## Technical Specification: 5W1H Semantic Decomposition

In the Intent-Aware RAG paradigm, we replace the "Black Box" embedding with a deterministic slot-filling process. This page defines the schema for our 6-dimensional extraction.

### 1. The Slot Schema
| Slot | Definition | Example Value |
| :--- | :--- | :--- |
| **Who** | Subject/Entity initiating action | "CEO", "Apple Inc.", "The User" |
| **When** | Temporal data (Absolute or Relative) | "2026-01-29", "Q3 2024", "Yesterday" |
| **Where** | Geographic or Logical location | "Paris", "AWS Cloud", "The Office" |
| **What** | The core action or event | "Signed contract", "System crash" |
| **Why** | Motivation, Cause, or Reasoning | "Due to budget cuts", "For security" |
| **How** | Method, Process, or Quantitative data | "Via API", "With a 10% increase" |

### 2. The Extraction Workflow (The Pipeline)
Traditional RAG skips this. We implement it as an ETL (Extract, Transform, Load) step:

1. **Named Entity Recognition (NER):** Identify 'Who', 'Where', and 'When'.
2. **Action Parsing:** Extract the 'What' using dependency parsing.
3. **Logic Inference:** Use a lightweight LLM (Qwen2.5/Llama-3) to map the 'Why' and 'How'.



### 3. Handling Ambiguity & NULLs
One of the primary strengths of this model is **Explicit Null Handling**. If a document does not mention a 'When' (Time), we mark it as `NULL`. 

**Why this matters:** When a user asks "When did this happen?", our retriever can instantly filter out all chunks where `When == NULL`, preventing the LLM from hallucinating a date from nearby irrelevant text.