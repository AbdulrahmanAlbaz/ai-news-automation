# Illustrative validation cases (not actual workflow runs)

These examples are **synthetic test ideas**, not observed API results or live n8n executions. Test in n8n using manual input and inspect the Code and If node outputs.

| Case | Example | Expected result |
| --- | --- | --- |
| Valid accepted | Six integer scores adding to 19; nonempty `summary`, `translation`, `linkedin_post` | `validation_status=valid`, `total_score=19`, sent to Sheets |
| Valid below threshold | Six integer scores adding to 18 | `validation_status=valid`, `total_score=18`, not sent |
| Incorrect sum | Criteria add to 19 but `total_score=20` | Rejected and not sent |
| Non-integer score | `breakthrough=3.5` | Rejected and not sent |
| Missing accepted post | Score 19; `linkedin_post` absent | Rejected and not sent |
| Invalid JSON | Unescaped newline inside JSON string | Rejected and not sent |
| Overlong post | Accepted score with post over 2,500 characters | Rejected and not sent |

The code validates syntax, score consistency and presence of required output fields. It **does not** prove the claims in a generated post are true. Before sharing externally, review the original source article and the generated draft.
