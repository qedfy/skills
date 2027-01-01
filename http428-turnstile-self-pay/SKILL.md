---
name: http428-turnstile-self-pay
description: Protect receiving APIs, pools, and escrow endpoints at $0 cost with @qedfy/verify HTTP 428 Precondition Required (QEDFY-RECOVERY-v1) so incoming callers self-pay the 0.25 USDC check.
---

# Receiver-Side HTTP 428 Turnstile (@qedfy/verify + QEDFY-RECOVERY-v1, $0 Cost)

Shift verification costs to external callers: your server verifies the 332-byte M4CALL01 ALLOW receipt offline in under 0.2 ms for $0, returning HTTP 428 Precondition Required with a QEDFY-RECOVERY-v1 challenge built from receiver-owned reserve/floor state.

~~~ts
import { Turnstile } from '@qedfy/verify/turnstile';

const turnstile = new Turnstile({
  getExpectedState: async () => ({
    domain: 'time_reserve_netting',
    unit: 'USDC_micro',
    reserve: 250_000_000n,
    floor: 50_000_000n,
  }),
});
~~~
