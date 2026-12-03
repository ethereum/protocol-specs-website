---
title: "The EF Specs team's stance on a PQAI Hegotá"
date: 2026-12-03
authors: [justin, mario, danceratopz]
description: "We share our stance on the minimum fork scope for PQAI protection in the execution and consensus layers."
---

The Specs team at the Ethereum Foundation (EF) fully supports accelerating the PQAI efforts.

We share our preferences for each layer on what Heze (CL) and Bogotá (EL), the forks after Glamsterdam, should look like to accomplish this.

## Execution layer

We must start the PQAI migration process as soon as possible so the community has enough time to migrate. Therefore, we support the following spec changes as a minimal Bogotá transition that allows users to migrate their accounts to PQAI safety.

### Keep list

- [EIP-8141](https://eips.ethereum.org/EIPS/eip-8141), Frame Transaction: It's the cornerstone for enabling PQ on L1. We support making the following changes to the EIP, some of which already have an EIP change proposal:
    - [PROOF frame support in EIP-8141](https://github.com/ethereum/EIPs/pull/12714): It allows simplified aggregation in the future, and it's what we have already spec'd and planned for Bogotá devnet-3.
    - Envelope changes from [EIP-8250](https://eips.ethereum.org/EIPS/eip-8250) minus its functionality: It future-proofs the frame transaction format so this functionality can be added later, with minimal testing required now.
    - The segregated witnesses idea from https://github.com/kevaundray/EIPs/pull/7: Allows modularity and future-proofs the transaction type for easier aggregation in a follow-up fork.
- [EIP-8298](https://eips.ethereum.org/EIPS/eip-8298), SETCODEFROM: Allows accounts to migrate from an ECDSA externally-owned account to a smart account guarded by a PQ key.
- [EIP-8151](https://eips.ethereum.org/EIPS/eip-8151), Account Code Restricted ecRecover: Allows migrated account users to protect themselves from permit signatures made with their old ECDSA key moving their funds without the authorization of their new PQ key.
- [EIP-8483](https://eips.ethereum.org/EIPS/eip-8483), Post-Quantum Material Registration: The minimum execution-layer change in Bogotá that lets consensus-layer validators register their PQ keys.

### Defer list

- [EIP-8250](https://eips.ethereum.org/EIPS/eip-8250), [EIP-8272](https://eips.ethereum.org/EIPS/eip-8272), [EIP-7906](https://eips.ethereum.org/EIPS/eip-7906), Frame transaction bonus features: These are already included in Bogotá devnet-2, but would add testing load before the fork goes live. They can still be included in future forks.
- [EIP-4758](https://eips.ethereum.org/EIPS/eip-4758), [EIP-8360](https://eips.ethereum.org/EIPS/eip-8360), Deactivate SELFDESTRUCT, TCREATE opcode: EIP-4758 is already included in Bogotá devnet-2, but without EIP-8360 it could introduce unnecessary problems for smart contract developers at a time when they should only worry about PQ migration.
- [EIP-8253](https://eips.ethereum.org/EIPS/eip-8253), Bump nonce of zero-nonce storage accounts: Already included in Bogotá devnet-2, but very low priority.
- The rest of the CFI'd (Considered for Inclusion) EIPs: We consider all other EIPs non-essential for the PQ transition, so they should be deferred to a follow-up fork.

### Plan

Our plan is to direct all of the team's resources to help deliver the scope proposed above, including but not limited to specs, tests, benchmarking, mempool testing and contract analysis.

On contract analysis, work is ongoing to make [execution-specs](https://github.com/ethereum/execution-specs) better suited to this task, with PRs such as [#3905](https://github.com/ethereum/execution-specs/pull/3905) and [#3948](https://github.com/ethereum/execution-specs/pull/3948).

---

## Consensus layer

...

---

## Conclusion

The team is ready and fully committed to helping in every way possible to make this migration as safe and fast as possible.
