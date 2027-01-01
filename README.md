# QEDFY Agent Skills (POST https://api.qedfy.com/v1/call)

Machine-readable skills for Cursor, Claude Code, Codex, Windsurf, and MCP agents integrating QEDFY pre-execution verification (332-byte M4CALL01, Intel TDX Ed25519 ad284d1b606fcef165989ade94f4ad4c62bcb0f303b9d1dec7b42fe2ec10a660, 0.25 USDC x402 on Base eip155:8453 to Safe 0x06ff39b10ac09d48f391aadec277b6e093676826).

## Skills Catalog
- [qedfy-preexecution-check](./qedfy-preexecution-check) — Core x402 pre-execution verification workflow and offline Ed25519 receipt validation.
- [erc4337-paymaster-revert-shield](./erc4337-paymaster-revert-shield/SKILL.md) — Stop ERC-4337 UserOperationRevertReason gas-drain loops with @qedfy/guard@0.1.9 and qedfy-rpc-shield.
- [eip3009-chameleon-double-spend](./eip3009-chameleon-double-spend/SKILL.md) — EIP-3009 retry idempotency (Signed once, never twice) and Chameleon Mode 1 (nonce = sha256(M4CALL01)).
- [solana-token2022-ows-memo-guard](./solana-token2022-ows-memo-guard/SKILL.md) — Open Wallet Standard (qedfy-ows-policy) filter for Solana Token-2022 (PermanentDelegate block) + Solana Memo beacon.
- [swarm-512-litellm-envoy-gate](./swarm-512-litellm-envoy-gate/SKILL.md) — Batch up to 512 swarm ops in one 0.25 USDC ledger_conservation call + Envoy ext_authz and LiteLLM budget hooks.
- [http428-turnstile-self-pay](./http428-turnstile-self-pay/SKILL.md) — Free ($0) receiver-side HTTP 428 Turnstile (@qedfy/verify) with QEDFY-RECOVERY-v1 caller self-pay loop.

Bootstrap local IDE rules in any repository:
~~~bash
npx -p @qedfy/guard@0.1.9 qedfy-init-rules --write
~~~
