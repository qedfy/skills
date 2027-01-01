---
name: solana-token2022-ows-memo-guard
description: Enforce Open Wallet Standard (OWS) pre-sign policy for Solana USDC and Token-2022 (blocking PermanentDelegate, TransferFee, TransferHook) and attach Solana Memo M4CALL01 beacons.
---

# Solana Token-2022 Pre-Sign OWS Policy & Memo Beacon (@qedfy/guard 0.1.9)

Block hostile Solana Token-2022 (TokenzQdBNbLqP5VEhdkAS6EPFLC1PHnBqCXEpPxuEb) mint extensions (PermanentDelegate, TransferFee, TransferHook, hidden address-lookup tables, authority swaps) before the wallet signs, while settling the 0.25 USDC M4CALL01 verification fee on Base (POST https://api.qedfy.com/v1/call).

~~~ts
import { evaluateOwsPolicy } from '@qedfy/guard/ows-policy';
import { buildSolanaMemoInstruction } from '@qedfy/guard/chameleon';

const decision = await evaluateOwsPolicy(owsPolicyContext, {
  config: { reserve: 50_000_000n, floor: 10_000_000n, trust: {}, solana: { authority: agentPubkeyBase58 } },
  precheck: async ({ requestBytes }, signal) => fetchM4Call01FromApiQedfyCom(requestBytes, signal),
});
if (!decision.allow) throw new Error('Blocked before sign: ' + decision.reason);

const memoIx = buildSolanaMemoInstruction(receiptBytes);
~~~

CLI hook (stdin -> stdout JSON, fail-closed): npx -p @qedfy/guard@0.1.9 qedfy-ows-policy
