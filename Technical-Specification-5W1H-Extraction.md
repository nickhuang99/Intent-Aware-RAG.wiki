# Technical Specification: 5W1H Semantic Decomposition

In the Intent-Aware RAG paradigm, we replace the "Black Box" embedding with a deterministic slot-filling process. This page defines the schema for our 6-dimensional extraction.

## 1. The Slot Schema
| Slot | Definition | Example Value |
| :--- | :--- | :--- |
| **Who** | Subject/Entity initiating action | "CEO", "Apple Inc.", "The User" |
| **When** | Temporal data (Absolute or Relative) | "2026-01-29", "Q3 2024", "Yesterday" |
| **Where** | Geographic or Logical location | "Paris", "AWS Cloud", "The Office" |
| **What** | The core action or event | "Signed contract", "System crash" |
| **Why** | Motivation, Cause, or Reasoning | "Due to budget cuts", "For security" |
| **How** | Method, Process, or Quantitative data | "Via API", "With a 10% increase" |

## 2. The Logic of "Targeted Retrieval"
Unlike vector search which treats all text as an undifferentiated mass, 5W1H allows for **Intent-Based Filtering**:

* **Scenario:** User asks "Where did this happen?"
* **Traditional RAG:** Searches for keywords.
* **5W1H RAG:** Uses 'Who' and 'What' as anchors, then filters for results where `Where != NULL`.

## 3. Future Implementation Goals
- [ ] Develop a lightweight 5W1H extractor using Llama-3/Qwen.
- [ ] Test hybrid indexing (Vector + SQL-like slots).
- [ ] Establish a "Logic-Consistency Score" to replace simple Cosine Similarity.