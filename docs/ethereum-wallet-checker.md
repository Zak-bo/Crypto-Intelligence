# Free Ethereum Wallet Checker

The Crypto Intelligence Ethereum Wallet Checker is a free, read-only tool for checking basic on-chain information about an Ethereum address.

**[Open the Ethereum Wallet Checker](https://crypto-intelligence-x402.zakery585.workers.dev/ethereum-wallet-checker/)**

## What it checks

The checker returns basic information for the submitted address, including:

- Native ETH balance
- Whether contract code is present at the address, helping distinguish a contract from an externally owned or currently empty address
- The Ethereum block number used for the check

It is intended as a quick first look at an address—not a full wallet investigation.

## How to use it

1. Open the [Ethereum Wallet Checker](https://crypto-intelligence-x402.zakery585.workers.dev/ethereum-wallet-checker/).
2. Enter the Ethereum address you want to inspect.
3. Submit the check and review the returned balance, address type information, and block number.

The underlying recipient-check endpoint can also be called directly:

`GET https://crypto-intelligence-x402.zakery585.workers.dev/api/recipient-check?chain=ethereum&address=0x...`

Replace `0x...` with the address to check. For the current response fields and behavior, refer to the live [API specification](https://crypto-intelligence-x402.zakery585.workers.dev/openapi.json).

## What the result does—and does not—tell you

A balance and contract-code check can help confirm basic facts about an address on Ethereum. It cannot establish:

- Who controls the address
- Whether the address belongs to a particular person or organization
- Whether a transaction will succeed
- Whether a contract is audited or free of vulnerabilities
- Whether sending funds to the address is safe

An address with no contract code is not automatically trustworthy, and an address with contract code is not automatically malicious.

## Base and Ethereum

Crypto Intelligence currently offers free recipient checks on both Base and Ethereum. The paid wallet intelligence report is currently available for Base; the Ethereum checker is a separate, limited free tool.

- [Check a Base recipient](https://crypto-intelligence-x402.zakery585.workers.dev/)
- [Read about Base Wallet Intelligence](base-wallet-intelligence.md)

## Related pages

- [x402 Pay-Per-Request API](x402-pay-per-request-api.md)
- [Crypto Intelligence home](https://crypto-intelligence-x402.zakery585.workers.dev/)
