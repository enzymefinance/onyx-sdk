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

**API caching:** these routes are cached for up to 60 seconds and send `Cache-Control: public, s-maxage=60, max-age=0`, so a CDN or other shared cache may keep the response for 60 seconds and browsers do not cache it:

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

Every request counts toward the limit, including ones answered from the cache. The 60-second routes listed above return the same response for up to 60 seconds, so polling them more than once a minute gets you nothing new and still uses up your limit. Other routes are cached for about 10 seconds.

---

## How do I poll for new activity efficiently?

Use the `since` parameter on `GET /vaults/{id}/activities` so each poll returns only what is new:

```
GET /vaults/{id}/activities?since=<id of the last activity you stored>&limit=100
# results are oldest first; while hasMore is true, repeat with &cursor=<nextCursor> (keep since)
# store the id of the last activity returned and use it as since on the next poll
```

A few tips:

- Poll activities at most once a minute. They are a history route, so faster polling mostly returns cached data.
- For financials, pass `start` and `end` to read only the range you need instead of the full history.
- An unknown `since` id returns `400 Bad Request`. If that happens, fall back to a full read and store the latest id again.
