# Base Wallet Intelligence API

Crypto Intelligence provides an on-demand wallet intelligence report for addresses on **Base**. It is designed for developers, AI agents, and research workflows that need a compact way to request public on-chain wallet context.

**[Open Crypto Intelligence](https://crypto-intelligence-x402.zakery585.workers.dev/)** · **[View API specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json)**

## What it is

The paid wallet intelligence endpoint is:

`GET /api/wallet-intelligence`

Each successful report request costs **0.05 USDC on Base** and uses the **x402** payment protocol.

The endpoint accepts:

| Parameter | Required | Description |
| --- | --- | --- |
| `address` | Yes | Wallet address to inspect |
| `fromBlock` | No | Optional starting block for the requested analysis range |
| `toBlock` | No | Optional ending block for the requested analysis range |

Use the live [OpenAPI document](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json) as the source of truth for the exact response schema, parameter validation, and payment details.

## Who it is for

- **Application developers** adding wallet context to a product or workflow.
- **AI agents** that need to request wallet data as part of a larger task.
- **On-chain researchers** looking for a repeatable, address-based analysis request.
- **Automation builders** who prefer metered, per-request access instead of a subscription.

## Pricing and network

- Price: **0.05 USDC per report**
- Network: **Base** (`eip155:8453`)
- Payment flow: **x402**

The wallet intelligence report is currently a Base product. Ethereum support for the free recipient checker is separate; it does not imply that this paid report endpoint supports Ethereum.

## Integration starting point

1. Open the [API specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json).
2. Review the endpoint's current query parameters and response schema.
3. Use an x402-compatible client or payment flow to make a paid request.
4. Handle the response according to the schema published by the live API.

This page intentionally does not duplicate a full client implementation: payment and response details can evolve, so the live OpenAPI document should be treated as authoritative.

## Related pages

- [Ethereum Wallet Checker](ethereum-wallet-checker.md)
- [x402 Pay-Per-Request API](x402-pay-per-request-api.md)
- [Crypto Intelligence home](https://crypto-intelligence-x402.zakery585.workers.dev/)

## Scope and limitations

The service analyzes publicly available blockchain data. It does not custody assets, sign transactions, or move funds. A wallet report is informational and should not be treated as proof of identity, intent, legitimacy, or future behavior, or as a guarantee about the safety of an address or transaction.
