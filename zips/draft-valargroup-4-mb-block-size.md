
    ZIP: Unassigned
    Title: Increase the Block Size Limit to 4 MB
    Owners: Dev Ojha <dev@valargroup.dev>
            Evan Forbes <evan@valargroup.dev>
    Status: Draft
    Category: Consensus
    Created: 2026-11-06
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

The terms "block chain", "consensus branch", and "network upgrade" follow
ZIP 200. [^zip-0200] Block and transaction encodings follow the Zcash Protocol
Specification. [^protocol]

MB means 1,000,000 bytes. The existing block
size limit is 2 MB; this proposal increases it to 4 MB.

An "orphan block" is a valid mined block that does not remain on the selected
chain. The "orphan rate" is the fraction of all mined blocks that become
orphan blocks.

A block's "reach 90%" is the elapsed time from the miner's solution-ready
event until 72 of the experiment's 80 nodes, including the proposer, publish
the block as their verified best tip. Timestamps are clock-corrected.


# Abstract

This proposal increases the block size limit from 2,000,000 to 4,000,000 bytes
(4 MB) in a network upgrade after NU7. It preserves the shielded action limits
and shared shielded budget in force: ZIP 218's at 25-second spacing, or
ZIP 223's scaled limits at 20-second spacing. [^zip-0218] [^zip-0223] It also
preserves the 2,000,000-byte transaction cap currently enforced by consensus
and the existing signature-operation limit.

The additional space primarily increases capacity for transparent
transactions. It prepares the block byte budget for future shielded
throughput without raising today's shielded scanning burden through an
action-limit increase. A future proposal to increase shielded action limits
would depend on adoption and operational validation of private information
retrieval (PIR), with measured wallet bandwidth and privacy costs.

The proposal also changes block-message size negotiation so that upgraded
peers can relay valid 4 MB blocks over legacy TCP gossip. It does not require
a new block-propagation protocol. It leaves block target spacing to separate
proposals, such as ZIP 223. [^zip-0223] Larger blocks increase full-node
bandwidth, storage, and potential validation work.


# Motivation

ZIP 218 separates the block byte budget from the shielded action budget.
The byte budget limits serialized data; the action budget limits shielded
work and compact sync bandwidth. Its action limits do not apply to the
transparent components of transactions. [^zip-0218]

With the upcoming Tachyon shielded pool, wallets are intended to use more
scalable flows, such as out-of-band communication and PIR, to discover
incoming transactions. Given that, the limiters on the throughput of Zcash
will be off-chain services and the throughput of consensus itself.
Increasing the throughput of consensus necessitates increasing the block
size, lowering the average block time, or both. Under single-chain proof of
work, it is hard to reduce block times too far because of their high
variance, hence it is critical to take on the trade-off of larger block
sizes.

Increasing the byte budget now allows more transparent transactions when
bytes are the binding constraint. Increasing transparent throughput is an
intermediate benefit, not Zcash's long-term scaling objective. Deploying
and measuring larger blocks also prepares the network for future shielded
throughput once wallets can handle it privately and efficiently.

Distributed measurements on Zakura and Zebra nodes show a mean reach 90% of
1.14–1.56 seconds for 4 MB blocks over legacy TCP gossip. The larger limit
therefore does not depend on a new block-propagation protocol. On an
all-Zakura network, Zakura's BPv1 block propagation protocol cut the mean
reach 90% to 0.23 seconds. [^bpv1]

This proposal separates those decisions. It increases block space while
retaining all shielded action limits. PIR adoption does not automatically
activate higher limits; any change requires a separate consensus proposal.


# Requirements

- Increase the maximum serialized block size to exactly 4 MB.
- Preserve historical validity and all existing shielded action limits.
- Preserve transaction-size, signature-operation, and script limits.
- Support full-sized blocks through relay, synchronization, and mining.
- Bound resource use before accepting untrusted block bodies.


# Specification

## Activation and block size

Define the following constants:

$$\mathsf{FourMBActivationHeight} : \mathbb{N}.$$

$$\mathsf{FourMBBlockSizeLimit} : \mathbb{N} := 4\times10^6 = 4{,}000{,}000.$$

A deployment ZIP will assign $\mathsf{FourMBActivationHeight}$ for each
network. It MUST be greater than that network's NU7 activation height.
Let $A = \mathsf{FourMBActivationHeight}$. For block height
$h \in \mathbb{N}$, define:

$$\mathsf{BlockSizeLimit}(h) := \begin{cases}2{,}000{,}000 & h < A,\\4{,}000{,}000 & h \geq A.\end{cases}$$

Replace the fixed block size bound in § 7.6 'Block Header Encoding and
Consensus' with the requirement that a block at height $h$ MUST have encoded
size at most $\mathsf{BlockSizeLimit}(h)$. [^protocol-blockheader]

In the same section, qualify the comparison with Bitcoin's block size limit:
Zcash's 2,000,000-byte limit applies below $A$; the 4,000,000-byte limit applies
at or above $A$.

In ZIP 218's specification, and in ZIP 223's if it is active, replace the
statement that the overall 2 MB block size limit continues to apply with a
reference to $\mathsf{BlockSizeLimit}(h)$ after this proposal activates. The
shielded action limits in force remain unchanged. [^zip-0218] [^zip-0223]

Encoded size includes the block header, its Equihash solution, the encoded
transaction count, and every transaction, including the coinbase. It excludes
the 24-byte P2P message header and storage or RPC wrappers. No field receives
a size discount.

Validators MUST select the limit using the candidate block's height on its
parent chain. The local tip height and the peer's advertised height MUST NOT
determine consensus validity. Validators MUST retain the old limit below
$A$, including during initial synchronization, side-chain validation, and
reorganizations across activation.

## Transaction and computational limits

Define $\mathsf{TransactionSizeLimit} : \mathbb{N} := 2{,}000{,}000$ bytes.
For every block at or above $A$, each transaction, including the coinbase,
MUST have encoded size at most $\mathsf{TransactionSizeLimit}$.
Pre-activation transaction rules remain unchanged.

The transaction bound remains independent of the block bound. The additional
space admits more transactions. zcashd already enforces an explicit
2,000,000-byte transaction cap. The protocol specification states a
100,000-byte cap before Sapling; after Sapling, the block envelope also
limits the size of any included transaction. This proposal makes the
independent 2,000,000-byte post-activation transaction cap explicit, so
increasing the block envelope does not admit larger individual transactions.
[^zcashd-limits] [^protocol]

The block signature-operation limit remains 20,000, using the existing
counting rules, including P2SH signature operations. Existing script limits
and transaction-format bounds remain unchanged. [^zcashd-limits]

This proposal does not change block target spacing. The propagation and
orphan-rate evaluations below consider both ZIP 218's 25-second spacing and
ZIP 223's 20-second spacing. [^zip-0218] [^zip-0223]

## Block relay and message framing

ZIP 204 currently limits each message payload to 2,097,152 bytes. That limit
cannot carry a valid 4 MB block. Amend its 'Maximum Message Size' rules as
follows. [^zip-0204]

Define $\mathsf{FourMBProtocolVersion} : \mathbb{N}$, to be assigned by the
deployment ZIP. For a connection whose negotiated protocol version is at
least this value, the maximum `block` message payload is 4,000,000 bytes.
For older negotiated versions, retain the 2,097,152-byte maximum. Other
commands retain their existing payload and item-count limits.

Nodes MUST reject a declared payload length above the applicable maximum
before allocating a buffer for that payload. A decoder MUST consume exactly
one block from a `block` payload and reject trailing data, truncated fields,
and invalid encodings. Existing checksum checks remain in force.

Upgraded nodes MUST support the larger `block` payload on upgraded
connections even when their local tip is below $A$. They still apply the
height-dependent consensus bound when validating the block. This permits
initial synchronization and out-of-order delivery across activation without
accepting oversized pre-activation blocks.

Senders MUST NOT send a payload above the peer connection's negotiated
maximum. The deployment MUST update minimum peer versions and apply
ZIP 201's upgrade peer-management rules so that upgraded nodes can retain
compatible peers at activation. [^zip-0201]

## Mining and node interfaces

`getblocktemplate` MUST report `sizelimit` for the candidate height, normally
one above the selected parent. Template selection MUST reserve space for
the complete header, encoded transaction count, and completed coinbase.
Miners MUST re-evaluate the limit when a parent change crosses activation.

Block submission and retrieval interfaces MUST support every otherwise-valid
block within the applicable limit. This includes proposal validation, RPC
submission, historical retrieval, and local block import.

Deserializers MUST distinguish the block envelope limit from transaction
and field limits. Increasing the block limit MUST NOT implicitly increase
`tx`, inventory, address, or header-message limits. Nodes SHOULD bound
aggregate queued block bytes and decoded memory, rather than relying only
on a count of blocks or connections.

This proposal does not increase mempool memory defaults or change ZIP 317's
fee calculation. ZIP 401's cost limit remains a node resource policy, not a
fixed entitlement to a number of full blocks. [^zip-0317] [^zip-0401]


# Rationale

## Choice of block size

The authors chose 4 MB to double the byte budget. ZIP 218 uses Ethereum's
historical proof-of-work orphan rate of 5.4% as its safety threshold.
[^zip-0218]

At 25-second spacing, the experiment below estimates orphan rates of
2.46–3.83% for 4 MB blocks. At 20-second spacing, the estimates for mixed
Zakura and Zebra networks rise to 3.91–4.77%. ZIP 223's 2 MB runs observed
orphan rates up to 1.49 times ZIP 218's model at 20-second spacing.
[^zip-0223] If that gap holds at 4 MB, a mixed network at 20-second spacing
would exceed the 5.4% threshold. For an all-Zakura network using BPv1, the
models estimate 0.48–0.93% at either spacing. [^bpv1]

## Throughput and resource costs

The new byte budget is $4{,}000{,}000/2{,}000{,}000 = 2$ times the old
budget, an increase of 100%. Transaction throughput depends
on the workload. Transparent transactions can use the additional space,
but signature operations, script execution, and UTXO access can become
binding constraints. Action-limited shielded workloads do not receive a
corresponding increase in transactions per block.

Post-quantum transparent transactions fill the byte limit long before the
signature-operation limit. A Bonsai signature takes 7,812 bytes, and a
single-signature PQ input counts one signature operation. [^zip-0273]
[^zip-0274] A 4 MB block therefore holds at most about 512 PQ signature
verifications, far below the 20,000 limit. Legacy P2PKH transactions count one
signature operation per output. Blocks of one-input, two-output P2PKH payments
reach the 20,000 limit at about 2.4 MB.

The following bounds assume every canonical block reaches 4 MB and blocks
arrive at the stated target spacing:

| Target spacing | Raw block payload rate | Raw block data per day | Capacity relative to 2 MB at 25 seconds |
|----------------|------------------------|------------------------|----------------------------------------|
| 25 seconds | 160,000 bytes/second | 13.824 GB | 2.0× |
| 20 seconds | 200,000 bytes/second | 17.28 GB | 2.5× |

These figures exclude repeated relay, orphan blocks, transport overhead,
indexes, and state growth. They describe full-block traffic, not light-wallet
compact sync. Compact sync that requests only shielded data stays bounded by
the unchanged action limits. Wallets that also request transparent data
download more as transparent use of the extra space grows. Disk and memory
costs can grow differently from serialized bytes, especially for blocks with
many small transparent outputs.

Keeping the 20,000 signature-operation limit bounds counted operations; it
does not bound all validation work. Transparent-heavy blocks require
measurements of script execution, UTXO reads and writes, memory, and
validation-to-mining-tip latency.

## Propagation experiments and expected orphan rates

Three December 2026 private-network campaigns measured how 4 MB blocks
propagate. Two campaigns measured legacy TCP gossip: one targeted 25-second
spacing and the other 20-second spacing. Each legacy campaign ran one arm per
network. The third campaign measured Zakura's BPv1 block propagation protocol
on an all-Zakura network, with one arm at each spacing. [^bpv1] Every arm ran
on 80 DigitalOcean `c-8` hosts in 10 regions: Amsterdam, Bangalore,
Frankfurt, London, New York (two), San Francisco (two), Singapore, and
Toronto.

Every host ran one CPU Equihash miner with equal calibrated weight. Hosts used
cubic congestion control, `fq_codel`, and `tcp_slow_start_after_idle=0`.
Nodes in the legacy campaigns used legacy TCP gossip only, and Chrony kept
every measured clock offset below 0.7 ms. The BPv1 campaign ran a Zakura
development build that includes Zakura pull request 3033. [^zakura-3033] Each
of its nodes connected directly to the other 79 over QUIC. Chrony kept its
clock offsets during scoring within 1.1 ms.

Each arm scored 40 consecutive canonical blocks after warmup. Twelve
generators submitted large transparent filler transactions, 18–28 per block.
No scored block held shielded actions. Blocks measured 3.90–3.99 MB. Each
arm's median block measured 3.98–3.99 MB. Zakura verifies a 4 MB block of
Bonsai transactions about 3 ms slower than one of these filler blocks.
[^zip-0274] Every time below that includes block verification adds 3 ms for
that.

### Reach 90%

The table gives each arm's reach 90%, with nearest-rank percentiles over its
40 scored blocks:

| Campaign | Network (80 nodes) | Mean spacing | Median | Mean | P90 | P95 | Max | Reached 72 |
|----------|--------------------|--------------|--------|------|-----|-----|-----|------------|
| Legacy 25 s | 80 Zakura | 25.17 s | 1.118 s | 1.138 s | 1.387 s | 1.525 s | 2.070 s | 40/40 |
| Legacy 25 s | 40 Zakura + 40 Zebra v8.0.0 | 29.32 s | 1.421 s | 1.534 s | 2.028 s | 2.389 s | 2.737 s | 40/40 |
| Legacy 25 s | 40 Zakura + 40 Zebra Andale | 21.69 s | 1.479 s | 1.537 s | 2.027 s | 2.279 s | 2.403 s | 40/40 |
| Legacy 20 s | 80 Zakura | 19.99 s | 1.138 s | 1.176 s | 1.387 s | 1.516 s | 1.948 s | 40/40 |
| Legacy 20 s | 40 Zakura + 40 Zebra v8.0.0 | 19.20 s | 1.576 s | 1.556 s\* | 2.103 s | 2.515 s | 2.693 s\* | 39/40 |
| BPv1 25 s | 80 Zakura | 28.47 s | 0.221 s | 0.233 s | 0.279 s | 0.281 s | 0.284 s | 40/40 |
| BPv1 20 s | 80 Zakura | 16.71 s | 0.218 s | 0.230 s | 0.282 s | 0.282 s | 0.287 s | 40/40 |

\* In the 20 s mixed arm, only 66 nodes published the block at height 649.
The other 14 adopted a competing block at that height and then the canonical
block at height 650. The median, P90, and P95 rank this miss after the 39
observed blocks. The mean and max cover those 39 blocks.

Zebra v8.0.0 and Zebra Andale performed about the same. Their 25-second arms
had mean reach 90% of 1.534 s and 1.537 s.

BPv1 cut the all-Zakura mean reach 90% by 79.56–80.49%, from 1.138–1.176 s
to 0.230–0.233 s. The BPv1 and legacy campaigns used different hosts and Zakura
revisions, so this comparison does not isolate the protocol. In each BPv1
arm, a Bangalore node was the 72nd to publish 39 of the 40 blocks.

At the 72nd node, almost all of the delay came before the full block body
arrived. The median time from solution to body was 1.097–1.556 s. The median
time from body to verified tip was 18.0–19.2 ms in the Zakura and
Zebra v8.0.0 arms. In the Zebra Andale arm, it was 25.0 ms at the median and
139 ms at P95. In the BPv1 arms, the median time from body assembly to
verified tip at the 72nd node was 19.3–19.8 ms.

### Expected orphan rates

A 40-block window cannot establish a long-run orphan rate. In the 20-second
campaign, the Zakura arm saw 4 orphan blocks among 44 distinct tips: 9.09%, with
a 95% Wilson interval of 3.59–21.16%. The mixed arm saw 1 among 41: 2.44%, with
an interval of 0.43–12.60%. In the BPv1 campaign, the 25-second arm saw no
orphan blocks among 40, with an interval of 0.00–8.76%. The 20-second arm saw 2
among 42: 4.76%, with an interval of 1.32–15.79%. Its blocks arrived every 16.71
seconds on average. Both orphan blocks were mined about 0.15 seconds after the
canonical block, before that block reached their miners. This proposal therefore
estimates orphan rates with two models:

1. **ZIP 218's model:** $p \approx 0.55 \times$ reach 90% $/ T$, using the
   median and mean reach 90%. [^zip-0218]
2. **Poisson model:** $p = 1 - e^{-\tau / T}$. Here $\tau$ is the mean time
   from solution to verified tip across all nodes. This model assumes equal
   hash rate per node.

| Campaign | Network | Mean $\tau$ | Orphan rate at 25 s (ZIP 218 / Poisson) | Orphan rate at 20 s (ZIP 218 / Poisson) |
|----------|---------|-------------|-----------------------------------------|-----------------------------------------|
| Legacy 25 s | 80 Zakura | 0.663 s | 2.46–2.50% / 2.62% | 3.07–3.13% / 3.26% |
| Legacy 25 s | 40 Zakura + 40 Zebra v8.0.0 | 0.846 s | 3.13–3.37% / 3.33% | 3.91–4.22% / 4.14% |
| Legacy 25 s | 40 Zakura + 40 Zebra Andale | 0.978 s | 3.25–3.38% / 3.83% | 4.07–4.23% / 4.77% |
| Legacy 20 s | 80 Zakura | 0.676 s | 2.50–2.59% / 2.67% | 3.13–3.24% / 3.32% |
| Legacy 20 s | 40 Zakura + 40 Zebra v8.0.0 | 0.838 s | 3.42–3.47% / 3.30% | 4.28–4.33% / 4.10% |
| BPv1 25 s | 80 Zakura | 0.186 s | 0.49–0.51% / 0.74% | 0.61–0.64% / 0.93% |
| BPv1 20 s | 80 Zakura | 0.183 s | 0.48–0.50% / 0.73% | 0.60–0.63% / 0.91% |

ZIP 223's 2 MB runs show how far ZIP 218's model can miss. [^zip-0223] At
20-second spacing, its Zakura-only network observed an orphan rate of 2.83%.
The model predicts 1.90% from that network's 0.69-second mean reach 90%, a
gap of 1.49 times. At 25-second spacing, the observed rates were within
1.11 times the model. If the 20-second gap holds at 4 MB, the mixed arms at
20-second spacing would reach 6.28–6.38%. The legacy Zakura-only arms would
reach 4.66–4.82%, and the BPv1 arms 0.94–0.95%. At the Poisson model's 1.09%
rate for 16.71-second spacing, the BPv1 20-second arm had a 7.67% chance of
seeing two or more orphan blocks among 42.

The test networks spread hash rate evenly across 80 miners. Mainnet
concentrates hash rate in mining pools. As ZIP 218 notes for its devnet, an
even spread makes these figures close to a worst case. [^zip-0218] The mixed
arms also ran half their nodes on Zebra. Zebra nodes mined about 17% of recent
Mainnet blocks. [^zip-0223]

BPv1 runs only between Zakura nodes; Zebra nodes receive blocks over legacy
TCP gossip. The BPv1 figures therefore apply to networks where Zakura nodes
carry most blocks between miners. Each BPv1 node also connected directly to
every other node. Mainnet nodes connect to a subset of the network, so BPv1
there could take longer.

**Limitations and TODO:** Each of the 280 scored blocks held a coinbase and
18–28 large transparent filler transactions. None held shielded actions.
With the Bonsai adjustment, verification at the 72nd node took 18–25 ms at the
median. A full shielded action budget or many small transparent transactions
would take longer. Before advancing to Proposed status, repeat the campaigns
with blocks that fill the Ironwood action limit in force and fill the
remaining bytes with Bonsai transactions. [^zip-0274] Measure orphan rates
over hundreds of blocks at each target spacing.

## Computation and I/O benchmarks

The original Zcash block-size increase prompted analysis of verification
costs across different input/output mixes. [^zcashd-worst-case] A fixed
signature-operation limit does not capture every validation cost.

Before deployment, benchmark the following workloads at the proposed limit:

| Workload | Costs to examine |
|----------|------------------|
| Many small transparent transactions | Per-transaction overhead and UTXO lookups |
| Output-heavy transparent transactions | UTXO growth and database writes |
| Signature-heavy transparent transactions | Signature verification and script execution |
| Mixed transparent and shielded transactions | Combined UTXO and proof-verification work under unchanged action limits |

For each workload, report validation-to-mining-tip time, UTXO reads and writes,
and peak memory. Record client version, hardware, and cache conditions so
others can reproduce the results.


# Deployment

Deploy through a network upgrade after NU7. A deployment ZIP will assign
activation heights, consensus branch IDs, and the new protocol version.
This proposal can activate with a separately specified spacing change, but
does not require a 20-second target. Activation alongside ZIP 223's
20-second spacing depends on the Bonsai and Ironwood runs that the
'Expected orphan rates' section calls for. [^zip-0223]

Before advancing to Proposed status, publish reproducible experiment inputs
and resolve the deployment assignments. Validate the byte and computational
boundaries across independent clients. Run matched 4 MB transparent and
mixed workloads at the selected spacing, including constrained bandwidth,
propagation tails, orphan blocks, UTXO growth, and mining-tip adoption.


# References

[^BCP14]: [Information on BCP 14](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification](protocol/protocol.pdf)

[^protocol-blockheader]: [Zcash Protocol Specification, § 7.6: Block Header Encoding and Consensus](protocol/protocol.pdf#blockheader)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](https://zips.z.cash/zip-0200)

[^zip-0201]: [ZIP 201: Network Peer Management for Overwinter](https://zips.z.cash/zip-0201)

[^zip-0204]: [ZIP 204: Zcash P2P Network Protocol](https://zips.z.cash/zip-0204)

[^zip-0218]: [ZIP 218: 25-second Block Target Spacing](https://zips.z.cash/zip-0218)

[^zip-0223]: [ZIP 223: Reduce Block Target Spacing from 25 to 20 Seconds](https://zips.z.cash/zip-0223)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](https://zips.z.cash/zip-0273)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](https://zips.z.cash/zip-0274)

[^zip-0317]: [ZIP 317: Proportional Transfer Fee Mechanism](https://zips.z.cash/zip-0317)

[^zip-0401]: [ZIP 401: Addressing Mempool Denial-of-Service](https://zips.z.cash/zip-0401)

[^zcashd-limits]: [zcashd: consensus limits](https://github.com/zcash/zcash/blob/master/src/consensus/consensus.h)

[^zcashd-worst-case]: [zcashd issue #1077: Worst-case block verification costs](https://github.com/zcash/zcash/issues/1077)

[^bpv1]: [Zakura: BPv1 protocol specification](https://github.com/zakura-core/zakura/blob/main/docs/specs/bpv1.md)

[^zakura-3033]: [Zakura pull request 3033: Plan 32 MB seeds in under a millisecond and send source seeds first](https://github.com/zakura-core/zakura/pull/3033)
