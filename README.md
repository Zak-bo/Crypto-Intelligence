# Crypto Intelligence

On-chain wallet intelligence for Base and Ethereum.

Crypto Intelligence provides lightweight wallet-recipient checks and a pay-per-request wallet intelligence API for developers, AI agents, and on-chain research workflows.

**[Open Crypto Intelligence](https://crypto-intelligence-x402.zakery585.workers.dev/)** · **[Ethereum Wallet Checker](https://crypto-intelligence-x402.zakery585.workers.dev/ethereum-wallet-checker/)** · **[API Specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json)**

## What you can do

### Check a wallet recipient — free

Use the recipient checker to inspect an address on Base or Ethereum. The checker provides basic on-chain information, including:

- Native ETH balance on the selected network
- Whether the address has deployed contract code or appears to be an externally owned / empty address
- The block number used for the check

Start with the [Base recipient checker](https://crypto-intelligence-x402.zakery585.workers.dev/) or open the [Ethereum wallet checker](https://crypto-intelligence-x402.zakery585.workers.dev/ethereum-wallet-checker/).

**Important:** A recipient check is a limited, read-only preview. It is not a transaction simulation, audit, identity verification, or guarantee that an address or transaction is safe.

### Wallet intelligence API — $0.05 per report

The wallet intelligence API provides an on-demand report for a wallet on Base.

- **Endpoint:** `GET /api/wallet-intelligence`
- **Price:** 0.05 USDC per request
- **Payment network:** Base
- **Payment protocol:** x402
- **Required query parameter:** `address`
- **Optional query parameters:** `fromBlock`, `toBlock`

The report is designed to help developers and automated agents inspect wallet activity and token-transfer context. See the live [OpenAPI specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json) for the current request and response schema.

## API endpoints

| Endpoint | Purpose |
| --- | --- |
| `GET /api/recipient-check` | Free recipient check; Base is the default network |
| `GET /api/recipient-check?chain=ethereum&address=0x...` | Free Ethereum recipient check |
| `GET /api/wallet-intelligence?address=0x...` | Paid Base wallet intelligence report |
| `GET /health` | Service health |
| `GET /api/stats` | Public usage statistics |
| `GET /openapi.json` | OpenAPI specification |

For exact parameters, response fields, and payment requirements, use the live [API specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json).

## Documentation

- [Base Wallet Intelligence API](docs/base-wallet-intelligence.md) — paid Base wallet reports, pricing, parameters, and integration starting points.
- [Free Ethereum Wallet Checker](docs/ethereum-wallet-checker.md) — what the free checker returns and its limitations.
- [x402 Pay-Per-Request API](docs/x402-pay-per-request-api.md) — how metered USDC payments work for the wallet intelligence endpoint.

## Built for

- Developers integrating wallet intelligence into applications
- AI agents that need on-demand blockchain context
- Researchers reviewing public on-chain activity
- Teams building Base and Ethereum workflows

## Network coverage

- **Base:** Free recipient checks and paid wallet intelligence reports.
- **Ethereum:** Free recipient checks.

Ethereum recipient checking does not mean the paid wallet intelligence report is available on Ethereum.

## Important limitations

Crypto Intelligence reads publicly available blockchain data. It does not custody assets, sign transactions, or move funds. A balance or contract-code check cannot establish ownership, intent, legitimacy, or future behavior. Do your own review before sending assets or interacting with a contract.

## Try it

Visit **[crypto-intelligence-x402.zakery585.workers.dev](https://crypto-intelligence-x402.zakery585.workers.dev/)** to use the live tools and find the current integration details.
