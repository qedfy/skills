# QEDFY agent skills

[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/qedfy/skills)

⭐ **If QEDFY is useful to you, please star this repository** — it helps other agent builders find it. Try a receipt check in your browser: https://qedfy.com/verify.html

Skills for AI agents that move money.

```
npx skills add qedfy/skills
```

- [`qedfy-preexecution-check`](qedfy-preexecution-check/SKILL.md): before a treasury transaction, get a signed ALLOW/BLOCK on the numbers (x402, 0.25 USDC on Base).

Site: https://qedfy.com · One-call guide: https://qedfy.com/pay.html

## Canonical Discovery & Provenance
- Gateway: `https://api.qedfy.com/v1/call` (proxy to the Intel TDX enclave `https://p8090.m357.opf-mainnet-rofl-35.rofl.app`). After a payment is sent, a 503 means re-send the same `PAYMENT-SIGNATURE`, never sign again.
- Manifests: `https://qedfy.com/.well-known/mcp.json` · `https://qedfy.com/.well-known/trust-proofs.json`
- npm (provenance) and JSR: `@qedfy/guard@^0.1.6` (signs the fee once) · `@qedfy/verify@^0.1.5` · PyPI: `qedfy-mcp>=0.1.10`

## Documentation

- [FAQ](docs/FAQ.md) — what QEDFY checks, price, verdicts, receipts, “signed once, never twice”
- [Troubleshooting](docs/TROUBLESHOOTING.md) — every error message and what to do
- Spec for agents: https://qedfy.com/llms-full.txt · OpenAPI: https://qedfy.com/openapi.json
