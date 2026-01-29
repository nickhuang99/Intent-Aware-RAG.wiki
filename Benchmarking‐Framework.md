# Benchmarking: 5W1H vs. Standard Vector RAG

We measure performance using "Logical Precision" rather than just semantic similarity.

## Metric 1: Hallucination Rate (HR)
* **Definition**: How often the model provides a slot value (like a Date) when the source text contains `NULL` for that slot.
* **Goal**: 5W1H should achieve **0% HR** by using hard dimension filters.

## Metric 2: Retrieval Noise Ratio (RNR)
* **Definition**: The percentage of top-k retrieved chunks that actually contain the requested 5W1H dimension.
* **Vector RAG**: Usually 30-50% (High noise).
* **5W1H RAG**: 100% (Filters out all chunks missing the required slot).



## Metric 3: Intent-Accuracy (IA)
Does the system correctly identify if the user is **Supplementing** (looking for a missing slot) or **Verifying** (checking an existing one)?