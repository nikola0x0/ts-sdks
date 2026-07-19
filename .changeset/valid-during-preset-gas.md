---
'@mysten/sui': patch
---

Attach the required `ValidDuring` expiration to address-balance sponsored transactions when a gas budget is preset, and repair an explicit `None` expiration (e.g. from bytes parsed with `Transaction.from`) when the gas payment is empty
