# DoraHacks Build 表单填写材料（InvoiceRail / QDay）

**Name**: InvoiceRail

**Tagline（≤160 字）**: Stablecoin invoicing on QDay Aevum: issue in tUSD8, settle in parts, withdraw whenever, cancel what expires. No owner, no fees, no proxy — 13 tests.

**Demo video**: https://github.com/jdz-green/invoicerail/releases/download/v0.1.0/qday-demo.mp4

**Links**:
- GitHub: https://github.com/jdz-green/invoicerail
- Page: 部署后填（`ui/index.html` 可直接打开）
- Video: https://youtu.be/<待上传>

**Description（markdown）**:

## What it is

One end-to-end stablecoin payment flow on QDay Aevum: a merchant issues an invoice in tUSD8, a payer settles it in full or in parts, overpayment is rejected rather than refunded, the merchant withdraws at any time, and every state change emits an event a bookkeeper can reconcile without indexing raw transfers.

## Why it fits

Invoicing is the first thing a freelancer or small merchant needs on a new chain. The contract is small enough to audit in one sitting (under 200 lines) while still handling the cases that break naive implementations: partial payments, overpayment, expiry, cancellation, reentrancy on withdrawal, and tokens with unusual return semantics.

## What is verified

| item | evidence |
|---|---|
| 13 Foundry tests | `forge test` — happy path, partial, overpay, expiry, cancel, permissions, no-return token, unknown invoice, zero amount, duplicate id, full lifecycle |
| Deploy + full lifecycle against live chain state | `forge script script/Deploy.s.sol --fork-url https://rpc-test.qday.info` |
| Transfer integrity | checked by **balance delta**, so a fee-on-transfer token cannot make the books lie |
| A page that works | `ui/index.html` reads any deployment and settles through a browser wallet; verified against an anvil fork with a real invoice; QDay RPC allows browser CORS |
| Network facts | chain id 44005; tUSD8 `0x456569838f1d43009A91ebA4263147Afd7233483` (1496 bytes of code) |

## What is not done

The Aevum faucet requires the claiming address to hold ETH, USDT or USDC on Ethereum mainnet, so the testnet deployment is pending a small mainnet holding. Everything up to the broadcast is prepared and simulated; this is stated plainly rather than claiming a deployment that does not exist.

## Deploy

```console
$ PRIVATE_KEY=0x... forge script script/Deploy.s.sol \
    --rpc-url https://rpc-test.qday.info --broadcast
```

**Tags**: Stablecoin, Payments, DeFi
