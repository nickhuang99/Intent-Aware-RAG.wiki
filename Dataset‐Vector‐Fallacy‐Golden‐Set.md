# The "Vector Fallacy" Golden Set (v1.0)

This dataset contains "Trap Queries" designed to expose the logical gaps in standard vector-based RAG. 

## 1. Temporal Gaps (The "When" Test)
Standard RAG often retrieves documents that discuss the subject but lack the specific time data requested.

| ID | Query | Expected Filter | Context Note |
|:---|:---|:---|:---|
| T1 | "When did the CEO sign the deal?" | `When != NULL` | Must exclude chunks describing the deal that don't mention the date. |
| T2 | "What was the deadline for the Q3 report?" | `When != NULL` | Prevents hallucinating a general date from a nearby paragraph. |

## 2. Locational Gaps (The "Where" Test)
| ID | Query | Expected Filter | Context Note |
|:---|:---|:---|:---|
| L1 | "Where is the 2026 Olympics held?" | `Where != NULL` | Standard RAG might pull "London 2012" due to high similarity. |

## 3. Verification Gaps (The "Dispute" Test)
| ID | Query | Expected Check | Intent |
|:---|:---|:---|:---|
| V1 | "Is the AI Summit in Shanghai?" | `Verify(Where="Shanghai")` | If the doc says "Beijing," the system must flag a conflict. |