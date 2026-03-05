# MODEL_REQUIREMENTS.md — The Paranoid Agent

## Cost Envelope

| Task | Model | Cost |
|------|-------|------|
| Meme content generation | Ollama llama3.2:latest (local) | $0 |
| Caption generation | Ollama llama3.2:latest (local) | $0 |
| Image rendering | sharp (local) | $0 |
| Instagram API | Meta Graph API (free tier) | $0 |
| **Total per post** | | **$0** |
| **Total per day (3 posts)** | | **$0** |

## Constraints

- Content generation: local Ollama only. No paid API calls for meme generation.
- Image rendering: local sharp. No third-party image services.
- If Ollama is down, queue from drafts rather than calling paid API.

## Escalation

Only escalate to paid model if:
- Ollama output quality consistently fails (3+ bad generations in a row)
- Caption requires factual accuracy (e.g., quoting real price data)

Escalation model: `claude-3-haiku` via Anthropic direct (not OpenRouter — credits depleted)
