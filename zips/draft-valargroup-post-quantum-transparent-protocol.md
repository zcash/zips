    ZIP: Unassigned
    Title: Post-Quantum Transparent Protocol
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
            Adam Tucker <adam@valargroup.dev>
            Evan Forbes <evan@valargroup.dev>
    Status: Draft
    Category: Consensus / Wallet
    Created: Pending submission
    License: MIT

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT" and "MAY" in this
document are to be interpreted as described in BCP 14 [^BCP14] when, and
only when, they appear in all capitals.

The terms "Mainnet", "Testnet" and "Regtest" are to be interpreted as
described in the Zcash Protocol Specification [^protocol].

* **Bonsai**: the hash-based signature scheme specified in the draft ZIP
  "Bonsai: A Post-Quantum Transparent Signature Scheme" [^draft-bonsai].
  This document uses its public keys, signatures and verification, and
  defines none of them.
* **PQ**: post-quantum.
* **Legacy**: a transparent input, output, script or coin as it exists
  before this proposal, authorized by ECDSA.
* **PQ output**: an entry of a transaction's PQ output list. It holds a
  value, a format, a scheme and a commitment. It is not a script.
* **PQ input**: an entry of a transaction's PQ input list. It spends one PQ
  coin.
* **Coin**: an unspent output. A coin is either a legacy coin or a PQ
  coin, according to the list that created it. This is its **kind**.
* **Body**: the script that a PQ output commits to and that a spend of it
  reveals and runs. It is the counterpart of a P2SH redeem script.
* **Commitment**: the hash of a body, as the output's format defines it.
* **Format**: a byte in a PQ output that selects how the output is read and
  spent: the commitment's hash and length, and the spend rules.
* **Scheme**: a byte in a PQ output that selects, within a format, which
  signature scheme its body's signature checks use.
* **Input script**: the script in a PQ input's authorizing data. It pushes
  the spend's arguments and then the body.
* **Check**: one execution of a PQ signature-checking opcode with a
  non-empty signature.

# Abstract

This ZIP proposes a post-quantum transparent output that is spent with a
hash-based signature in place of ECDSA. It specifies how the Bonsai
signature scheme [^draft-bonsai] is integrated into the Zcash protocol.

A PQ output is a 42-byte typed entry in a list of its own inside the
transparent bundle of a v7 transaction [^zip-0248]. It names its format and
its signature scheme, and commits to the script that may spend it with a
32-byte BLAKE2b-256 hash. One format and one scheme are defined: format 0 with
scheme 1, Bonsai. A spend reveals the committed script, which checks
signatures with three opcodes of its own under rules that bound the
verification work of a block by the block's size.

This ZIP also specifies the changes to the transaction digests, the
consensus rules, the size limits, how the existing fee rule applies, a
Unified Address receiver that carries a PQ destination, and a Unified
Incoming Viewing Key item that lets a watch-only wallet find payments to
such receivers. Legacy transparent outputs stay valid and are spent as they
are today.

# Motivation

Transparent spends are authorized by ECDSA signatures. A sufficiently
capable quantum computer could derive an ECDSA private key from its public
key and sign a spend. A recipient who wants spending authority that
survives this has no transparent option today.

The Bonsai draft [^draft-bonsai] proposes a signature scheme sized for this
use and leaves its integration into the protocol to a separate proposal:
transaction formats, scripts, address encodings, fees and limits. This is
that proposal.

The integration has three goals beyond carrying a larger signature:

* **A payment that nobody could spend is rejected when it is made.** A
  P2SH output shows nothing of how it will be spent until the spend. If the
  identifier of a PQ scheme lived inside a redeem script, an output naming
  an undefined scheme would be accepted, and the mistake would surface only
  when the receiver failed to spend it. Here the format and scheme are in
  the output, so a validator rejects an undefined pair in the transaction
  that creates it, while the sender still holds the funds.
* **Old rules never read a PQ output as something else.** A PQ output is
  not a script, so there is nothing for the legacy script rules to run and
  nothing an empty input script can satisfy.
* **A block's verification work stays bounded by its size.**  A spender 
  can write a legacy script that makes a node check one signature many 
  times. With 7,812-byte signatures, a node could then have to do far 
  more hashing to verify a block than the block's size would suggest.

# Privacy Implications

* PQ outputs are transparent. Their values, their spends and the links
  between them are public permanently, exactly as for legacy transparent
  outputs. A shielded payment remains the private option, and nothing here
  changes shielded protocols.
* A PQ output is distinguishable from a legacy output, and its format and
  scheme are visible when it is created. While few parties use PQ outputs,
  using one is itself identifying.
* A spend reveals the body. A body with several keys, a threshold or a
  timelock reveals that policy at the time of the spend, as a P2SH redeem
  script does.
* A wallet that follows the single-key body of this ZIP uses one key per
  address. Outputs paid to the same address are linked by their identical
  commitment, as outputs to one legacy address are.
* A Unified Incoming Viewing Key that carries PQ receivers lets its
  holder recognize every payment to those receivers, and links them as
  belonging to one account. The payments themselves are already public.
* Bonsai signatures can reveal, after a few signatures from one key, which
  of its two signer profiles the key uses. See the Privacy Implications of
  the Bonsai draft [^draft-bonsai].

# Requirements

* A recipient can receive transparent funds that only a Bonsai signature
  can spend. No ECDSA signature, alone or in combination, can spend them.
* An output whose format and scheme no rules define is invalid in the
  transaction that creates it.
* Software that does not implement this ZIP rejects any transaction that
  creates or spends a PQ output. It never treats one as spendable under
  other rules.
* The number of signature verifications a block can require is at most the
  block's size divided by the signature size, however its scripts are
  written.
* Legacy transparent outputs, and transactions that use only them, keep
  their validity and their rules.
* A wallet can offer a PQ destination in a Unified Address, alone or
  beside an Orchard receiver.
* A watch-only wallet can be given the PQ destinations it needs to find
  payments, without any key that can spend them.
* An address derived from a key is recoverable from that key alone.

# Non-requirements

* Retiring or restricting ECDSA transparent outputs.
* Moving funding-stream or other consensus-mandated destinations to PQ
  outputs.
* Deriving Bonsai keys from a wallet's seed phrase, and how a wallet
  generates addresses in advance and scans for them on recovery.
* The protocol between a wallet and a signing device.
* Scripts that require signatures from more than one scheme. Examples
  include scripts that require both Bonsai and ECDSA signatures and
  multisignature scripts that combine Bonsai with a future PQ signature
  scheme.
* One signature that authorizes several inputs sharing a key.
* A standalone address encoding for a single PQ destination. This ZIP
  specifies only the Unified Address receiver.
* PQ receivers in a Unified Full Viewing Key.

# Specification

## Overview

This section is not normative.

```
Transparent bundle, effecting data (in the transaction identifier)
  legacy inputs, legacy outputs               unchanged
  PQ input:   prevout (36 bytes)  nSequence (4 bytes)
  PQ output:  value (8 bytes)  format (1 byte)  scheme (1 byte)  commitment (32 bytes)

Transparent bundle, authorizing data
  legacy input records                        unchanged
  PQ input record:  sighashInfo (01 00)  input script = arguments, then the body
```

The output says which rules apply, and the body says who may spend. To pay
a PQ destination, a sender writes a PQ output carrying the destination's
commitment. To spend it, the owner reveals the body as the last push of the
input script, preceded by the signatures the body asks for. A validator
checks that the body hashes to the commitment and runs it.

## Constants

| Name | Value | Meaning |
|------|------:|---------|
| $\mathsf{PQFormat0}$ | 0 | The only defined format |
| $\mathsf{PQSchemeBonsai}$ | 1 | Bonsai, the only scheme defined in format 0 |
| $\mathsf{PQOutputBytes}$ | 42 | Size of an encoded PQ output |
| $\mathsf{CommitmentBytes}$ | 32 | Size of a format 0 commitment |
| $\mathsf{PublicKeyBytes}$ | 40 | Size of a Bonsai public key [^draft-bonsai] |
| $\mathsf{SignatureBytes}$ | 7,812 | Size of a Bonsai signature [^draft-bonsai] |
| $\mathsf{MaxInputChecks}$ | 20 | Most checks with a non-empty signature in one PQ input |
| $\mathsf{MaxArgumentBytes}$ | 7,813 | Largest argument an input script may push |
| $\mathsf{MaxInputScriptBytes}$ | 174,080 | Largest input script (170 KiB) |
| $\mathsf{MaxBodyBytes}$ | 10,000 | Largest body |
| $\mathsf{MaxStackBytes}$ | 1,048,576 | Largest total size of the items on both stacks (1 MiB) |
| $\mathsf{PQActivationHeight}$ | NU8 activation height | See [Deployment] |

`OP_CHECKPQSIG` is the opcode `0xba`, `OP_CHECKPQSIGVERIFY` is
`0xbb` and `OP_CHECKPQSIGADD` is `0xbc`. These are the **PQ checking
opcodes**.

$\mathsf{SHA256}$ is the hash function of FIPS 180-4 [^FIPS180].
$\mathsf{BLAKE2b\text{-}256}(p, x)$ is BLAKE2b with a 32-byte output,
personalization $p$ and input $x$, as used in ZIP 248 [^zip-0248].

## PQ outputs

A PQ output is encoded as:

| Bytes | Name | Data Type | Description |
|-------|------|-----------|-------------|
| `8` | `value` | `int64` | The value of the output in zatoshi, little-endian. |
| `1` | `format` | `uint8` | The output format. |
| `1` | `scheme` | `uint8` | The signature scheme within the format. |
| `32` | `commitment` | `byte[32]` | The commitment to the body. |

The defined pairs are:

| `format` | `scheme` | Signature scheme | `commitment` |
|---------:|---------:|------------------|--------------|
| 0 | 1 | Bonsai [^draft-bonsai] | $\mathsf{BLAKE2b\text{-}256}(\texttt{"ZcashIP273Script"}, \mathsf{body})$ |

Every other pair is undefined. A transaction that contains a PQ output
with an undefined pair is invalid. A later ZIP may define further schemes
in format 0, or further formats.

The `value` of a PQ output MUST be in the range $0$ to $\mathsf{MAX\_MONEY}$
inclusive.

The commitment is the BLAKE2b-256 hash of the body's bytes exactly, with
personalization "ZcashIP273Script". Nothing in a PQ output or in the rules
for creating it constrains the body, which is not known until the output
is spent.

## The v7 transparent bundle

PQ inputs and outputs occur only in the v7 transparent bundle (type 0,
variant 0). "Transparent Bundle" in ZIP 248 [^zip-0248] defines the field
order, counts, lock time and authorizing records. A PQ input's `scriptSig`
is its input script, as defined in [Input script].

### Outpoints and coin kinds

ZIP 248 [^zip-0248] assigns legacy and PQ outputs a shared outpoint space,
with legacy outputs first.

Each output, when created, becomes a coin of the kind of its list: a legacy
coin or a PQ coin. A PQ coin has a value, a format, a scheme and a
commitment, and no script.

A legacy transparent input MUST spend a legacy coin. A PQ input MUST spend
a PQ coin. A transaction that violates either rule is invalid.

The kind of the coin an outpoint refers to cannot be determined from the
spending transaction. A validator therefore records each coin's kind when
the coin is created, and checks it when the coin is spent.

The rules that an outpoint must refer to an unspent coin, and that no coin
is spent twice, apply to PQ inputs as they do to legacy inputs, over the
one set of coins.

### Value pool delta

Both kinds of coin belong to the same transparent chain value pool.
The "Transparent Bundle" section of ZIP 248 [^zip-0248] defines the
combined value pool delta.

### Transaction lock time

The finality rules in "Transaction lock time" of ZIP 248 [^zip-0248] cover
both input lists. A body evaluates `OP_CHECKLOCKTIMEVERIFY` [^bip-0065]
against the transaction's `lock_time` and the PQ input's `nSequence`.

## Digests

"Transparent Digests" in ZIP 248 [^zip-0248] defines the commitments to
PQ effects (T.3.0d), authorizing data (A.1.0c) and spent coins (S.4b).
For a PQ input, use the "Variant 0 Signature Digest" with `bundleType = 0`,
`bundleVariant = 0` and the PQ input context in S.7. Every variant 0
signer commits to the spent PQ coins through S.4b.

## Signed message

A signature for a PQ input is a Bonsai signature [^draft-bonsai] over the
message

$M = \mathsf{len} \,\|\, \mathsf{ctx} \,\|\, \mathsf{digest}$

where:

* $\mathsf{digest}$ is the 32-byte signature digest of the input, as
  defined in [Digests];
* $\mathsf{ctx}$ is the signing context: the ASCII string `ZCASH/PQ/OUT/`,
  then the network name, then the `format` byte and the `scheme` byte of
  the PQ coin being spent;
* $\mathsf{len}$ is the length of $\mathsf{ctx}$ in bytes, as one byte.

The network name is `main` on Mainnet, `test` on Testnet and `regtest` on
Regtest. For format 0 and scheme 1:

| Network | $\mathsf{len} \,\|\, \mathsf{ctx}$ (hex) |
|---------|------------------------------------------|
| Mainnet | `13 5a434153482f50512f4f55542f6d61696e 00 01` |
| Testnet | `13 5a434153482f50512f4f55542f74657374 00 01` |
| Regtest | `16 5a434153482f50512f4f55542f72656774657374 00 01` |

## Spending a PQ output

A PQ input is valid only if its input script satisfies every rule of this
section. These rules apply to PQ inputs only. Legacy inputs, in the same
transaction or any other, are validated as they are today.

The scheme of the PQ coin being spent selects the public key size, the
signature size and the verification algorithm used below. For scheme 1
these are $\mathsf{PublicKeyBytes}$, $\mathsf{SignatureBytes}$ and Bonsai
verification [^draft-bonsai].

### Input script

1. The input script MUST be at most $\mathsf{MaxInputScriptBytes}$ bytes.
   This counts the arguments, the body and all their push encodings,
   excluding the script's `compactSize` length prefix.
2. The input script MUST consist only of push operations, and each MUST use
   the shortest encoding for the item it pushes.
   `OP_RESERVED` (`0x50`) MUST NOT appear in opcode position. The byte
   `0x50` MAY appear within pushed data.
3. The input script MUST contain at least one push and at most 1,000
   pushes. The item pushed last is the body. The items pushed before it,
   in order, are the arguments.
   The 1,000-push limit applies during parsing, while the operation limit and
   final-stack requirement further constrain how many arguments a body can consume.
4. Each argument MUST be at most $\mathsf{MaxArgumentBytes}$ bytes.
5. The body MUST be at most $\mathsf{MaxBodyBytes}$ bytes.
6. The body MUST hash to the commitment of the PQ coin being spent:
   $\mathsf{BLAKE2b\text{-}256}(\texttt{"ZcashIP273Script"}, \mathsf{body}) = \mathtt{commitment}$.

### Evaluation

The body is executed as a script, with the arguments as the initial stack,
the first argument at the bottom. Execution follows the rules for
transparent scripts [^protocol] with the following changes. There are no
optional verification flags.

1. The PQ checking opcodes are defined, as specified in
   [Signature checks]. Each counts as one operation towards the operation
   limit, whether or not it is executed.
2. A body that contains `OP_CHECKSIG`, `OP_CHECKSIGVERIFY`,
   `OP_CHECKMULTISIG`, `OP_CHECKMULTISIGVERIFY`, `OP_RIPEMD160`, `OP_SHA1`,
   `OP_HASH160`, `OP_2DUP`, `OP_3DUP`, `OP_OVER`, `OP_2OVER`, `OP_PICK` or
   `OP_TUCK` as an opcode is invalid, whether or not the opcode would be
   executed. Bytes inside pushed data are not opcodes.
3. `OP_CHECKLOCKTIMEVERIFY` is enforced [^bip-0065].
4. Every push that the body executes MUST use the shortest encoding for
   the item it pushes, and every item that an opcode reads as a number
   MUST be minimally encoded.
5. The item that `OP_IF` or `OP_NOTIF` consumes MUST be either empty or
   the single byte `0x01`.
6. An executed opcode listed in [Legacy item size] MUST NOT take an item
   longer than 520 bytes.
7. When execution ends, the main stack MUST hold exactly one item, and
   that item MUST be true. The alternate stack may contain any number of
   items permitted by the stack limits.
8. The P2SH rules [^bip-0016] do not apply to the body. It is run once,
   and nothing it leaves on the stack is run as a further script.

The following limits apply:

| Limit | Value |
|-------|------:|
| Item pushed by the body | 520 bytes |
| Items on the main and alternate stacks together | 1,000 |
| Bytes of the items on the main and alternate stacks together | $\mathsf{MaxStackBytes}$ |
| Operations | 201 |

The 520-byte limit applies to a literal encoded in the body, even in a
branch that is not executed. Only an argument can be longer than 520 bytes.
Under rules 2 and 6, a body can consume such an argument with a PQ checking
opcode, drop it, move it to the alternate stack and back, read its length
with `OP_SIZE`, or leave it as the final item that rule 7 checks. No opcode
can copy, hash, compare, test or reorder it.

The two stack limits are checked before the first opcode executes, and
after each opcode. The arguments count towards both.

In a legacy script, the bytes `0xba`, `0xbb` and `0xbc` remain undefined
opcodes, which are invalid when executed.

### Legacy item size

This table lists the opcodes that rule 6 of [Evaluation] applies to, and
which of their items it limits.

| Opcode | Items limited to 520 bytes |
|--------|----------------------------|
| `OP_DUP`, `OP_IFDUP`, `OP_SHA256`, `OP_HASH256`, `OP_VERIFY` | The top item |
| `OP_EQUAL`, `OP_EQUALVERIFY`, `OP_SWAP` | The top two items |
| `OP_ROT` | The top three items |
| `OP_2SWAP` | The top four items |
| `OP_2ROT` | The top six items |
| `OP_ROLL` | The $n + 1$ items below the number $n$ that it pops, or none if $n$ is 0 |

`OP_IFDUP` applies the limit whether or not its item is true.

### Signature checks

The PQ checking opcodes take their operands from the stack, the last named
on top:

| Opcode | Stack before | Stack after |
|--------|--------------|-------------|
| `OP_CHECKPQSIG` | `sig` `pk` | `result` |
| `OP_CHECKPQSIGVERIFY` | `sig` `pk` | |
| `OP_CHECKPQSIGADD` | `sig` `n` `pk` | `n'` |

Each first evaluates the check of `sig` against `pk`:

1. If `sig` is empty: the spend is invalid unless `pk` is exactly
   $\mathsf{PublicKeyBytes}$ bytes. Otherwise the check is false. No
   signature verification is performed, and the check costs nothing
   towards the [Check budget].
2. If `sig` is not empty, the check is charged to the [Check budget], and
   the spend is invalid unless all of the following hold:
   * the last byte of `sig` is `0x01` (`SIGHASH_ALL`);
   * `pk` is exactly $\mathsf{PublicKeyBytes}$ bytes;
   * `sig` without its last byte is exactly $\mathsf{SignatureBytes}$
     bytes;
   * that signature is a valid signature of the message $M$ of
     [Signed message] under the public key `pk`.

   If they hold, the check is true.

A check with a non-empty signature is therefore never false: it is true,
or the spend is invalid.

Then:

* `OP_CHECKPQSIG` pushes the result of the check: the byte `0x01` if
  true, and an empty item if false.
* `OP_CHECKPQSIGVERIFY` pushes nothing. The spend is invalid if the
  check is false.
* `OP_CHECKPQSIGADD` reads `n` as a number of at most four bytes and
  pushes $n + 1$ if the check is true, and $n$ if it is false.

### Check budget

Let $L$ be the length in bytes of the input script, without its
`compactSize` length prefix. The check budget of the input is
$\mathsf{min}(\mathsf{floor}(L / \mathsf{SignatureBytes}), \mathsf{MaxInputChecks})$.
A spend MUST NOT evaluate more checks with a non-empty signature than its
check budget. A check that would exceed this makes the spend invalid,
before its signature is verified.

The budget counts checks with non-empty signatures, not candidate public
keys. Each check consumes one unit of the budget, even if two checks are
given the same signature. A body cannot copy a signature-sized argument,
since `OP_DUP` and `OP_IFDUP` take only items of at most 520 bytes (see
[Legacy item size]). The body size limit in [Input script] and the operation
limit in [Evaluation] still apply. Each checking opcode counts towards
the operation limit even when its signature is empty.

## Consensus rules

This section collects the consensus rules of this ZIP. A transaction is
invalid if any of the following holds.

1. It is in a block of height below $\mathsf{PQActivationHeight}$ and has
   `pq_in_count` or `pq_out_count` greater than zero.
2. It contains a PQ output whose `format` and `scheme` are not a defined
   pair, or whose `value` is out of range.
3. A legacy transparent input spends a PQ coin, or a PQ input spends a
   legacy coin.
4. A PQ input does not satisfy [Spending a PQ output].
5. The value pool delta of its transparent bundle does not satisfy
   [Value pool delta].
6. It is a coinbase transaction and has `pq_in_count` greater than zero.

In addition:

* Starting at $\mathsf{PQActivationHeight}$, a coinbase transaction MAY
  contain PQ outputs. A PQ coin created by a coinbase transaction is
  subject to the same maturity rule as a legacy
  coin created by one: it MUST NOT be spent by a transaction in a block
  fewer than 100 blocks after it [^protocol-txnconsensus].
* For the rule that a transaction with one or more transparent inputs from
  coinbase transactions MUST have no transparent outputs
  [^protocol-txnconsensus], PQ inputs count as transparent inputs and PQ
  outputs count as transparent outputs.

## Signature operation count

A PQ input contributes to the count of signature operations in a block.
That count and its limit of 20,000 per block are inherited from Bitcoin
and apply as they do today. The contribution of a PQ input is the smaller
of:

* the number of PQ checking opcodes in the body, counting every occurrence
  whether or not it would be executed, and not counting bytes inside
  pushed data; and
* the check budget of the input, as in [Check budget].

A PQ output contributes nothing. The legacy counting procedure is not
applied to a PQ input script or to a body.

## Fees

The conventional fee of ZIP 317 [^zip-0317] applies unchanged, with PQ
inputs and outputs counted in the transparent contribution:

* each PQ input adds $36 + 4 + 2 + \mathsf{CompactSizeLen}(L) + L$ bytes to
  $\mathit{tx\_in\_total\_size}$: its outpoint, sequence number,
  `TransparentSighashInfo` and length-prefixed input script, where $L$ is
  the length of the input script;
* each PQ output adds $\mathsf{PQOutputBytes} = 42$ bytes to
  $\mathit{tx\_out\_total\_size}$.

There is no discount for signature bytes.

## Single-key body

This section places a requirement on wallets. It is not a consensus rule:
a validator cannot distinguish this body from any other before it is
spent.

The single-key body for a Bonsai public key $\mathsf{pk}$ is the 42 bytes

$\mathtt{0x28} \,\|\, \mathsf{pk} \,\|\, \mathtt{0xba}$

that is, a push of the 40-byte key followed by `OP_CHECKPQSIG`.

A wallet that issues a PQ address for a key it derives, and keeps no
record of the body besides the key, MUST commit to the single-key body of
that key. The address is then a function of the key alone, so that
restoring the key restores the ability to find and spend the funds.

A PQ output committing to a single-key body is spent with an input script
of 7,859 bytes: a push of the signature followed by the byte `0x01`
(`4d 85 1e`, then 7,813 bytes), and a push of the body (`2a`, then 42
bytes).

A wallet MAY commit to any other body, such as a threshold of several
keys. A wallet that does so is responsible for keeping the body, without
which the output cannot be spent. A k-of-n threshold is written with
`OP_CHECKPQSIGADD`. For example, a 2-of-3 over keys A, B and C is

```
<A> OP_CHECKPQSIG <B> OP_CHECKPQSIGADD <C> OP_CHECKPQSIGADD OP_2 OP_NUMEQUAL
```

spent with one argument per key, in reverse order of the keys, each either
a signature or an empty item.

In this template, a successful k-of-n spend uses k checks for n candidate
keys. The n checking opcodes and the final `OP_NUMEQUAL` count as $n + 1$
operations, so the 201-operation limit permits up to 200 candidate keys
in this template. A 20-of-21 spend with twenty valid signatures and one
empty item uses twenty checks and can satisfy consensus. A 21-of-21 spend
would require a twenty-first check and is invalid.

A wallet MUST NOT commit to a body that it cannot spend under
[Spending a PQ output]. In particular a body containing a legacy
signature-checking opcode, a 160-bit hash opcode or a copy opcode other
than `OP_DUP` and `OP_IFDUP`, or requiring more than
$\mathsf{MaxInputChecks}$ non-empty signature checks on every execution
path, cannot be spent, and no rule detects this when the output is created.

## Unified Address receiver

This section assigns a ZIP 316 [^zip-0316] typecode to a PQ receiver, so
that a Unified Address can name a PQ destination, and defines a Unified
Incoming Viewing Key item that carries such destinations. ZIP 316 takes
additions to its typecode registry from 2xxx-series ZIPs. The ZIP Editors
add the entry below to that registry when this ZIP reaches Proposed status.
Until then the typecode is provisional.

| Typecode | Description | R0 | R2 `zu` | R2 `tu` |
|----------|-------------|----|---------|---------|
| `0x04` | Post-quantum pay-to-script-hash, format 0 | open | no | yes |

The R0 and R2 columns cover Unified Addresses. Typecode `0x04` is also
permitted in a Revision 2 Unified Incoming Viewing Key (UIVK), as specified
in [Unified Incoming Viewing Key item]. It is not permitted in a Unified
Full Viewing Key (UFVK) under this ZIP. Support for PQ receivers in UFVKs
is deferred to a future proposal.

* **Data.** The data is 33 bytes: the `scheme` byte and then the 32-byte
  `commitment` of the PQ output that pays the receiver. Consumers MUST
  reject a receiver with this typecode whose data is any other length.
  Consumers MUST NOT reject a receiver because they do not know its scheme.
* **One typecode per format.** The typecode implies format 0, and the data
  names the scheme. A scheme defined later in format 0 uses this typecode.
  A later format, which changes the encoding of the output a sender writes,
  takes a typecode of its own.
* **It is a transparent Item.** A Revision 2 Unified Address that contains
  it MUST use the `tu` prefix, and it MAY be the only receiver there. A
  `zu` address MUST NOT contain it.
* **Allowed receivers.** A Unified Address that contains a receiver with
  typecode `0x04` MUST contain exactly one such receiver, and MAY also
  contain one Orchard receiver (typecode `0x03`), which pays into the
  Ironwood pool [^zip-2005]. Producers MUST NOT include any other
  receiver unless a subsequent ZIP explicitly permits that combination.
  Consumers MUST reject a Unified Address that combines this receiver with
  P2PKH (`0x00`), P2SH (`0x01`), or Sapling (`0x02`). Consumers MUST ignore
  receivers with typecodes they do not recognize. ZIP 316 governs Metadata
  Items, including MUST-understand Metadata Items.
* **Preference order:** Orchard, then this receiver. A sender that supports
  only one of them pays that one.

A sender that selects this receiver MUST pay it with a PQ output of
format 0, and MUST copy the receiver's `scheme` and `commitment` into the
output unchanged:

```
Decoded receiver Item   04 | 21 | scheme | commitment[32]
Encoded PQ output       value[8] | 00 | scheme | commitment[32]
```

Here `21` (hexadecimal) is the length of the receiver data, and the sender
supplies the value of the payment. The sender does not need to know the
scheme: it builds the same output, with the same size and fee, for every
scheme. If the pair of format 0 and the receiver's scheme is not defined
at the height of the payment, the transaction is invalid under [PQ outputs]
and is rejected without loss of funds. A sender that does not implement
this ZIP treats the receiver as an unknown Item, as ZIP 316 specifies, and
pays the Orchard receiver if the address has one.

### Unified Incoming Viewing Key item

So that a watch-only wallet can find the payments to a set of PQ
receivers, a Revision 2 UIVK [^zip-0316] MAY include one item with
typecode `0x04`. Its data is $N \geq 1$ concatenated 33-byte entries
$e_0 \,\|\, e_1 \,\|\, \cdots \,\|\, e_{N-1}$, each the data of one PQ
receiver: a `scheme` byte and a 32-byte `commitment`. The entries are
framed by the typecode and length fields of ZIP 316, with no separate
count. Consumers MUST reject an item with empty data, or with data whose
length is not a multiple of 33.

A UIVK that contains this item MAY also contain one Orchard incoming
viewing key item (typecode `0x03`) and Metadata Items. Producers MUST NOT
include any other viewing key item unless a subsequent ZIP explicitly
permits that combination. Consumers MUST reject a UIVK that combines this
item with a P2PKH (`0x00`), P2SH (`0x01`), or Sapling (`0x02`) item.
Consumers MUST ignore viewing key items with typecodes they do not
recognize, including when deriving a Unified Address. ZIP 316 governs
Metadata Items, including MUST-understand Metadata Items.

When a Unified Address is derived from the UIVK at diversifier index $j$
(ZIP 316, "Deriving a Unified Address from a UIVK" [^zip-0316]):

* **Index mapping.** The index $j$ is valid for this item if and only if
  $0 \leq j < N$. Derivation then selects $e_j$ as the PQ receiver, the
  Item `04 | 21 | e_j`.
* **List exhaustion.** An index $j \geq N$ is invalid for this item.
  Consumers MUST NOT derive a PQ receiver, or a Unified Address containing
  one, at such an index until the exporter provides a UIVK whose
  list covers it.
* **Append-only re-exports.** A watch-only wallet can watch only the
  receivers it was given, and cannot derive further ones. When the exporter
  provides an updated UIVK for the same account, it MUST keep
  every earlier entry at its index and append new entries at the end. On
  reimport for the same account, a wallet MUST reject a UIVK whose list
  changes an entry at an index it already knows, and SHOULD add any new
  entries while continuing to watch the earlier ones. Reimporting the same
  list changes nothing.

For example, let $A$, $B$ and $C$ be three distinct 33-byte entries. Two
wallets that import the first export and then the second derive the same
receivers at every index:

```
First export (N = 2):    04 | 42 | A | B
  index 0  ->  04 | 21 | A
  index 1  ->  04 | 21 | B
  index 2  ->  invalid (list exhausted)

Second export (N = 3):   04 | 63 | A | B | C
  index 0  ->  04 | 21 | A   (unchanged)
  index 1  ->  04 | 21 | B   (unchanged)
  index 2  ->  04 | 21 | C
```

UFVK semantics, including change receivers and the derivation of a UIVK
from a UFVK, are left to a later proposal.

## Relay policy

This section is not a consensus rule. It gives recommended relay policy
for unmined transactions, which implementations SHOULD follow unless they
have reason not to.

* For each PQ input, nodes SHOULD allow up to $\mathsf{MaxInputChecks}$
  (20) signature operations, counted as in [Signature operation count],
  and up to 163 KiB (166,912 bytes) for the input script.
* For mempool admission and relay, nodes SHOULD use a default maximum of
  320,000 bytes for the complete serialized transaction. This limit
  applies to all transactions, including those with no PQ inputs.
* The limit of 4,000 signature operations per standard transaction applies
  as it does today, with each PQ input counted as in
  [Signature operation count].
* The legacy limits on the size of an input script, and the requirement
  that it be push-only, are not applied to a PQ input, which
  [Spending a PQ output] already constrains.
* A PQ output is dust below 57 zatoshis, by the existing formula applied
  to an output of 42 bytes.
* A PQ input of an unmined transaction spends only a coin that is in the
  best chain, not the output of another unmined transaction.

## Worked example

This section is not normative.

The Bonsai public key

```
c7dafd90b356690c2fc2e5f89bbe5174172acde077a719deace0852d8a65eec1bbb72d4c40759d07
```

has the single-key body

```
28c7dafd90b356690c2fc2e5f89bbe5174172acde077a719deace0852d8a65eec1bbb72d4c40759d07ba
```

and the commitment

```
40ea1dc25507b3479d9b268a47f3fd5b69abab599f6291780fb799d9ea5f1303
```

A PQ output paying 100 ZEC to it is the 42 bytes

```
00e40b5402000000 00 01 40ea1dc25507b3479d9b268a47f3fd5b69abab599f6291780fb799d9ea5f1303
```

Spending it takes an input script of 7,859 bytes, which allows one check.
For the fee, the input counts $36 + 4 + 2 + 3 + 7{,}859 = 7{,}904$ bytes,
which is $\mathsf{ceiling}(7{,}904 / 150) = 53$ logical actions.

A 2-of-3 body is 128 bytes. Spending it with two signatures takes an input
script of 15,763 bytes, which allows two checks, and counts 15,808 bytes or
106 logical actions.

## Open questions

* **Argument size.** $\mathsf{MaxArgumentBytes}$ is the size of one
  Bonsai signature and its hash type. A scheme with larger signatures
  would require a per-scheme limit.
* **`OP_NOP1` to `OP_NOP10` in a body.** They are no-ops today, and this
  specification and the reference implementation leave them so. Rejecting
  them in a body would keep them available for later use.
* **Revision 0 Unified Addresses.** Whether a Revision 0 Unified Address
  may carry typecode `0x04` beside an Orchard receiver. Revision 0 lists
  its transparent typecodes by number (`0x00` and `0x01`). If the answer is
  no, a Unified Address with this receiver is always a Revision 2 `tu`
  address. The reference implementation accepts such a Revision 0 address.
* **Block size.** The bound on `pq_in_count` below $2^{16}$ relies on the
  2,000,000-byte block size limit. A larger limit would need an explicit
  bound on the count.

# Rationale

## A typed entry, not a script

An earlier design wrote the PQ output as a script among the legacy outputs,
of the form `OP_<format> OP_<scheme> <32-byte push>`. Under rules that do
not know it, a script starting with `OP_0` is three pushes that leave a
true value, so an empty input script spends it: the output was spendable
by anyone wherever the PQ rule was missing. It also needed exceptions. A
script of that shape revealed as a P2SH redeem script had to keep the
legacy rules, so as not to freeze existing coins, and a non-minimal push
fell outside the reserved shape.

A typed entry has neither problem. It is never a script, so it fails
closed: software without these rules cannot decode a transparent bundle
whose PQ lists are not empty, and rejects the transaction. No legacy script
gains or changes a meaning.

Wrapping the PQ script in an ordinary P2SH output was also considered. It
would let existing senders pay a PQ destination without new code. It keeps
the 20-byte hash, hides the scheme until the spend, and leaves a validator
unable to tell a PQ output from a legacy one, which a later restriction of
ECDSA outputs would need.

## Format and scheme

The format says how to read and check the output: the commitment's hash
and length, and the spend rules. The scheme says which signatures are
valid under that format. They are separate because they change for
different reasons. A new signature scheme does not need a new format, and
a later change to the commitment, such as a 48-byte SHA-384 commitment, is
one new format in which each scheme keeps its number. A single version
number would need one new value per scheme for every such change. The
second layer costs one byte per output.

The signing context names both bytes. Scheme numbers may be reused across
formats, so a context naming only the scheme would let a signature made
under one format verify under another. The context also names the network,
because consensus branch identifiers are scoped to a network upgrade and
not to a network.

## In the transparent bundle, with one set of coins

PQ coins are transparent value: public amounts, public links, one value
pool. Placing them in the transparent bundle states that, and lets one
`lock_time` and one value pool delta serve both kinds.

A bundle type of its own was considered. It would not have been
self-contained: its outputs are numbered after the transparent bundle's,
and `lock_time` lives in the transparent bundle. Its advantage is that it
can be added by a later ZIP at any time, where the lists can be added only
before variant 0 of the transparent bundle is final. The lists were chosen
because PQ outputs are intended to activate with v7, so that no software
ever knows the transparent bundle without them.

One outpoint space means wallets, explorers and a validator's coin
database see one kind of outpoint. The cost is the coin kind that a
validator stores, and the rule that an input may spend only a coin of its
own kind. Without that rule a PQ coin could be claimed by a legacy input
with an arbitrary script, or a legacy coin run under the PQ rules.

## Every signer commits to the spent PQ coins

ZIP 248 commits every variant 0 signature to each spent transparent coin's
value and spending conditions, so that a host cannot obtain signatures in
separate sessions using inconsistent descriptions of the other inputs
[^zip-0248]. The transaction identifier covers the outpoints of the PQ
inputs and the transparent value pool delta. These fix the total value of
the spent PQ coins, but not how it splits across them or which commitment
locks each. S.4b gives that commitment to every signer of every bundle,
so a legacy, shielded or PQ signer commits to the same PQ coins. The PQ
signature context does not repeat the digest, so it enters a PQ signature
digest once.

Folding the PQ coins into S.3 and S.4 was considered. It reaches the same
property, but redefines two ZIP 248 digests and mixes two coin encodings
in each.

## Commitment to a script, with BLAKE2b-256

The output commits to a script and not to a key, because a key hash cannot
express thresholds, timelocks or recovery branches.

The commitment is 32 bytes, where P2SH uses 20. For an address that a
wallet generates on its own, substituting a script requires a second
preimage. Collisions matter when another party can influence the script
before the address is agreed, as a dishonest participant in a multi-party
setup could. The generic classical collision bound is about $2^{80}$ work
for a 20-byte commitment and $2^{128}$ for a 32-byte one. A 48-byte hash
would raise it to $2^{192}$ at 16 more bytes per output, and is left to a
later format.

The hash is BLAKE2b-256 with a personalization, as for the transaction
digests of ZIP 244 and ZIP 248, rather than the plain SHA-256 of Bitcoin's
pay-to-witness-script-hash. Both give the same bounds. The personalization
"ZcashIP273Script" keeps the commitment apart from every other hash of the
same bytes, such as a script hash of an identical script on another chain,
and hardware signers already compute BLAKE2b for Bonsai.

## No 160-bit hashes in a body

A body that contains `OP_RIPEMD160`, `OP_SHA1` or `OP_HASH160` is invalid
under rule 2 of [Evaluation]. Each produces a 160-bit result. Generic
attacks on a 160-bit hash find a collision in about $2^{80}$ evaluations,
and Grover's algorithm [^grover] finds a preimage in about $2^{80}$ quantum
evaluations. For SHA-256, and for the 32-byte commitment, both figures are
about $2^{128}$. Practical collisions are known for SHA-1 [^sha1-collision].

CPUs with SHA extensions accelerate SHA-1 and SHA-256 but not RIPEMD-160.
On one such CPU, using one core, a 2,000,000-byte block of bodies that each
copied a 7,813-byte argument and hashed it 85 times took 805 ms to verify
with `OP_RIPEMD160` and 146 ms with `OP_SHA256`. A block of single-key
spends took 15 ms. On a CPU without SHA extensions the gap is smaller.
This ZIP also rejects such a body for a second reason: it copies and
hashes an item longer than 520 bytes (see
[Opcodes limited to the legacy item size]).

`OP_SHA256` and `OP_HASH256` remain. A hash lock that pairs with an
`OP_HASH160` lock on another chain can use `OP_SHA256` of the same
preimage, since spending either lock reveals it. Because
$\mathsf{HASH160}(x) = \mathsf{RIPEMD160}(\mathsf{SHA256}(x))$, the other
party can check that the two locks match from the SHA-256 digest alone.
Legacy scripts keep all three opcodes.

## Opcodes limited to the legacy item size

PQ inputs lift legacy script's 520-byte item limit for one reason: a Bonsai
signature does not fit under it. Nothing else a body handles needs items
that large. PQ public keys are 40 bytes, hash preimages and digests are
typically 32 bytes, and numbers are a few bytes. If every opcode accepted
items as large as an argument, a body could copy or hash up to 7,813 bytes
for each byte of opcode, and the work it could cause per byte of input
would exceed what legacy scripts allow.

The rules for opcodes that copy, hash, compare or reorder stack items
therefore follow from what each one is used for. A copy opcode that never
ran on Zcash mainnet and has no use this ZIP aims to support is removed by
rule 2 of [Evaluation]. The remaining opcodes are kept, and because none of
their uses takes a signature, [Legacy item size] bounds their items to 520
bytes. Removal is the safer choice for an unused opcode because only it can
be revisited: a later network upgrade can enable an opcode, but cannot
remove one once coins are locked to bodies that use it.

Bitcoin script has eight opcodes that copy stack items. Of the 164,332,016
transparent inputs in Zcash mainnet history up to block 3,653,787 (7
December 2026), only `OP_DUP` ran in any. It ran 155,031,528 times, almost
always in pay-to-public-key-hash scripts, and copied a 33-byte item
154,890,494 times and a 65-byte item the other 141,034 times.

* `OP_2DUP`, `OP_3DUP`, `OP_OVER`, `OP_2OVER`, `OP_PICK` and `OP_TUCK` are
  removed. None of them ran on Zcash mainnet, and their main use in
  Bitcoin, arithmetic on many small limbs in BitVM-style scripts
  [^bitvm], is not one this ZIP aims to support.
* `OP_DUP` and `OP_IFDUP` are kept for Lightning-style contracts. A
  key-hash body copies a public key with `OP_DUP` before hashing it, as
  BOLT 3 [^bolt-3] HTLC outputs do with the revocation key. `OP_IFDUP`
  never ran on Zcash mainnet, but Lightning anchor outputs apply it to the
  result of a signature check. Neither use copies a signature. `OP_IFDUP`
  applies the limit even to a false item, which it would not copy, so it
  never reads a signature-sized item to decide whether it is true.
* `OP_SWAP`, `OP_ROT`, `OP_2SWAP`, `OP_2ROT` and `OP_ROLL` are kept for
  scripts that reorder items other than signatures; BOLT 3 HTLC outputs,
  for example, swap a key with a payment preimage. The limit covers every
  item whose position the opcode changes. For `OP_ROLL` $n$ with $n > 0$
  that is all $n + 1$ items in its reach, not only the item it lifts,
  since lifting an item past a signature moves the signature too.
  `0 OP_ROLL` moves nothing and limits nothing.
* `OP_SHA256` and `OP_HASH256` are kept for hash locks, whose preimages are
  typically 32 bytes. `OP_EQUAL` and `OP_EQUALVERIFY` are kept to compare
  digests and keys, and `OP_VERIFY` to test the results of checks and
  comparisons. A body has no reason to hash, compare or test a signature.

A signature-sized argument can therefore be consumed by a PQ checking
opcode, dropped, moved to the alternate stack and back, measured with
`OP_SIZE` or left as the final item, but no opcode can copy, hash,
compare, test or reorder it. Every
opcode that copies or hashes takes items of at most 520 bytes, so the
copying and hashing a body can cause per byte of input is no more than
legacy scripts allow.

## Opcodes of their own

An earlier design ended bodies with `OP_CHECKSIG`, which checked the PQ
scheme inside a body and ECDSA everywhere else. The same byte would have
meant two things depending on where a script ran, and the legacy
interpreter needed a hook for it. With dedicated opcodes the legacy
interpreter is unchanged, and the legacy signature opcodes are refused in a
body.

Refusing them means a body cannot mix algorithms. A body that offers "my PQ
key, or my ECDSA key after a timelock" would leave an attacker who can
forge ECDSA a path to the funds, so it must not be spendable. Refusing the
opcodes outright is one rule with no bypass. It also rules out a body that
requires both a Bonsai and an ECDSA signature, which would be stronger than
either alone. Supporting that safely needs either a composite scheme with
its own scheme number or an analysis of every branch of a script, and is
left to a later proposal.

The opcodes are named for post-quantum checks, not for Bonsai, so that they
stay general. A later scheme can reuse them under its own scheme number,
including a composite scheme whose check requires signatures under more
than one algorithm, without new opcodes or a rename.

## Bounding verification work

The size of a signature limits how many fit in a block. That bounds
verification work only if one signature means one check, which legacy
script does not guarantee:

* `OP_CHECKMULTISIG` does not know which key a signature belongs to, so it
  tries keys in turn. A 1-of-20 whose matching key is last runs 20 checks.
* A failed check returns false and the script continues, so a script can
  run checks that are meant to fail.
* A script can copy a stack item for one byte, so one supplied signature
  can be checked repeatedly.

Under those rules and the 201-operation limit, one input could run 182
checks. A per-input limit in relay policy does not help, since a block
producer may include any transaction that satisfies consensus.

Three rules remove this:

* `OP_CHECKPQSIGADD` replaces multisig, as `OP_CHECKSIGADD` does in
  BIP 342 [^bip-0342]. Each signature is paired with its key by position,
  so a k-of-n runs exactly k checks.
* A non-empty signature that fails makes the spend invalid. Only an empty
  signature is false, which costs no hashing. This also stops a third
  party from replacing an empty signature with other bytes that evaluate
  to false.
* The check budget charges each check the size of a signature against the
  input script. A body cannot copy a signature-sized argument
  (see [Legacy item size]), but the budget does not rely on this: each
  check must be covered by a signature's worth of bytes in the input
  script, however the body arranges its arguments.
* Legacy consensus limits each `OP_CHECKMULTISIG` to twenty candidate
  keys. PQ bodies have no such opcode. The limit of twenty applies across
  the entire PQ input and counts only checks with non-empty signatures.
  This bounds the verification work that a single input runs in sequence.

However its scripts are written, a block can then demand at most its size
divided by the signature size: about 256 checks in 2,000,000 bytes, against
about 253 in a block full of single-key spends. No separate block
verification budget or weighted operation count is needed.

Hashing by opcodes such as `OP_SHA256` is not covered by the budget.
[Legacy item size] limits what they hash to items of at most 520 bytes, so
their ratio of bytes hashed to bytes of input is the one legacy scripts
already allow.

## Fixed evaluation rules

ZIP 248 leaves the input script out of the transaction identifier. Without
minimal pushes, minimal numbers, the `OP_IF` rule and the requirement of
exactly one final stack item, a third party could change an input script in
ways that leave the spend valid. In legacy script several of these are
relay policy only. Here they are consensus rules, and there are no
verification flags to choose.

The signature digest does not depend on the hash type, so the hash type
byte must be fixed. Otherwise anyone relaying a transaction could change
that byte and leave the signature valid.

## Explicit size limits

Legacy script limits each pushed item to 520 bytes, which cannot carry a
7,812-byte signature. That limit also kept input scripts and stack memory
small without any rule saying so. PQ inputs lift it for arguments and
replace what it provided with explicit limits.

A body can copy an item with one byte of opcode. In legacy scripts, 1,000
items of at most 520 bytes keep a stack under about 520 KB. In a PQ input,
copies are limited to items of at most 520 bytes (see [Legacy item size])
and the arguments are bounded by the input script limit. Without the copy
limit, 1,000 items of 7,813 bytes would take about 7.8 MB.
$\mathsf{MaxStackBytes}$ states the bound directly rather than leaving it
to follow from these other limits. It holds about 134 signature-sized
items.

The 170 KiB input script limit bounds the data supplied by a spend,
including arguments that never undergo signature verification. A pushed
Bonsai signature takes 7,816 bytes including its hash type and push
encoding. Twenty such pushes and a maximum-size pushed body take
$20 \times 7{,}816 + 10{,}003 = 166{,}323$ bytes. This leaves 7,757 bytes for
additional arguments under consensus, of which 589 bytes fit under the
recommended relay limit.
With a smaller body, the input can hold twenty-two signature-sized pushes
and still have 2,128 bytes for the pushed body and other arguments.
The independent check budget limits the input to twenty signature
verifications in either case.

## Rationale for the signature operation count

The legacy counter stops at the large pushes of a PQ input script and
reads the PQ checking opcodes as unknown, so it cannot be used. The count
defined here is an upper bound on the checks a spend can run: a body has no
loops, so it cannot run more checks than it has checking opcodes, and it
cannot run more than its budget. A 2-of-20 with two signatures counts 2.

## Rationale for the PQ relay limits

NEAR's Chain Signatures network uses multiparty computation (MPC) to
produce a single signature. In October 2026, NEAR reported a quorum of
11 of 17 operators [^near-mpc]. A PQ alternative could give each operator
a separate Bonsai key and enforce the quorum in the spending script.
An 11-of-17 spend would use eleven checks and fit a limit of 15.

Suppose the same group required 16 of 17 operators to authorize a
recovery spend. That would let one operator be offline. A relay limit of
15 would keep every such spend out of standard mempools even though it
could be mined. Lowering the threshold to obtain relay would let a
smaller group move the funds. Allowing all twenty checks permitted by
consensus avoids that tradeoff.

The byte limit matters independently. Seventeen pushed Bonsai signatures
alone take 132,872 bytes, more than the 127,243 bytes budgeted for
fifteen signatures and a maximum-size pushed body.

Legacy transparent relay policy sizes a large ECDSA multisignature spend
and rounds up. For a 15-of-15 P2SH spend with compressed public keys,
zcashd budgets 1,627 bytes for the input script and rounds the limit up
to 1,650 bytes, leaving 23 bytes of headroom [^zcashd-relay-size].

The recommended PQ relay limit follows the same approach. Twenty signature
pushes and a maximum-size pushed body occupy 166,323 bytes. Rounding up
to the next whole KiB gives 166,912 bytes, leaving 589 bytes for other
arguments. For example, a 20-of-21 spend needs one additional byte for the
empty signature slot of the non-signing key. A smaller body leaves more
room for arguments. The transaction-wide signature operation limit and the
fee for the encoded bytes still apply.

A wallet may need four confirmed 10-of-20 coins to make one payment.
Each input requires ten signatures over its own digest, even when the
same ten keys authorize all four spends. With the threshold script
described above, each input carries ten signature pushes, ten empty
slots, and a copy of the spending script. With one P2PKH output the
transaction occupies 316,339 bytes, leaving 3,661 bytes under the
recommended default. A payment spending two 20-of-20 coins with one
P2PKH output also requires forty signatures and occupies 314,517 bytes.
A 250,000-byte limit would exclude both payments.

For a payment with only 1-of-20 Bonsai inputs, one P2PKH output, and
no other bundles, the 320,000-byte limit allows at most **36 inputs**.
Each input contributes 8,725 bytes, including one signature push,
nineteen empty slots, and the threshold script containing all twenty
public keys. With the 91 bytes common to both examples, 36 inputs
occupy 314,191 bytes and 37 inputs occupy 322,916 bytes. This bound
depends on the transaction shape and the configured relay limit.

## Rationale for fees

A single-key PQ input contributes 7,904 bytes, or 53 logical actions
under ZIP 317 [^zip-0317]. The signature accounts for 7,812 of those bytes.
Discounting them would undercharge for the block space, relay bandwidth
and archival storage they consume. The spender pays for the input. The
sender pays for a 42-byte output, compared with 34 bytes for P2PKH.

In a single-threaded benchmark on an Apple M4 Max [^bonsai-verification],
median verification time was 61.3 microseconds for a Bonsai signature and
13.1 microseconds for a secp256k1 ECDSA signature. Dividing by 7,904 bytes
and the ZIP 317 standard P2PKH input size of 150 bytes, respectively,
gives about one eleventh the verification time per input byte for Bonsai.
These measurements cover signature verification alone and give no reason
to add a separate verification surcharge.

## Rationale for the Unified Address receiver

The receiver lets a recipient publish a PQ destination in the address format
that wallets already parse. Senders that implement this ZIP pay it.

This ZIP allows Producers to pair a PQ receiver only with Orchard. A sender
that does not implement this ZIP ignores the PQ receiver and pays another
receiver of the address. If that were a P2PKH or P2SH receiver, a recipient
who asked for post-quantum authorization would receive ECDSA-authorized
funds without either party noticing. An Orchard receiver is a safe fallback:
the payment is shielded, and funds in the Ironwood pool remain recoverable
by their owner if discrete logarithms are broken [^zip-2005]. Sapling funds
do not [^zip-2005], so a Sapling receiver is excluded too. Senders that
cannot pay either receiver cannot pay the address, which is the intended
outcome.

A sender cannot select a receiver it does not recognize. Ignoring such
receivers lets older wallets pay an address that also includes a future
receiver. Likewise, a wallet can derive an address from the viewing key
items it recognizes.

Orchard ranks above the PQ receiver because a shielded payment is private
now, while a PQ transparent payment is public permanently.

A typecode distinguishes receivers that a sender must pay differently.
Paying this receiver means writing a PQ output and copying bytes into it,
and that is the same for every scheme: the sender never signs with the
scheme or runs the body, and the output's size, fee and dust threshold do
not depend on it. The scheme is therefore part of the receiver's data, as
the contents of a redeem script are invisible to a sender paying a P2SH
receiver. A wallet that can pay typecode `0x04` can pay a scheme defined
later without an update, and the rule that an undefined pair invalidates
the transaction that creates it makes a mistaken or premature scheme byte
fail before any funds move. A later format changes the encoding of the
output a sender writes, so it takes a new typecode.

The experimental typecode range was not used for the provisional
value because the shared ZIP 316 test vectors use those values for their
unknown-receiver cases.

A watch-only wallet cannot derive further Bonsai public keys from an
extended public key. The exporter therefore supplies a finite list.
Keeping earlier entries at their indices ensures that wallets importing
the same exports agree on every address they derive.

Listing receivers keeps each entry at 33 bytes regardless of the spending
policy and lets a wallet detect payments without learning the public keys
or policy. Unlike the P2SH viewing key item in ZIP 316 [^zip-0316], this
item does not let multisig cosigners independently reconstruct receivers
from the agreed policy. They must exchange the necessary public keys
separately to construct and verify the list. A watch-only wallet also
needs more information about the body to estimate the input size and fee
and to prepare an unsigned transaction for signing.

# Deployment

This ZIP is scheduled for deployment as part of NU8, the network upgrade
following NU7. $\mathsf{PQActivationHeight}$ on each network is the
activation height of NU8 on that network.

PQ inputs and outputs exist only in v7 transactions, so the v7 transaction
format [^zip-0248] MUST be active on a network no later than NU8 activates
there. The two PQ lists are part of transparent bundle variant 0 from
its first use. Before NU8 both lists MUST be empty.

The signature scheme this ZIP integrates has had no independent security
review yet [^draft-bonsai]. Deployment of this ZIP depends on that review.

# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf)

[^protocol-txnconsensus]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3]. Section 7.1.2: Transaction Consensus Rules](protocol/protocol.pdf#txnconsensus)


[^draft-bonsai]: Draft ZIP: Bonsai: A Post-Quantum Transparent Signature Scheme. TODO: link once published.

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0317]: [ZIP 317: Proportional Transfer Fee Mechanism](zip-0317.rst)

[^bonsai-verification]: [Bonsai: Signature verification per input byte](https://bonsai.zakura.com/integration#verification), 6 December 2026.

[^zcashd-relay-size]: zcashd v6.11.0, [Standard input script size](https://github.com/zcash/zcash/blob/v6.11.0/src/policy/policy.cpp#L92-L99).

[^near-mpc]: NEAR, [Chain Signatures Now Run Entirely Inside TEEs](https://www.near.org/blog/chain-signatures-tee), 23 October 2026.

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^bip-0016]: [BIP 16: Pay to Script Hash](https://github.com/bitcoin/bips/blob/master/bip-0016.mediawiki)

[^bip-0065]: [BIP 65: OP_CHECKLOCKTIMEVERIFY](https://github.com/bitcoin/bips/blob/master/bip-0065.mediawiki)

[^bip-0342]: [BIP 342: Validation of Taproot Scripts](https://github.com/bitcoin/bips/blob/master/bip-0342.mediawiki)

[^grover]: Lov K. Grover, [A fast quantum mechanical algorithm for database search](https://arxiv.org/abs/quant-ph/9605043), STOC 1996.

[^bolt-3]: [BOLT #3: Bitcoin Transaction and Script Formats](https://github.com/lightning/bolts/blob/master/03-transactions.md)

[^bitvm]: [BitVM](https://github.com/BitVM/BitVM)

[^sha1-collision]: Marc Stevens, Elie Bursztein, Pierre Karpman, Ange Albertini and Yarik Markov, [The first collision for full SHA-1](https://shattered.io/static/shattered.pdf), CRYPTO 2017.

[^FIPS180]: [FIPS 180-4: Secure Hash Standard (SHS). National Institute of Standards and Technology, August 2015.](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)

