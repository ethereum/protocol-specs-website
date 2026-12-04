---
title: "The EF Specs team stance on PQAI Hegotá"
date: 2026-12-04
authors: [justin, mario, danceratopz, jochem]
description: "We share the Specs Team stance on the minimum fork scope to ensure PQAI protection in Ethereum's Execution and Consensus Layers."
---

The Ethereum Foundation Specs team believes [PQAI](https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351) should be the sole priority for Hegotá.

Core developers need to act deliberately and swiftly to provide Ethereum and its users a smooth and safe transition from today's elliptic-curve signatures to quantum-safe cryptography. Speeding up PQ work alone is not enough: every additional EIP needs more testing and hardening, and extends the security review cycle before a quantum-safe Ethereum can ship. To deliver PQ protection safely and on time, we believe Hegotá's scope must be reduced to what the migration needs, and everything else deferred to a later fork.

Below we share what we think Hegotá should keep and defer on each layer.

## Execution layer (Bogotá)

We must start the PQAI migration process as soon as possible so the community has enough time to migrate. Therefore, we support the following spec changes as a minimal Bogotá transition that allows users to migrate their accounts to PQAI safety.

### Include

- [EIP-8141 _Frame Transaction_](https://eips.ethereum.org/EIPS/eip-8141) is the cornerstone for migrating Ethereum accounts to PQ safety, and we support it with the following changes for Bogotá:
    - [PROOF Frame support in EIP-8141](https://github.com/ethereum/EIPs/pull/12714) simplifies transaction aggregation in a later fork. Core developers already agreed to include it in [`bogota-devnet-3`](https://notes.ethereum.org/@ethpandaops/bogota-devnet-3) on [ACDT #105](https://forkcast.org/calls/acdt/105/).
    - Transaction envelope changes that make EIP-8141 forward compatible with [EIP-8250 _Keyed Nonces for Frame Transactions_](https://eips.ethereum.org/EIPS/eip-8250). EIP-8250 itself is deferred, and can be added in a later fork without a breaking change.
    - ["Segregated witnesses"](https://github.com/kevaundray/EIPs/pull/7) make the transaction type modular and future-proof, simplifying transaction aggregation in a later fork.
- [EIP-8298 _SETCODEFROM Code Reuse Instruction_](https://eips.ethereum.org/EIPS/eip-8298) allows an ECDSA externally owned account to migrate to a smart account guarded by a PQ key. Together with [EIP-3607 _Reject transactions from senders with deployed code_](https://eips.ethereum.org/EIPS/eip-3607), this means the old ECDSA key can no longer send transactions.
- [EIP-8151 _Account Code Restricted ecRecover_](https://eips.ethereum.org/EIPS/eip-8151) closes the remaining entry point: it makes the `ecrecover` precompile reject signatures from a migrated account's old ECDSA key, so signatures such as permits ([ERC-2612](https://eips.ethereum.org/EIPS/eip-2612)) can no longer authorize moving its funds.
- [EIP-8483 _Post-Quantum Material Registration_](https://eips.ethereum.org/EIPS/eip-8483) is the minimum execution-layer change in Bogotá that will allow consensus-layer validators to register their PQ keys.

### Defer

As stated above, we must reduce scope to deliver a quantum-safe Ethereum on time. This means deferring features that are not essential for the PQ migration:

- Optional frame transaction features are already included in [`bogota-devnet-2`](https://notes.ethereum.org/@ethpandaops/bogota-devnet-2), but would add testing and hardening before the fork ships. They can still be included in a later fork:
    - [EIP-8250 _Keyed Nonces for Frame Transactions_](https://eips.ethereum.org/EIPS/eip-8250)
    - [EIP-8272 _Recent Roots for Frame Transactions_](https://eips.ethereum.org/EIPS/eip-8272)
    - [EIP-7906 _Transaction Assertions via State Diff Opcode_](https://eips.ethereum.org/EIPS/eip-7906)
- [EIP-4758 _Deactivate SELFDESTRUCT_](https://eips.ethereum.org/EIPS/eip-4758) is already included in `bogota-devnet-2`, but without [EIP-8360 _TCREATE Opcode_](https://eips.ethereum.org/EIPS/eip-8360) it could cause unnecessary problems for smart contract developers at a time when they should focus on PQ migration.
- [EIP-8253 _Bump nonce of zero-nonce storage accounts_](https://eips.ethereum.org/EIPS/eip-8253) is already included in `bogota-devnet-2`, but is not needed for the PQ migration.
- All other CFI'd (Considered for Inclusion) EIPs are non-essential for the PQ migration and should be deferred to a later fork.

---

## Consensus layer (Heze)

### Include

#### [EIP-8015: Remove `deposit` and `eth1data` fields](https://eips.ethereum.org/EIPS/eip-8015)

This EIP removes beacon chain fields made obsolete by [EIP-6110](https://eips.ethereum.org/EIPS/eip-6110) in-protocol deposits. It is not needed for the PQ migration, but it does not complicate the migration either. It is a simple and self-contained change, and keeping it is less work than removing it. It has broad support from core developers and is the only non-headliner EIP already scheduled for inclusion in Heze.

#### [EIP-8365: Disallow new 0x00 validators](https://eips.ethereum.org/EIPS/eip-8365)

This EIP stops new validators from being created with BLS (`0x00`) withdrawal credentials. Such validators cannot register PQ material without first converting to `0x01` withdrawal credentials, because registration is done through execution-layer requests that must come from the validator's execution withdrawal address. Validators that remain `0x00` will be forcibly exited during the PQ migration upgrade, so allowing new ones would only increase the number of validators that must later be exited.

#### [EIP-8483: Post-Quantum Material Registration](https://eips.ethereum.org/EIPS/eip-8483)

This EIP allows validators to register their PQ material ahead of the PQ migration, and it is the most important consensus-layer change in Heze. Validators need enough time to register, and the migration can only begin once a sufficient share of the validator set has registered. For the PQ migration to happen in 2027, this EIP must ship in Heze.

### Defer

#### [EIP-7805: Fork-choice enforced Inclusion Lists (FOCIL)](https://eips.ethereum.org/EIPS/eip-7805)

This EIP strengthens Ethereum's censorship resistance by having a committee of validators publish inclusion lists of transactions that each execution payload must satisfy. FOCIL remains an important part of Ethereum's future. However, its interactions with frame transactions would complicate the PQ migration, so it should be deferred.

#### [EIP-8148: Custom sweep threshold for validators](https://eips.ethereum.org/EIPS/eip-8148)

This EIP allows validators with compounding (`0x02`) withdrawal credentials to set a custom balance threshold above which their rewards are swept to their withdrawal address. It may encourage `0x01` validators to consolidate, but it is not needed for the PQ migration.

#### [EIP-8334: Bundled Attestation Propagation](https://github.com/ethereum/EIPs/pull/11905)

This EIP propagates attestations in bundles that deduplicate their shared attestation data, which reduces bandwidth and latency within a subnet. However, attestations will change significantly in the PQ migration upgrade. Modifying them in Heze as well would complicate testing for both upgrades.

#### [EIP-8383: Reduce CL Block Retention Window](https://eips.ethereum.org/EIPS/eip-8383)

This EIP reduces the minimum window for which consensus-layer clients must serve historical blocks from 33,024 epochs (about five months) to 8,192 epochs (about 36 days). It lowers storage requirements for node operators, but it is not needed for the PQ migration.

#### [EIP-8411: Fast Execution Payload Broadcast](https://eips.ethereum.org/EIPS/eip-8411)

This EIP splits the execution payload into chunks that are broadcast separately, each verifiable against a Merkle root committed in the builder's bid. Execution payloads will become considerably larger once transactions carry leanSPHINCS signatures. Chunking would help these larger payloads propagate faster. However, it is a fairly complex change compared to the EIPs listed for inclusion, and it would almost certainly delay the Heze upgrade.

---

## Conclusion

Our plan is to direct all of the team's resources to help deliver the scope proposed above, including but not limited to specs, tests, benchmarking, mempool testing and smart contract analysis.

The team is ready and fully committed to helping in every way possible to make this migration as safe and fast as possible.
