# AI News Automation — بالعربي

An n8n workflow prototype that reads AI-news **RSS excerpts**, uses an OpenRouter-hosted LLM to score and draft content in Egyptian Arabic, and saves accepted drafts to Google Sheets for **manual review**. Built by Abdelrahman Elbaz.

## Actual workflow
```mermaid
flowchart TD
    A[Three RSS feeds] --> B[LLM scoring and draft generation]
    B --> C[Parse JSON and validate six scores]
    C --> D{Valid result with score >= 19?}
    D -->|Yes| E[Append draft and score to Google Sheets]
    D -->|No| F[Skip]
```

- **RSS triggers:** The Gradient, OpenAI and MIT Technology Review. The configured polling hours (9, 10, 11) use the n8n instance timezone; **they are not publishing times**.
- **LLM:** OpenRouter model selection in the exported workflow; API credentials and model availability must be configured by the operator.
- **Decision:** six model-generated editorial criteria scored 0–5, accepted at **19/30** or higher.
- **Validation:** Code node checks valid JSON, integer score ranges, matching sum, required summary/translation/post fields on accepted items and a 2,500-character post limit. Malformed results are skipped.
- **Output:** Google Sheets row containing score and post draft. **There is no automatic LinkedIn posting.**

## Setup
1. Import `n8n-workflow/latest AI news.json` into n8n.
2. Configure your own OpenRouter and Google Sheets credentials.
3. Choose an available model in the OpenRouter Chat Model node; the saved identifier may no longer be available.
4. Replace `YOUR_GOOGLE_SHEET_ID`, select your target sheet and map its `Content` and `Score` columns.
5. Check RSS feed URLs, configure timezone, then run a manual test before activating.
6. Review source material and drafts before publishing manually.

## Repository files
- `n8n-workflow/latest AI news.json`: export of the workflow.
- `prompts/system_prompt.txt` and `prompts/user_prompt.txt`: prompt text mirrored in the workflow export.
- `examples/README.md`: **illustrative**, non-live validation examples.

## Limitations
RSS `contentSnippet` is not the complete article. Generated summaries and scores require human verification against the source. Automated checks validate **structure**, not factual correctness or hallucinations. The export does not implement source-level fact checking, deduplication, LinkedIn publication, a human-approval UI or Python validation scripts. Live integration with feeds, the LLM and Google Sheets **has not been verified** as part of this documentation/code update.

The example model output and scores in this repository are synthetic illustrations, **not execution logs** or proof of production reliability.

[LinkedIn](https://www.linkedin.com/in/a-elbaz/)
