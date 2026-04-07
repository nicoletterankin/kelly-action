<p align="center">
  <a href="https://api.thedailylesson.com">
    <img src="https://api.thedailylesson.com/og.svg" alt="Kelly Intelligence" width="640">
  </a>
</p>

<h1 align="center">Kelly AI Code Review — GitHub Action</h1>

<p align="center">
  <strong>AI code review on every pull request.</strong> Powered by Claude. OpenAI-compatible. 500 free reviews/month.
</p>

<p align="center">
  <a href="https://github.com/marketplace/actions/kelly-ai-code-review"><img alt="GitHub Marketplace" src="https://img.shields.io/badge/Marketplace-Kelly_Action-purple?style=for-the-badge"></a>
  <a href="https://api.thedailylesson.com"><img alt="Free tier" src="https://img.shields.io/badge/Free-500%2Fmo-22c55e?style=for-the-badge"></a>
  <a href="./LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-eab308?style=for-the-badge"></a>
</p>

---

## What it does

On every pull request, this Action sends the diff to [Kelly Intelligence](https://api.thedailylesson.com) (an OpenAI-compatible Claude API) and posts a code review as a comment on the PR. Three lines of YAML, zero infrastructure, free for the first 500 PRs/month.

## Quick start

1. Get a free API key at [api.thedailylesson.com](https://api.thedailylesson.com) (500 calls/month, no card).
2. Add the key as a repo secret: `KELLY_API_KEY`.
3. Drop this into `.github/workflows/kelly-review.yml`:

```yaml
name: Kelly Review
on:
  pull_request:
    types: [opened, synchronize, reopened]

permissions:
  contents: read
  pull-requests: write

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0
      - uses: nicoletterankin/kelly-action@v1
        with:
          kelly-api-key: ${{ secrets.KELLY_API_KEY }}
```

That's it. Open a PR, get a review.

## Inputs

| Name | Required | Default | Description |
|------|----------|---------|-------------|
| `kelly-api-key` | Yes | — | Your Kelly Intelligence API key. |
| `model` | No | `kelly-sonnet` | One of: `kelly-haiku`, `kelly-sonnet`, `kelly-opus`, `claude-haiku`, `claude-sonnet`, `claude-opus`. |
| `github-token` | No | `${{ github.token }}` | Token used to post the review comment. |
| `max-diff-bytes` | No | `20000` | Diffs larger than this are truncated before being sent. |
| `prompt` | No | (built-in) | Custom system prompt for the reviewer. |

## Outputs

| Name | Description |
|------|-------------|
| `review` | The full review text returned by Kelly. |

## Why Kelly instead of raw OpenAI/Claude?

- **OpenAI-compatible** — same shape as `gpt-4o`, but routed to Claude.
- **162K-word vocabulary RAG** — Kelly auto-injects definitions when you ask about a term.
- **Free tier** — 500 calls/month, no card required.
- **Tutor persona** — `kelly-*` models add an opinionated 5-phase Socratic teaching style.

## Cost reference

| Model | Best for | Tier needed |
|-------|----------|-------------|
| `kelly-haiku` | Tiny PRs, doc fixes | Free |
| `kelly-sonnet` | Default — most PRs | Free |
| `kelly-opus` | Architectural reviews | Pro |

## License

MIT

Built by [Lesson of the Day, PBC](https://lotdpbc.com) — a public benefit corporation building learning infrastructure.
