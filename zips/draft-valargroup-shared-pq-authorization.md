    ZIP: Unassigned
    Title: Shared Authorization for Post-Quantum Transparent Inputs
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus
    Updates: ZIP 248, ZIP 273, ZIP 317
    Created: 2026-12-12
    License: MIT

# Terminology

The key words "MUST", "MUST NOT" and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

This ZIP uses the terms of the Zcash Protocol Specification [^protocol], the v7
transaction format [^zip-0248] and the post-quantum (PQ) transparent protocol
[^zip-0273]. A **check** is the execution of a PQ signature-checking opcode
with a nonempty signature. The **first input** is entry 0 of `pq_in_effecting`.
Its authorization is entry 0 of `pq_in_auth`. Byte strings are hexadecimal.
`CompactSize` is the canonical integer encoding used by ZIP 248.

# Abstract

This ZIP allows a v7 transaction to spend multiple post-quantum (PQ)
transparent coins with one authorization. Spending ten coins received
at the same single-key address requires one signature instead of ten,
reducing the encoded input size by 89.5% and signature verifications
from ten to one.

Shared authorization is optional. All transparent inputs must spend PQ
coins with identical script commitments and use the same sequence
number. Coin values may differ. The transaction can pay any permitted
recipients and include shielded bundles.

The first input supplies the script and signatures. A validator checks
every coin independently and executes the script once. Each signature
commits to all transaction effects and every spent transparent coin.
Shared authorization also covers multisignature (k-of-n threshold)
scripts. Each required signer signs once for all inputs, so a k-of-n
spend needs k signatures in total instead of k per input.

Sharing can lower transaction fees for wallets that receive repeated
payments at one address. The matching script commitments already link
these payments publicly, although cheaper consolidation may encourage
address reuse.

# Motivation

A Bonsai signature is 7,812 bytes [^zip-0274].

Mining pools and exchanges pay this cost most often, because they receive
many payments at one address and spend them together. A miner may receive
repeated payouts from a pool at one address. An exchange sweeps the
payments at each customer's deposit address into its hot wallet.

Mainnet history shows the pattern. Of the 25 most used keys, nine are
attributed to mining pools and one to an exchange, each spending from a
single address [^reuse]. The nine pool addresses spent 2,088,919 coins in
204,684 transactions, about ten per transaction. Of those coins, 91% were
spent two or more at a time in a transaction with no inputs from any other
address, which is the case sharing covers. The exchange address spent
423,975 coins, 48% of them in that way.

Spending ten coins at one single-key PQ address takes ten signatures, which
alone occupy 78,120 bytes. Sharing needs one. It saves 70,740 bytes, or
89.5% of the encoded inputs.

| Ten single-key inputs | Individual | Shared |
|-----------------------|-----------:|-------:|
| Signatures | 10 | 1 |
| Bonsai verifications | 10 | 1 |
| Encoded input bytes | 79,030 | 8,290 |
| ZIP 317 input actions | 99 | 13 |

We estimate that sharing would have saved 36.3% of transparent signatures
in the year ending at height 3,615,768, excluding sweeps of the former
Zcash Community Grants address [^sample]. This estimate uses historical
address reuse as a proxy for eligibility and ignores transaction size
limits (see [Comparison with the earlier design]).

An exchange that sweeps each deposit address separately would have saved
63,255 signatures across 4,829 sweeps [^sweeps].

Sharing also conserves the per-key signing budget specified in ZIP 274
[^zip-0274]. Spending $N$ coins together consumes one signature per
required signer instead of $N$. This extends the useful lifetime of keys
that receive frequent deposits, such as those operated by exchanges and
custodians.

Signatures also cost time. With a prepared key, a physical Ledger Nano S
Plus took 85.27 seconds for ten signatures including USB transfer
[^ledger]. On an Apple M4 Max, single-threaded verification took a median
of 61.3 µs per signature [^verification].

## Why one signature can cover several inputs (non-normative)

Suppose Alice spends two coins she received at the same single-key address.
Under ZIP 248, both signatures already cover all transaction effects and
both coins. Each signature also singles out one input by repeating its details
and giving its position in the input list. This extra information is the
[signature context (S.7)](https://zips.z.cash/zip-0248#s-7-transparent-signature-context).
Even if the coins have the same value, they came from different outputs,
so removing just the position would still leave two different messages.

Shared authorization sets the first byte (S.1) to `01` and omits the
input-specific context (S.7). It also omits the digests of legacy input
amounts (S.3) and scripts (S.4). Shared spends cannot include legacy
inputs, so both digests would be constant.

```
                               Individual          Shared
S.1       Signing variant      00                  01 (provisional)
S.2       Transaction ID       32 bytes            32 bytes
S.3, S.4  Legacy input digests 64 bytes            Omitted
S.4b      Spent PQ outputs     32 bytes            32 bytes
S.5, S.6  Bundle identifiers    2 bytes             2 bytes
S.7       Signature context    100 bytes           Omitted
                               ------------------  -----------------
          Bytes hashed         231                 67
          Digest Bonsai signs  32 bytes per input  32 bytes for both
```

Omitting S.7 is safe here because two other parts of the signed message
already cover every input in order.

* The transaction ID (S.2) includes the [PQ effects digest](https://zips.z.cash/zip-0248#t-3-0d-pq-effects-digest),
  which identifies each previous output by transaction ID and output
  index and records each input's sequence number.
* The [spent PQ outputs digest (S.4b)](https://zips.z.cash/zip-0248#s-4b-pq-spent-outputs-digest)
  covers each coin's value, format, signature scheme and script commitment.

The [Shared spending rules] require the same spending policy and sequence
number for both inputs. Alice authorizes both together, so there is no
single input to pick out. Adding, removing or reordering inputs invalidates
her signature.

# Privacy Implications

Each PQ transparent output reveals its script commitment when it is created.
Observers can already link outputs with identical commitments before any of
them are spent. Sharing adds no new link between those outputs.

Each PQ input records its signing variant, so observers can see whether a
wallet used shared authorization. While few wallets support sharing, its
use can help identify the wallet software.

Cheaper consolidation may encourage address reuse. For example, a wallet
that returns change to the address it spent from may pay a lower fee when
it spends that change together with later deposits. The matching commitment
also makes the change easy to recognize. In a transaction with two transparent
outputs, this can reveal which amount went to the recipient.

Wallets can use fresh receivers for payments and change where available,
and share only when several payments have already arrived at one address.

# Requirements

* Allow one authorization to cover every eligible transparent input together.
* Bind each signature to all transaction effects and all spent transparent coins.
* Bound verification work and account for every coin and every encoded byte.
* Preserve individual authorization for every existing spending path.
* Allow shared authorization for multisignature (k-of-n threshold) spends.
  Each required signer signs once for all inputs, and the number of
  required signers is the same as for a single input.

# Non-requirements

* Covering coins with different script commitments, such as coins sent to
  different keys or to different thresholds, with one authorization. A
  transaction that spends such coins uses individual authorization.
* Sharing in transactions that mix legacy and PQ transparent inputs. Such
  transactions use individual authorization.
* Specifying how partially created Zcash transactions (PCZTs) represent,
  combine or finalize shared authorizations. This belongs in a separate
  wallet specification.
* Keys, addresses, outputs, Bonsai, the transaction version, relay size
  limits, expiry and branch binding are unchanged.

# Specification

## Activation and scope

Before the adopting network upgrade activates, full validators MUST reject
shared authorization. From activation it is available for PQ inputs of the v7
transparent bundle (`bundleType = 0`, `bundleVariant = 0`), including spends of
coins created earlier. It remains available under every later network upgrade
unless that upgrade withdraws it. A transaction's consensus branch ID is that
of the epoch of the block containing it, so a check by block height and a
check by branch ID agree.

It MUST NOT be used for other inputs or bundles. In a transaction whose PQ
inputs select variant 1, every shielded signature still uses the variant 0
digest unchanged.

All rules of ZIPs 248 and 273 apply except as amended below. Individual
authorization (sighash variant 0) is unchanged. This draft uses the provisional
sighash variant 1 (`01`) for shared authorization throughout.

## Variant selection and encoding

If any PQ input selects variant 1, the transaction MUST have at least two
PQ inputs and no legacy transparent inputs. Every PQ input MUST then select
variant 1 and satisfy [Shared spending rules].

Each PQ input retains its `TransparentInputAuth` record in input order.
For both variants, `associatedData` MUST be empty. The first byte below is
`sizeSighashInfo`, the length of the variant byte alone.

| PQ input | `TransparentSighashInfo` | Length-prefixed `scriptSig` |
|----------|--------------------------|-----------------------------|
| Individual | `01 00` | Complete ZIP 273 encoding |
| First shared | `01 01` | Complete ZIP 273 encoding |
| Each later shared | `01 01` | `00` |

An empty script encodes as `00`. A script containing `OP_0` encodes as
`01 00` and is invalid on a later shared input.

## Shared signature digest

For sighash variant 1, hash the following 67 bytes in order with BLAKE2b-256
personalized by `ZcashSigHash_v7_`. Field numbers refer to ZIP 248 [^zip-0248].

```
S.1    01                          1 byte   sighashVariant
S.2    txid_digest                32 bytes
S.4b   pq_spent_outputs_digest    32 bytes
S.5    00                          1 byte   CompactSize(bundleType)
S.6    00                          1 byte   CompactSize(bundleVariant)
```

S.3, S.4 and S.7 contribute no bytes. Do not insert empty-list hashes,
length prefixes or placeholders for these fields.

S.2 binds the transaction effects, including ordered outpoints, sequences,
outputs, expiry height and consensus branch ID. S.4b binds each spent PQ
coin's value, format, scheme and commitment in input order.

The transaction identifier and authorizing digest algorithms are unchanged.
A.1.0c hashes the exact `pq_in_auth` sequence, including every
`TransparentSighashInfo` and length-prefixed `scriptSig`.

## Shared spending rules

For variant 1, the steps below replace ZIP 273's per-input “Spending a PQ
output”. A full validator MUST reject the transaction if any step fails. It
MUST NOT retry with individual authorization. Because later scripts are
empty, no transaction satisfies both variants. The rule forbids evaluating
the first input under the variant 0 digest.

1. Check [Variant selection and encoding]. All outpoints MUST be distinct
   and all PQ inputs MUST have the same `nSequence`. Parse the first input
   script under ZIP 273. Each later script MUST be empty. Only these later
   scripts are exempt from ZIP 273's requirement of 1 to 1,000 push
   operations. A validator SHOULD perform these checks before resolving
   any coin.
2. Resolve every input to an unspent PQ coin. All coins MUST have format 0,
   scheme 1 (Bonsai) and the same 32-byte commitment. Enforce maturity,
   finality, lock time and value limits. Values may differ. Count each
   value separately in the transparent value pool delta.
3. Hash the body of the first input script with BLAKE2b-256 personalized
   by `ZcashIP273Script`. The result MUST equal the common commitment.
4. Evaluate only the first script, once, under ZIP 273 using the transaction's
   `lock_time` and the common `nSequence`. For every Bonsai signature, use the
   [Shared signature digest] as the message $M$ and the six ASCII bytes
   `ZcashT` as the context. At least one PQ checking opcode MUST execute with
   a nonempty signature. Every check given a nonempty signature MUST verify,
   and the final evaluation MUST succeed. A check given an empty signature
   is false without verification, as in ZIP 273, and does not satisfy this
   requirement. The result applies to all transparent inputs.

## Multisignature spends

The rules above apply to every body that ZIP 273 permits, including k-of-n
threshold bodies written with `OP_CHECKPQSIGADD` [^zip-0273]. No
additional rule applies to them.

In a shared multisignature spend, each signing key signs the
[Shared signature digest] once. The first input script supplies that
signature as the argument for its key and an empty argument for each key
that does not sign, as ZIP 273 specifies for a single input. A single evaluation of the
body then checks the threshold for all transparent inputs, so a k-of-n
spend requires k valid signatures for the whole transaction. Each of them
commits to every input, so a signature cannot be reused in a transaction
that spends a different set of coins. Test vector “Five inputs with a
2-of-3 policy” shows an example.

## Verification and signature operation count

Apply ZIP 273's “Check budget” and “Signature operation count” rules only
to the first input. All subsequent inputs contribute zero to both counts.

## Changes to ZIP 248

The definitions above remain in this ZIP. ZIP 248 changes in five places,
each referring to them. Below, “ZIP TBD” stands for the number that the ZIP
Editors assign to this ZIP, and `[#zip-tbd]_` for a reference to it, which
is also added to “References”.

In “Bundle-local rules”, replace:

> ```
> * For each PQ input, the ``sighashInfo`` of the corresponding entry in
>   ``pq_in_auth`` MUST specify sighash variant 0.
> ```

with:

> ```
> * For each PQ input, the ``sighashInfo`` of the corresponding entry in
>   ``pq_in_auth`` MUST specify sighash variant 0 or sighash variant 1. A
>   transaction in which any of them specifies sighash variant 1 MUST satisfy
>   the 'Variant selection and encoding' section of ZIP TBD. [#zip-tbd]_
> ```

In “Sighash Variants”, after:

> ```
> Variant 0 is the "commit to all effecting data" sighash algorithm.
> ```

add:

> ```
> Variant 1 also commits to all effecting data and to every spent PQ coin,
> but to no single input, so that one authorization covers every PQ input of
> a transparent bundle. It is defined in ZIP TBD. [#zip-tbd]_
> ```

In “Variant 0 Signature Digest”, replace:

> ```
> For sighash variant 0 (the only variant
> currently defined for v7 transactions), the digest algorithm is as specified
> below.
> ```

with:

> ```
> For sighash variant 0, the digest algorithm is as specified below. The digest
> algorithm for sighash variant 1 is specified in the 'Shared signature digest'
> section of ZIP TBD. [#zip-tbd]_
> ```

In “Transparent Sighash Algorithms”, replace:

> ```
> For the transparent bundle at ``bundleVariant = 0``, sighash variant 0 is the
> only variant defined, and its ``associatedData`` is the empty byte string. A
> signature made with it commits to the digest defined in `Variant 0 Signature
> Digest`_, with ``bundleType = 0``, ``bundleVariant = 0``, and the
> ``signature_context`` defined in `S.7: Transparent Signature Context`_.
> ```

with:

> ```
> For the transparent bundle at ``bundleVariant = 0``, sighash variants 0 and 1
> are defined. The ``associatedData`` of each is the empty byte string. A
> signature made with variant 0 commits to the digest defined in `Variant 0
> Signature Digest`_, with ``bundleType = 0``, ``bundleVariant = 0``, and the
> ``signature_context`` defined in `S.7: Transparent Signature Context`_.
> Variant 1 is defined only for PQ inputs. A signature made with it commits to
> the digest defined in the 'Shared signature digest' section of ZIP TBD.
> [#zip-tbd]_
> ```

In the same section, replace:

> ```
> A PQ input uses sighash variant 0, as required in `Bundle-local rules`_. The
> PQ protocol specifies how the input script uses the resulting digest. [#zip-0273]_
> ```

with:

> ```
> A PQ input uses a sighash variant permitted by `Bundle-local rules`_. The
> PQ protocol specifies how the input script uses the resulting digest. [#zip-0273]_
> ```

## Changes to ZIP 273

ZIP 273 changes in five places. Its check budget, signature operation count
and input size formulas remain as written: for an empty input script they
already give a budget of zero, zero signature operations and 43 bytes. ZIP
273 is a Markdown document, so `[^zip-tbd]` stands for the reference to
this ZIP.

In “Non-requirements”, remove:

> ```
> * One signature that authorizes several inputs sharing a key.
> ```

In “Input script”, replace:

> ```
> A PQ input script consists of 1 to 1,000 push operations.
> ```

with:

> ```
> A PQ input script consists of 1 to 1,000 push operations. The one exception
> is a PQ input, other than the first, whose `sighashInfo` specifies sighash
> variant 1. Its input script is empty, as specified in "Shared spending
> rules" in ZIP TBD [^zip-tbd].
> ```

In “Digests”, replace:

> ```
> For a PQ input, use the "Variant 0 Signature Digest" with `bundleType = 0`,
> `bundleVariant = 0` and the PQ input context in S.7.
> ```

with:

> ```
> For a PQ input whose `sighashInfo` specifies sighash variant 0, use the
> "Variant 0 Signature Digest" with `bundleType = 0`, `bundleVariant = 0` and
> the PQ input context in S.7. For sighash variant 1, use the digest defined
> in "Shared signature digest" in ZIP TBD [^zip-tbd].
> ```

In “Spending a PQ output”, replace:

> ```
> A PQ input is valid only if its `scriptSig` has the encoding defined in
> [Input script], its body hashes to the commitment of the PQ coin being
> spent, and evaluation succeeds under the rules below.
> ```

with:

> ```
> A PQ input whose `sighashInfo` specifies sighash variant 0 is valid only if
> its `scriptSig` has the encoding defined in [Input script], its body hashes
> to the commitment of the PQ coin being spent, and evaluation succeeds under
> the rules below. PQ inputs that specify sighash variant 1 are valid only as
> specified in "Shared spending rules" in ZIP TBD [^zip-tbd], which evaluates
> the first PQ input's script once under the rules below.
> ```

In “Fees”, after:

> ```
> A PQ input with an input script of $L$ bytes contributes
> $36 + 4 + 2 + \mathsf{CompactSizeLen}(L) + L$ bytes to $P$. This includes
> the outpoint, sequence number, `TransparentSighashInfo` and length-prefixed
> input script.
> ```

add:

> ```
> From Revision 4 of ZIP 317 [^zip-0317], a transaction whose PQ inputs
> specify sighash variant 1 counts each PQ input after the first at the
> legacy rate, as specified in ZIP TBD [^zip-tbd]. Each such input occupies
> 43 bytes.
> ```

## Changes to ZIP 317

The first shared PQ input keeps the PQ rate of 800 bytes per logical action.
Each later one counts at the legacy rate of 160 bytes. ZIP 317 [^zip-0317]
numbers its changes as revisions, so this one is written as Revision 4, the
next unused number. ZIP 317 changes in three places. Its “Status” field,
“References” and “Change History” gain the matching entries.

In “Revisions”, after:

> ```
> * Revision 3: Counts one logical action per 160 legacy transparent input
>   bytes or 800 post-quantum (PQ) transparent input bytes. It applies to all
>   transaction versions from the activation height of NU8. Wallets use the
>   height at which they expect miners to include the transaction. Nodes use
>   the height of the next block.
> ```

add:

> ```
> .. _`Revision 4`:
>
> * Revision 4: Counts each PQ transparent input after the first at the
>   legacy rate of 160 bytes per logical action, in a transaction whose PQ
>   inputs use shared authorization as specified in ZIP TBD. [#zip-tbd]_ It
>   applies from the activation height of NU9. Wallets use the height at which
>   they expect miners to include the transaction. Nodes use the height of the
>   next block.
> ```

In “Fee calculation”, after:

> ```
> Combine all inputs before rounding to whole actions. For example, 179
> legacy input bytes and 1,505 PQ input bytes together count as three input
> actions. One additional PQ byte raises the count to four.
> ```

add:

> ```
> For a v7 transaction whose PQ inputs specify sighash variant 1 [#zip-tbd]_,
> `Revision 4`_ replaces the input term of the transparent contribution with
> $\mathsf{ceiling}((P_1 + 5 S) / 800)$. Such a transaction has no legacy
> transparent inputs.
>
> * Let $P_1$ be the encoded size in bytes of the first PQ input.
> * Let $S$ be the total encoded size in bytes of the other PQ inputs.
>
> For example, a first input of 7,903 bytes and nine later inputs of 43 bytes
> each count as 13 input actions.
> ```

In “Deployment”, after:

> ```
> `Revision 3`_ applies from NU8 [#zip-0248]_. It changes the transparent
> contribution and leaves the marginal fee unchanged.
> ```

add:

> ```
> `Revision 4`_ applies from NU9. It changes only the input term of
> transactions that use shared authorization. [#zip-tbd]_
> ```

# Rationale

## Why one execution suffices

A format 0 body has the same arguments and signature digest for every shared
input. It cannot directly inspect the input position, outpoint, amount or
outputs.

`OP_CHECKLOCKTIMEVERIFY` checks the transaction's `lock_time` and the input's
`nSequence`. The former is transaction-wide, and the shared spending rules
require the latter to be identical across all inputs.

Exposing additional per-input data to scripts would require revisiting the
single-execution rule.

At least one check must run to bind the spend to the digest. This excludes
signature-free branches without prescribing wallet templates. Timelocks,
recovery paths and alternative key orders remain available.

## Why require all transparent inputs?

An earlier version of this proposal allowed multiple independent authorization
groups in one transaction. For example, a transaction spending ten coins from
Alice's address and five from Bob's could use one authorization for Alice's
inputs and another for Bob's.

Under variant 1 of this ZIP, all transparent inputs share one authorization.
The input list defines the group, so consensus needs no additional rules for
group membership, group references or what each group signs.

The trade-off is that a single input from a different address can prevent
sharing.

### Comparison with the earlier design

The table estimates the percentage of transparent signatures each design
would have saved on Mainnet at heights 3,195,288 through 3,615,768, before
applying transaction size limits [^sample].

| Sample | Current design | Earlier design | Savings retained |
|--------|---------------:|---------------:|-----------------:|
| All transactions sampled | 30.6% | 55.2% | 55.5% |
| Excluding former ZCG sweeps | 36.3% | 46.9% | 77.3% |

Excluding former ZCG sweeps, the current design retains **77.3% of the
signature savings** achievable with independent groups.

These estimates use historical ECDSA address reuse as a proxy for sharing
eligibility. They cannot establish whether PQ inputs would have identical
sequences or use the same spending path.

### Why exclude former ZCG sweeps?

Each of 372 sweeps spent 1,000 coins from the former Zcash Community Grants
(ZCG) address and one coin from a second address. The earlier design could
share authorization across the first 1,000 inputs. Under the current design,
the extra input prevents sharing across the entire transaction.

These sweeps account for much of the difference between the two designs.
ZIP 2008 changed the funding address [^zip-2008]. At NU8, ZIP 1018 redirects
the 8% funding stream to a lockbox [^zip-1018]. Existing coins remain
spendable, but the stream creates no new coins to sweep so the primary benefit
of the alternative becomes obsolete.

## What limits a shared spend?

Sharing makes it cheaper to add transparent inputs, so a validator may
have to process more coins for the same number of bytes. For example,
spending 1,000 single-key coins together requires one signature check
and 1,000 coin lookups. Each coin contributes separately to the balance,
and a node applying the transaction must mark each coin spent. ZIP 273's
check budget bounds the signature checks. Transaction and block size
bound the number of coins.

A separate input limit would reduce the work of validating one shared
transaction. A wallet could still spend the same coins in several
transactions, repeating the first script and its signature checks.
Individual PQ spends with short scripts can already name a similar number
of coins per transaction, and minimal legacy spends can fit more coins
per block. For these reasons this ZIP sets no separate upper limit on
the number of shared inputs.

Each input after the first occupies 43 bytes (36 for the outpoint, 4 for
the sequence and 3 for authorization). A single-key spend with $n$ inputs
therefore uses $7{,}903 + 43(n - 1)$ input bytes. Outputs, other bundles
and transaction overhead also count toward the size limits.

The table summarizes the limits in this ZIP, ZIP 273 [^zip-0273] and the
Zcash Protocol Specification [^protocol]. Relay limits are recommended
defaults. Consensus limits apply even when a miner includes a transaction
directly in a block.

| Scope | Resource | Limit | Effect on a shared spend |
|-------|----------|-------|------------------|
| Transaction | Shared inputs | At least 2 | Each additional input costs 43 bytes. The available space depends on the first script and the rest of the transaction. |
| Transaction | Total size | 320,000 bytes (relay), 2,000,000 bytes (consensus) | A block must also fit its header, transaction count and coinbase. |
| Transaction | PQ checks | 1 to 20 | One check per 7,812 bytes of first script, capped at 20 from 156,240 bytes onward. |
| Transaction | Signature operations | 4,000 (relay) | The shared inputs contribute at most 20. |
| First input script | Size excluding length prefix | 174,080 bytes (consensus), 166,912 bytes (relay) | Relay binds first. Twenty signature pushes and a maximum-size pushed body leave 609 bytes for other arguments. |
| First input script | Pushes | 1 to 1,000 | The final push supplies the body, leaving at most 999 arguments. |
| First input script | Argument size | 7,812 bytes | A Bonsai signature fills one argument. |
| Body | Encoded size | 10,000 bytes | Data-heavy bodies can reach this limit before the operation limit. |
| Body | Operations | 201 | ZIP 273's threshold template allows 200 candidate keys plus one final comparison. |
| Body | Literals and restricted operands | 520 bytes each | A signature exceeds this limit, so the first script supplies it as an argument. |
| Body | Main and alternate stacks combined | 1,000 items, 1,048,576 bytes | The item limit can bind. Format 0's other limits bound stack data to 278,600 bytes. |
| Block | Shared inputs | 2,000,000 bytes per block | The single-key example below fits 46,280 inputs in one transaction. Each additional shared spend needs its own first script. |
| Block | PQ checks | At most 256 | Block size and the 7,812-byte charge per check give this upper bound before overhead. |
| Block | Signature operations | 20,000 | PQ inputs alone contribute at most 256. The limit can still bind in blocks with legacy scripts. |

### Transaction validation cost

Under the default relay size limit, a consolidation can spend about 40
single-key PQ coins individually or about 7,250 with sharing. The
difference comes from the signature on each individual input. A node
cannot assume that a transaction it receives contains those signatures.

| Transaction | Inputs | Warm cache | Cold cache |
|-------------|-------:|-----------:|-----------:|
| Individual PQ, short scripts near the relay limit (estimate) | 7,100–7,400 | Unmeasured | Unmeasured |
| Shared, single key | 512 | 9 ms | 127 ms |
| Shared, single key near the relay limit | 7,250 | 122 ms | 1.71 s |
| Shared, single key near the block limit | 46,280 | 760 ms | 6.07 s |

An individual PQ input with an empty script occupies 43 bytes. That script
is invalid and a validator can reject it before looking up any coins.
An input that pushes a one-byte `OP_TRUE` body occupies 45 bytes and can
spend a coin committed to that body under variant 0. The first row
estimates how many coins these encodings can name, ignoring the small
amount of space needed for the rest of the transaction.
A validator that resolves every coin before checking scripts may look up
that many coins even if it ultimately rejects the transaction.

The shared rows report medians of three runs on an Intel Xeon Platinum
8358 using a standalone validator and five million synthetic unspent
outputs in RocksDB. They include coin lookups and exclude database writes.
With a cold cache, rejecting a 7,250-input shared transaction whose last
coin had the wrong commitment took 1.70 seconds. The node does this
work even though a rejected transaction pays no fee.

### Block validation cost

We reserved 2,000 bytes for the header, transaction count and coinbase,
leaving 1,998,000 bytes for the transactions in each workload.

| Workload | Transactions | Inputs | Warm cache | Cold cache |
|----------|-------------:|-------:|-----------:|-----------:|
| Legacy P2PKH consolidations | 27 | 13,352 | 853 ms | 3.92 s |
| Shared, batches of up to 512 inputs | 67 | 34,091 | 580 ms | 5.45 s |
| Shared, same batches repeated | 67 | 34,091 | 566 ms | 5.40 s |
| Shared, one single-key spend | 1 | 46,280 | 774 ms | 6.09 s |
| Minimal legacy v4 (`OP_TRUE`) | 1 | 48,730 | 830 ms | 6.17 s |

We used batches of up to 512 inputs to measure the cost of splitting a
consolidation. Each time is the median of three runs of the standalone
validator, including the database write batch.
Each cold run starts with an empty page cache for the database. Later
transactions can reuse pages read by earlier transactions.

Sharing lets ordinary single-key consolidations spend more coins per
block than legacy P2PKH consolidations. Minimal legacy spends already
allow more coin lookups per block than the single shared spend above.
A separate block-wide budget for coin lookups would need to cover all
transparent inputs.

## Fee weighting

ZIP 317 discounts PQ input bytes because a Bonsai signature is large
relative to the cost of verifying it. A later shared input carries no
signature, so ZIP TBD counts its bytes at the legacy rate.

| Input | Bytes | Input actions |
|-------|------:|--------------:|
| Legacy P2PKH | 151 | 0.94 |
| First shared PQ, single key | 7,903 | 9.88 |
| Each later shared PQ | 43 | 0.27 |

A later shared input pays about 28% of what a legacy input pays. It needs
the same coin lookup and state update, but no signature check.

In the first two block workloads above, average validation time per shared
input was about 27% of the legacy P2PKH average with warm database pages
and 54% with cold pages [^fee-benchmark]. These averages include the
first input of each transaction. The fee ratio is close to the warm-cache
ratio and about half the cold-cache ratio.

The 7,250 single-key inputs in the relay example occupy
319,610 bytes and count as 1,959 input actions under [Changes to ZIP 317].

## Exchange sweeps

An exchange may assign each customer a separate deposit address and
periodically sweep the funds into a common hot wallet. A single sweep can
therefore spend coins from many addresses.

The earlier design allowed each address with repeated deposits to form an
independent authorization group in the same transaction. Under the current
design, combining inputs from different addresses prevents sharing.

Because the exchange controls both the deposit addresses and the hot wallet,
it can choose how to split the sweep across transactions.

* Sweep each address with multiple deposits in a separate transaction using
  shared authorization.
* Batch the remaining single deposits together using individual authorization.

If all sweeps pay the same hot-wallet script, the exchange can later spend
the proceeds together using shared authorization.

### Impact on historical exchange sweeps

The table compares both designs under default relay limits using a sample
of 4,829 exchange-linked sweeps [^sweeps].

| Design | Signatures saved | Transactions required |
|--------|-----------------:|----------------------:|
| Current design, splitting by address | 63,255 | 26,376 |
| Earlier design, independent groups | 63,255 | 5,802 |

By splitting sweeps by address, exchanges in this sample could have achieved
the same signature savings without consensus support for independent
authorization groups. This would have required 4.5 times as many transactions.

# Security Considerations

A signer given only a 32-byte digest cannot tell whether it is signing for
one input or for every PQ input in the transaction. The variant byte (S.1)
is part of the data hashed to produce the digest.

Before signing, each signer SHOULD authenticate every spent transparent
coin, check that all inputs share the same spending policy and sequence
number, review the full transaction effects, including recipients, change
and fee, and compute the signature digest itself. A signer SHOULD refuse to
sign the variant 1 digest for a transaction that has legacy transparent
inputs. That digest does not cover their amounts or scripts, and the
transaction is invalid.

In a single-key shared spend, one signature authorizes every transparent
input in the transaction. A signing service that limits the number of
requests still needs to examine the transaction effects to enforce a
limit on the number or value of coins spent.

S.1 separates the two signing variants. Omitting S.3 and S.4 relies on
the rule excluding legacy inputs. Every spent transparent coin is a PQ
coin, so S.2 and S.4b together cover the ordered list of inputs and their
coins. Under the security assumptions of ZIPs 248 and
273, changing the list, any spent coin, a sequence, payment, fee, expiry
height or consensus branch invalidates the signatures.

Valid individual and shared authorizations of the same effects have the same
transaction identifier and different authorizing digests. A validator cannot
cache authorization results by transaction identifier alone.

# Open Questions

* **Which variant byte should the ZIP Editors assign?** The
  [deferred broadcast draft](draft-nuttycom-deferred-broadcast-sighash.md)
  also proposes `01` for transparent signatures. Its digest omits the expiry
  height and consensus branch ID. The two variants need distinct assignments
  in both the authorization records and S.1. As currently specified, shared
  authorization cannot be combined with deferred broadcast. If both
  proposals advance, their interaction needs to be resolved before
  activation.
* **Should blocks have a separate budget for coin lookups?** The number
  of coins a block can spend grows with the block size limit. The
  [Block validation cost] measurements cover a standalone validator.
  What lookup budget, if any, do full-node measurements support across
  legacy and PQ transparent spends?

# Deployment

Proposed for NU9.

## Authorization and fees

Before quoting a fee, check that the inputs are eligible and that the
required signers support sharing for this spending policy. A signer may
support single-key spends first.

The transaction identifier commits to the explicit fee but excludes the
signing variant [^zip-0248]. For identical transaction effects, both forms
pay the same fee. Under [Changes to ZIP 317], sharing can lower the
conventional fee by reducing the input contribution. The conventional fee
stays the same if outputs determine the transparent contribution in both
forms.

If sharing is unavailable, price the individual form and check its size
before signing. A fee quoted for sharing may fall below the conventional
fee for individual authorization. If the transaction is too large, select
different inputs or split the spend where possible. Shared PQ signatures
cannot authorize individual inputs. Changing the explicit fee also changes
the transaction identifier and requires new signatures over the revised
effects.

# Test Vectors

These examples use provisional byte `01`. Signed transactions and their
expected digests are pending variant assignment and review.

## Shared digest example

This example tests only the final hash in [Shared signature digest].
The two intermediate digests are synthetic. All bytes are in hash input
or output order.

```
S.2    000102030405060708090a0b0c0d0e0f101112131415161718191a1b1c1d1e1f
S.4b   202122232425262728292a2b2c2d2e2f303132333435363738393a3b3c3d3e3f

Input   01 || S.2 || S.4b || 00 || 00
Digest  bcf41be7c69c6b1a542d1965afe77272a54ef804796ed63d8c441e8a15b6ad02
```

## Three single-key inputs

For equal commitments and sequences, let `A` be the 7,858-byte single-key
script. The three authorization records in order are

```
01 01 fd b2 1e <A>
01 01 00
01 01 00
```

The inputs occupy 7,989 bytes instead of 23,709. They require one signature
and count as one signature operation.

## Five inputs with a 2-of-3 policy

Keys 1 and 3 sign the shared digest. The first input carries

```
body    = 28 <K1> ba 28 <K2> bc 28 <K3> bc 52 9c
script  = 4d 84 1e <sig3> 00 4d 84 1e <sig1> 4c 80 <body>
```

The body occupies 128 bytes. The 15,761-byte script has a budget of two,
so its three checking opcodes count as two signature operations. Each later
record is `01 01 00`. Two signatures suffice in place of ten.

## Conformance cases

* Reject a single shared input. Accept otherwise valid shared spends with
  2, 252, 253, 512, 513 and 7,250 inputs. Check the CompactSize transition
  at 253 and include two shared spends in one block. Cover a validator
  that resolves a later input before the first and a later input whose
  coin is created earlier in the same block.
* Test relay policy separately from consensus. With the recommended
  defaults, accept an otherwise standard 320,000-byte shared transaction
  for relay and decline a 320,001-byte one. Accept each in an otherwise
  valid block with room for it.
* Accept unequal amounts, different recipients, shielded bundles whose
  signatures use the variant 0 digest, single-key,
  timelocked, conditional recovery and `OP_CHECKPQSIGADD` spends (1-of-2,
  2-of-3, 20-of-20 and unsorted keys) meeting the check requirement.
* Reject legacy inputs in shared spends, mixed variants, differing commitments
  or sequences, duplicate outpoints, unsupported formats or schemes, nonempty
  `associatedData`, malformed lengths (a `sizeSighashInfo` other than 1, a
  noncanonical CompactSize, a script length past the end of the data), an
  empty first script or any later nonempty script.
* Reject paths executing no check, including `OP_TRUE`, pure hashlocks,
  0-of-$n$ and signature-free branches. Reject nonminimal pushes, failed
  checks, exceeded budgets and other ZIP 273 violations. Preserve valid
  variant 0 spends, including signature-free paths, mixed legacy and PQ
  inputs and large consolidations.
* Reject shared signatures made over a digest that includes S.3, S.4 or
  both. With no legacy inputs, check that the variant 0 digest still
  includes both fields for individual PQ and shielded signatures.
* Keep signatures fixed and reject additions, removals, reordering and each
  change listed in [Security Considerations]. For identical effects check
  equal transaction identifiers and different authorizing digests.
* Reject unknown and inactive variants. Test spending pre-activation coins
  on both sides of activation and after a reorganization across it.

# Reference Implementation

Draft implementations exist and are not merged. They use the provisional
variant byte and a placeholder NU9 branch ID on test networks only.
The following revisions of
[Common](https://github.com/zakura-core/common/tree/0901e0cc0980564f33d291ffd58cc26658dbd35c),
[Zakura](https://github.com/zakura-core/zakura/tree/d7d5b5294bae08e00471103d9d81606fefa6d364)
and the [wallet libraries](https://github.com/zakura-core/wallet-libraries/tree/bcfb27cecb29ef60cd37612e157620d0e5cd0a70)
still enforce an earlier draft's 512-input limit. They need to accept
larger shared spends that satisfy this specification.

* [Common](https://github.com/zakura-core/common/pull/924) encodes the
  records, verifies the script, and builds and signs shared spends.
  [Revision `0901e0cc`](https://github.com/zakura-core/common/blob/0901e0cc0980564f33d291ffd58cc26658dbd35c/crates/zcash_primitives/src/transaction/sighash_v7.rs#L203-L211)
  hashes the 67 bytes of [Shared signature digest] and produces no shared
  digest for a transaction with legacy transparent inputs. Its fee rule
  counts each later shared input at the legacy rate.
* [Zakura](https://github.com/zakura-core/zakura/pull/3032) enforces
  activation, resolves the coins, accounts for one execution and applies
  the same fee weighting to mempool admission and block templates.
* [The wallet libraries](https://github.com/zakura-core/wallet-libraries/pull/608)
  select the variant before quoting a fee and coordinate signing.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification.](protocol/protocol.pdf)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-0273]: [ZIP 273. Post-Quantum Transparent Protocol.](zip-0273.md)

[^zip-0274]: [ZIP 274. Bonsai, a Post-Quantum Transparent Signature Scheme.](zip-0274.md)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^zip-2008]: [ZIP 2008. Update to the ZCG funding address list.](zip-2008.md)

[^zip-1018]: [ZIP 1018. Future Dev and Legal Defense Fund Lockbox.](zip-1018.md)

[^reuse]: Counts cover confirmed transparent spends from genesis through
    height 3,615,768. Among 8,461,100 P2PKH addresses the median signed once
    and the 99th percentile 342 times. Pool and exchange names come from
    published address labels. Of the other 15 keys, two are the ZIP 214
    funding stream keys and 13 are unlabelled. Per-transaction figures
    count the inputs each address supplied to a transaction. A transaction
    counts toward the last two percentages when it has two or more inputs
    and all of them come from that address. The scan itself is not yet
    published.

[^sample]: For each address supplying $m$ inputs and $s$ signatures, retain
    $\lfloor s/m \rfloor$ signatures. For whole transactions apply this only
    to single-address spends. Including and excluding spends from
    `t3cFfPt1Bcvgez9ZbMBFWeZsskxTkPzGCow`, respectively, the sample has
    4,781,238 and 4,036,866 signatures. Groups save 2,637,673 and 1,894,417.
    Whole transactions save 1,463,478 in either sample. The model ignores
    transaction size limits. Ratios use unrounded counts.

[^sweeps]: Attribution is inferred from two clusters of addresses spent
    together in transparent-only, single-output payments to
    [labelled exchange hot wallets](https://api.zecblock.com/v1/labels).
    Model single-key PQ inputs, one PQ output and sufficient funds for fees.
    For default relay size, batch up to 40 addresses in first-appearance
    order with two reference bytes per grouped input, or up to 40 individual
    single coins. No address supplied more than 59 inputs per sweep.
    The original model priced all PQ input bytes at the ZIP 317 Revision 3
    rate. Splitting required 1,065,418 input actions versus 1,059,905 for
    groups. At 1,000 zatoshis per action, the estimated additional fee was
    0.055 ZEC across the sample. This estimate predates the fee weighting in
    ZIP TBD and excludes operating costs and later spends of the proceeds.

[^fee-benchmark]: Derived from the first two rows of the table in “Block
    validation cost”, dividing each time by the number of inputs. With cold
    database pages the shared workload also read 62% more bytes from disk.

[^ledger]: [Bonsai. Ledger Nano S Plus signing measurements, messages 130 through 139.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/ledger-parents-blake2s-stream.csv)

[^verification]: [Bonsai. Signature verification per input byte, 6 December 2026.](https://bonsai.zakura.com/integration#verification)
