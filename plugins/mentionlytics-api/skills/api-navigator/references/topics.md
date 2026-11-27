# Topics Reference: Topics Clustering (beta)

Topics clustering groups the mentions that match the filters into topics: mentions that are about the same thing, each topic with an AI summary.

- Both endpoints are **beta** and need `Authorization: Bearer <token>`.
- Until API documentation version 2.1.27 they were `POST /v2/topics/clustering` and `GET /v2/topics/clustering/{uuid}`. Those paths answer `404` now; a clustering started on them can be read with its `uuid` on `GET /v2/mentions/clustering/{uuid}`.
- They need topics clustering on the account. Without it they answer `403` with `"error": "topic_clustering_not_available"`.
- Neither needs write access. `POST /v2/mentions/clustering` counts toward the **read** limits, not the write limits.
- `GET /v2/mentions/clustering/{uuid}` is never cached, so each poll returns the current status.

| Method | Endpoint | What it does |
| :--- | :--- | :--- |
| `POST` | `/v2/mentions/clustering` | Start a clustering; answers `202` at once with its `uuid` |
| `GET` | `/v2/mentions/clustering/{uuid}` | Its `status`, and its topics once it is `completed` |

## Contents
1. [How a clustering runs](#flow)
2. [POST /v2/mentions/clustering](#start)
3. [GET /v2/mentions/clustering/{uuid}](#get)
4. [Reading the mentions of a topic](#mentions)
5. [Polling example](#example)
6. [Error responses](#errors)

---

<a name="flow"></a>
## How a clustering runs

A clustering takes minutes, so it runs in the background:

1. `POST /v2/mentions/clustering` with the filters in the query string. It answers `202` with `{uuid, status: "pending", created_at, timeout_at}`.
2. `GET /v2/mentions/clustering/{uuid}` every **10 to 15 seconds** while `status` is `pending`, until `timeout_at` at the latest.
3. Stop on `completed` (the topics are in `clusters`) or `failed` (`error` says why; start a new one).

Rules:
- **One at a time.** An account can have one pending clustering started through the API. Another `POST` answers `409 clustering_pending`, with the pending clustering's `timeout_at`, and its `uuid` when the same user started it: poll that one instead of starting a new one. Topics made in the web app don't count.
- **30 minutes at most.** A clustering that hasn't finished by `timeout_at` (30 minutes after it started) is `failed` with `clustering_timeout`, and no longer blocks a new one.
- **Only its user can read it.** The user whose token started a clustering is the only one who can read it; anyone else gets `404 clustering_not_found`.

<a name="start"></a>
## POST /v2/mentions/clustering

All parameters go in the **query string**. The request takes **no body**; a body answers `400`.

**Clustering parameters**

| Parameter | Values | Default |
| :--- | :--- | :--- |
| `grouping` | How close mentions have to be to share a topic: `strict` (very similar mentions, narrower topics), `moderately_strict`, `balanced`, `moderately_loose`, `loose` (related mentions, broader topics) | `moderately_loose` |
| `queryLimit` | How many mentions are grouped at most: `normal` (up to 10,000). When more match, a sample of them is grouped. Only `normal` is available for now | `normal` |
| `summaryLanguage` | `auto` (each topic in the language of its mentions); `none` (no summaries: each topic has the text of one of its mentions); or one of `ar`, `bg`, `bn`, `cs`, `da`, `de`, `el`, `en`, `es`, `et`, `fi`, `fr`, `he`, `hi`, `hr`, `hu`, `id`, `it`, `ja`, `ko`, `lt`, `lv`, `nl`, `no`, `pl`, `pt`, `ro`, `ru`, `sk`, `sl`, `sr`, `sv`, `sw`, `th`, `tr`, `uk`, `vi`, `zh`. It doesn't choose which mentions are grouped; `language` does | `auto` |
| `summaryLength` | `shorter` or `longer`. A summary can come out a little longer | `shorter` |

**Filters:** the mention filters of `/v2/mentions`, with the same values and defaults (see `endpoints.md`): `channels`, `categories`, `contentType`, `sentiment`, `emotion`, `country`, `language`, `relevance` (default `normal`), `startDate`, `endDate` (default the last 7 days), `trackers` (default `brandmonitoring`) and `trackerGroups`. `preset`, `fields` and `mention_ids` are not accepted.

```bash
curl -X POST "https://api.mentionlytics.com/v2/mentions/clustering?startDate=20261101&endDate=20261124&trackers=brandmonitoring&grouping=balanced&summaryLanguage=en" \
  -H "Authorization: Bearer $MENTIONLYTICS_API_TOKEN"
```

**Expected response (202):**

```json
{
  "uuid": "3f0c9a52-7d1e-4b8a-9c36-5e2f1a7b8d40",
  "status": "pending",
  "created_at": "2026-11-24T10:00:00.000Z",
  "timeout_at": "2026-11-24T10:30:00.000Z"
}
```

A clustering makes up to **100 topics**. A mention that isn't close enough to others belongs to no topic, so the topics need not add up to every matching mention.

<a name="get"></a>
## GET /v2/mentions/clustering/{uuid}

- `{uuid}` is the `uuid` the `POST` returned. One that isn't a UUID answers `400`.
- `fields` *(string)*: comma-separated fields of each topic, all by default. Dotted names select nested fields: `description,total.mentions,tracker_totals`.

```bash
curl "https://api.mentionlytics.com/v2/mentions/clustering/3f0c9a52-7d1e-4b8a-9c36-5e2f1a7b8d40" \
  -H "Authorization: Bearer $MENTIONLYTICS_API_TOKEN"
```

**Expected response (200)**, by `status`:

| `status` | Body |
| :--- | :--- |
| `pending` | `{uuid, status, created_at, timeout_at}`, as the `POST` answered. Ask again in 10 to 15 seconds |
| `completed` | `{uuid, status, created_at, completed_at, clusters: [Topic]}`. `clusters` is ordered largest first, and is empty when no mentions are close enough to make a topic, or none match the filters |
| `failed` | `{uuid, status, created_at, error, message}`. `error` is `clustering_failed` (it couldn't be completed) or `clustering_timeout` (it didn't finish within 30 minutes). Start a new one |

All times are UTC.

```json
{
  "uuid": "3f0c9a52-7d1e-4b8a-9c36-5e2f1a7b8d40",
  "status": "completed",
  "created_at": "2026-11-24T10:00:00.000Z",
  "completed_at": "2026-11-24T10:02:41.000Z",
  "clusters": [
    {
      "description": "Customers welcome the new loyalty program, and several ask when it reaches other countries.",
      "mention_ids": [123456, 123457, 123458],
      "total": {
        "mentions": 45, "reach": 125000, "engagement": 5600,
        "positive_mentions": 30, "negative_mentions": 5, "neutral_mentions": 10,
        "web_mentions": 15, "twitter_mentions": 12, "retweet_mentions": 8,
        "facebook_mentions": 5, "youtube_mentions": 2, "instagram_mentions": 3, "others_mentions": 0
      },
      "tracker_totals": [
        { "id": 101, "name": "My Brand", "type": "trackerGroup", "total": 45,
          "trackers": [ { "id": 201, "name": "Brand Name Mentions", "type": "tracker", "total": 45 } ] }
      ]
    }
  ]
}
```

**Topic fields**

| Field | Notes |
| :--- | :--- |
| `description` | AI summary of the topic. The text of one of its mentions when `summaryLanguage` is `none`, or when the summary couldn't be made |
| `mention_ids` | IDs of the topic's mentions (see below) |
| `total` | `mentions`, `reach`, `engagement`, `positive_mentions`, `negative_mentions`, `neutral_mentions`, and per channel `web_mentions`, `twitter_mentions` (retweets left out), `retweet_mentions`, `facebook_mentions`, `youtube_mentions`, `instagram_mentions`, `others_mentions` (other channels, reviews included) |
| `tracker_totals` | `[{id, name, type: "trackerGroup", total, trackers: [{id, name, type: "tracker", total}]}]`. A group the user can't see, or one deleted since the clustering was made, is left out |

<a name="mentions"></a>
## Reading the mentions of a topic

Pass a topic's `mention_ids` to `GET /v2/mentions?mention_ids=…` **together with the clustering's filters**. `mention_ids` ignores the dates, but the other filters still apply with their defaults (`relevance=normal`, `trackers=brandmonitoring`), so a clustering started with other filters returns fewer mentions if they are left out.

<a name="example"></a>
## Polling example

Uses the `MentionlyticsClient` of `auth-rate-limits.md`, which refreshes the token and waits out `429`s.

```python
import time


def run_clustering(client, params):
    resp = client.request("POST", "/v2/mentions/clustering", params=params)
    if resp.status_code == 409:
        pending = resp.json()
        if "uuid" not in pending:  # another user of the account started it
            raise RuntimeError(f"A clustering is pending until {pending['timeout_at']}")
        uuid = pending["uuid"]  # ours: poll it instead of starting another
    elif resp.status_code == 202:
        uuid = resp.json()["uuid"]
    else:
        resp.raise_for_status()
        raise RuntimeError(f"Unexpected status {resp.status_code}")

    while True:
        time.sleep(12)
        resp = client.request("GET", f"/v2/mentions/clustering/{uuid}")
        resp.raise_for_status()
        body = resp.json()
        if body["status"] == "completed":
            return body["clusters"]
        if body["status"] == "failed":
            raise RuntimeError(f"{body['error']}: {body['message']}")


clusters = run_clustering(client, {"startDate": "20261101", "endDate": "20261124", "grouping": "balanced"})
```

A clustering times out after 30 minutes, so the loop ends with `completed` or `failed`.

---

<a name="errors"></a>
## Error responses

| HTTP | `error` values | Notes |
| :--- | :--- | :--- |
| `400` | (validation) | `{ "errors": [{ "field": "...", "message": "..." }] }`: an unknown parameter or value, a request body on the `POST`, a `uuid` that isn't a UUID |
| `401` | `unauthorized`, `invalid_token`, `token_expired`, `invalid_token_options` | Refresh the token once, then retry |
| `403` | `topic_clustering_not_available`, `access_denied`, `account_blocked`, `apiV2_not_available`, `account_inactive` | Don't retry |
| `404` | `clustering_not_found` | `GET` only: no clustering with this UUID that this user started |
| `409` | `clustering_pending` | `POST` only: the account has a pending clustering. The body adds `timeout_at`, and `uuid` when the same user started it |
| `429` | `rate_limit_exceeded` | Read limits; see `auth-rate-limits.md` |
| `520` | `internal_error` | Retry with backoff |
