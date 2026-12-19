# x402 Pay-Per-Request API

Crypto Intelligence uses **x402** to charge for its Base wallet intelligence report on a per-request basis.

**[Open Crypto Intelligence](https://crypto-intelligence-x402.zakery585.workers.dev/)** · **[View the live API specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json)**

## What is pay-per-request access?

Instead of requiring a recurring subscription or an account plan, the wallet intelligence endpoint is priced per report request. The current price is **0.05 USDC on Base**.

The paid endpoint is:

`GET /api/wallet-intelligence`

It requires an `address` query parameter and optionally accepts `fromBlock` and `toBlock`.

## Payment details

| Item | Current configuration |
| --- | --- |
| Protocol | x402 |
| Network | Base |
| CAIP-2 network identifier | `eip155:8453` |
| Price | 0.05 USDC per report |
| Endpoint | `GET /api/wallet-intelligence` |

Consult the live [OpenAPI specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json) for the current payment requirements and response schema.

## How to get started

1. Confirm that your application or agent can use an x402-compatible payment flow.
2. Read the live API specification to understand the endpoint's required parameters and payment response.
3. Request a wallet report using the required `address` parameter.
4. Complete the payment flow described by the API and process the returned report.

Do not assume that a normal unauthenticated HTTP request will return a paid report. Follow the payment instructions returned by the live service and its current specification.

## Why this model is useful

Per-request pricing can be useful when API usage is intermittent, automated, or tied to a specific task. An application can request a report when it needs one rather than committing to a recurring subscription.

Potential use cases include:

- Agent workflows that retrieve wallet context on demand
- Developer tools that enrich a user-submitted address
- Research scripts that request individual reports
- Applications that want usage-based access

## Network scope

The paid wallet intelligence endpoint currently supports Base. The free Ethereum recipient checker is a separate feature and is not an Ethereum version of the paid report API.

## Related pages

- [Base Wallet Intelligence API](base-wallet-intelligence.md)
- [Free Ethereum Wallet Checker](ethereum-wallet-checker.md)
- [Crypto Intelligence home](https://crypto-intelligence-x402.zakery585.workers.dev/)
