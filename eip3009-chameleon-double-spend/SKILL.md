---
name: eip3009-chameleon-double-spend
description: Prevent EIP-3009 transferWithAuthorization double-spend on x402 retries (HTTP 202/502/503/504) and bind sha256(M4CALL01) directly into the 32-byte EIP-3009 nonce via Chameleon Mode 1.
---

# EIP-3009 Nonce Replay Protection & Chameleon Mode 1 (@qedfy/guard/chameleon)

1. Signed once, never twice: after signing an EIP-3009 PAYMENT-SIGNATURE, on HTTP 202, 502, 503, 504, or network timeout, retry the exact same PAYMENT-SIGNATURE header and request body before validBefore without generating a new nonce. For legacy x402-fetch v1, set maxValue >= 250000n.
2. Chameleon Mode 1: embed the sha256 of the 332-byte M4CALL01 ALLOW receipt directly inside the 32-byte EIP-3009 authorization nonce so Base USDC receivers can verify pre-execution clearance offline at $0 cost.

~~~ts
import { buildChameleonEip3009 } from '@qedfy/guard/chameleon';

const envelope = buildChameleonEip3009({
  receipt: receiptBase64OrBytes,
  from: agentWallet,
  to: recipientAddress,
  valueAtoms: 1_500_000,
  validBefore: Math.floor(Date.now() / 1000) + 600,
});
// envelope.typed_data.message.nonce === '0x' + envelope.receipt_sha256 (standard Base USDC v2 EIP-712)
~~~
