# QEDFY agent skills

Skills for AI agents that move money.

```
npx skills add qedfy/skills
```

- [`qedfy-preexecution-check`](qedfy-preexecution-check/SKILL.md): before a treasury transaction, get a signed ALLOW/BLOCK on the numbers (x402, 0.25 USDC on Base).

Site: https://qedfy.com · One-call guide: https://qedfy.com/pay.html

## Canonical Discovery & Provenance
- Gateway: `https://api.qedfy.com/v1/call` (307 -> Intel TDX enclave; use `curl -L`)
- Manifests: `https://qedfy.com/.well-known/mcp.json` · `https://qedfy.com/.well-known/trust-proofs.json`
- JSR: `@qedfy/verify@0.1.3` (18/18, Sigstore Rekor) · `@qedfy/guard@0.1.3` (18/18, Sigstore Rekor)
