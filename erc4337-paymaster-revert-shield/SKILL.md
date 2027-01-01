---
name: erc4337-paymaster-revert-shield
description: Stop ERC-4337 UserOperationRevertReason gas drain loops on Base smart accounts, bundlers, and paymasters using @qedfy/guard 0.1.9 pre-execution netting and loopback qedfy-rpc-shield.
---

# ERC-4337 Smart Account & Paymaster Revert Loop Shield (Base 8453)

Prevent EntryPoint (0x5FF137D4b0FDCD49DcA30c7CF57E578a026d2789 / 0x0000000071727De22E5E9d8BAf0edAc6f37da032) UserOperationRevertReason loops where concurrent agents burn sponsored Paymaster gas on depleted reserves or nonce/slippage races.

## Zero-Code Loopback RPC Proxy (BASE_RPC_URL drop-in)
~~~bash
npx -p @qedfy/guard@0.1.9 qedfy-rpc-shield
# Set BASE_RPC_URL=http://127.0.0.1:8545 -> free 2-of-N read quorum ($0), blocks unguarded eth_sendRawTransaction / eth_sendBundle with HTTP 428 until X-QEDFY-Receipt (M4CALL01 ALLOW) is attached.
~~~

## Pre-UserOp Reserve Netting (0.25 USDC via POST https://api.qedfy.com/v1/call)
~~~ts
import { buildRequest, verifyReceipt } from '@qedfy/guard/shield';

const req = buildRequest('time_reserve_netting', {
  unit: 'USDC_micro',
  reserve: 100_000_000n,
  floor: 20_000_000n,
  scenarios: [[25_000_000n], [15_000_000n]],
});
// Submit req.json to POST https://api.qedfy.com/v1/call (x402 eip155:8453, 250000 atoms -> 0x06ff39b10ac09d48f391aadec277b6e093676826)
// Verify 332-byte M4CALL01 offline (<0.2ms) with Ed25519 key ad284d1b606fcef165989ade94f4ad4c62bcb0f303b9d1dec7b42fe2ec10a660; abort UserOp signing on BLOCK.
~~~
