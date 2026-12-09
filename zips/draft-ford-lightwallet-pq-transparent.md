    ZIP: Unassigned
    Title: Light Client Protocol Extensions for Post-Quantum Transparent Outputs
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
            Gustavo Valverde <g.valverde02@gmail.com>
    Status: Draft
    Category: Standards / Wallet / Ecosystem
    Created: 2026-12-09
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are
to be interpreted as described in BCP 14 [^BCP14] when, and only when,
they appear in all capitals.

The terms "Mainnet", "Testnet", and "Regtest" are to be interpreted as
described in § 3.12 ‘Mainnet and Testnet’ of the Zcash Protocol
Specification [^protocol-networks].

The terms "light client" and "proxy server" are to be interpreted as
described in ZIP 307 [^zip-0307]. The terms "v7 transaction" and "bundle
type" are to be interpreted as described in ZIP 248 [^zip-0248]. The terms
"PQ output", "PQ input", "PQ coin", "format", "scheme", "commitment",
"body", and "PQ receiver" are to be interpreted as described in ZIP 273
[^zip-0273]. The terms "Unified Address", "Revision 2", and "Metadata Item"
are to be interpreted as described in ZIP 316 [^zip-0316].

This document defines the following terms:

Light wallet server

: A server implementing the `CompactTxStreamer` gRPC service defined in
  `lightwallet-protocol` [^lightwallet-protocol], serving compact blocks
  and optionally address-indexed transparent queries.

Shared outpoint index

: The zero-based index of an output in a v7 transaction's unified
  transparent outpoint space. If the transaction's transparent bundle has
  $n$ legacy transparent outputs and $m$ PQ outputs, the legacy outputs
  occupy indices $0 \ldots n - 1$, and PQ output $j \in \{0 \ldots m - 1\}$
  occupies index $n + j$.

PQ lookup address

: A ZIP 316 Revision 2 transparent-including Unified Address (`tu`,
  `tutest`, or `turegtest`) whose only receiver item is a single PQ
  receiver (typecode `0x04`, ZIP 273 [^zip-0273]), optionally accompanied
  by valid ZIP 316 Metadata Items.

Canonical PQ lookup address

: The lowercase encoding of a PQ lookup address with no Metadata Items,
  using the human-readable part of the active network.


# Abstract

This ZIP specifies additive extensions to `lightwallet-protocol`
[^lightwallet-protocol] for the post-quantum (PQ) transparent inputs and
outputs defined in ZIP 273 [^zip-0273] and the explicit v7 transaction fees
defined in ZIP 248 [^zip-0248] and ZIP 2002 [^zip-2002].

For compact block scanning, this ZIP adds `CompactPqTxOut`,
`CompactTx.pqVin`, `CompactTx.pqVout`, and `PoolType.PQ_TRANSPARENT`. A
light client can request PQ transparent data from `GetBlockRange` and
`GetMempoolTx` without disclosing its PQ receivers or addresses to the
server. Each `CompactPqTxOut` carries its shared outpoint index $n + j$ so
clients can track spends even when legacy `vout` is omitted.

For address-indexed lookups, this ZIP adds
`LightdInfo.pqTransparentSupport`, adds `PqOutputData` to
`GetAddressUtxosReply`, and extends the existing transparent address RPCs
to accept PQ lookup addresses. This lets wallets reuse existing transparent
UTXO, balance, and transaction lookup paths, with the same privacy trade-off
as legacy transparent address queries: the server learns which PQ receivers
the client queries.


# Motivation

ZIP 307 [^zip-0307] introduced the Zcash light client protocol for Sapling.
Later protocol additions (Orchard compact actions, transparent compact
outputs and `PoolType` filtering, Ironwood support, and `GetStandardFee`)
were specified in `zcash/lightwallet-protocol` [^lightwallet-protocol].
For NU8 [^zip-0280], ZIP 273 [^zip-0273] adds post-quantum transparent
inputs and outputs to the v7 transparent bundle. Existing light client
messages cannot represent these coins for four reasons:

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
* Existing transparent address RPCs (`GetTaddressTransactions`,
  `GetAddressUtxos`, `GetTaddressBalance`, and their streaming variants)
  accept only legacy t-addresses and return only `scriptPubKey`-based
  UTXOs. Without an explicit capability flag and error rules, a wallet
  talking to an older server could mistake an empty response for a zero
  balance.
* ZIP 248 [^zip-0248] and ZIP 2002 [^zip-2002] record a v7 transaction's
  fee explicitly as the value pool delta of bundle type `5`. Even a
  stateless server can therefore populate `CompactTx.fee` for non-coinbase
  v7 transactions that spend transparent or PQ inputs, provided coinbase
  transactions (whose fee delta records fees collected rather than paid)
  are handled separately.


# Privacy Implications

* A light client that scans PQ outputs and spends through `GetBlockRange`
  or `GetMempoolTx` with `PoolType.PQ_TRANSPARENT` reveals to the server
  that it is fetching PQ transparent data, but does not reveal any PQ
  receiver, commitment, address, or watch window. This preserves the
  payment-detection privacy model of ZIP 307 [^zip-0307] for PQ transparent
  funds.
* A light client that calls `GetTaddressTransactions`, `GetTaddressTxids`,
  `GetTaddressBalance`, `GetTaddressBalanceStream`, `GetAddressUtxos`, or
  `GetAddressUtxosStream` with PQ lookup addresses discloses every queried
  `(scheme, commitment)` pair to the server. Sending multiple addresses in
  one request or over one connection lets the server link those receivers
  and observe the client's discovery window (ZIP 333 [^zip-0333]). This is
  the same disclosure model as legacy transparent address RPCs.
* If a client sends Mainnet PQ lookup addresses to a server on another
  network without checking `LightdInfo.chainName` first, the server learns
  those Mainnet commitments before rejecting the address prefix.
* Returning canonical lowercase, metadata-free addresses in server replies
  avoids reflecting client-supplied metadata (such as Address Expiry) or
  casing back in UTXO responses.


# Requirements

* Existing clients that do not request `PoolType.PQ_TRANSPARENT` and do not
  send PQ lookup addresses continue to receive unchanged responses from
  upgraded servers.
* Servers advertise PQ transparent address support explicitly and reject
  unsupported PQ requests rather than silently omitting PQ data.
* Compact PQ outputs carry their shared outpoint index $n + j$ regardless
  of whether legacy transparent outputs are included in the response.
* Both compact scanning and address-indexed lookup work over existing
  `CompactTxStreamer` RPC methods.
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

This specification defines additions to `compact_formats.proto` and
`service.proto` (package `cash.z.wallet.sdk.rpc`) in `lightwallet-protocol`
[^lightwallet-protocol]. Field numbers are assigned relative to
`lightwallet-protocol` v0.6.0.

## Capability Discovery

`LightdInfo` in `service.proto` adds field `19`:

```protobuf
message LightdInfo {
    // Existing fields 1..18 unchanged.
    bool pqTransparentSupport = 19;
}
```

* A server MUST set `pqTransparentSupport` to `true` if and only if its
  transparent address RPCs accept valid PQ lookup addresses for the active
  network and populate `GetAddressUtxosReply.pq` (field `7`) for PQ coins.
* `lightwalletProtocolVersion` (field `18`) SHOULD report the version of
  `lightwallet-protocol` served by the instance once a release containing
  these extensions is tagged.
* `chainName` (field `4`) SHOULD identify the served network (`"main"` for
  Mainnet, `"test"` for Testnet, `"regtest"` for Regtest).
* Before sending `PoolType.PQ_TRANSPARENT` or any PQ lookup address, a
  client MUST call `GetLightdInfo` and verify that `chainName` matches the
  client's network. Before sending any PQ lookup address, a client MUST
  also verify that `LightdInfo.pqTransparentSupport` is `true`.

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
* `commitment` (field `4`) MUST be the raw `commitment` bytes (the 32-byte
  BLAKE2b-256 hash of the script body for format 0, ZIP 273 [^zip-0273]).
* `index` (field `5`) MUST be the shared outpoint index $n + j$. The server
  MUST compute `index` using the full transaction's legacy output count $n$
  even when `CompactTx.vout` is omitted by pool filtering.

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
the explicit fee as the signed 64-bit value pool delta of bundle type `5`
(`mValuePoolDeltas[5]`).

* For a non-coinbase v7 transaction (`CompactTx.index > 0`, or any mempool
  transaction):
  * If bundle type `5` is absent from `mValuePoolDeltas`, `CompactTx.fee`
    (field `3`) MUST be `0`.
  * If `mValuePoolDeltas[5]` is negative and
    $-(\texttt{mValuePoolDeltas}[5]) \leq 2^{32} - 1$, a server SHOULD set
    `CompactTx.fee` to $-(\texttt{mValuePoolDeltas}[5])$.
  * If `mValuePoolDeltas[5]` is positive, or equals $-2^{63}$, or its
    negated magnitude exceeds $2^{32} - 1$, the server MUST leave
    `CompactTx.fee` unset (`0`) and MUST NOT wrap or overflow.
* For a coinbase v7 transaction (`CompactTx.index == 0`),
  `mValuePoolDeltas[5]` is the sum of fees collected by the block rather
  than a fee paid by the coinbase transaction. The server MUST set
  `CompactTx.fee` to `0`.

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

* `GetBlock` MUST return transaction data for all pools supported by the
  server, including `vin` and `vout`, and `pqVin` and `pqVout` when the
  server supports PQ compact data.
* For `GetBlockRange` and `GetMempoolTx`:
  * When `poolTypes` is empty, the server MUST return only shielded pools
    (`SAPLING`, `ORCHARD`, and `IRONWOOD`), omitting `vin`, `vout`,
    `pqVin`, and `pqVout`.
  * When `poolTypes` includes `PQ_TRANSPARENT` and the server supports PQ
    compact data, the server MUST populate `pqVin` and `pqVout` and MUST
    retain transactions whose only elements in the requested pools are PQ
    inputs or PQ outputs (including coinbase transactions with `pqVout`).
  * A server that does not serve PQ compact data MUST reject any
    `GetBlockRange` or `GetMempoolTx` request whose `poolTypes` includes
    `PQ_TRANSPARENT` with gRPC status `UNIMPLEMENTED` or
    `INVALID_ARGUMENT`, even if no PQ transactions occur in the requested
    range. It MUST NOT succeed with silently omitted PQ fields.
  * Servers MUST reject `POOL_TYPE_INVALID` (`0`) and any unrecognized
    `PoolType` integer value with gRPC status `INVALID_ARGUMENT`.
* `GetBlockRangeNullifiers` (deprecated) returns only shielded nullifiers.
  Servers MUST ignore both `TRANSPARENT` and `PQ_TRANSPARENT` in
  `poolTypes`, even when PQ compact data is unsupported.

## PQ Lookup Addresses and Transparent Address RPCs

When `LightdInfo.pqTransparentSupport` is `true`, the address fields of
`Address`, `AddressList`, `TransparentAddressBlockFilter`,
`GetAddressUtxosArg`, and `GetAddressUtxosReply` MAY hold PQ lookup
addresses in addition to legacy t-addresses (`t1`/`t3` on Mainnet,
`tm`/`t2` on Testnet and Regtest). This applies to:

* `GetTaddressTransactions`
* `GetTaddressTxids` (deprecated)
* `GetTaddressBalance`
* `GetTaddressBalanceStream`
* `GetAddressUtxos`
* `GetAddressUtxosStream`

Multi-address requests (`AddressList`, `GetTaddressBalanceStream`, and
`GetAddressUtxosArg`) MAY mix legacy t-addresses and PQ lookup addresses in
one call. Servers MUST return the combined balance or union of UTXOs across
all supplied addresses.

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
   network (`tu` on Mainnet, `tutest` on Testnet, `turegtest` on Regtest).
   Addresses with another network's HRP, a shielded-only HRP (`zu`,
   `zutest`, `zuregtest`), or a Revision 0 HRP (`u`, `utest`, `uregtest`)
   MUST be rejected.
4. Require exactly one receiver (non-metadata) item in the decoded item
   list, with typecode `0x04` (provisional, ZIP 273 [^zip-0273]) and a
   payload of exactly 33 bytes: `scheme` (1 byte) followed by `commitment`
   (32 bytes), identifying format `0`. A Unified Address with zero
   receivers, more than one receiver (including Orchard plus PQ), or any
   receiver typecode other than `0x04` MUST be rejected.
5. Handle ZIP 316 Metadata Items as follows:
   * Address Expiry items (`0xE0` of length 4 bytes, `0xE1` of length 8
     bytes) MUST be length-checked, accepted even if expired, and ignored
     for lookup matching.
   * Ignorable Metadata Items (typecodes `0xC0` through `0xDF` inclusive)
     MUST be ignored.
   * Any other MUST-understand Metadata Item (typecodes `0xE2` through
     `0xFC` inclusive) MUST cause the address to be rejected.

### Error Precedence

* A server MUST validate syntax and active-network membership of all
  supplied address strings before checking `pqTransparentSupport`. Any
  malformed, over-length, multi-receiver, or wrong-network address (alone
  or alongside valid addresses) MUST fail with gRPC status
  `INVALID_ARGUMENT`.
* If all supplied addresses are valid for the active network, at least one
  is a PQ lookup address, and `pqTransparentSupport` is `false`, a server
  implementing this specification MUST fail with gRPC status
  `UNIMPLEMENTED`. (Servers predating this specification return
  `INVALID_ARGUMENT` because they parse only legacy t-addresses.)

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
  $n + j > 2^{31} - 1$, the server MUST return an error rather than wrap.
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

## Client Synchronization

A wallet tracking PQ transparent funds MAY use either discovery path:

* Request `PoolType.PQ_TRANSPARENT` in `GetBlockRange` (and optionally
  `GetMempoolTx`), match `CompactPqTxOut.(format, scheme, commitment)`
  against its watched receivers (ZIP 333 [^zip-0333]), and match spends via
  `CompactTx.pqVin` against tracked `(txid, index)` outpoints.
* Call `GetTaddressTransactions` (and optionally `GetAddressUtxos` or
  `GetAddressUtxosStream`) with canonical PQ lookup addresses when
  `LightdInfo.pqTransparentSupport` is `true`, parsing returned v7
  transactions to record both receipts and spends.

In either path, clients SHOULD track PQ outpoints by shared outpoint index
$n + j$, handle receipts and spends occurring in the same block without
assuming intra-block ordering from address-indexed RPCs, and reconcile
spends (not only unspent UTXOs) before selecting inputs or advancing
ZIP 333 [^zip-0333] receiver windows.


# Rationale

* **Separate `pqVin` / `pqVout` and server-computed `index`.** Keeping PQ
  fields disjoint from `vin` and `vout` leaves legacy transparent compact
  scanners unchanged and lets clients scan `PQ_TRANSPARENT` without
  downloading legacy `scriptPubKey` outputs. Including `index = n + j` in
  `CompactPqTxOut` avoids forcing clients to download `vout` just to count
  legacy outputs.
* **Reusing existing transparent address RPCs.** Extending
  `GetTaddressTransactions`, `GetTaddressBalance`, and `GetAddressUtxos`
  with single-receiver ZIP 316 Revision 2 `tu` addresses avoids adding
  parallel PQ-only history RPCs and reuses an address encoding that wallet
  libraries already implement. Capping lookup strings at 256 characters
  bounds `F4Jumble` CPU and memory cost on untrusted gRPC inputs.
* **`PqOutputData` as a sub-message on `GetAddressUtxosReply`.** Placing
  `format`, `scheme`, and `commitment` inside a dedicated message field
  (`pq = 7`) leaves `script` unambiguous for legacy P2PKH/P2SH outputs and
  gives proto3 explicit field presence when `format == 0`.


# Open questions

* Should this specification be assigned a new 300-series ZIP number, or
  integrated into a revision of ZIP 307 [^zip-0307] once the ZIP 307
  cleanup pull request is merged?
* Draft pull request `zcash/lightwallet-protocol#39` [^lwp-pr-39] still has
  comments referencing a 32-byte `0x04` receiver payload and SHA-256
  commitments from an earlier draft; those comments need to be updated to
  match ZIP 273 [^zip-0273] (33-byte `scheme || commitment` and
  BLAKE2b-256) before release.
* `LightdInfo.pqTransparentSupport` (field `19`) signals PQ support on the
  transparent address RPCs. Should stateless compact-only servers that
  serve `PoolType.PQ_TRANSPARENT` without an address index rely on
  `lightwalletProtocolVersion` plus `UNIMPLEMENTED` rejection, or should
  `LightdInfo` add a separate capability bit for compact PQ support?
* Under ZIP 273 [^zip-0273], a Revision 2 Unified Address with typecode
  `0x04` and an unrecognized `scheme` byte is syntactically valid. When a
  server receives such a PQ lookup address, should it return an empty
  result (when indexing arbitrary `(format = 0, scheme, commitment)`
  tuples), `UNIMPLEMENTED` (when indexing only scheme `1`), or
  `INVALID_ARGUMENT`?
* How does mixed legacy and PQ pagination in `GetAddressUtxos` interact
  with height-boundary pagination rules (`lightwallet-protocol#36`)?


# Reference implementation

* Protobuf schema: <https://github.com/zcash/lightwallet-protocol/pull/39>
* `lightwalletd`: <https://github.com/zcashlabs/lightwalletd>
* `ztreamer`: <https://github.com/zcashlabs/ztreamer>
* Wallet library integration: <https://github.com/zakura-core/wallet-libraries/pull/471>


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

[^lightwallet-protocol]: [Zcash Light Client Protocol (lightwallet-protocol)](https://github.com/zcash/lightwallet-protocol)

[^lwp-pr-39]: [lightwallet-protocol PR #39: Add post-quantum transparent compact fields, capability bit, and PQ addresses](https://github.com/zcash/lightwallet-protocol/pull/39)
