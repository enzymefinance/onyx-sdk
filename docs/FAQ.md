# FAQ

Common questions about the Enzyme Onyx SDK and API.

---

## When should I use SDK vs API?

| Aspect              | API                                    | SDK                                  |
| ------------------- | -------------------------------------- | ------------------------------------ |
| **Read Data**       | Indexed, cached, fast (see below)      | Direct RPC, real-time but slower     |
| **Write Data**      | Not supported                          | Full transaction support             |
| **Historical Data** | Time-series financials, past deposits  | Current state only                   |
| **Rate Limits**     | 200 requests per minute per IP         | RPC provider limits                  |
| **Authentication**  | None required                          | Wallet signature for writes          |
| **Use Case**        | Dashboards, analytics, read-heavy apps | Deposits, redemptions, admin actions |
| **Dependencies**    | None (REST/fetch)                      | viem, wallet provider, RPC           |
| **Offline Support** | Can cache responses                    | Requires live RPC                    |

**API caching:** the routes below are cached on the server for up to 60 seconds and send `Cache-Control: public, s-maxage=60, max-age=0`. Browsers do not reuse them without asking the server again. If you put a CDN or other shared cache in front, it may keep a response for another 60 seconds, so data can be up to about 2 minutes old.

- `GET /vaults/{id}/activities`
- `GET /vaults/{id}/financials`
- `GET /vaults/{id}/deposits`
- `GET /vaults/{id}/configuration`
- `GET /vaults/{id}/moved-assets`
- `GET /vaults/{id}/components/fee-handler/{address}/fee-settlements`
- `GET /vaults/{id}/components/fee-handler/{address}/fee-claims`
- `GET /vaults/{id}/components/sync-deposit-handlers/{address}/deposits`
- `GET /vaults/{id}/components/sync-redeem-handlers/{address}/redeems`

All other routes, including `GET /vaults/{id}/deposits/{wallet}`, are cached for about 10 seconds.

**Recommendation:** Use a hybrid approach:

- **API** for reading vault data (metrics, deposits, history) - it's faster and doesn't count against RPC limits
- **SDK** for user transactions (deposits, redemptions, approvals) - required for blockchain writes

**Example Architecture:**

```
Your App
├── Display vault list → API (GET /vault-collections/{id})
├── Show vault metrics → API (GET /vaults/{id})
├── Show user balance → API (GET /vaults/{id}/deposits/{wallet})
├── Request deposit → SDK (Components.ERC7540LikeDepositQueue.requestDeposit)
└── Approve tokens → SDK (Asset.approve)
```

---

## What networks are supported?

The API serves these networks:

| Network         | Chain ID |
| --------------- | -------- |
| Ethereum        | 1        |
| Arbitrum One    | 42161    |
| Base            | 8453     |
| Plume           | 98866    |
| BNB Smart Chain | 56       |
| Avalanche       | 43114    |
| MegaETH         | 4326     |
| Sepolia         | 11155111 |

Sepolia is a testnet. Only the networks in this table are supported, even if `GET /chains` returns others.

The SDK can only build transactions on networks that have a contract release in `@enzymefinance/onyx-environment`. Being in its `Network` enum is not enough: check the `NetworkWithRelease` type, which lists the networks `getEnvironment` accepts.

---

## Do I need an API key?

**No.** The Onyx Public API requires no authentication. You can start making requests immediately at `https://api.onyx.enzyme.finance`, the production API. Always use this host.

---

## What's the rate limit?

Each IP address can make up to 200 requests per minute. Above that, the API answers with `429 Too Many Requests` and a `Retry-After` header that tells you how many seconds to wait. Back off for at least that long, then retry.

Every request counts toward the limit, including ones answered from the cache. The 60-second routes listed above return the same response for up to 60 seconds, so polling them more than once a minute gets you nothing new and still uses up your limit.

---

## How do I poll for new activity efficiently?

Use the `since` parameter on `GET /vaults/{id}/activities` so each poll returns only what is new:

1. **First run:** call `GET https://api.onyx.enzyme.finance/vaults/{id}/activities?order=ASC&limit=1` to get the vault's oldest activity, and store `activities[0].id`. If `activities` is empty, the vault has no activity yet: store nothing and repeat this step on the next poll.
2. **Each poll:** call `GET https://api.onyx.enzyme.finance/vaults/{id}/activities?since=<stored id>&limit=100`. Results are oldest first. While `hasMore` is true, call again with `&cursor=<nextCursor>` added, keeping `since`.
3. **After the last page:** store the `id` of the last item in the last page's `activities`. If the poll returned no activities, keep the id you already have.

Only use ids from step 1 or from `since` reads as the next `since`. An id from a normal read (without `since`) can be in a second that is still being indexed, and using it can skip activity for good.

`since` reads only return activity older than the second of the newest fully indexed block, so they run about a second behind the chain. Several blocks can share a second, and this keeps a late block from being skipped. Anything newer shows up on the next poll.

A few tips:

- Poll activities at most once a minute (see the rate limit section above).
- For financials, pass `start` and `end` (Unix timestamps in seconds) to read only the range you need instead of the full history.
- `since` returns `400 Bad Request` if the id is empty or malformed, is not an activity of this vault, or if you also pass `order=DESC`.
- If an id that a `since` read returned earlier now gets a `400`, a chain reorg dropped it. Keep the ids from a few earlier polls, start again from an older one, and skip activities you already have. If none of them work, go back to step 1.
