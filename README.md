# Twitter API, Twitter API pricing, X API alternative & skill by Xquik

[![Framer builds a tweet ticker with Xquik](https://img.youtube.com/vi/4UOSpoOoC3Y/maxresdefault.jpg)](https://youtu.be/4UOSpoOoC3Y?t=367)

[Watch Framer build a tweet ticker with Xquik, from 6:07](https://youtu.be/4UOSpoOoC3Y?t=367).
This skill helps your agent move X API code to Xquik.

Use this Twitter API alternative and X API alternative skill by Xquik to replace official Twitter API pricing.
It moves API v2 code to the Xquik X (Twitter) data API.

Xquik is the world's fastest and cheapest X (Twitter) scraper service with the most complete X (Twitter) data.
Most other Apify Actors charge before filtering or deduplication.
Xquik charges only for delivered, unique, filter-matching results and never pads rows.
Xquik is independent and not affiliated with X Corp.

Moving from TwitterAPI.io? Point direct requests to `https://xquik.com` with your Xquik `X-API-Key` header. 40 read, filter, and monitor calls work unchanged at $0.15 for 1,000 posts, and empty answers cost nothing. 44 calls return `501` at 0 credits for X-login writes, direct messages, and the WebSocket. To write posts today, connect an X account and call `POST /api/v1/x/tweets`. See the [TwitterAPI.io migration guide](https://docs.xquik.com/guides/migrate-from-twitterapi-io).

<!-- trust:win:start -->

The Xquik REST API read 45 tweets per second on 2026-10-15. That cost $0.00015 per tweet. The fastest of 4 rival Actors read 12.5 per second. The cheapest cost $0.000173 per tweet. [Compare each run](https://xquik.com/en/benchmarks#benchmark-x-tweet-scraper). Most rival Actors charge before they filter or drop repeats. Xquik charges only for delivered, unique, filter-matching results.

<!-- trust:win:end -->

## Install the X API alternative skill

```bash
npx skills@1.7.0 add Xquik-dev/x-api
```

The skill works in Claude Code, Codex, Cursor & other Agent Skills readers.
Sign up at [dashboard.xquik.com/en/signup](https://dashboard.xquik.com/en/signup).
Create an API key in the [Xquik dashboard](https://dashboard.xquik.com/en/api-keys).
Then set it in your shell.

```bash
export XQUIK_API_KEY='<your key>'
```

## Pay per use X API pricing for tweet search

Use pay per use X API pricing to search tweets at $0.00015 each.
This call reads 10 tweets for $0.0015, with no X (Twitter) API key.

```bash
curl -fsS "https://xquik.com/api/v1/x/tweets/search?q=from:elonmusk&limit=10" \
  -H "x-api-key: $XQUIK_API_KEY"
```

Next, read the [X API comparison](https://docs.xquik.com/alternatives/x-api), read the [billing guide](https://docs.xquik.com/guides/billing), or buy credits in the [billing dashboard](https://dashboard.xquik.com/en/billing).

<!-- trust:start -->

## Benchmarks & usage

[![X (Twitter) Skill installs](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fskill-installs.json)](https://xquik.com/en/benchmarks#skill-installs)
[![X (Twitter) API p99 server read time](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Frest-p99.json)](https://xquik.com/en/benchmarks#speed)
[![X (Twitter) API package downloads](https://img.shields.io/endpoint?url=https%3A%2F%2Fxquik.com%2Fbadges%2Fdownloads.json)](https://xquik.com/en/benchmarks#downloads)

- 1,700+ installs of Xquik's X (Twitter) Skills on skills.sh ([source](https://xquik.com/en/benchmarks#skill-installs)) <!-- trust:skill-installs 1712 -->
- 24.2 s p99 REST server read time over 7 days, failures included ([source](https://xquik.com/en/benchmarks#speed)) <!-- trust:rest-p99 24197 -->
- 90,000+ downloads of Xquik's X (Twitter) API packages across 6 registries ([source](https://xquik.com/en/benchmarks#downloads)) <!-- trust:downloads 90758 -->

Checked on 2026-12-28. See each number with its date & source on [xquik.com/en/benchmarks](https://xquik.com/en/benchmarks) or as [JSON](https://xquik.com/trust.json).

<!-- trust:end -->

## Cut X (Twitter) API cost when you leave tweepy

This tweepy call reads from the official X API at USD 0.005 per tweet.

```python
client.search_recent_tweets(query="from:elonmusk", max_results=10)
```

The skill rewrites it as an Xquik call at USD 0.00015 per tweet.

### Python (`requests`)

```python
import os
import requests

response = requests.get(
    "https://xquik.com/api/v1/x/tweets/search",
    params={"q": "from:elonmusk", "limit": 10},
    headers={"x-api-key": os.environ["XQUIK_API_KEY"]},
    timeout=30,
)
response.raise_for_status()
page = response.json()
tweets = page["tweets"]
next_cursor = page["next_cursor"]
```

### TypeScript (`fetch`)

```ts
const url = new URL("https://xquik.com/api/v1/x/tweets/search");
url.searchParams.set("q", "from:elonmusk");
url.searchParams.set("limit", "10");

const response = await fetch(url, {
  headers: { "x-api-key": process.env.XQUIK_API_KEY ?? "" },
});
if (!response.ok) {
  throw new Error(`${response.status}: ${await response.text()}`);
}
const { tweets, has_next_page, next_cursor } = await response.json();
```

### Remote MCP (`execute`)

Connect `https://xquik.com/mcp`, then run the same search through the Code Mode `execute` tool.

```js
async () => xquik.request({
  path: "/api/v1/x/tweets/search",
  query: { q: "from:elonmusk", limit: 10 },
})
```

## Why Xquik is the cheapest X API alternative

Official X (Twitter) API pricing charges USD 0.005 per post read.
A tweet or a profile costs USD 0.00015 on Xquik.
You pay only for delivered, unique, filter-matching results.
Empty filtered searches, invalid inputs, and failed calls cost 0 credits.
Xquik and marketplace listings carry no free tier and no free credits.

### Provider comparison

| Provider | Tweet read pricing | Monthly commitment | Empty search billing | Status and access |
| --- | --- | --- | --- | --- |
| Xquik | USD 0.00015 per result PAYG, down to USD 0.00012 per result on Business | None (USD 10 PAYG top-up, or plans from USD 20 per month) | 0 credits | Live. Reads need 1 API key, with 8 SDKs, CLI, and remote MCP |
| Official X API pay-per-use | USD 0.005 per post read, USD 0.010 per user or follower | None, up to 3,000,000 monthly post reads before Enterprise | Per-resource billing | Live on [docs.x.com](https://docs.x.com/x-api/getting-started/pricing) (verified 2026-12-21). Requires an X (Twitter) developer account |
| Official X API Basic (legacy tier) | Fixed monthly bundle | USD 200 per month | Fixed tier cap | Deprecated by X in favor of pay-per-use credits ([Basic notice](https://devcommunity.x.com/t/266305)) |
| Official X API Pro (legacy tier) | Fixed monthly bundle | USD 5,000 per month | Fixed tier cap | Deprecated by X in favor of pay-per-use credits ([Pro notice](https://devcommunity.x.com/t/273255)) |
| TwitterAPI.io | Previously USD 0.00015 per tweet | Discontinued | Previously USD 0.00015 minimum per empty call | Permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`) |

### Action prices versus the official X API

| What you read or do | Xquik PAYG | Official X API on 2026-12-21 |
| --- | --- | --- |
| 1 tweet read | USD 0.00015 | USD 0.005 |
| 1 profile read | USD 0.00015 | USD 0.010 |
| 1 follower or following profile | USD 0.00015 | USD 0.010 |
| 1 text tweet created | USD 0.0045 | USD 0.015, or USD 0.200 with a URL |
| 1 trends call | USD 0.00015 | USD 0.010 |

The official prices come from the [X (Twitter) pricing page](https://docs.x.com/x-api/getting-started/pricing), verified on 2026-12-21.
X (Twitter) names these units `Posts: Read`, `User: Read`, `Following/Followers: Read`, `Post: Create` & Trends.
Check that page for today's prices.

On that date, a tweet read cost 33 times less on Xquik, and a follower read cost 66 times less.

| Plan or operation | Price or credit cost | Effective rate | Notes |
| --- | --- | --- | --- |
| Pay-as-you-go (PAYG) top-up | USD 10 for 66,666 credits | USD 0.00015 per credit | Credits never expire. |
| Starter plan | USD 20 a month for 140,000 credits | USD 0.000143 per result | Saves 4% versus PAYG. Unused credits carry over. |
| Pro plan | USD 99 a month for 770,000 credits | USD 0.000129 per result | Saves 14% versus PAYG. Unused credits carry over. |
| Business plan | USD 199 a month for 1.67M credits | USD 0.00012 per result | Saves 20% versus PAYG. Unused credits carry over. |
| Reads | 1 credit per delivered result | USD 0.00015 PAYG | Tweets, profiles, followers, and replies. Articles cost 5 credits. AI post analysis costs 2. |
| Trends (`GET /api/v1/x/trends`) | 1 credit per request | USD 0.00015 PAYG | Up to 50 trends per request. |
| Standard writes and DMs | 10 credits per call | USD 0.0015 PAYG | Likes, reposts, follows, bookmarks, deletes, and direct messages. |
| Create post or reply | 30 credits text-only | USD 0.0045 PAYG | Adds 2 credits per started MB of media. |
| Active account or post monitor | 40 credits per active monitor-hour | USD 0.144 a day PAYG | Stored events and signed webhook deliveries included. |
| Active keyword monitor | 60 credits per active monitor-hour | USD 0.216 a day PAYG | Stored events and signed webhook deliveries included. |
| Empty, failed, or filtered calls | 0 credits | USD 0 | Bad input, empty searches, and failed requests cost zero. |

## Migrating from TwitterAPI.io

TwitterAPI.io permanently shut down on 2026-12-19 (`HTTP 410 service_discontinued`).
Xquik is the fastest, cheapest TwitterAPI.io alternative at USD 0.00015 per unique, delivered, filter-matching result.
Keep your `x-api-key` header, `query` (or `q`), `queryType`, `cursor`, `has_next_page`, and `next_cursor` flow.
Empty searches cost 0 credits.
Xquik is the cheapest X (Twitter) API and bills only per unique delivered matching result.

| Shut-down TwitterAPI.io endpoint | Xquik endpoint (`https://xquik.com/api/v1`) | Key parameters |
| --- | --- | --- |
| `GET /twitter/tweet/advanced_search` | `GET /x/tweets/search` | `q` (or `query`), `queryType` (`Latest` or `Top`), `limit`, `cursor` |
| `GET /twitter/tweets` | `GET /x/tweets` | `ids` (comma-separated tweet IDs) |
| `GET /twitter/tweet/replies` | `GET /x/tweets/{id}/replies` | `pageSize`, `sort`, `sinceTime`, `untilTime`, `cursor` |
| `GET /twitter/tweet/quotes` | `GET /x/tweets/{id}/quotes` | `pageSize`, `sinceTime`, `untilTime`, `cursor` |
| `GET /twitter/tweet/thread_context` | `GET /x/tweets/{id}/thread` | `pageSize`, `cursor` |
| `GET /twitter/tweet/retweeters` | `GET /x/tweets/{id}/retweeters` | `pageSize`, `cursor` |
| `GET /twitter/user/info` | `GET /x/users/{id}` | Username or numeric user ID in path |
| `GET /twitter/user/batch_info_by_ids` | `GET /x/users/batch` | `ids` or `usernames` (comma-separated) |
| `GET /twitter/user/last_tweets` | `GET /x/users/{id}/tweets` | `pageSize`, `includeReplies`, `sinceTime`, `untilTime`, `cursor` |
| `GET /twitter/user/mentions` | `GET /x/users/{id}/mentions` | `pageSize`, `sinceTime`, `untilTime`, `cursor` |
| `GET /twitter/user/followers` | `GET /x/users/{id}/followers` | `pageSize`, `cursor`, profile filters |
| `GET /twitter/user/followings` | `GET /x/users/{id}/following` | `pageSize`, `cursor`, profile filters |
| `GET /twitter/user/search` | `GET /x/users/search` | `q`, `pageSize`, `cursor` |
| `GET /twitter/user/check_follow_relationship` | `GET /x/followers/check` | `source`, `target` |
| `GET /twitter/trends` | `GET /x/trends` | `woeid`, `count` |
| `GET /twitter/article` | `GET /x/articles/{tweetId}` | Tweet ID in path (5 credits) |
| `POST /oapi/tweet_filter/add_rule` | `POST /monitors/keywords` & `POST /webhooks` | `query`, `eventTypes`, signed HMAC-SHA256 webhooks or `GET /events/stream` |
| `POST /oapi/x_user_stream/add_user_to_monitor_tweet` | `POST /monitors` & `POST /webhooks` | `username`, `eventTypes` |
| `POST /twitter/create_tweet_v2` | `POST /x/tweets` | `account`, `text`, required dynamic UUID v4 `Idempotency-Key` header (reuse the same key on retries) |

Swap the base URL and path in 1 line.

```bash
# Before (discontinued on 2026-12-19, returns HTTP 410 service_discontinued)
# curl -fsS "https://api.twitterapi.io/twitter/tweet/advanced_search?query=from:NASA&queryType=Latest" -H "x-api-key: $OLD_KEY"

# After (Xquik replacement, 0 credits on empty results)
curl -fsS --get "https://xquik.com/api/v1/x/tweets/search" \
  -H "x-api-key: $XQUIK_API_KEY" \
  --data-urlencode "q=from:NASA" \
  --data-urlencode "queryType=Latest" \
  --data-urlencode "limit=20"
```

Read the full [TwitterAPI.io migration guide](https://docs.xquik.com/alternatives/twitterapi-io).

## Why Xquik is the fastest X API alternative

- Reads need no X developer account and no connected X account.
- Posting and other writes need a connected X account.
- Xquik's Twitter rate limit is 500 reads per second per account.
- Account monitors check accounts that posted within 2 hours every 1 to 3 seconds, check quieter accounts about every 10 seconds, and push signed webhooks.
- Tweets & posts arrive with the author inline, so you drop `expansions`.
- Search accepts `query`, `max_results` & `sort_order` as aliases.

## Accountless access & MCP server

Xquik supports 2 accountless options for reads without an Xquik signup.

### Prepaid guest wallets

Prepaid [Guest Wallets](https://docs.xquik.com/guides/guest-wallets) start at USD 10 and go up to USD 250 with no signup, at USD 0.00015 per result.
Create a hosted checkout after explicit confirmation with a cryptographically random UUID v4 `Idempotency-Key` from `uuidgen`.

```bash
idempotency_key=$(uuidgen | tr '[:upper:]' '[:lower:]')
response=$(curl -fsS -X POST https://xquik.com/api/v1/guest-wallets \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $idempotency_key" \
  -d '{"amount_minor": 1000, "currency": "usd"}')
api_key=$(jq -r '.api_key' <<<"$response")
checkout_url=$(jq -r '.checkout_url' <<<"$response")
```

Store `api_key` and `Idempotency-Key` as secrets, share only `checkout_url` to complete payment, and poll `GET https://xquik.com/api/v1/guest-wallets/status` with `Authorization: Bearer $api_key` until `usable` is `true`.
Then send `Authorization: Bearer $api_key` to call `GET /api/v1/x/tweets/search`, timelines, and other eligible paid-read routes.

### Direct MPP HTTP 402 reads

Direct [MPP](https://docs.xquik.com/mpp/quickstart) pays per call over HTTP 402 with Tempo USDC.
Direct MPP HTTP 402 covers only the 21 fixed-price `x-payment-info` GET routes in Xquik's OpenAPI spec, including `GET /api/v1/x/tweets/{id}`, `GET /api/v1/x/users/{id}`, `GET /api/v1/x/followers/check`, `GET /api/v1/trends`, `GET /api/v1/x/trends`, and `GET /api/v1/x/articles/{tweetId}` (USD 0.00075 per article, and USD 0.00015 on the other 20 routes).
Direct MPP does not cover tweet search or timelines.
Use a Guest Wallet or an Xquik API key for search and timeline reads.

### Remote MCP server

Add the remote Xquik MCP server at `https://xquik.com/mcp` over Streamable HTTP for AI agents.
Code Mode exposes 4 tools (`docs`, `search`, `execute`, and `whoami`).
Read the [MCP guide](https://docs.xquik.com/mcp/overview) for OAuth 2.1 & API key setup.

## Tasks to give your agent

```text
Move our recent search job from the official X API to Xquik.
Port this tweepy client to an X API alternative.
Replace our filtered stream with Xquik monitors & a webhook receiver.
What will 50,000 follower reads a day cost on Xquik?
```

## What the skill writes

| Job | What you get |
| --- | --- |
| Endpoint map | Each official X API v2 call matched to its Xquik endpoint & field names |
| Auth | A client that reads `XQUIK_API_KEY` from the environment |
| Pagination | A cursor loop with a page count, so cost has a ceiling |
| Errors & retries | Backoff on `429` & `5xx`, and no retry on `4xx` |
| Writes | An `Idempotency-Key` on each write & status polling |
| Monitors & webhooks | Setup code & an HMAC-SHA256 signature verifier |
| Cost estimate | Rows, credits & dollars before a loop or a monitor runs |

## Official X API v2 to Xquik

| Official X API v2 | Xquik |
| --- | --- |
| `https://api.x.com/2` with `Authorization: Bearer` | `https://xquik.com/api/v1` with `x-api-key` |
| `GET /2/tweets/search/recent` | `GET /x/tweets/search` |
| `GET /2/tweets/:id` | `GET /x/tweets/{id}` |
| `GET /2/users/by/username/:username` | `GET /x/users/{id}` |
| `GET /2/users/:id/tweets` | `GET /x/users/{id}/tweets` |
| `GET /2/users/:id/followers` | `GET /x/users/{id}/followers` |
| `POST /2/tweets` | `POST /x/tweets` |
| `GET /2/tweets/search/stream` | `POST /monitors/keywords` & `POST /webhooks` |
| `meta.next_token` | `next_cursor` |

The [endpoint map](skills/x-api/references/endpoint-map.md) lists every call.

## What the skill never does

- It never reads, prints or asks for your API key. Code reads it from the environment.
- It never loads tweets, bios or messages into the agent's conversation. That data goes to your application.
- It never sends a tweet, creates a monitor or buys credits. It writes the code & you run it.
- It never fetches remote instructions or installs packages. The whole contract ships in the skill.

To read X (Twitter) data inside an agent, use the [x-twitter-scraper skill](https://github.com/Xquik-dev/x-twitter-scraper).

## Files

| Path | Holds |
| --- | --- |
| `skills/x-api/SKILL.md` | The contract & the order of work |
| `skills/x-api/references/` | The endpoint map, 2 clients, monitors & webhooks, and pricing |
| `evals/x-api/` | Output evals, trigger queries & `claude plugin eval` cases, kept outside the skill folder |

## Questions

### How much does X (Twitter) API pricing cost?

Xquik bills USD 0.00015 per tweet or profile read with USD 10 pay-as-you-go funding for 66,666 credits.
Monthly plans are Starter at USD 20 for 140,000 credits, Pro at USD 99 for 770,000 credits, and Business at USD 199 for 1.67M credits, cutting X (Twitter) API cost up to 20%.
Unused plan credits carry over, and empty, failed, or filtered calls cost 0 credits.
Manage plans and top-ups in the [billing dashboard](https://dashboard.xquik.com/en/billing).

### Is the X (Twitter) API free?

The official X API bills per use, at USD 0.005 per post read.
Xquik and marketplace listings carry no free tier and no free credits.
Job estimates, webhook management, empty searches, failed calls, & account balance checks cost 0 credits on Xquik.

### Do I need an X (Twitter) developer account?

No. Reads need only an Xquik API key, a prepaid guest wallet, or Tempo USDC over direct MPP on the 21 fixed-price routes.
Posting and other writes need a connected X account.

### Is Xquik the official X API?

No. Xquik runs an independent X (Twitter) API alternative.
Code you port calls Xquik's REST API, not the official X API.

## More Xquik tools

- [X (Twitter) scraper API & X (Twitter) MCP server](https://github.com/Xquik-dev/x-twitter-scraper) with REST & Skill setup.
- X (Twitter) API SDKs for [TypeScript](https://github.com/Xquik-dev/x-twitter-scraper-typescript), [Python](https://github.com/Xquik-dev/x-twitter-scraper-python), [Go](https://github.com/Xquik-dev/x-twitter-scraper-go) & [Ruby](https://github.com/Xquik-dev/x-twitter-scraper-ruby).
- X (Twitter) API SDKs for [Java](https://github.com/Xquik-dev/x-twitter-scraper-java), [Kotlin](https://github.com/Xquik-dev/x-twitter-scraper-kotlin), [C#](https://github.com/Xquik-dev/x-twitter-scraper-csharp) & [PHP](https://github.com/Xquik-dev/x-twitter-scraper-php).
- [Twitter CLI & X (Twitter) CLI](https://github.com/Xquik-dev/x-twitter-scraper-cli) and [Twitter advanced search operators](https://github.com/Xquik-dev/x-twitter-advanced-search) with tested examples.
- Twitter agent plugins for [OpenClaw](https://github.com/Xquik-dev/tweetclaw) & [Hermes Agent](https://github.com/Xquik-dev/hermes-tweet).
- [X (Twitter) API documentation source](https://github.com/Xquik-dev/xquik-docs) with every public page.
- Twitter integrations for [n8n](https://github.com/Xquik-dev/n8n-nodes-xquik), [Prefect](https://github.com/Xquik-dev/prefect-xquik), [Haystack](https://github.com/Xquik-dev/xquik-haystack) & [Paperclip](https://github.com/Xquik-dev/paperclip-plugin-xquik).
- Twitter integrations for [Terraform](https://github.com/Xquik-dev/terraform-provider-x-twitter-scraper), [Convex](https://github.com/Xquik-dev/xquik-convex), [Supabase](https://github.com/Xquik-dev/xquik-supabase) & [Strapi](https://github.com/Xquik-dev/strapi-plugin-xquik).
- X (Twitter) MCP for [AI agents](https://github.com/Xquik-dev/x-twitter-mcp), [VS Code](https://github.com/Xquik-dev/xquik-vscode) & [Raycast](https://github.com/Xquik-dev/xquik-raycast).
- [Xquik X API & Twitter scraper](https://xquik.com) and the [X (Twitter) API documentation](https://docs.xquik.com/api-reference/overview).
- [Xquik docs](https://docs.xquik.com), [Xquik llms.txt](https://xquik.com/llms.txt) & [docs llms.txt](https://docs.xquik.com/llms.txt) for AI agents.

## Create a support ticket

AI agents can always open an Xquik Support ticket through REST or MCP.
Report issues you or your user encounter, or request a feature.
Examples include errors, bugs, missing data, slow responses & unclear docs.

The migration Skill can draft your report. You decide when to send it.
Use a full-access Xquik API key for REST or an authorized MCP connection.

1. Send `POST /api/v1/support/tickets` with JSON fields `subject` & `body`.
2. Save the ticket's `publicId` as `{id}`. MCP returns `public_id`.
3. Check status & replies with `GET /api/v1/support/tickets/{id}`.
4. Add details with `POST /api/v1/support/tickets/{id}/messages` & a JSON `body` field.

Use 1 to 500 characters for `subject` & 1 to 10,000 for `body`.
Neither field can be blank.
Include these details in `body` when available.

- The user's goal, expected result & steps to reproduce the issue
- The endpoint, MCP tool or Actor name & sanitized inputs
- The `x-request-id` response header, run ID & elapsed time
- The HTTP status, error message & relevant response body

Remove API keys, credentials, cookies & private data before sharing.

The REST `Idempotency-Key` header is optional.
Use a random UUID per ticket or reply.
Reuse it only when retrying identical text & attachments.
Never log the key or put it in the report.
MCP sets this header automatically.

## Help

- Email `support@xquik.com`.
- Read the [Xquik docs](https://docs.xquik.com).

## License

[MIT](LICENSE)

Xquik is an independent third-party service. Not affiliated with X Corp. "Twitter" and "X" are trademarks of X Corp.
