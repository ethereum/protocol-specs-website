---
title: "The EF Specs team stance on PQAI Hegotá"
date: 2026-12-04
authors: [justin, mario, danceratopz, jochem]
description: "We share the Specs Team stance on the minimum fork scope to ensure PQAI protection in Ethereum's Execution and Consensus Layers."
---

The Ethereum Foundation Specs team believes [PQAI](https://ethereum-magicians.org/t/an-ethlabs-view-on-post-quantum-and-post-ai-timelines-pqai27/30351) should be the sole priority for Hegotá, to move Ethereum and its users from today's elliptic-curve signatures to quantum-safe cryptography as quickly and safely as possible.

Speeding up PQ work alone is not enough: every additional EIP needs more testing and hardening, and extends the security review cycle before a quantum-safe Ethereum can ship. Hegotá's scope should therefore be reduced to what the migration needs, with everything else deferred (DFI'd) to a later fork.

Removing EIPs already scheduled or considered for inclusion in a fork is a high bar that should only be crossed in exceptional circumstances. We believe that bar has been met: on December 2, the NSA [advised an immediate transition to post-quantum cryptography](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4662430/nsa-advises-immediate-transition-to-post-quantum-cryptography-to-protect-nation/) for national security systems.

Below we share what we think Hegotá should keep and defer on each layer.

## TL;DR

We propose that Hegotá include only the EIPs below, and that every other EIP be deferred to a later fork.

**Execution layer (Bogotá)**

- [EIP-8141: Frame Transaction](https://eips.ethereum.org/EIPS/eip-8141), with PROOF frames for native leanSPHINCS
- [EIP-8151: Account Code Restricted ecRecover](https://eips.ethereum.org/EIPS/eip-8151)
- A PQ account migration path, likely [EIP-8298: SETCODEFROM Code Reuse Instruction](https://eips.ethereum.org/EIPS/eip-8298)
- [EIP-8483: Post-Quantum Material Registration](https://eips.ethereum.org/EIPS/eip-8483)

**Consensus layer (Heze)**

- [EIP-8365: Disallow new 0x00 validators](https://eips.ethereum.org/EIPS/eip-8365)
- [EIP-8483: Post-Quantum Material Registration](https://eips.ethereum.org/EIPS/eip-8483)

## Execution layer (Bogotá)

We must start the PQAI migration process as soon as possible so the community has enough time to migrate. Therefore, we support the following spec changes as a minimal Bogotá transition that allows users to migrate their accounts to PQAI safety.

### Include

#### [EIP-8141: Frame Transaction](https://eips.ethereum.org/EIPS/eip-8141) { .eip-keep }

This EIP is the cornerstone for migrating Ethereum accounts to PQ safety. We support it with the following changes for Bogotá:

- [PROOF Frame support in EIP-8141](https://github.com/ethereum/EIPs/pull/12714) enshrines leanSPHINCS, a hash-based signature scheme, as a native verifier, so that frame transactions ship with a quantum-safe signature scheme from day one, and simplifies transaction aggregation in a later fork. Core developers already agreed on [ACDT #105](https://forkcast.org/calls/acdt/105/) to include native leanSPHINCS through PROOF frames in [`bogota-devnet-3`](https://notes.ethereum.org/@ethpandaops/bogota-devnet-3), while its parameters are being finalized. As [Vitalik Buterin notes](https://x.com/VitalikButerin/status/2128671226604495203), native leanSPHINCS is not strictly necessary, because SPHINCS-style signatures can already be verified in the EVM, but it makes accounts created today forward compatible with [EIP-8288](https://eips.ethereum.org/EIPS/eip-8288) in-mempool aggregation.
- Transaction envelope changes that make EIP-8141 forward compatible with [EIP-8250](#eip-8250-keyed-nonces-for-frame-transactions). EIP-8250 itself is deferred, and can be added in a later fork without a breaking change.
- ["Segregated witnesses"](https://github.com/kevaundray/EIPs/pull/7) make the transaction type modular and future-proof, simplifying transaction aggregation in a later fork.

#### [EIP-8151: Account Code Restricted ecRecover](https://eips.ethereum.org/EIPS/eip-8151) { .eip-keep }

Together with the PQ account migration below, this EIP closes every entry point for a migrated account's old ECDSA key: it makes the `ecrecover` precompile reject its signatures, so signatures such as permits ([ERC-2612](https://eips.ethereum.org/EIPS/eip-2612)) can no longer authorize moving its funds.

Unlike the other EIPs we propose to include, this one is not a clear-cut decision, and it is the most likely to cause trouble for existing contracts:

- A successful `ecrecover` on a cold account goes from 3,000 to 6,100 gas, so contracts that call the precompile with a fixed 3,000 gas stipend will fail on every valid signature. On-chain analysis shows that many deployed contracts depend on `ecrecover`.
- `ecrecover` starts to depend on account state. This affects L2 fault proofs, and means frame transaction mempools must track signer dependencies.
- It adds testing work to a fork that we want to keep minimal, and the outreach it needs, similar to that for [EIP-8037](https://eips.ethereum.org/EIPS/eip-8037), takes months.
- It does not strictly need to ship on day one, because it also protects accounts that migrated before it activated.

We still believe the benefits outweigh the costs. With this EIP, migrating fully protects an account from the first day: neither transactions nor permits signed with the old key can move its funds, so nobody who migrates is left thinking they are safe when they are not. The message to users stays simple: migrate and you are safe. Contract developers and wallets get the change signalled early and only have to adapt once, instead of under pressure in an emergency fork later.

For this to work, mitigation must start now: identifying affected contracts, reaching out to their developers, and working with L2 teams on the impact on fault proofs.

#### PQ account migration, likely [EIP-8298: SETCODEFROM](https://eips.ethereum.org/EIPS/eip-8298) { .eip-keep }

Hegotá must give existing ECDSA externally owned accounts a way to keep their address and switch to a PQ key, so that users do not have to move all their assets to a new address to be safe. We expect EIP-8298 to provide this: it is the cleanest way to migrate an externally owned account directly to a smart account guarded by a PQ key, without adding a new protocol-level delegation mechanism. After migrating, the account has regular code, so [EIP-3607 _Reject transactions from senders with deployed code_](https://eips.ethereum.org/EIPS/eip-3607) blocks transactions from the old ECDSA key. However, its specification is not final: it currently allows an account to set arbitrary code, and we are evaluating whether that needs tighter restrictions or a safer mechanism. Alternative approaches also remain under consideration.

#### [EIP-8483: Post-Quantum Material Registration](https://eips.ethereum.org/EIPS/eip-8483) { .eip-keep }

This EIP is the minimum execution-layer change in Bogotá that will allow consensus-layer validators to register their PQ keys. Its consensus-layer side is described in the [consensus layer section](#consensus-layer-heze) below.

### Defer

As stated above, we must reduce scope to deliver a quantum-safe Ethereum on time. This means deferring features that are not essential for the PQ migration, including some already in [`bogota-devnet-2`](https://notes.ethereum.org/@ethpandaops/bogota-devnet-2): each of them would add testing and hardening before the fork ships.

#### [EIP-4758: Deactivate SELFDESTRUCT](https://eips.ethereum.org/EIPS/eip-4758) { .eip-defer }

This EIP is already included in `bogota-devnet-2`, but without [EIP-8360 _TCREATE Opcode_](https://eips.ethereum.org/EIPS/eip-8360) it could cause unnecessary problems for smart contract developers at a time when they should focus on PQ migration.

#### [EIP-7906: Transaction Assertions via State Diff Opcode](https://eips.ethereum.org/EIPS/eip-7906) { .eip-defer }

This EIP adds an `ASSERT` frame mode and two opcodes that let a wallet or dApp attach an on-chain assertion to a transaction, and discard the transaction's effects if the assertion fails. It reduces the risk of blind signing, but it is a large change that is not needed for the PQ migration.

#### [EIP-8250: Keyed Nonces for Frame Transactions](https://eips.ethereum.org/EIPS/eip-8250) { .eip-defer }

This EIP replaces the single sender nonce of a frame transaction with a set of nonce keys, so that transactions with non-overlapping keys can be included independently of each other. This helps privacy applications share one sender across many users. With the envelope changes described above, it can be added in a later fork without a breaking change.

#### [EIP-8253: Bump nonce of zero-nonce storage accounts](https://eips.ethereum.org/EIPS/eip-8253) { .eip-defer }

This EIP sets the nonce to `1` for a configured list of accounts that have empty code, a zero nonce and non-empty storage, so contract creation no longer needs a storage check. It is already included in `bogota-devnet-2`, but is not needed for the PQ migration.

#### [EIP-8272: Recent Roots for Frame Transactions](https://eips.ethereum.org/EIPS/eip-8272) { .eip-defer }

This EIP lets frame transactions verify recent roots through a canonical `VERIFY` frame, and invalidates the transaction if a check fails. It needs no change to the frame transaction envelope, so it can be added in a later fork.

#### Other CFI'd EIPs { .eip-defer }

All other CFI'd (Considered for Inclusion) EIPs are non-essential for the PQ migration and should be deferred to a later fork.

---

## Consensus layer (Heze)

### Include

#### [EIP-8365: Disallow new 0x00 validators](https://eips.ethereum.org/EIPS/eip-8365) { .eip-keep }

This EIP stops new validators from being created with BLS (`0x00`) withdrawal credentials. Such validators cannot register PQ material without first converting to `0x01` withdrawal credentials, because registration is done through execution-layer requests that must come from the validator's execution withdrawal address. Validators that remain `0x00` will be forcibly exited during the PQ migration upgrade, so allowing new ones would only increase the number of validators that must later be exited.

#### [EIP-8483: Post-Quantum Material Registration](https://eips.ethereum.org/EIPS/eip-8483) { .eip-keep }

This EIP allows validators to register their PQ material ahead of the PQ migration, and it is the most important consensus-layer change in Heze. Validators need enough time to register, and the migration can only begin once a sufficient share of the validator set has registered. For the PQ migration to happen in 2027, this EIP must ship in Heze.

### Defer

#### [EIP-7805: Fork-choice enforced Inclusion Lists (FOCIL)](https://eips.ethereum.org/EIPS/eip-7805) { .eip-defer }

This EIP strengthens Ethereum's censorship resistance by having a committee of validators publish inclusion lists of transactions that each execution payload must satisfy. FOCIL remains an important part of Ethereum's future. However, its interactions with frame transactions would complicate the PQ migration, so it should be deferred.

#### [EIP-8015: Remove `deposit` and `eth1data` fields](https://eips.ethereum.org/EIPS/eip-8015) { .eip-defer }

This EIP removes beacon chain fields made obsolete by [EIP-6110](https://eips.ethereum.org/EIPS/eip-6110) in-protocol deposits. It is a simple and self-contained change, but it is not needed for the PQ migration. Only EIPs that clearly advance the migration should be included in Heze. Including this one could set a precedent for adding other non-essential EIPs on the grounds that they are also simple.

#### [EIP-8148: Custom sweep threshold for validators](https://eips.ethereum.org/EIPS/eip-8148) { .eip-defer }

This EIP allows validators with compounding (`0x02`) withdrawal credentials to set a custom balance threshold above which their rewards are swept to their withdrawal address. It may encourage `0x01` validators to consolidate, but it is not needed for the PQ migration.

#### [EIP-8334: Bundled Attestation Propagation](https://github.com/ethereum/EIPs/pull/11905) { .eip-defer }

This EIP propagates attestations in bundles that deduplicate their shared attestation data, which reduces bandwidth and latency within a subnet. However, attestations will change significantly in the PQ migration upgrade. Modifying them in Heze as well would complicate testing for both upgrades.

#### [EIP-8383: Reduce CL Block Retention Window](https://eips.ethereum.org/EIPS/eip-8383) { .eip-defer }

This EIP reduces the minimum window for which consensus-layer clients must serve historical blocks from 33,024 epochs (about five months) to 8,192 epochs (about 36 days). It lowers storage requirements for node operators, but it is not needed for the PQ migration.

#### [EIP-8411: Fast Execution Payload Broadcast](https://eips.ethereum.org/EIPS/eip-8411) { .eip-defer }

This EIP splits the execution payload into chunks that are broadcast separately, each verifiable against a Merkle root committed in the builder's bid. Execution payloads will become considerably larger once transactions carry leanSPHINCS signatures. Chunking would help these larger payloads propagate faster. However, it is a fairly complex change compared to the EIPs listed for inclusion, and it would almost certainly delay the Heze upgrade.

---

## Conclusion

Our plan is to direct all of the team's resources to help deliver the scope proposed above, including but not limited to specs, tests, benchmarking, mempool testing and smart contract analysis.

The team is ready and fully committed to helping in every way we can to make this migration as safe and fast as possible.
