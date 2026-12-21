    ZIP: Unassigned
    Title: Light Client Protocol Extensions for Post-Quantum Transparent Outputs
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
            Gustavo Valverde <g.valverde02@gmail.com>
    Status: Draft
    Category: Standards / Ecosystem
    Created: 2026-12-09
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are
to be interpreted as described in BCP 14 [^BCP14] when, and only when,
they appear in all capitals.

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’ of the Zcash Protocol Specification
[^protocol-networks].

The term "light client" is to be interpreted as described in ZIP 307
[^zip-0307]. The terms "v7 transaction" and "bundle type" are to be
interpreted as described in ZIP 248 [^zip-0248]. The terms "PQ output",
"PQ input", "PQ coin", "format", "scheme", "commitment", "body", and
"PQ receiver" are to be interpreted as described in ZIP 273 [^zip-0273].
The terms "Unified Address", "Revision 2", and "Metadata Item" are to be
interpreted as described in ZIP 316 [^zip-0316].

This document defines the following terms:

Light wallet server
:   A proxy server (in ZIP 307 [^zip-0307] terminology) implementing the
    `CompactTxStreamer` gRPC service defined in `lightwallet-protocol`
    [^lightwallet-protocol], serving compact blocks and optionally
    address-indexed transparent queries.

Shared outpoint index
:   The zero-based index of an output in a v7 transaction's unified
    transparent outpoint space. If the transaction's transparent bundle has
    $n$ legacy transparent outputs and $m$ PQ outputs, the legacy outputs
    occupy indices $0 \ldots n - 1$, and PQ output $j \in \{0 \ldots m - 1\}$
    occupies index $n + j$.

PQ lookup address
:   A ZIP 316 Revision 2 transparent-including Unified Address (`tu` on
    Mainnet or `tutest` on Testnet) whose only receiver item is a single PQ
    receiver (provisional typecode `0x04`, ZIP 273 [^zip-0273]), optionally
    accompanied by valid ZIP 316 Metadata Items. Implementations that support
    Regtest use the corresponding `zcash_address` human-readable part
    (`turegtest`).

Canonical PQ lookup address
:   The lowercase encoding of a PQ lookup address with no Metadata Items,
    using the human-readable part of the active network.


# Abstract

This ZIP specifies additive extensions to `lightwallet-protocol`
[^lightwallet-protocol] for the post-quantum (PQ) transparent inputs and
outputs defined in ZIP 273 [^zip-0273] and the explicit v7 transaction fees
defined in ZIP 248 [^zip-0248] and ZIP 2002 [^zip-2002].

For compact block scanning, this ZIP adds `CompactPqTxOut`,
`CompactTx.pqVin`, `CompactTx.pqVout`, `PoolType.PQ_TRANSPARENT`, and
`LightdInfo.pqCompactSupport`. A light client can verify compact PQ support
and fetch PQ transparent data from `GetBlockRange` and `GetMempoolTx`
without disclosing its PQ receivers or addresses to the server. Each
`CompactPqTxOut` carries its shared outpoint index $n + j$ so clients can
track spends even when legacy `vout` is omitted.

For address-indexed lookups, this ZIP adds
`LightdInfo.pqTransparentSupport`, adds `PqOutputData` to
`GetAddressUtxosReply`, and extends the existing transparent address RPCs
to accept PQ lookup addresses and return both funding and spending
transactions. This lets wallets reuse existing transparent UTXO, balance,
and transaction lookup paths, with the same privacy trade-off as legacy
transparent address queries: the server learns which PQ receivers the
client queries.


# Motivation

ZIP 307 [^zip-0307] introduced the Zcash light client protocol for Sapling.
Later protocol additions (Orchard compact actions, transparent compact
outputs and `PoolType` filtering, Ironwood support, and `GetStandardFee`)
were specified in `zcash/lightwallet-protocol` [^lightwallet-protocol].
For NU8 [^zip-0280], ZIP 273 [^zip-0273] adds post-quantum transparent
inputs and outputs to the v7 transparent bundle. Existing light client
messages cannot represent these coins for three reasons:

* A PQ output does not carry a `scriptPubKey`. Instead, it carries a value,
  a `format` byte, a `scheme` byte, and a 32-byte `commitment` to the PQ
  spending script (its *body*), which is revealed and executed only when
  the coin is spent. Existing `TxOut` and `GetAddressUtxosReply` messages
  assume a `scriptPubKey` byte string.
* Legacy transparent outputs and PQ outputs share a single outpoint index
  space within a v7 transaction. PQ output $j$ has outpoint index $n + j$,
  where $n$ is the number of legacy transparent outputs in that
  transaction. If a server prunes legacy `vout` during compact streaming, a
  client cannot determine $n + j$ unless the server sends it.
* The existing transparent address methods accept only legacy t-addresses.
  `GetAddressUtxos` replies encode a `scriptPubKey`, the balance methods
  return an amount, and the history methods return raw transactions.
  Without explicit capability flags and error rules, a wallet talking to an
  older server could mistake an empty response for a zero balance or an
  unused receiver.

Separately, ZIP 248 [^zip-0248] and ZIP 2002 [^zip-2002] record a v7
transaction's fee explicitly as the value pool delta of bundle type `5`,
variant `0`. Even a stateless server can therefore populate `CompactTx.fee`
for non-coinbase v7 transactions that spend transparent or PQ inputs,
provided coinbase transactions (whose fee delta records fees collected
rather than paid) are handled separately.


# Privacy Implications

* When a light client scans PQ outputs and spends through `GetBlockRange`
  or `GetMempoolTx` with `PoolType.PQ_TRANSPARENT`, it matches its watched
  receivers locally. The server learns that the client requested PQ
  transparent data, which height ranges it requested, request timing, and
  any targeted `GetTransaction` follow-ups, but not which receivers the
  client watches.
* A light client that calls `GetTaddressTransactions`, `GetTaddressTxids`,
  `GetTaddressBalance`, `GetTaddressBalanceStream`, `GetAddressUtxos`, or
  `GetAddressUtxosStream` with PQ lookup addresses discloses every queried
  `(scheme, commitment)` pair to the server. Sending multiple addresses in
  one request or over one connection lets the server link those receivers
  and observe the client's discovery window (ZIP 333 [^zip-0333]). This is
  the same disclosure model as legacy transparent address RPCs.
* If a client sends Mainnet PQ lookup addresses to a server on another
  network without checking `LightdInfo.chainName` first, or sends Testnet
  PQ lookup addresses to a Regtest server that also reports `"test"`, the
  server learns those commitments before rejecting the address prefix.
* Returning canonical lowercase, metadata-free addresses in server replies
  avoids reflecting client-supplied metadata (such as Address Expiry) or
  casing back in UTXO responses.


# Requirements

* Existing clients continue to decode responses, keep the empty-filter pool
  default, and see no change in the meaning of existing fields. Unary
  `GetBlock` responses may carry the new PQ fields, and `CompactTx.fee` may
  be populated for v7 transactions.
* Servers advertise compact PQ support and address-indexed PQ support
  explicitly with separate default-false capability flags, and reject
  unsupported PQ requests rather than silently omitting PQ data.
* Compact PQ outputs carry their shared outpoint index $n + j$ regardless
  of whether legacy transparent outputs are included in the response.
* Both compact scanning and address-indexed lookup work over existing
  `CompactTxStreamer` RPC methods, and address-indexed history returns both
  funding and spending transactions.
* PQ lookup address parsing follows ZIP 316 Revision 2 and ZIP 273
  (typecode `0x04`, 33-byte `scheme || commitment`), bounds input size
  against `F4Jumble` cost, and does not hardcode a single format-0
  signature scheme in its wire format.
* `CompactTx.fee` reports non-coinbase v7 explicit fees when they fit in a
  32-bit unsigned integer and never reports coinbase fee collection as a
  fee paid.


# Non-requirements

* Updating ZIP 307 [^zip-0307] to document pre-NU8 `lightwallet-protocol`
  revisions (Orchard, legacy transparent compact data, Ironwood, or
  `GetStandardFee`).
* Consensus validation of PQ outputs, PQ scripts, or Bonsai signatures, and
  wallet key derivation or signing budgets (specified in ZIP 248
  [^zip-0248], ZIP 273 [^zip-0273], ZIP 274 [^zip-0274], and ZIP 333
  [^zip-0333]).
* Private Information Retrieval (PIR) for transparent or PQ UTXOs, or
  authenticated block header and transaction inclusion proofs.


# Specification

This specification describes the extensions in `compact_formats.proto` and
`service.proto` (package `cash.z.wallet.sdk.rpc`) in `lightwallet-protocol`
v0.7.0 [^lwp-v0.7.0].

Servers supporting these extensions target ZIP 248 [^zip-0248] v7
transactions with `nVersionGroupId = 0x8787A320` and the ZIP 273
[^zip-0273] PQ transparent bundle layout.

## Capability Discovery

`LightdInfo` in `service.proto` adds fields `19` and `20`:

```protobuf
message LightdInfo {
    // Existing fields 1..18 unchanged.
    bool pqTransparentSupport = 19;
    bool pqCompactSupport = 20;
}
```

* A server MUST set `pqTransparentSupport` (field `19`) to `true` if and
  only if all six transparent address RPCs support at least ZIP 273 format `0`,
  scheme `1` (Bonsai [^zip-0274]) on the active network. This requires
  indexed receipts and spends, balances, and UTXOs with
  `GetAddressUtxosReply.pq` (field `7`), whether served locally or by a
  backing node. Parsing an address alone does not suffice. This flag does
  not imply support for any other scheme or certify the index height.
* A server MUST set `pqCompactSupport` (field `20`) to `true` if and only
  if `GetBlock`, `GetBlockRange`, and `GetMempoolTx` extract and serve
  `CompactTx.pqVin` and `CompactTx.pqVout` for all v7 transactions in the
  served chain and mempool.
* `lightwalletProtocolVersion` (field `18`) SHOULD report the version of
  `lightwallet-protocol` served by the instance (such as `"v0.7.0"`).
* `chainName` (field `4`) SHOULD identify the served network (`"main"` for
  Mainnet, `"test"` for Testnet). Implementations serving Regtest commonly
  report `"test"` (matching Zebra, Zakura, and `service.proto`) or
  `"regtest"`.
* Before sending `PoolType.PQ_TRANSPARENT` or any PQ lookup address, a
  client MUST call `GetLightdInfo` and confirm that `chainName` is
  consistent with its network. If `chainName` is `"test"`, the client MUST
  also confirm the network's genesis block hash (for example, by checking
  the `prevHash` of block 1) before sending any PQ lookup address.
* Before requesting `PQ_TRANSPARENT` or treating empty compact PQ fields
  in `GetBlock` as evidence of absence, a client MUST verify that
  `LightdInfo.pqCompactSupport` is `true`.
* Before sending any PQ lookup address, a client MUST verify that
  `LightdInfo.pqTransparentSupport` is `true`.

Before advertising `pqCompactSupport = true`, a server MUST be able to
provide complete PQ data for every block it serves, including cached blocks.
It MAY retain valid pre-NU8 entries, rebuild only affected heights, or
extract PQ data on demand from the full block with the same hash. Missing
data in a cache entry is not evidence that the block has no PQ transactions.
If extraction fails, the server MUST fail any RPC requiring that data rather
than return an incomplete block.

## Compact Block and Transaction Extensions

### `CompactPqTxOut`

`compact_formats.proto` adds `CompactPqTxOut` to represent one entry of a
v7 transaction's PQ output list (ZIP 273 [^zip-0273]):

```protobuf
message CompactPqTxOut {
    uint64 value = 1;
    uint32 format = 2;
    uint32 scheme = 3;
    bytes commitment = 4;
    uint32 index = 5;
}
```

For PQ output $j$ (zero-based, in list order) of a v7 transaction whose
transparent bundle has $n$ legacy transparent outputs:

* `value` (field `1`) MUST be the output's value in zatoshis.
* `format` (field `2`) MUST be the output's 1-byte `format` value (`0` for
  ZIP 273 format 0).
* `scheme` (field `3`) MUST be the output's 1-byte `scheme` value (`1` for
  Bonsai [^zip-0274] in format 0).
* `commitment` (field `4`) MUST be the raw commitment bytes from the
  output, as defined in ZIP 273 [^zip-0273].
* `index` (field `5`) MUST be the shared outpoint index $n + j$. The server
  MUST compute `index` using the full transaction's legacy output count $n$
  even when `CompactTx.vout` is omitted by pool filtering. For example, if
  a transaction has two legacy transparent outputs, its first PQ output has
  `index = 2`, including in a response where `vout` is filtered out. A
  later spend of that output has `prevoutTxid` set to the creating
  transaction's txid and `prevoutIndex = 2`.

### `CompactTx` and `CompactTxIn`

`CompactTx` in `compact_formats.proto` adds fields `10` and `11`:

```protobuf
message CompactTx {
    // Existing fields 1..9 unchanged.
    repeated CompactTxIn pqVin = 10;
    repeated CompactPqTxOut pqVout = 11;
}
```

* `pqVin` (field `10`) MUST contain one `CompactTxIn` per PQ input of the
  v7 transparent bundle, in list order. Each entry's `prevoutTxid` MUST be
  in protocol byte order (not byte-reversed or hex-encoded), and its
  `prevoutIndex` MUST be the shared outpoint index $n + j$ of the spent PQ
  output in the referenced transaction.
* `pqVout` (field `11`) MUST contain one `CompactPqTxOut` per PQ output of
  the v7 transparent bundle, in list order.
* Legacy transparent inputs and outputs MUST appear only in `vin` (field
  `7`) and `vout` (field `8`). PQ inputs and outputs MUST appear only in
  `pqVin` and `pqVout`.
* A coinbase transaction has no PQ inputs (`pqVin` MUST be empty), and MAY
  have PQ outputs in `pqVout` (ZIP 273 [^zip-0273]).

### Explicit v7 Fees in `CompactTx.fee`

In a v7 transaction, ZIP 248 [^zip-0248] and ZIP 2002 [^zip-2002] encode
the explicit fee in `mValuePoolDeltas` under bundle type `5`, variant `0`.

* For a non-coinbase v7 transaction (including any mempool transaction,
  regardless of its `CompactTx.index` value):
  * If bundle type `5` is absent from `mValuePoolDeltas`, `CompactTx.fee`
    (field `3`) MUST be `0`.
  * If bundle type `5` is present and
    $-(\texttt{mValuePoolDeltas}[5]) \leq 2^{32} - 1$, the server MUST set
    `CompactTx.fee` to $-(\texttt{mValuePoolDeltas}[5])$.
  * If $-(\texttt{mValuePoolDeltas}[5]) > 2^{32} - 1$, the server MUST
    leave `CompactTx.fee` unset (`0`) and MUST NOT wrap or overflow.
* For the coinbase transaction of a mined block, `mValuePoolDeltas[5]` is
  the sum of fees collected by the block rather than a fee paid by the
  coinbase transaction. The server MUST set `CompactTx.fee` to `0`.

A client MUST NOT infer from `CompactTx.fee = 0` alone that a transaction
paid no fee. If the exact fee is needed in this case, the client SHOULD
decode the full transaction (available via `GetTransaction`).

## Pool Selection and Compact Block RPCs

`PoolType` in `service.proto` adds value `5`:

```protobuf
enum PoolType {
    POOL_TYPE_INVALID = 0;
    TRANSPARENT = 1;
    SAPLING = 2;
    ORCHARD = 3;
    IRONWOOD = 4;
    PQ_TRANSPARENT = 5;
}
```

In consensus, PQ coins hold transparent value (ZIP 273 [^zip-0273]);
`PQ_TRANSPARENT` selects the `pqVin` and `pqVout` fields rather than a
separate chain value pool. `TRANSPARENT` MUST NOT select `pqVin` or
`pqVout`, and `PQ_TRANSPARENT` MUST NOT select `vin` or `vout`.

* `GetBlock` MUST include legacy `vin` and `vout` regardless of
  `pqCompactSupport`, in addition to shielded data. It MUST also include
  `pqVin` and `pqVout` when `pqCompactSupport` is `true`. These rules apply
  both by height and, where supported, by hash. As in `lightwallet-protocol`
  [^lightwallet-protocol], `vin` omits the coinbase null outpoint.
* For `GetBlockRange` and `GetMempoolTx`:
  * When `poolTypes` is empty, the server MUST return only shielded pools
    (`SAPLING`, `ORCHARD`, and `IRONWOOD`), omitting `vin`, `vout`,
    `pqVin`, and `pqVout`.
  * When `poolTypes` includes `PQ_TRANSPARENT` and `pqCompactSupport` is
    `true`, the server MUST populate `pqVin` and `pqVout` and MUST retain
    transactions whose only elements in the requested pools are PQ inputs
    or PQ outputs (including coinbase transactions with `pqVout` and
    spend-only mempool transactions).
  * When `pqCompactSupport` is `false`, the server MUST reject any
    `GetBlockRange` or `GetMempoolTx` request whose `poolTypes` includes
    `PQ_TRANSPARENT` with gRPC status `UNIMPLEMENTED`, even if no PQ
    transactions occur in the requested range. It MUST NOT succeed with
    silently omitted PQ fields.
  * Servers MUST reject `POOL_TYPE_INVALID` (`0`) and any unrecognized
    `PoolType` integer value with gRPC status `INVALID_ARGUMENT`.
* `GetBlockRangeNullifiers` (deprecated) returns only shielded nullifiers.
  Servers MUST strip both `TRANSPARENT` and `PQ_TRANSPARENT` from
  `poolTypes` first (even when `pqCompactSupport` is `false`), and then
  apply the usual shielded-pool default if no pool types remain.

## Raw Transaction and Mempool RPCs

* `GetTransaction` MUST return the complete serialized v7 transaction bytes
  (including ZIP 273 PQ inputs and outputs) when queried for a v7
  transaction.
* `SendTransaction` MUST accept valid serialized v7 transactions (including
  transactions with PQ inputs or PQ outputs) and forward them to the
  backing node.
* `GetMempoolStream` MUST include unmined v7 transactions (including
  PQ-only transactions) with `RawTransaction.height = 0`.
* Unmined entries returned by `GetMempoolTx` or `GetMempoolStream` are
  tentative and MUST NOT be counted toward ZIP 333 [^zip-0333] settlement.

## PQ Lookup Addresses and Transparent Address RPCs

When `LightdInfo.pqTransparentSupport` is `true`, the address fields of
`Address`, `AddressList`, `TransparentAddressBlockFilter`,
`GetAddressUtxosArg`, and `GetAddressUtxosReply` MAY hold PQ lookup
addresses in addition to legacy t-addresses (`t1`/`t3` on Mainnet,
`tm`/`t2` on Testnet). This applies to:

* `GetTaddressTransactions`
* `GetTaddressTxids` (deprecated)
* `GetTaddressBalance`
* `GetTaddressBalanceStream`
* `GetAddressUtxos`
* `GetAddressUtxosStream`

All six transparent address RPCs operate on mined transactions only and
exclude mempool transactions. Clients SHOULD send canonical PQ lookup
addresses to avoid disclosing metadata.

Multi-address requests (`AddressList`, `GetTaddressBalanceStream`, and
`GetAddressUtxosArg`) MAY mix legacy t-addresses and PQ lookup addresses in
one call. Servers MUST return the combined balance or union of UTXOs across
all supplied addresses.

### Mined PQ History

For a PQ lookup address, `GetTaddressTransactions` and `GetTaddressTxids`
both stream complete `RawTransaction` messages. The following rules apply
to both RPCs.

* The client MUST specify `range.start` and use heights, not hashes.
  Let $S$ be `range.start.height`. A nonzero `range.end.height` selects
  exactly that height $H$. If `range.end` is absent or its height is zero,
  the server MUST select $H$ once, at the tip of its best chain when it
  begins the lookup. It MUST NOT follow a moving tip or substitute a
  lagging address index's tip.
* The range is inclusive. The server MUST reject an explicit $S > H$ with
  `INVALID_ARGUMENT`. It MUST NOT swap, clamp, or truncate either bound.
  If $S$ exceeds a tip selected by default, the range is empty and the
  server MUST NOT return transactions from the tip.
* The server MUST return exactly once each transaction mined in $[S, H]$
  that creates an output to the receiver or spends an output created to
  it, including spends of outputs created before $S$. A transaction that
  matches multiple times still produces one message. Each message MUST
  contain the matching transaction's bytes and its mined height on that
  chain, never a mempool or side-chain sentinel.

The server MUST bind the lookup to the identity of the best-chain block
at $H$ when it starts the index read. Before completing with gRPC status
`OK`, it MUST establish that the block is still on the best chain, that
its address index covers the entire range through that block, and
that the index lookup and all transaction reads refer to one coherent
best-chain history through that block. This applies even when the lookup
returns no transaction IDs. A backend guarantee binding those reads to
the indexed chain can establish coverage; checking the heights of returned
transactions alone cannot.

If the requested end is unavailable, the index falls short of $H$ or has
gaps in the range, or a reorganization invalidates the end block or any read, the
server MUST fail the RPC with a non-`OK` status, even if it has already
sent messages. The same applies if a transaction is missing or no longer
mined in the range. An extension or reorganization strictly above $H$
does not by itself invalidate the result.

### Parsing and Validation

When parsing a candidate PQ lookup address, a server MUST enforce the
following rules:

1. Reject any string longer than 256 ASCII characters. Servers MUST NOT
   trim leading or trailing whitespace.
2. Decode strictly per ZIP 316 Revision 2 [^zip-0316]: valid BIP 350
   Bech32m checksum, pure lowercase or pure uppercase only (rejecting mixed
   case), zero trailing 5-to-8-bit padding bits, valid `F4Jumble` inverse,
   and valid trailing 16-byte HRP padding.
3. Accept only the transparent-including Revision 2 HRP for the active
   network (`tu` on Mainnet, `tutest` on Testnet). Addresses with another
   network's HRP, a shielded-only HRP (`zu`, `zutest`), or a Revision 0 HRP
   (`u`, `utest`) MUST be rejected. (Regtest implementations apply the same
   rule using the `zcash_address` HRP `turegtest`.)
4. Require exactly one receiver (non-metadata) item in the decoded item
   list, with typecode `0x04` (provisional, ZIP 273 [^zip-0273]) and a
   payload of exactly 33 bytes: `scheme` (1 byte) followed by `commitment`
   (32 bytes), identifying format `0`. A Unified Address with zero
   receivers, more than one receiver (including Orchard plus PQ), or any
   receiver typecode other than `0x04` MUST be rejected.

   This is a lookup syntax, narrower than the payment-address rules of
   ZIP 273 [^zip-0273]. A client holding a ZIP 273 address with an Orchard
   or unknown receiver MUST derive the canonical PQ lookup address locally
   before querying. This also keeps the Orchard receiver out of the
   request.
5. Handle ZIP 316 Metadata Items as follows:
   * Address Expiry items (`0xE0` of length 4 bytes, `0xE1` of length 8
     bytes) MUST be length-checked, accepted even if expired, and ignored
     for lookup matching.
   * Ignorable Metadata Items (typecodes `0xC0` through `0xDF` inclusive)
     MUST be ignored.
   * Any other MUST-understand Metadata Item (typecodes `0xE2` through
     `0xFC` inclusive) MUST cause the address to be rejected.

### Scheme Coverage

Under ZIP 273 [^zip-0273], a Revision 2 receiver with typecode `0x04` and
an unrecognized `scheme` byte is syntactically valid. Servers MUST accept
any byte as the scheme when parsing and MUST match the exact
`(format = 0, scheme, commitment)` tuple when querying the index. Support
for additional format-0 schemes is optional. The v0.7.0 schema has no
list of supported schemes; clients MUST handle `UNIMPLEMENTED` for an
additional scheme even when `pqTransparentSupport` is `true`.

### Address Errors

* A malformed, over-length, multi-receiver, or wrong-network lookup address
  MUST cause the RPC to fail with gRPC status `INVALID_ARGUMENT`.
* A valid PQ lookup address MUST cause the RPC to fail with `UNIMPLEMENTED`
  if `pqTransparentSupport` is `false` or the scheme is not indexed.
  An unrecognized scheme alone MUST NOT cause `INVALID_ARGUMENT`.
* If both errors occur in one request, either status is permitted. A server
  MAY fail as soon as it detects either error, including before client
  half-close in `GetTaddressBalanceStream`. It MUST NOT succeed unless
  it has validated and included all requested addresses. In particular,
  omitting an unsupported receiver from a balance or returning an empty
  stream for it with status `OK` is forbidden.

### Canonicalization and Deduplication

Because distinct address strings can name the same `(format = 0, scheme,
commitment)` receiver (for instance, uppercase versus lowercase, or with an
Address Expiry item):

* In `GetAddressUtxosReply.address`, a server MUST emit the canonical PQ
  lookup address: lowercase, with no Metadata Items, using the active
  network's HRP.
* In multi-address requests (`GetTaddressBalance`,
  `GetTaddressBalanceStream`, `GetAddressUtxos`, `GetAddressUtxosStream`),
  servers MUST deduplicate equivalent spellings of the same PQ lookup
  address so coins are not double-counted or returned more than once.

### `PqOutputData` and `GetAddressUtxosReply`

`service.proto` adds `PqOutputData` and field `7` (`pq`) on
`GetAddressUtxosReply`:

```protobuf
message PqOutputData {
    uint32 format = 1;
    uint32 scheme = 2;
    bytes commitment = 3;
}

message GetAddressUtxosReply {
    string address = 6;
    bytes txid = 1;
    int32 index = 2;
    bytes script = 3;
    int64 valueZat = 4;
    uint64 height = 5;
    PqOutputData pq = 7;
}
```

For a PQ coin in `GetAddressUtxosReply`:

* `address` (field `6`) MUST be the canonical PQ lookup address for the
  coin on the active network.
* `txid` (field `1`) MUST be the transaction identifier in protocol byte
  order.
* `index` (field `2`) MUST be the shared outpoint index $n + j$. If
  $n + j > 2^{31} - 1$, the server MUST fail with gRPC status `DATA_LOSS`
  rather than wrap.
* `script` (field `3`) MUST be empty.
* `valueZat` (field `4`) MUST be the output value in zatoshis.
* `height` (field `5`) MUST be the mined block height of the transaction.
* `pq` (field `7`) MUST be present, with `format`, `scheme`, and
  `commitment` matching the v7 PQ output.

For a legacy transparent coin, `script` MUST carry the `scriptPubKey` and
`pq` MUST be absent.

Because `format` is `0` for ZIP 273 format 0 and proto3 omits zero scalar
defaults on the wire, clients MUST identify PQ coins by checking message
presence of `GetAddressUtxosReply.pq` (with empty `script`), and MUST NOT
test `pq.format != 0`.

In both `GetAddressUtxos` and `GetAddressUtxosStream`, a client MUST
reject an inconsistent response and MUST NOT credit coins from it.
In particular, it MUST check that:

* `txid` is 32 bytes, `index` is nonnegative, and `valueZat` is between
  zero and $\mathsf{MAX\_MONEY}$ ($2.1 \times 10^{15}$ zatoshis), inclusive.
* `address` identifies a requested receiver on the active network.
  A legacy address has no `pq` and has the corresponding `scriptPubKey`.
  A PQ address has `pq` and an empty `script`.
* `pq.format` and `pq.scheme` are each in $[0, 255]$ before conversion to
  bytes. For a ZIP 273 lookup, `format` is `0`, `commitment` is exactly
  32 bytes, and `address` is the canonical encoding of that tuple.

## Client Synchronization

Discovery coverage records which receivers a wallet has checked for
receipts and spends over a range of mined blocks on a particular chain.
To establish coverage, a client MUST select an end height $H$ and the
intended block hash at $H$ before the pass, and use one of these paths:

* **Compact scan.** With `pqCompactSupport = true`, request
  `PQ_TRANSPARENT` in `GetBlockRange`. Check that the stream contains
  every requested height, including blocks with no matches, in the
  requested order, and verify chain continuity through the intended block
  (for example, using `hash` and `prevHash`). Match
  `(format, scheme, commitment)` in `pqVout` against watched receivers
  and `pqVin` against tracked `(txid, index)` outpoints.
* **Bounded history.** With `pqTransparentSupport = true`, query
  `GetTaddressTransactions` or `GetTaddressTxids` for each receiver with
  an explicit nonzero end height $H$. Check that every transaction is
  mined in the requested range and parse it to identify receipts and
  spends. An omitted or zero end does not tell the client which tip the
  server selected.

The client MUST account for receipts and spends independently of response
order, including spends of previously tracked outputs. Before recording
coverage it MUST receive final `OK` for every contributing RPC and
confirm that the server's block at $H$ still has the intended hash (for
example, with `GetBlock` by height). A failed stream, even after rows,
or a missing or mismatched end-block identity MUST NOT establish coverage.
An empty history stream with final `OK` is subject to the same chain
check. The client MUST rewind affected coverage and wallet state on a
later reorganization. These checks rely on the server's completeness
guarantee; they do not prove that a malicious server included every match.

Balance and UTXO RPCs are live observations of mined state. They have no
as-of selector or response block identity; `startHeight` filters by
creation height. A spend at $H + 1$ can change either result without
changing the hash at $H$. Clients MUST NOT use these observations to
establish discovery coverage, infer that a receiver was never used, or
reconstruct a snapshot at $H$ merely by rechecking that hash.

Under the initial restrictions of ZIP 333 [^zip-0333], a full wallet
MUST watch external index 0. The external window is fixed at $[0, 1)$,
there is no internal window, and settlement MUST NOT advance the window.
On upgrade, wallets MUST continue watching known previously issued
receivers. The exception for seed recovery of earlier accounts is
specified in ZIP 333, “Deployment”: wallets supporting that recovery MUST
apply the external sliding window with $W = 1$, recompute it for each
settled payment (even if later spent), and watch every receiver below the
resulting window end.


# Rationale

* **Separate `pqCompactSupport` and `pqTransparentSupport` flags.** A
  protocol version identifies a schema, whereas capability bits identify
  what a running server actually serves. Deployed pre-PQ servers (such as
  Go `lightwalletd` v0.6.x) ignore unknown `PoolType` values in proto3 and
  return an empty PQ stream with status `OK`; a default-false
  `pqCompactSupport` bit prevents a client from trusting such a scan as
  complete. Keeping it separate from `pqTransparentSupport` allows
  stateless compact-only servers and address-indexed servers to advertise
  their profiles independently.
* **Separate `pqVin` / `pqVout` and server-computed `index`.** Keeping PQ
  fields disjoint from `vin` and `vout` leaves legacy transparent compact
  scanners unchanged and lets clients scan `PQ_TRANSPARENT` without
  downloading legacy `scriptPubKey` outputs. Including `index = n + j` in
  `CompactPqTxOut` avoids forcing clients to download `vout` just to count
  legacy outputs.
* **Retaining `CompactTx.fee`.** Field `3` is a proto3 `uint32` without
  presence. A zero fee, an unreported fee, and a fee too large to encode
  all read as zero. A presence-bearing `uint64` could distinguish these
  cases, but would require a new field and agreement rules for clients
  reading both fields. The v0.7.0 schema uses the full v7 transaction as
  the source of the exact fee in ambiguous cases.
* **Reusing existing transparent address RPCs.** Extending
  `GetTaddressTransactions`, `GetTaddressBalance`, and `GetAddressUtxos`
  with single-receiver ZIP 316 Revision 2 `tu` addresses avoids adding
  parallel PQ-only history RPCs and reuses an address encoding that wallet
  libraries already implement. Requiring canonical input would exclude
  uppercase and metadata-bearing addresses accepted by v0.7.0. Expiry
  governs new payments, not discovery of past payments. Canonical replies
  and deduplication by receiver give those aliases one identity. Capping
  lookup strings at 256 characters bounds `F4Jumble` CPU and memory cost
  on untrusted gRPC inputs.
* **`PqOutputData` as a sub-message on `GetAddressUtxosReply`.** Placing
  `format`, `scheme`, and `commitment` inside a dedicated message field
  (`pq = 7`) leaves `script` unambiguous for legacy P2PKH/P2SH outputs and
  gives proto3 explicit field presence when `format == 0`.


# Test vectors

## Receiver and transactions

Use the 100 ZEC output from the worked example in ZIP 273 [^zip-0273].
Its format is `0`, scheme is `1`, value is `10000000000` zatoshis, and
commitment in hexadecimal is:

```
17dd8d3d7131697cd5ed50ee385fa59086385a1ae1297a4c4f90edd7b0608ac2
```

The following Mainnet strings are, in order, the canonical address `A`,
an alias `B` with Address Expiry Height 1 (item bytes `e0 04 01000000`),
and a distinct receiver `C` with the same commitment but scheme `255`:

```
tu1xutrwp58eyuhxztt0ek2vhlpna77cnrwuapna83lrhsmxcfrs58zzy89t2sk0c0d2t2est09d8neuh864u0adx2g
tu1spvls8weghwmln9qn7j5wfum72w7ptww40wwgvfrt02gwlj6kh8x9n4mlyywf9zd3q0uh9uaqg4hejn9fatwuvpmr54qaqzult
tu1m35t0v5fz7vsu0tzlcd0mgfh6y44lfxf86xey96lm2tsaj9d5qlrnvq2mtc4y2gdhs9z4ufpupckn7ezev93nsen
```

In a mock chain after NU8, let `T` be a non-coinbase v7 transaction
mined at $H$ with one legacy input, two legacy outputs, and just this PQ
output. Use the 32 successive bytes `00` through `1f` in protocol order
as its synthetic txid. Let `U` spend this output with no PQ outputs,
first in the mempool and then mined at $H + 1$. There are no other
matches for `A`. Unless specified, both capabilities are enabled.

## Compact projection and fees

With `poolTypes = [PQ_TRANSPARENT]`, `T` has empty `vin` and `vout` and
one `pqVout` with `index = 2`. The spend-only match `U` appears even
in `GetMempoolTx` with no exclusions. Example protobuf encodings of
`T.pqVout[0]` (`CompactPqTxOut`) and `U.pqVin[0]` (`CompactTxIn`),
respectively, without enclosing field tags or lengths:

```
08 80c8afa025 1801 2220 17dd8d3d7131697cd5ed50ee385fa59086385a1ae1297a4c4f90edd7b0608ac2 2802
0a20 000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f 1002
```

* Unary `GetBlock` at $H$ includes the legacy input and both legacy
  outputs with compact PQ support on or off. With support on it also
  includes the PQ output at index 2. A cached block missing that output
  requires repair or supplementation before it can satisfy this request.
* In `GetBlockRange` and `GetMempoolTx`, an empty filter returns neither
  legacy nor PQ transparent fields. With compact PQ support off, selecting
  `PQ_TRANSPARENT` gives `UNIMPLEMENTED` even for a range with no matches.
* For non-coinbase v7 fee deltas absent, `-4294967295`, and `-4294967296`,
  expect `fee` values `0`, `4294967295`, and `0`, respectively. A mempool
  transaction with `index = 0` and delta `-50000` reports `50000`. A v7
  coinbase with delta `50000` and one PQ output reports `0`, has empty
  `pqVin`, and retains the output when PQ data is selected.

## Address queries and live state

* At tip $H$, with `U` still unmined, request `A`, its uppercase spelling,
  and `B` together. Both balance methods return `10000000000`. Both UTXO
  methods with no limits return one row for `(T, 2)` at $H$, address `A`,
  `valueZat = 10000000000`, empty `script`, and the receiver above in `pq`.
  Omitting the zero-valued `format` scalar is valid.
* Vary one field at a time: omit `pq`, set `script` to byte `51`, set
  `format` or `scheme` to `256`, shorten the commitment to 31 bytes,
  substitute `C` for `A`, set `index` to `-1`, or set `valueZat` to `-1`
  or `2100000000000001`. Each response is rejected without credit.
* With only Bonsai indexed, `C` yields `UNIMPLEMENTED`. With address
  support off, `A` yields `UNIMPLEMENTED`. Changing only the first letter
  of `A` to uppercase yields `INVALID_ARGUMENT` in either configuration.
  Combining the malformed string and an unsupported address in either
  order, including in `GetTaddressBalanceStream`, gives either error,
  never a successful partial balance.
* Mine `U` between the balance and UTXO calls. The balance read at $H$
  remains `10000000000` in the first reply but the UTXO list at $H + 1$
  is empty. The hash at $H$ is unchanged. Neither call establishes
  coverage; history through $H$ still contains `T`.

## History and discovery

Run each history case with both `GetTaddressTransactions` and
`GetTaddressTxids` for `A`. Successful results below include final `OK`;
each failure requires non-`OK` and establishes no coverage.

* With `U` mined, $[H, H]$ returns only `T`, and $[H + 1, H + 1]$ only
  `U`, even if the index lists its ID twice. $[H, H + 1]$ returns both.
  Processing the spend first gives the same final state: one receipt,
  now spent. $[H - 1, H - 1]$ succeeds with no messages.
* At tip $H$, both $[H - 5, H + 2]$ and $[H + 1, H + 2]$ fail. An
  explicit $[H + 1, H]$ gives `INVALID_ARGUMENT`. With start $H$ and
  end omitted or zero, select $H$ once: mining `U` during the read does
  not add it to the result.
* At tip $H$ with the index only through $H - 1$, a lookup starting at
  $H - 1$ and ending at $H$, zero, or an omitted end fails even if the
  index reports no matches.
* Start on a branch without `T`, obtain an empty ID list through $H$,
  then replace the end block with the one containing `T` before completion.
  The lookup fails. Likewise, after sending `T` for $[H, H + 1]$, losing
  `U` to a reorganization fails the stream; the client cannot use the
  delivered prefix as coverage.
* After final `OK`, change the hash at the selected end before the
  client's check. Even a successful empty history establishes no coverage.
  For a compact scan, dropping a height with no matches likewise prevents
  coverage even with final `OK`.
* Once `T` settles, the initial ZIP 333 external window remains $[0, 1)$.
  In the earlier-account recovery case with `A` at external index 0,
  the settled receipt triggers a search of index 1 even though `U` spent it.


# Open questions

* Assign a new 300-series ZIP number linked from the ZIP 307 cleanup pull
  request (`zcash/zips#1202` [^zips-pr-1202]), rather than folding these
  extensions into ZIP 307 directly.
* Coordinate mixed legacy and PQ pagination in `GetAddressUtxos` and
  `GetAddressUtxosStream` with draft `zcash/lightwallet-protocol#36`
  [^lwp-pr-36] (applying complete-height pagination once to the
  deduplicated union across all supplied addresses in both unary and
  streaming forms).


# Reference implementation

These examples illustrate individual features; inclusion here does not
imply conformance to every requirement of this ZIP.

* Protobuf schema: `zcash/lightwallet-protocol` `v0.7.0` [^lwp-v0.7.0]
  (`f9394119`, MIT)
* `lightwalletd`: `zcash/lightwalletd` `v0.7.0` [^lightwalletd-v0.7.0]
  (compact PQ with cache migration at NU8 and address-indexed PQ profiles,
  MIT)
* `ztreamer`: <https://github.com/zcashlabs/ztreamer> (address-indexed PQ
  profile, plus opt-in `--pq-compact-support` on-demand compact PQ support
  in <https://github.com/zcashlabs/ztreamer/pull/449>, `7264520e`, MIT or
  Apache-2.0)
* `zinder`: <https://github.com/ZcashFoundation/zinder> (backend-derived
  address-indexed PQ profile and compact PQ support in
  <https://github.com/ZcashFoundation/zinder/pull/1337> and
  <https://github.com/ZcashFoundation/zinder/pull/1425>, `1cbaaa0a`, MIT)
* Wallet library integration:
  <https://github.com/zakura-core/wallet-libraries/pull/471> (`8e368274`,
  client address-indexed PQ discovery, MIT or Apache-2.0)


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](zip-0274.md)

[^zip-0280]: [ZIP 280: Deployment of the NU8 Network Upgrade](zip-0280.md)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0333]: [ZIP 333: Post-Quantum Transparent Key and Address Derivation](zip-0333.md)

[^zip-2002]: [ZIP 2002: Explicit Fees](zip-2002.rst)

[^zips-pr-1202]: [zcash/zips PR #1202: Update out-of-date light client protocol definition (ZIP 307)](https://github.com/zcash/zips/pull/1202)

[^lightwallet-protocol]: [Zcash Light Client Protocol (lightwallet-protocol)](https://github.com/zcash/lightwallet-protocol)

[^lwp-v0.7.0]: [lightwallet-protocol v0.7.0](https://github.com/zcash/lightwallet-protocol/tree/v0.7.0/walletrpc)

[^lwp-pr-36]: [lightwallet-protocol PR #36: Document GetAddressUtxos paging: end pages on a complete height](https://github.com/zcash/lightwallet-protocol/pull/36)

[^lightwalletd-v0.7.0]: [zcash/lightwalletd v0.7.0](https://github.com/zcash/lightwalletd/releases/tag/v0.7.0)
