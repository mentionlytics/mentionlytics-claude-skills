# Mentionlytics API Plugin

Teach Claude how to work with the [Mentionlytics API](https://www.mentionlytics.com) (v2). It covers reading mentions, sentiment and analytics such as EMV and MQI, reading who the authors of the mentions are, reading what AI engines answer about your brand and which pages they cite, grouping mentions into topics, and creating, updating, pausing and deleting trackers and tracker groups. Token refresh, rate limits and caching are handled correctly out of the box.

## What's included

| Skill | Purpose |
| :--- | :--- |
| `api-navigator` | Operational guide for the Mentionlytics API v2 (documentation version 2.1.29): endpoint routing, parameters and response fields, AI Visibility answers and citations, topics clustering, tracker and tracker group writes, channel and category tokens, token refresh, rate limits, caching and errors. |

## Setup

1. Get your API tokens in the Mentionlytics web app under **Settings → Api/Access Tokens → User API Tokens**. Your plan must include API access.
2. Export them as environment variables:

```bash
export MENTIONLYTICS_API_TOKEN="your-bearer-token"
export MENTIONLYTICS_REFRESH_TOKEN="your-refresh-token"
```

The skill never hardcodes or prints tokens.

Three parts of the API are in beta:
- **AI Visibility's brand overview, citation overview and citation analysis** need AI Visibility on your account. The answers themselves are not in beta.
- **Topics clustering** needs topics clustering on your account.
- **Writes** (creating, changing and deleting trackers and tracker groups) are enabled for an account on request, after review, and the token's user must be an admin on the account.

One endpoint is in alpha, an early version whose parameters and response can change, or which can be removed, without notice: the **AI demographics** of the mention authors (`GET /v2/mentions/ai-demographics`).

## Example prompts

- "Pull the top 20 influencers mentioning my brand this month from the Mentionlytics API"
- "Write a Python script that fetches yesterday's mentions and groups them by sentiment"
- "What's the trending hashtag breakdown for my competitors tracker over the last 7 days?"
- "Break down my brand mentions by country and language for last month"
- "What share of the people mentioning my brand this month are women, and which age groups and occupations are most common?"
- "How often do ChatGPT and Perplexity name my brand compared with my competitors this month?"
- "Which pages did AI answers cite about my brand last week, and how do those pages present us?"
- "Which pages do AI engines cite most in answers about my brand this month, and on which engines?"
- "Group last week's negative mentions of my brand into topics and summarize each one"
- "Create a tracker group for my competitors with a keyword tracker for each of them"
- "Pause every tracker in my Competitors group"
- "How many more keyword trackers can I create on my plan?"

## Skill structure

```
skills/api-navigator/
├── SKILL.md                        # Core workflow, routing matrix, key rules
└── references/
    ├── endpoints.md                # Mention, analytics, list and usage endpoints
    ├── answers.md                  # AI Visibility answers, brand overview, citations
    ├── topics.md                   # Topics clustering: start, poll, read the topics
    ├── write-endpoints.md          # Creating, updating and deleting trackers and groups
    ├── channels-categories.md      # Channel IDs and category tokens
    └── auth-rate-limits.md         # Token refresh, rate limits, retries, caching
```

## What's new in 2.1.4

- Covers API v2 documentation version 2.1.29.
- Updated: boolean queries take up to 4,000 characters again. With X among a tracker's sources, a boolean query too long to search X with (over 2,000 characters as an X search, with the tracker's language, country and `ignore_retweets`) answers `422 x_rule_too_long` (`write-endpoints.md`).

## What's new in 2.1.3

- Covers API v2 documentation version 2.1.28.
- New (alpha): AI demographics, who the authors of the mentions are, as the AI reads their public profiles: entity type, gender, age, occupation and interests, as percentages, with `demographics` and `limit` (`endpoints.md`).

## What's new in 2.1.2

- Covers API v2 documentation version 2.1.27.
- Updated: topics clustering is now `POST /v2/mentions/clustering` and `GET /v2/mentions/clustering/{uuid}`. The old `/v2/topics/clustering` paths answer `404`.

## What's new in 2.1.1

- Covers API v2 documentation version 2.1.25.
- New: DeepSeek as an AI Visibility engine: `engines=deepseek` on the answer endpoints, DeepSeek's answers with the `engine.id` `deepseek`, and `prompt.sources.deepseek` in the tracker list.

## What's new in 2.1.0

- Covers API v2 documentation version 2.1.24.
- New: the citation overview, the pages AI answers cite most, with their analysis and a breakdown by engine (`answers.md`).
- New: topics clustering, which groups mentions into topics with AI summaries, and how to poll it (`topics.md`).
- New: Grok as an AI Visibility engine in the tracker list, and that Grok's citations always have `is_citation` false.
- New: the daily write headers `X-RateLimit-Daily-Limit`, `X-RateLimit-Daily-Remaining` and `X-RateLimit-Daily-Reset` on every write response.
- Updated: account usage, with `aiCredits`, `remaining` for brand and trial accounts, and how mentions and users are counted.
- Updated: `GET /v2/answers` is no longer beta; boolean queries take up to 2,000 characters.

## What's new in 2.0.0

- Covers API v2 documentation version 2.1.17.
- New: AI Visibility answers, brand overview and citation analysis (`answers.md`).
- New: creating, updating, pausing, resuming and deleting trackers and tracker groups, with their own write limits (`write-endpoints.md`).
- Updated: parameters and response fields of every read endpoint, the tracker and group lists and account usage; token refresh errors and a retry helper.
- Corrected: read limits (5 per second and 100 per minute, per account, both answering `rate_limit_exceeded`), the `X-RateLimit-*` header names, and the cache (30 seconds, `GET` responses only).
- New: the podcast categories `podcast` and `spotify` (channel 99).
- Removed: the web category `comments`, which the API doesn't accept.

## License

MIT
