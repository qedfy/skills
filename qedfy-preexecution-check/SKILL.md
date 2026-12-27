---
name: qedfy-preexecution-check
description: Use before an agent moves treasury funds (transfer, payout, withdrawal, Safe transaction) to get an independent signed ALLOW/BLOCK on the numbers it is about to act on — e.g. whether a reserve stays above its floor after the outflow. Pay-per-call over x402, 0.25 USDC on Base, no account or API key.
---

# QEDFY pre-execution check

QEDFY checks the numbers an agent is about to act on and returns **ALLOW** or **BLOCK** with an Ed25519 receipt signed inside a hardware enclave (Intel TDX on Oasis ROFL). One call costs 0.25 USDC on Base, paid with x402. No account, no API key.

## When to use
- Before sending funds out of a treasury or Safe: will the reserve stay above its floor in every scenario?
- Before releasing a payout: is what is owed backed by what is held?
- When a counterparty asks for proof that you checked: pass the receipt in the `X-QEDFY-Receipt` header.

Do not use it as a price oracle or to judge market risk. It checks the numbers you supply.

## Fastest path: one call before a payout
Example: the agent is about to send 90,000 USDC from a 100,000 USDC reserve that must keep 20,000. Send exactly:
```json
{"graph":{"floor":20000000000,"reserve":100000000000,"scenarios":[[90000000000]],"unit":"USDC_micro"},"kind":"time_reserve_netting"}
```
→ **BLOCK** (10,000 would remain, below the floor). With payout `30000000000` → **ALLOW**. Guide: https://qedfy.com/pay.html

Easiest, with double-pay protection built in: TypeScript `npm i @qedfy/guard` (>= 0.1.6: `qedfyPaidCall`, `withQedfyGuard`), Python / MCP `uvx qedfy-mcp` (>= 0.1.10). Both pay the enclave directly and sign the payment once.

With the MCP server (`uvx qedfy-mcp`): call `qedfy_guard_payout(reserve, floor, payout)`. It builds this request, pays automatically when the node price is within `QEDFY_MAX_PRICE_ATOMS` (default 0.25 USDC), verifies the receipt and returns `EXECUTE_IF_YOUR_POLICY_ALLOWS` or `DO_NOT_EXECUTE`. On any error it returns `DO_NOT_EXECUTE`.

## Policy templates (make the check a workflow rule)
Your operator sets one. Then the check is a required step before signing, not a separate purchase decision:
- `QEDFY_POLICY=always`: check before every treasury transfer.
- `QEDFY_POLICY=payouts_above:<atoms>`: check payouts above that amount (for example `1000000000` = 1,000 USDC).
- `QEDFY_POLICY=reserve_floor`: check when the payout would leave less than 2× the floor.

Flow: intent → required by policy → price within your limit → pay → verify receipt → execute only if your own policy and QEDFY both allow.

Before paying you know: the exact price, what is checked, what you get (ALLOW/BLOCK + 332-byte receipt), max latency about 60 s, no duplicate charge for a repeated payment, and that refusals are free. No verdict is given before payment.

## How to call (raw x402)
1. `POST https://api.qedfy.com/v1/call` with JSON, for example:
   ```json
   {"kind":"time_reserve_netting","graph":{"unit":"token_budget","reserve":100,"floor":10,"scenarios":[[20,-5,30]]}}
   ```
   Integers only (for USDC amounts use atomic units, 1 = 0.000001). No floats. Full schema: https://qedfy.com/openapi.json
2. The unpaid call returns `402` with header `PAYMENT-REQUIRED` (x402 v2, scheme `exact`, network `eip155:8453`, 250000 atoms of USDC). Nothing is charged.
3. Sign an EIP-3009 `transferWithAuthorization` for exactly that amount with your x402 client and repeat the same request with header `PAYMENT-SIGNATURE`.
4. On `202 PAYMENT_PENDING_L2`, repeat with the same `PAYMENT-SIGNATURE` after a few seconds. Never create a second payment for the same request.
   **Signed once, never twice:** after you sent a `PAYMENT-SIGNATURE`, treat `502`/`503`/`504` (including a gateway `503 ... "charged":false`) or a dropped connection as *unknown*, not as a refusal: re-send the very same header — to `https://api.qedfy.com/v1/call` or directly to the enclave `https://p8090.m357.opf-mainnet-rofl-35.rofl.app/v1/call` — for up to 90 s. A USDC nonce settles at most once, so re-sending cannot charge twice; a new signature can.
5. On `200` you get `result` (verdict) and `m4call01` (receipt, 332 bytes hex).

Before paying you may check `GET https://api.qedfy.com/v1/stats`: if `stats.halted` is `true`, the service is paused and no call is charged.

## Rules
- **ALLOW** is one verified pre-execution check, not permission. Execute only if your own policy also allows the transaction, and only with a receipt signed by node key `ad284d1b606fcef165989ade94f4ad4c62bcb0f303b9d1dec7b42fe2ec10a660`.
- On **BLOCK**, do not execute. Reduce the amount or fix the inputs and check again.
- Submit competing outflows from one reserve as one problem, not as separate checks.
- A receipt is a signed result for the supplied inputs: not authority to execute, not proof of solvency, not proof that the snapshot is true.
- Refusals **before** payment (`429`, `503`, malformed request, no `PAYMENT-SIGNATURE` sent) carry `"charged":false`. Once a payment was signed and sent, never sign a second one for that request.

## Limits
V ≤ 100, E ≤ 9900, scenarios ≤ 32, path ≤ 100, ops ≤ 512; 20 paid calls per payer per hour. Integers only, no duplicate JSON keys.

## More
- Full spec for agents: https://qedfy.com/llms-full.txt
- OpenAPI: https://qedfy.com/openapi.json
- Agent card: https://qedfy.com/.well-known/agent-card.json
- Contact: 402@qedfy.com
