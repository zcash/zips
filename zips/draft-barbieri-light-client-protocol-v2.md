```
ZIP: unassigned
Title: Zcash Light Client Protocol, Version 2
Owners: Eli Barbieri <elicbarbieri@gmail.com>
Status: Draft
Category: Standards / Wallet
Created: 2026-11-20
License: MIT
Discussions-To:
```

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", and "MAY" in this document are
to be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in all
capitals.

The terms "note commitment tree", "anchor", and "Merkle path" in this document are to be
interpreted as described in the Zcash protocol specification [^protocol-merkletree]
[^protocol-merklepath]. The terms "Orchard pool" and "Ironwood pool" are to be interpreted
as described in ZIP 2006 [^zip-2006]. The terms "legacy", "PQ input", "PQ output",
"format", "scheme", and "commitment" are to be interpreted as described in ZIP 273
[^zip-0273].

We define the following additional terms:

- note commitment Merkle path: a Merkle path in a note commitment tree, from a note's
  commitment to an anchor. ZIP 307 [^zip-0307] calls it an "incremental witness".
- segment: blocks $[1024 \cdot g, 1024 \cdot (g + 1) - 1]$ for segment index $g$, so the
  block at height $h$ is in segment $\lfloor h / 1024 \rfloor$.
- frontier: the roots of the complete subtrees that together hold the leaves of a note
  commitment tree of size $s$, one for each bit of $s$ that is 1
  ([example](#appendix:frontierexample)).
- committed root: a pool's note commitment tree root at the end of a block, as the block
  headers commit to it.

# Abstract

Version 2 of the Zcash light client protocol:

- Blocks are served compact, with:
  - Commitment tree nodes a client would otherwise hash as they are filled
  - a transparent input/output filter over vin/vout for reduced bandwidth
- Blocks at the tip and the mempool are pushed as full data on one tip stream to prevent
  an information leak when retrieving a memo or transparent output (bulk or incremental sync)
- No method takes an address, a txid, or a wallet-chosen filter
- Chain verification (headers, ZIP 244 digests, FlyClient proofs) is opt-in & data-endpoints
  are specified

# Motivation

In version 1:

- a client computes up to 65,535 hashes to build the note commitment Merkle path for each of its
  notes. This accounts for a substantial fraction of scanning CPU
- `GetTransaction` reveals the txid of every memo fetched
- transparent methods reveal and link the wallet's addresses
- no method serves the ZIP 221 history tree or the ZIP 244 digests, so a client cannot
  check what it is served

# Privacy Implications

- Scanning, the tip stream, and verification over the scanned range take no input from a
  wallet's contents. They reveal the scanned range and its timing, and so the wallet's
  birthday to within one segment.
- A synced wallet makes no request that depends on its contents, other than
  `SendTransaction`.
- Retrieval reveals each block requested, as do `GetBlockAuth` and each leaf of a
  `GetHistoryProof`, to a server that can link the request to the
  wallet by network path or timing. [Client operation](#clientoperation) recommends
  measures that limit this, and do not prevent it.

# Requirements

- No request reveals viewing keys, addresses, nullifiers, or note positions, and none
  other than `SendTransaction` reveals a txid
- Bandwidth between client and server is kept low, weighed against overall sync
  performance
- Verification is practical and efficient for clients

# Non-requirements

- Hiding which ranges a client scans (from passive observer or malicious indexer)
- Constant-bandwidth transport

# Specification

## Light client protocol

The light client protocol is `IndexService`. Its messages and methods are in
[Light client protocol definitions](#lightclientprotocoldefinitions).

### Sync

Segments (length 1024: TODO: Evaluate other tunings) fix where frontiers are served
([Note commitment trees](#notecommitmenttrees)) and where decoy windows begin
([Client operation](#clientoperation)). A client MUST start each scan at a segment's
first block.

| Phase                  | Method                                  |
| ---------------------- | --------------------------------------- |
| Start                  | `GetServerInfo`                         |
| Subtree roots          | `GetSubtreeRoots`                       |
| Each scan start        | `GetFrontiers`                          |
| Blocks                 | `GetCompactBlockRange`                  |
| Hits in compact blocks | `GetBlock`, per [Retrieval](#retrieval) |
| Tip and mempool        | `StreamTip`                             |
| Send                   | `SendTransaction`                       |
| Optional               | [Verification](#verificationprotocol)   |

A client chooses the block at which it switches from `GetCompactBlockRange` to
`StreamTip`. A client following the tip SHOULD use `StreamTip`: a block received in full
needs no retrieval.

### Server info

In `GetServerInfoResponse`, `protocol_version` is per [Versioning](#versioning), and
`upgrades` lists every network upgrade with a known activation height, in increasing height order.
`capabilities` lists what the server serves:

- `CAPABILITY_LIGHT_CLIENT`: `IndexService`
- `CAPABILITY_VERIFICATION`: `VerificationService`
  ([Verification protocol](#verificationprotocol))

### Blocks

`CompactBlock` holds a `CompactTx` for each transaction with a Sapling spend or output,
or an Orchard-pool or Ironwood-pool Action. `Block` holds a `Transaction` for every
transaction, with each output's `enc_ciphertext`, `cv` or `cv_net`, and
`out_ciphertext`.

`vin` and `vout` hold a transaction's legacy inputs and outputs. From NU8 [^zip-0280],
`pq_vin` and `pq_vout` hold the PQ inputs and PQ outputs of its transparent bundle
[^zip-0248], each in list order. Legacy and PQ outputs share one outpoint index space:
`pq_vout[j]` has index $n + j$, where $n$ is the length of `vout`.

A request names a block by its height on the server's best chain. Only
`StreamTipRequest.from` carries a hash. A range includes both `start_height` and
`end_height`, and is sent in order from `start_height`: descending when `start_height` is
the greater.

Every block hash and txid, in every message, is in the byte order of the block header and
transaction encodings: the reverse of the order that RPC interfaces and block explorers
display.

### Tip stream

A server MUST accept a `StreamTipRequest.from` that is on its best chain and at most 100
blocks (TODO: Evaluate other tunings) below its best tip. It MAY accept a lower one, and
otherwise returns `OUT_OF_RANGE`, or `NOT_FOUND` for a `from` not on its best chain. The
server sends:

1. `block` for each best-chain block after `from`;
1. `mempool_add` for each mempool transaction;
1. then, as they occur: `rollback` to the last common block on a reorganization followed
   by the new blocks, `block` for each new block, `mempool_add` for each new mempool
   transaction, and `mempool_remove` with the txid of each transaction leaving the
   mempool other than by inclusion in a sent block;
1. `tip`, the server's best tip, whenever 30 seconds (TODO: Evaluate other tunings) pass
   without another event.

A client SHOULD treat a stream with no event for 90 seconds as failed.

### Note commitment trees

```text
level                                   how a client obtains

32               root                   hashes it (~24 hashes per anchor)
                /    \
16          node      node              tree_nodes, GetSubtreeRoots (~1 hash per 65k actions not scanned)
           /    \
8       node    node                    tree_nodes
────────────────────────────────────────────────────────────────
1..7    /  \
     node  node                         hashes it (at most 255 hashes per note addressed to the wallet)
     / \   / \
0   cm cm cm cm                         CompactBlock
```

When a block completes a node at level 8 or above, that block carries the node in
`tree_nodes`. A client hashes only below level 8, in the 256-leaf subtrees that hold its
notes.

Each pool's note commitment tree is that of the Zcash protocol specification [^protocol-merkletree],
of depth 32 with note commitments (`cm`) as its leaves. Node $(\ell, i)$ covers leaves
$[i \cdot 2^{\ell}, (i + 1) \cdot 2^{\ell})$ and is encoded as its 32-byte hash. It is
**complete** at tree size $s$ when $(i + 1) \cdot 2^{\ell} \leq s$. $E_\ell$ is the empty
root at level $\ell$.

- **`tree_nodes`**, in every block: each node $(\ell, i)$ with $8 \leq \ell < 32$ that is
  complete after the block and not before it, $s < (i + 1) \cdot 2^{\ell} \leq s'$,
  ordered by level then index, where $s$ and $s'$ are the tree sizes before and after
  the block.
- **`GetFrontiers`**, for segment $g$: `block`, the last block before the segment (height
  $1024 \cdot g - 1$), its `chain_metadata`, and for each pool, with $s$ its tree size
  after that block, node $(\ell, \lfloor s / 2^{\ell} \rfloor - 1)$ for each set bit
  $\ell$ of $s$, in increasing $\ell$. For segment 0, `block` is unset and the frontiers
  are empty. A segment that starts above the best tip is `OUT_OF_RANGE`.
- **`GetSubtreeRoots`**, for one pool: each complete node $(16, i)$ with
  $i \geq$ `start_index`, in increasing $i$, with the hash and height of the block that
  completed it, and at most `max_entries` of them (0: no limit).

`ChainMetadata` holds each pool's tree size after the block. A client MUST discard a
`GetFrontiers` response whose `block.hash` is not the `prev_hash` of the segment's first
block: the chain has reorganized.

Neither `GetSubtreeRoots` field may depend on the wallet's notes: for `start_index` a
client MUST send 0, or the number of roots it already holds. With these roots a client
builds a note commitment Merkle path after scanning only the blocks that cover the note's
level-16 subtree and those that cover the anchor's.

A note commitment Merkle path to an anchor at tree size $S$ takes nodes left of the scan
start from `GetFrontiers`, and $E_\ell$ for nodes right of leaf $S$. The client
hashes the nodes that hold leaf $S$.

### Filters

`CompactBlock.transparent_filter` is a BIP 158 [^BIP158] Golomb-coded set over the block's
transparent items, encoded as in BIP 158 (the item count $N$ as a CompactSize, then the
set), with $P = 28$, $M = 401884653$ (TODO: Evaluate other tunings) and the first 16 bytes
of the block's hash as the SipHash-2-4 key. Its items, per transaction:

- $\mathtt{0x10} \,\|\, \mathsf{scriptPubKey}$ per legacy output, except empty or
  `OP_RETURN`;
- $\mathtt{0x11} \,\|\, \mathsf{txid} \,\|\, \mathsf{I2LEOSP}_{32}(\mathsf{index})$ per
  non-coinbase input, legacy or PQ;
- $\mathtt{0x12} \,\|\, \mathsf{format} \,\|\, \mathsf{scheme} \,\|\, \mathsf{commitment}$
  per PQ output. A PQ receiver [^zip-0273] is $\mathsf{scheme} \,\|\, \mathsf{commitment}$
  in format 0.

In a block received in full, clients match these against `vin`, `vout`, `pq_vin` and
`pq_vout` instead.

```text
search_filter(compact_block, transparent_addresses[], pq_receivers[], unspent_outputs[]) -> bool:
    key     = CompactBlock.hash[0..16]
    N, set  = decode(CompactBlock.transparent_filter)
    queries = { 0x10 || scriptPubKey(address)   for address in transparent_addresses }
            ∪ { 0x12 || 0x00 || receiver        for receiver in pq_receivers }
            ∪ { 0x11 || txid || index           for (txid, index) in unspent_outputs }
    for query in queries:
        if (SipHash-2-4(key, query) * N * M) >> 64 in set:
            return true
    return false
```

On `true` the client retrieves the block ([Retrieval](#retrieval)) and compares its inputs
and outputs with its queries: a query matches a block that does not hold it about once in $M$
times.

Measured on Mainnet, November 2026, on one core:

| Quantity                       | 40 queries       | 4096 queries    |
| ------------------------------ | ---------------- | --------------- |
| Time                           | 0.7 µs per block | 81 µs per block |
| Time, $2^{22}$ blocks          | 3 s              | 340 s           |
| False matches, $2^{22}$ blocks | 0.4              | 43              |

A filter takes about 3.8 bytes per item, 370 bytes per block on average: 1.3 GB for the
whole chain, a tenth of the 13.2 GB of transparent inputs and outputs it stands for.

### Retrieval

A client retrieves a block it holds only in compact form with `GetBlock` when the block
holds a note received by the wallet, spends a note of the wallet, or matches its
transparent filter queries.

A client MUST discard a returned block whose `hash` differs from the one it holds for
that height: the chain has reorganized.

A `GetBlock` retrieval reveals the block requested to the indexer
([Client operation](#clientoperation)).

### Client operation

Wallets SHOULD use the best-available anonymity and obfuscation when performing `GetBlock`
point-queries for transparent transactions and shielded memos.

- **Decoys:** a client MAY hide the blocks it retrieves among decoys. One that does
  SHOULD send `GetBlock` only in batches of this shape, so that wallets look alike:
  - **Window:** the 16 segments (TODO: Evaluate other tunings) with indices
    $[16 \cdot w, 16 \cdot w + 15]$, for window index $w$.
  - **Batch:** exactly 4 (TODO: Evaluate other tunings) requests per scanned window,
    plus further batches while retrievals for the window remain.
  - **Decoy:** the block of an item drawn uniformly from the window's Sapling outputs,
    Orchard-pool and Ironwood-pool Actions, nullifiers, and transparent filter items.
- **Timing:** a server that sees a client scan a window and then receives requests for
  its blocks can link them by timing. A client MAY send its batches only after its last
  `GetCompactBlockRange` has finished, with the windows in random order, and MAY scan
  over an anonymity network. It SHOULD NOT repeat a retrieval whose block it holds.
- **Unlinkable requests:** across requests it means to be unlinkable, a client MUST NOT
  use 0-RTT, TLS session resumption, or connection migration, and over `TRANSPORT_NYM`
  MUST use a new sender tag for each (by default a Nym client sends the same sender tag
  with every message to a recipient for as long as it runs). It SHOULD time each call's
  keepalive frames independently, with random jitter.
- **PIR:** a client MAY make a `GetBlock` or other point-query by private information retrieval, as
  specified separately.
- **Sending:** a wallet MUST send `SendTransaction` apart from any other batch, and use
  the best available anonymity.

### Light client protocol definitions

```protobuf
syntax = "proto3";

package zcash.lightclient.v2;

// Compact data

message ChainMetadata {
  uint64 sapling_commitment_tree_size = 1;
  uint64 orchard_commitment_tree_size = 2;
  uint64 ironwood_commitment_tree_size = 3;
}

message TreeNodes {
  repeated bytes sapling = 1;
  repeated bytes orchard = 2;
  repeated bytes ironwood = 3;
}

message TreeFrontier {
  repeated bytes nodes = 1;
}

message TreeFrontiers {
  TreeFrontier sapling = 1;
  TreeFrontier orchard = 2;
  TreeFrontier ironwood = 3;
}

message CompactBlock {
  uint64 height = 1;
  bytes hash = 2;
  bytes prev_hash = 3;
  uint32 time = 4;
  repeated CompactTx vtx = 5;
  ChainMetadata chain_metadata = 6;
  TreeNodes tree_nodes = 7;
  bytes transparent_filter = 8;
}

message CompactTx {
  uint64 index = 1;
  bytes txid = 2;
  uint32 fee = 3;
  repeated CompactSaplingSpend spends = 4;
  repeated CompactSaplingOutput outputs = 5;
  repeated CompactOrchardAction actions = 6;
  repeated CompactOrchardAction ironwood_actions = 7;
}

message CompactSaplingSpend {
  bytes nf = 1;
}

message CompactSaplingOutput {
  bytes cmu = 1; // [32]
  bytes ephemeral_key = 2; // [32]
  bytes ciphertext = 3; // [52]
}

message CompactOrchardAction {
  bytes nullifier = 1; // [32]
  bytes cmx = 2; // [32]
  bytes ephemeral_key = 3; // [32]
  bytes ciphertext = 4; // [52]
}

// Full data

message Block {
  uint64 height = 1;
  bytes hash = 2;
  bytes prev_hash = 3;
  uint32 time = 4;
  repeated Transaction vtx = 5;
  ChainMetadata chain_metadata = 6;
  TreeNodes tree_nodes = 7;
}

message Transaction {
  uint64 index = 1;
  bytes txid = 2;
  uint32 fee = 3;
  repeated SaplingSpend spends = 4;
  repeated SaplingOutput outputs = 5;
  repeated OrchardAction actions = 6;
  repeated OrchardAction ironwood_actions = 7;
  repeated TxIn vin = 8;
  repeated TxOut vout = 9;
  repeated PqTxIn pq_vin = 10;
  repeated PqTxOut pq_vout = 11;
}

message SaplingSpend {
  bytes nf = 1;
}

message SaplingOutput {
  bytes cmu = 1; // [32]
  bytes ephemeral_key = 2; // [32]
  bytes enc_ciphertext = 3; // [580]
  bytes cv = 4; // [32]
  bytes out_ciphertext = 5; // [80]
}

message OrchardAction {
  bytes nullifier = 1; // [32]
  bytes cmx = 2; // [32]
  bytes ephemeral_key = 3; // [32]
  bytes enc_ciphertext = 4; // [580]
  bytes cv_net = 5; // [32]
  bytes out_ciphertext = 6; // [80]
}

message TxIn {
  bytes prevout_txid = 1;
  uint32 prevout_index = 2;
}

message TxOut {
  uint64 value = 1;
  bytes script_pub_key = 2;
}

message PqTxIn {
  bytes prevout_txid = 1;
  uint32 prevout_index = 2;
  uint32 sequence = 3;
}

message PqTxOut {
  uint64 value = 1;
  uint32 format = 2;
  uint32 scheme = 3;
  bytes commitment = 4; // [32]
}

// Shared

enum SendResult {
  SEND_RESULT_ACCEPTED = 0;
  SEND_RESULT_ALREADY_KNOWN = 1;
  SEND_RESULT_REJECTED = 2;
}

message BlockId {
  uint64 height = 1;
  bytes hash = 2;
}

// Requests and responses

message GetCompactBlockRangeRequest {
  uint64 start_height = 1;
  uint64 end_height = 2;
}

message GetCompactBlockRangeResponse {
  CompactBlock block = 1;
}

message GetBlockRequest {
  uint64 height = 1;
}

message GetBlockResponse {
  Block block = 1;
}

message StreamTipRequest {
  BlockId from = 1;
}

message StreamTipResponse {
  oneof event {
    Block block = 1;
    BlockId rollback = 2;
    Transaction mempool_add = 3;
    bytes mempool_remove = 4;
    BlockId tip = 5;
  }
}

message SendTransactionRequest {
  bytes transaction = 1;
}

enum RejectReason {
  REJECT_REASON_INVALID = 0;
  REJECT_REASON_EXPIRED = 1;
  REJECT_REASON_DOUBLE_SPEND = 2;
  REJECT_REASON_FEE_TOO_LOW = 3;
}

message SendTransactionResponse {
  SendResult result = 1;
  RejectReason reject_reason = 2;
}

message NetworkUpgrade {
  string name = 1;
  uint32 consensus_branch_id = 2;
  uint64 activation_height = 3;
}

enum Transport {
  TRANSPORT_GRPC = 0;
  TRANSPORT_QUIC = 1;
  TRANSPORT_TOR = 2;
  TRANSPORT_NYM = 3;
  TRANSPORT_IROH = 4;
}

message TransportEndpoint {
  Transport transport = 1;
  string address = 2;
  bytes public_key = 3;
}

message GetServerInfoRequest {}

enum Capability {
  CAPABILITY_LIGHT_CLIENT = 0;
  CAPABILITY_VERIFICATION = 1;
}

message GetServerInfoResponse {
  string protocol_version = 1;
  bytes genesis_hash = 2;
  BlockId tip = 3;
  repeated NetworkUpgrade upgrades = 4;
  string server_name = 5;
  string server_version = 6;
  repeated TransportEndpoint transports = 7;
  repeated Capability capabilities = 8;
}

enum Pool {
  POOL_SAPLING = 0;
  POOL_ORCHARD = 1;
  POOL_IRONWOOD = 2;
}

message GetSubtreeRootsRequest {
  Pool pool = 1;
  uint32 start_index = 2;
  uint32 max_entries = 3;
}

message GetSubtreeRootsResponse {
  uint32 index = 1;
  bytes root = 2;
  bytes completing_hash = 3;
  uint64 completing_height = 4;
}

message GetFrontiersRequest {
  uint64 segment = 1;
}

message GetFrontiersResponse {
  BlockId block = 1;
  ChainMetadata chain_metadata = 2;
  TreeFrontiers frontiers = 3;
}

service IndexService {
  rpc GetCompactBlockRange(GetCompactBlockRangeRequest) returns (stream GetCompactBlockRangeResponse) {}
  rpc GetBlock(GetBlockRequest) returns (GetBlockResponse) {}
  rpc StreamTip(StreamTipRequest) returns (stream StreamTipResponse) {}
  rpc SendTransaction(SendTransactionRequest) returns (SendTransactionResponse) {}
  rpc GetServerInfo(GetServerInfoRequest) returns (GetServerInfoResponse) {}
  rpc GetSubtreeRoots(GetSubtreeRootsRequest) returns (stream GetSubtreeRootsResponse) {}
  rpc GetFrontiers(GetFrontiersRequest) returns (GetFrontiersResponse) {}
}
```

### Rationale for the light client protocol

<details>
<summary>Click to show/hide</summary>

Figures are from Mainnet samples, November 2026.

- **Tree nodes from level 8:** about 0.25 bytes per leaf; a client hashes only the
  256-leaf subtrees that hold its notes.
- **Frontiers by request:** as `GetTreeState` in version 1, but only at segment starts, so
  the request reveals no more than the scan that follows it. Sending them in each
  segment's first block would cost every client about 13 hashes per pool per segment.
- **Full blocks at the tip:** about 0.9–2.5 kbit/s, in place of selective memo and
  transparent requests.
- **Compact blocks for history:** full data across history would add about 96 GB per
  rescan.
- **No fixed switch point:** a server only has to bound how far back it streams full
  blocks; where a client switches affects that client alone.
- **Per-block filter key:** scripts recur (64.5% of appearances), so a fixed key would
  repeat a script's false match in every block that holds it.
- **$P = 28$:** a false match costs a block retrieval. A full rescan expects about 11 for
  $2^{10}$ queries. BIP 158's $P = 19$ would save 9 bits per item, about 0.4 GB over the
  chain, and expect about 5,500.
- **Item-sampled decoys:** real requests fall on blocks in proportion to their items.
- **Subtree roots:** as in version 1, a note is spendable before the blocks between it
  and the anchor are scanned. The request is the same for every wallet.
- **PQ transparent data in the baseline:** `protocol_version` is the only signal. Every
  2.0 server sends PQ items in the filter and PQ lists in full blocks, so one filter
  definition holds for `GetFilterHeaders` across servers. No method takes an address, so
  none needs a PQ form.
- **No index in `PqTxOut`:** a `Transaction` holds every legacy output, so the index
  follows from the length of `vout`.
- **`PqTxIn.sequence`:** ZIP 248 hashes PQ inputs and outputs into one digest (T.3.0d), so
  a client cannot check `pq_vout` without each PQ input's `nSequence`.

</details>

## Verification protocol

The verification protocol is `VerificationService`. Its messages and methods are in
[Verification protocol definitions](#verificationprotocoldefinitions).

By default a client trusts its server for chain data. A verifying client:

- recomputes each version 5 or 6 txid (ZIP 244 [^zip-0244], ZIP 229 [^zip-0229]) from
  `CompactTx` or `Transaction` plus the `DigestNodes` from `GetBlockAuth` or
  `GetBlockRangeAuth`, then the Merkle root, and compares it with the header's
  $\mathsf{hashMerkleRoot}$, rejecting duplicate txids. A `DigestNodes` field is unset
  where the transaction has nothing for it to digest, and ZIP 244 gives the digest of the
  empty component;
- takes the txid of a version 4 or earlier transaction from `TxAuthData.txid`, and cannot
  check that transaction's contents against it;
- for a `Transaction`, recomputes `transparent_digest` (ZIP 244, T.2) from
  `prevouts_digest` over `vin`, `DigestNodes.sequence_digest`, and `outputs_digest` over
  `vout`, and uses that in the txid in place of `DigestNodes.transparent_digest`. The
  `vin` of a version 5 or 6 coinbase transaction holds its one input, with the null outpoint.
  It likewise recomputes each memos digest from `enc_ciphertext`, and
  `sapling_outputs_noncompact_digest` from `cv`, `enc_ciphertext` and `out_ciphertext`;
- verifies `GetHistoryProof` per ZIP 221 and ZIP 244, receives the tip header before
  choosing FlyClient [^flyclient] samples (sampling parameters: TODO: Evaluate other
  tunings) with
  unpredictable randomness, verifies every
  accepted header's Equihash solution and target, and verifies recent and pre-Heartwood
  headers linearly or against a trusted checkpoint;
- checks Sapling, Orchard, and Ironwood frontiers and note commitment Merkle paths against
  the committed root:
  $\mathsf{hashFinalSaplingRoot}$ for Sapling before Heartwood, otherwise
  $\mathsf{hashLatestSaplingRoot}$, $\mathsf{hashLatestOrchardRoot}$, or (from NU6.3
  [^zip-0258]) $\mathsf{hashLatestIronwoodRoot}$ in the block's ZIP 221 [^zip-0221]
  history tree leaf;
- compares `GetFilterHeaders` across servers, where
  $\mathsf{header}_h = \mathsf{BLAKE2b\text{-}256}(\texttt{"ZcashLCFilterHdr"},
  \mathsf{BLAKE2b\text{-}256}(\texttt{"ZcashLCFilterHsh"}, \mathsf{filter}_h) \,\|\,
  \mathsf{header}_{h-1})$ over the best chain's transparent filters, with
  $\mathsf{header}_{-1}$ all zeros.

`GetHistoryProof` proves leaves of the ZIP 221 history tree that the block at `tip_height`
commits to. ZIP 221 starts a new tree at each network upgrade, so the tree's leaves are
the blocks from the last activation height below `tip_height` to `tip_height - 1`. A
`leaf_heights` entry outside them, or a `tip_height` at or below Heartwood activation, is
`INVALID_ARGUMENT`. A client MUST reject a response whose `tip_header` is not the header
it held when it chose its samples. The tree's first block is the only link to the earlier
upgrade's tree: a client always proves it as a leaf, then repeats with that block as
`tip_height`.

- `work_points`: FlyClient samples by work, not height. Each is a 32-byte integer $w$,
  encoded as `nSubTreeTotalWork`, and selects the leaf $j$ with $W_j \leq w < W_{j+1}$,
  where $W_j$ is the total work of the leaves before $j$. A $w$ at or above the tree's
  total work is `INVALID_ARGUMENT`. `leaves` holds the `leaf_heights` leaves, then the
  `work_points` leaves, each in request order.
- `peaks`: the tree's peaks, leftmost first. `nodes`: every sibling on a path from a
  proven leaf to its peak, each once, ordered by level (lowest first), then left to right.
  Each node is in ZIP 221's serialization for the tree's upgrade (ZIP 258 from NU6.3).
- `auth_data_root` and `block_commitments_terminator`: the rest of the tip's
  $\mathsf{hashBlockCommitments}$ preimage (ZIP 244), empty before NU5.
  `HistoryNodeProof.auth_data_root` is the same for the leaf's block.

For each leaf, a client checks `leaf_node` against `leaf_header`, then combines nodes as
in ZIP 221 ("Tree nodes and hashing") twice:

- the leaf with its siblings up to its peak, and the peaks to the root that `tip_header`
  commits to;
- the peaks left of its peak, then the left siblings on its path from the highest down, to
  the root that `leaf_header` commits to (FlyClient, Algorithm 2). Their work totals
  $W_j$. The tree's first block has no such nodes, and is not checked this way.

### Verification protocol definitions

```protobuf
// Continues the protobuf file of "Light client protocol definitions": same syntax and
// package, and its messages (such as BlockId) are in scope here.

message FilterHeader {
  uint64 height = 1;
  bytes header = 2;
}

message HistoryNodeProof {
  uint64 leaf_height = 1;
  bytes leaf_header = 2;
  bytes leaf_node = 3;
  bytes auth_data_root = 4;
}

message HistoryProof {
  bytes tip_header = 1;
  bytes auth_data_root = 2;
  bytes block_commitments_terminator = 3;
  repeated bytes peaks = 4;
  repeated HistoryNodeProof leaves = 5;
  repeated bytes nodes = 6;
}

message DigestNodes {
  uint32 tx_version = 1;
  bytes header_digest = 2;
  bytes transparent_digest = 3;
  bytes sapling_spends_noncompact_digest = 4;
  bytes sapling_outputs_memos_digest = 5;
  bytes sapling_outputs_noncompact_digest = 6;
  int64 sapling_value_balance = 7;
  bytes orchard_memos_digest = 8;
  bytes orchard_noncompact_digest = 9;
  uint32 orchard_flags = 10;
  int64 orchard_value_balance = 11;
  bytes orchard_anchor = 12;
  bytes ironwood_memos_digest = 13;
  bytes ironwood_noncompact_digest = 14;
  uint32 ironwood_flags = 15;
  int64 ironwood_value_balance = 16;
  bytes sequence_digest = 17;
}

message TxAuthData {
  oneof data {
    bytes txid = 1;
    DigestNodes digests = 2;
  }
}

message BlockAuth {
  uint64 height = 1;
  bytes header = 2;
  repeated TxAuthData transactions = 3;
}

// Requests and responses

message GetBlockAuthRequest {
  uint64 height = 1;
}

message GetBlockAuthResponse {
  BlockAuth block_auth = 1;
}

message GetBlockRangeAuthRequest {
  uint64 start_height = 1;
  uint64 end_height = 2;
}

message GetBlockRangeAuthResponse {
  BlockAuth block_auth = 1;
}

message GetHistoryProofRequest {
  uint64 tip_height = 1;
  repeated uint64 leaf_heights = 2;
  repeated bytes work_points = 3;
}

message GetHistoryProofResponse {
  HistoryProof history_proof = 1;
}

message GetFilterHeadersRequest {
  uint64 start_height = 1;
  uint64 end_height = 2;
}

message GetFilterHeadersResponse {
  FilterHeader filter_header = 1;
}

service VerificationService {
  rpc GetBlockAuth(GetBlockAuthRequest) returns (GetBlockAuthResponse) {}
  rpc GetBlockRangeAuth(GetBlockRangeAuthRequest) returns (stream GetBlockRangeAuthResponse) {}
  rpc GetHistoryProof(GetHistoryProofRequest) returns (GetHistoryProofResponse) {}
  rpc GetFilterHeaders(GetFilterHeadersRequest) returns (stream GetFilterHeadersResponse) {}
}
```

## Wire protocol

These rules apply to every method of both protocols.

### Transports

A server lists every endpoint it serves in `GetServerInfoResponse.transports`. On every
transport, `genesis_hash` in `GetServerInfo` names the network.

| Transport        | `address`                  | Security                                                                                                                                            | Calls                                                                |
| ---------------- | -------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| `TRANSPORT_GRPC` | `https://host[:port]`      | TLS 1.3, server authenticated by WebPKI                                                                                                             | gRPC over HTTP/2 [^grpc-http2], or gRPC-Web [^grpc-web] for browsers |
| `TRANSPORT_QUIC` | `host:port` (UDP)          | QUIC v1 [^rfc9000] with TLS 1.3 [^rfc9001]; server authenticated by WebPKI, or by `public_key` as a raw public key [^rfc7250]; ALPN [^rfc7301] `h3` | One bidirectional stream per call, [call framing](#callframing)      |
| `TRANSPORT_IROH` | Endpoint ID, 64 hex digits | iroh 1.x [^iroh-v1]: QUIC with TLS 1.3, authenticated with public keys [^rfc7250]; the server's key is the endpoint ID; ALPN [^rfc7301] `h3`        | One bidirectional stream per call, [call framing](#callframing)      |
| `TRANSPORT_TOR`  | `<v3 onion>.onion:port`    | Version 3 onion service [^tor-rend-spec], authenticated by its address                                                                              | One Tor stream per call, [call framing](#callframing)                |
| `TRANSPORT_NYM`  | Nym recipient address      | Nym end-to-end encryption to the recipient; replies over SURBs                                                                                      | One Nym stream [^nym-stream] per call, [call framing](#callframing)  |

A `TRANSPORT_IROH` server MUST publish its addresses under its endpoint ID on the
BitTorrent Mainline DHT, so that clients can discover the endpoint from the DHT.

### Call framing

Call framing follows the gRPC specification [^grpc-http2] without HTTP/2, so that it runs
on any bidirectional stream. The message frame, method paths and status codes are gRPC's.
The path and status are carried as frames instead of in HTTP/2 headers and trailers.

Each call is one bidirectional stream: an ordered, reliable sequence of bytes in each
direction. A client opens a new stream for each call, and calls on different streams are
independent.

Each stream carries only frames:

```text
frame:  [<flag> <length> <body>]
bytes:    1      4        length
```

| Flag   | Frame     | Sent by        | Body                                                                         |
| ------ | --------- | -------------- | ---------------------------------------------------------------------------- |
| `0x00` | Message   | client, server | A call's first frame: the method's gRPC path. Otherwise one protobuf message |
| `0x20` | Cancel    | client         | Empty; ends the call                                                         |
| `0x40` | Keepalive | client, server | Empty                                                                        |
| `0x80` | Status    | server         | One byte, the gRPC code of the [Errors](#errors) status; ends the call       |

A frame's `length` is big-endian. A receiver MUST skip a frame whose flag it does not
know.

```text
// Client connects
client->server  [<0x00> <length> </zcash.lightclient.v2.IndexService/GetServerInfo>] [<0x00> <length> <GetServerInfoRequest>]
server->client  [<0x00> <length> <GetServerInfoResponse>] [<0x80> <1> <status code>]

// Client catches up
client->server  [<0x00> <length> </zcash.lightclient.v2.IndexService/GetCompactBlockRange>] [<0x00> <length> <GetCompactBlockRangeRequest>]
server->client  [<0x00> <length> <GetCompactBlockRangeResponse>] ... [<0x80> <1> <status code>]

// Client Initiates Tip of Chain Stream
client->server  [<0x00> <length> </zcash.lightclient.v2.IndexService/StreamTip>] [<0x00> <length> <StreamTipRequest>] [<0x40> <0>] ... [<0x20> <0>]
server->client  [<0x00> <length> <StreamTipResponse>] ... [<0x40> <0>] ... [<0x00> <length> <StreamTipResponse>] ...
```

1. The client writes two message frames: the method's gRPC path, then the request.
1. The server writes a message frame for each response, then a status frame.
1. While the call is open, each side writes a keepalive frame whenever 30 seconds pass
   without it writing a frame. Either side MAY end a call on which it has received no
   frame for 90 seconds; a server does so with `RESOURCE_EXHAUSTED`.
1. A client cancels a call with a cancel frame, or by closing or resetting its stream.
   The server stops work on the call and writes nothing further.

### Errors

Every response uses one of these status codes, with no message and no details:

```text
OK                  success
INVALID_ARGUMENT    request violates this specification
NOT_FOUND           `StreamTipRequest.from` absent from the best chain
OUT_OF_RANGE        height above the best tip, or a `StreamTipRequest.from` the server does not accept
UNAVAILABLE         server not ready
RESOURCE_EXHAUSTED  server limit exceeded
UNIMPLEMENTED       method the server does not serve
```

```text
SEND_RESULT_ACCEPTED       accepted into the mempool
SEND_RESULT_ALREADY_KNOWN  already in the mempool or on the best chain
SEND_RESULT_REJECTED       any other outcome
```

```text
REJECT_REASON_EXPIRED       expiry height at or below the best tip
REJECT_REASON_DOUBLE_SPEND  spends a nullifier or outpoint already spent on the best chain or in the mempool
REJECT_REASON_FEE_TOO_LOW   fee below the ZIP 317 conventional fee
REJECT_REASON_INVALID       any other failure
```

### Versioning

`protocol_version` is `2.MINOR.PATCH`. A client MUST refuse a server whose value does not
parse or whose major version is not 2, and ignores `PATCH` (editorial changes to this
ZIP).

- **Major:** the package (`zcash.lightclient.v2`), which every method path carries. It
  changes only for an incompatible change.
- **Minor:** the mandatory baseline. A server reporting `2.N` serves every mandatory
  method and field of 2.0 through 2.N.
- **`capabilities`:** everything optional. A capability that a later minor version makes
  mandatory stays listed.

A minor version adds methods, fields, enum values, and capabilities; a new shielded pool
is new fields, in the minor version of its network upgrade. It never removes or reuses a
method name, field number, or enum value, changes a field's type or meaning, or makes a
response invalid for a client of an earlier minor version. A client MUST NOT rely on a
request field of 2.N unless the server reports at least 2.N.

So that later minor versions stay compatible:

- a server MUST answer a method it does not serve or does not know with `UNIMPLEMENTED`;
- a client MUST ignore unknown fields, and a message whose `oneof` holds no case it
  knows;
- a client MUST skip a `TransportEndpoint` with an unknown `transport`, and treat an
  unknown `RejectReason` as `REJECT_REASON_INVALID` and an unknown `SendResult` as
  `SEND_RESULT_REJECTED`.

Method names and `Capability` and `Transport` values are permanent. A method's meaning
never changes incompatibly: a redesign is a new method.

### Version history

| Version | Changes         |
| ------- | --------------- |
| 2.0.0   | Initial version |

### Rationale for the wire protocol

<details>
<summary>Click to show/hide</summary>

- **iroh DHT lookup:** a long-term priority for this protocol. A server named only by its
  endpoint ID and found through the Mainline DHT needs no fixed address, no domain name,
  and no lookup service run by a single operator. iroh's default lookup instead resolves
  through DNS servers run by its maintainers, and its DHT lookup is opt-in.
- **No free-text errors:** they leak server and request state [^issue-434].

</details>

# Open issues

- Parameter values: tree node level (8), segment length (1024), guaranteed tip stream depth (100),
  retrieval window and batch (16 segments, 4 requests), filter $P$ (28).
- FlyClient for Zcash's difficulty adjustment: sampling parameters, and the checks on each
  path node's work, times and targets. The paper proves security only for epoch-based
  adjustment.
- Version 7 transactions (ZIP 248): `DigestNodes` and the verification procedure cover
  only version 5 and 6 txids, so a client cannot yet check `pq_vin` and `pq_vout` against
  a header.
- iroh DHT lookup: community-run DHT bootstrap nodes and pkarr relays for wallets.
- Whether a mandatory method can ever be removed within a major version.

# Appendix: Frontier example

This appendix is informative. Four blocks append 5, 2, 3, and 4 note commitments to an
empty tree, shown to level 3.

```text
block 1: 5 actions, tree size 0 -> 5
  2           <##>
             /    \
  1      [##]      [##]
         /  \      /  \
  0    [cm] [cm] [cm] [cm] <cm>  .    .    .    .    .    .    .    .    .    .    .

block 2: 2 actions, tree size 5 -> 7
  2           <##>
             /    \
  1       ##        ##       <##>
         /  \      /  \      /  \
  0     cm   cm   cm   cm   cm  [cm] <cm>  .    .    .    .    .    .    .    .    .

block 3: 3 actions, tree size 7 -> 10
  3                     <##>
                     /        \
  2            ##                 [##]
             /    \              /    \
  1       ##        ##        ##       [##]      <##>
         /  \      /  \      /  \      /  \      /  \
  0     cm   cm   cm   cm   cm   cm   cm  [cm] [cm] [cm]  .    .    .    .    .    .

block 4: 4 actions, tree size 10 -> 14
  3                     <##>
                     /        \
  2            ##                  ##                 <##>
             /    \              /    \              /    \
  1       ##        ##        ##        ##        ##       [##]      <##>
         /  \      /  \      /  \      /  \      /  \      /  \      /  \
  0     cm   cm   cm   cm   cm   cm   cm   cm   cm   cm  [cm] [cm] [cm] [cm]  .    .

 cm   note commitment (a leaf, level 0)
 ##   node above the leaves, complete
 .    empty leaf
< >   on the frontier after the block
[ ]   added or completed by the block, not on the frontier
The number at the left of each row is its level.

TreeFrontier.nodes from GetFrontiers, were the next block the first of a segment:

after block   tree size s   nodes (32 bytes each)   level and index of each, from s
1              5 = 0101b    [cm, ##]                (0,4) (2,0)
2              7 = 0111b    [cm, ##, ##]            (0,6) (1,2) (2,0)
3             10 = 1010b    [##, ##]                (1,4) (3,0)
4             14 = 1110b    [##, ##, ##]            (1,6) (2,2) (3,0)
```

`nodes` holds only the hashes, lowest level first. Neither level nor index is sent: the
$k$th hash is for the $k$th 1 bit $\ell$ of $s$, counting from the lowest, at index
$\lfloor s / 2^{\ell} \rfloor - 1$.

The frontier has one node for each 1 bit of the tree size. When a block completes a
frontier node's right sibling, the two hash into their parent, which replaces them: block 3
replaces $(0,6)$, $(1,2)$ and $(2,0)$ with $(3,0)$.

# Reference implementation

In progress: Zingod (server) and pepper-sync (client).

# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^zip-0317]: [ZIP 317: Proportional Transfer Fee Mechanism](zip-0317.rst)

[^grpc-http2]: [gRPC over HTTP2](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-HTTP2.md)

[^grpc-web]: [gRPC Web](https://github.com/grpc/grpc/blob/master/doc/PROTOCOL-WEB.md)

[^rfc9000]: [RFC 9000: QUIC: A UDP-Based Multiplexed and Secure Transport](https://www.rfc-editor.org/rfc/rfc9000.html)

[^rfc9001]: [RFC 9001: Using TLS to Secure QUIC](https://www.rfc-editor.org/rfc/rfc9001.html)

[^rfc7250]: [RFC 7250: Using Raw Public Keys in TLS and DTLS](https://www.rfc-editor.org/rfc/rfc7250.html)

[^rfc7301]: [RFC 7301: TLS Application-Layer Protocol Negotiation Extension](https://www.rfc-editor.org/rfc/rfc7301.html)

[^iroh-v1]: [iroh, version 1.x (source code)](https://github.com/n0-computer/iroh)

[^tor-rend-spec]: [Tor Rendezvous Specification - Version 3](https://spec.torproject.org/rend-spec/)

[^nym-stream]: [Nym SDK: Mixnet streams](https://nymtech.net/docs/developers/rust/stream/tutorial)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)

[^protocol-merkletree]: [Zcash Protocol Specification. Section 3.8: Note Commitment Trees](protocol/protocol.pdf#merkletree)

[^protocol-merklepath]: [Zcash Protocol Specification. Section 4.9: Merkle Path Validity](protocol/protocol.pdf#merklepath)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^BIP158]: [BIP 158: Compact Block Filters for Light Clients](https://github.com/bitcoin/bips/blob/master/bip-0158.mediawiki)

[^zip-0244]: [ZIP 244: Transaction Identifier Non-Malleability](zip-0244.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^flyclient]: [Bünz, Kiffer, Luu, and Zamani. "FlyClient: Super-Light Clients for Cryptocurrencies." IEEE S&P 2020.](https://eprint.iacr.org/2019/226)

[^zip-0258]: [ZIP 258: Deployment of the NU6.3 Network Upgrade](zip-0258.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0280]: [ZIP 280: Deployment of the NU8 Network Upgrade](zip-0280.md)

[^zip-0221]: [ZIP 221: FlyClient - Consensus-Layer Changes](zip-0221.rst)

[^issue-434]: [zips#434: Privacy upgrades to the Zcash light client protocol](https://github.com/zcash/zips/issues/434)
