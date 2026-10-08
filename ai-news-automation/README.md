# AI News Automation — بالعربي

An n8n workflow prototype that turns AI-news RSS excerpts into scored Arabic LinkedIn-style drafts and saves selected drafts to Google Sheets. Built by Abdelrahman Elbaz.

## Workflow

```mermaid
flowchart TD
    A[Three RSS feeds] --> B[LLM scoring and drafting]
    B --> C[JSON and score validation]
    C --> D{Valid score at least 19?}
    D -->|Yes| E[Append draft to Google Sheets]
    D -->|No| F[Skip item]
```

Feeds: The Gradient, OpenAI, and MIT Technology Review. The exported workflow polls them at configured hours 9, 10, and 11 in the n8n workflow timezone. These are feed polling times, not publishing times.

## What is included

- Six scoring criteria, each 0–5; selection threshold 19/30.
- English summary, Egyptian Arabic translation, and Arabic post draft.
- OpenRouter model integration and Google Sheets output.
- Validation of JSON, score ranges, score totals, required accepted-output fields, and maximum post length.
- Prompt copies under `prompts/`, matching the workflow configuration.

## Setup

1. Import `n8n-workflow/latest AI news.json` into your n8n instance.
2. Configure your own OpenRouter and Google Sheets credentials; the public export contains no credential bindings.
3. Select an available OpenRouter model supported by your account. The saved model identifier is from the original project and has not been verified live.
4. Replace `YOUR_GOOGLE_SHEET_ID`, select your sheet, and map the `Content` and `Score` columns.
5. Set your workflow timezone, check each feed, and run a manual test before activating.
6. Review saved drafts and publish manually if appropriate.

## Limitations

The LLM receives RSS `contentSnippet`, not the full article. Its summaries should be assessed against that excerpt and the original source before publication. Scores are model-generated editorial judgments, not objective measures of research quality.

This export does not publish to LinkedIn, schedule posts, remove duplicates, or implement a human approval interface. It contains no Python helper scripts. Invalid model outputs are marked and skipped, without raw model text being written to the sheet. Live n8n, feed, model, and Sheets integration has not been verified in this refresh.

## Logo

![AI News بالعربي](logo/ai-news-bal3araby.png)
