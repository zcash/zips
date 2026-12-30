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
transparent coins with one authorization. For example, spending ten coins
received at the same single-key address requires one signature instead of
ten, reducing the encoded input size by 89.5% and the number of signature
verifications from ten to one. Based on a year of Mainnet spending patterns,
we estimate that shared authorization could eliminate 36.3% of all PQ
transparent signatures [^sample].

Shared authorization is optional. All transparent inputs must spend PQ
coins with identical script commitments and use the same sequence
number.

The first input supplies the script and signatures. A validator checks
every coin independently and executes the script once. Each signature
commits to all transaction effects and every spent transparent coin.
Shared authorization also covers multisignature (k-of-n threshold)
scripts. Each multisignature signer signs once for all inputs, so a k-of-n
spend requires k signatures in total instead of k per input.

Sharing lowers transaction fees for wallets that receive repeated
payments at one address.

# Motivation

A Bonsai signature is 7,812 bytes [^zip-0274]. Currently, every
transparent input requires a signature that goes on chain.

For users, that translates into higher fees and longer signing times.

For the chain, it increases peer-to-peer bandwidth, historical storage
and verification work.

Among users, mining pools and exchanges are affected most because they
receive many payments at one address and sweep them together.

Over a year of Mainnet history, we observed 1,540,489 transactions
spending transparent coins [^sample]. Of these, 24.7% spent multiple
coins. In 15.5% of all transactions, those coins came from a single
address. The remaining 9.2% spent coins from multiple addresses, a
pattern consistent with exchanges sweeping funds from different deposit
addresses into a hot wallet.

The lower fees offered by shared authorization may encourage exchanges to
sweep funds from each deposit address into a single wallet. In our investigation,
one exchange was comfortable migrating to this approach.

Transactions spending multiple coins from a single address accounted for
1.89 million signatures. Shared authorization would have reduced this to
240,000 signatures, a reduction of 87.3%. Had these signatures used
Bonsai, sharing would have saved 12.89 GB of block space over the year.
The magnitude scales with usage.

Regular users are affected as well. For example, spending ten coins at one
single-key PQ address takes ten signatures, which occupy 78,120 bytes.
Sharing saves 70,740 bytes, or 89.5% of the encoded inputs.

| Ten single-key inputs | Individual | Shared |
|-----------------------|-----------:|-------:|
| Signatures            |         10 |      1 |
| Bonsai verifications  |         10 |      1 |
| Encoded input bytes   |     79,030 |  8,290 |
| ZIP 317 input actions |         99 |     13 |

Sharing also conserves the per-key signing budget specified in ZIP 274
[^zip-0274]. Spending $N$ coins together consumes one signature per
required signer instead of $N$. This extends the useful lifetime of keys
that receive frequent deposits, such as those operated by exchanges and
custodians.

Additionally, sharing improves signing time on hardware wallets. A Bonsai signature
takes roughly 8 seconds on a Ledger Nano S device. With this proposal, the
signing time for a transaction with multiple transparent inputs stays
constant rather than growing linearly. The same reasoning applies to
on-chain signature verification.

## Non-normative description of cryptographic binding

Under ZIP 248, signing variant `00` includes a signature context (S.7)
[^zip-0248-s7] that makes each signature specific to a particular input.
However, the transaction ID (S.2) and the spent PQ outputs digest (S.4b)
already commit to the same input details and their order.

This is the key observation behind shared authorization. By omitting the
per-input signature context, we can shorten the signature digest preimage
and allow a single signature to authorize multiple inputs while preserving
the commitment to every input and its position in the transaction.

Shared authorization sets the first byte (S.1) to `01`. It also omits
the digests of legacy input amounts (S.3) and scripts (S.4). Since shared
spends cannot include legacy inputs, both digests would be constant.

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

* The transaction ID (S.2) includes the PQ effects digest [^zip-0248-t30d],
  which identifies each previous output by transaction ID and output
  index and records each input's sequence number.
* The spent PQ outputs digest (S.4b) [^zip-0248-s4b] covers each coin's
  value, format, signature scheme and script commitment.

The only binding we lose is which particular input the signature is
intended to authorize. Under shared authorization, the signature covers
all PQ inputs in the transaction, so this binding is unnecessary.

# Privacy Implications

Sharing authorization does not introduce a new public link between the coins.
Each PQ transparent output reveals its script commitment when it is created.
Observers can already link outputs with identical commitments before any of
them are spent.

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
shared authorization. From activation, it is available for PQ inputs of the v7
transparent bundle (`bundleType = 0`, `bundleVariant = 0`), including spends of
coins created earlier.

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

| PQ input          | `TransparentSighashInfo` | Length-prefixed `scriptSig` |
|-------------------|--------------------------|-----------------------------|
| Individual        | `01 00`                  | Complete ZIP 273 encoding   |
| First shared      | `01 01`                  | Complete ZIP 273 encoding   |
| Each later shared | `01 01`                  | `00`                        |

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

For variant 1, the steps below replace the per-input rules in ZIP 273's
“Spending a PQ output” section. A full validator MUST reject the transaction
if any step fails. It MUST NOT retry with individual authorization.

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
   and the final evaluation MUST succeed. The result applies to all
   transparent inputs.

## Multisignature spends

The rules above apply to every body that ZIP 273 permits, including k-of-n
threshold bodies written with `OP_CHECKPQSIGADD` [^zip-0273]. No
additional rule applies to them.

In a shared multisignature spend, each signing key signs the
[Shared signature digest] once. The first input script supplies that
signature as the argument for its key and an empty argument for each key
that does not sign, as ZIP 273 specifies for a single input. A single
evaluation of the body then checks the threshold for all transparent
inputs, so a k-of-n spend requires k valid signatures for the whole
transaction. Each of them commits to every input, so a signature cannot be
reused in a transaction that spends a different set of coins.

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
and input size formulas remain as written: for an empty input script, they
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

## Why one shared authorization per transaction?

We evaluated an alternative approach that allows multiple wallets to
contribute shared authorizations to a single transaction. It adds
meaningful consensus complexity because consensus must be group-aware,
where a group is the set of inputs from the same wallet.

Based on chain data, it appeared to be a common use case. However, we later
discovered that the primary use case was Zcash Community Grants (ZCG)
funding, which stopped in NU8.

Additionally, the primary reason it required multiple wallets to contribute
inputs to the same transaction was an implementation detail that could be
done differently.

The only other use case we found was exchanges sweeping funds from
different customer deposit addresses. However, the measured share was
small, and in our conversations, exchanges were comfortable seeking
alternative solutions. Therefore, we opted for a simple consensus rule.

## Resource limit analysis

Each input after the first is small: 43 bytes (36 for the outpoint, 4 for
the sequence and 3 for authorization). Only the first input carries the
signature.

A single-key spend with $n$ inputs therefore uses $7{,}903 + 43(n - 1)$
input bytes. The first input's 7,903 bytes carry the signature and the
body.

We evaluated adding a consensus limit on the number of inputs in a
transaction. However, after review and benchmarking, we found that:

* Legacy (ECDSA) transparent transactions have no per-transaction limit on
  the number of inputs.
* The number of inputs is bounded by the block size limit.
* On an 8-vCPU machine with a five-million-coin UTXO database, resolving
  all 46,280 transparent inputs of a block-sized shared-authorization
  transaction took a median of 371 ms with a cold cache and 176 ms with a
  warm cache, using Zakura's existing implementation.

As a result, we decided to keep the block size bound and avoid introducing
additional limits on the number of inputs.

## Fee weighting

ZIP 317 discounts PQ input bytes because a Bonsai signature is large
relative to the cost of verifying it. A later shared input carries no
signature, so ZIP TBD counts its bytes at the legacy rate.

| Input                       | Bytes | Input actions |
|-----------------------------|------:|--------------:|
| Legacy P2PKH                |   151 |          0.94 |
| First shared PQ, single key | 7,903 |          9.88 |
| Each later shared PQ        |    43 |          0.27 |

# Open Questions

* **Which variant byte should the ZIP Editors assign?** The
  [deferred broadcast draft](draft-nuttycom-deferred-broadcast-sighash.md)
  also proposes `01` for transparent signatures. Its digest omits the expiry
  height and consensus branch ID. The two variants need distinct assignments
  in both the authorization records and S.1. As currently specified, shared
  authorization cannot be combined with deferred broadcast. If both
  proposals advance, their interaction needs to be resolved before
  activation.

# Deployment

Proposed for NU9.

# Reference Implementation

* [Common](https://github.com/zakura-core/common/pull/924): the encoding,
  the shared signature digest, script verification, fee weighting, and
  building and signing shared spends.
* [Zakura](https://github.com/zakura-core/zakura/pull/3032): activation,
  coin lookup, the single script execution, and fee weighting for mempool
  admission and block templates.
* [Wallet libraries](https://github.com/zakura-core/wallet-libraries/pull/608):
  choosing between shared and individual authorization and coordinating
  signing.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification.](protocol/protocol.pdf)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-0248-s7]: [ZIP 248. Extensible Transaction Format, section S.7: Transparent Signature Context.](https://zips.z.cash/zip-0248#s-7-transparent-signature-context)

[^zip-0248-t30d]: [ZIP 248. Extensible Transaction Format, section T.3.0d: pq_effects_digest.](https://zips.z.cash/zip-0248#t-3-0d-pq-effects-digest)

[^zip-0248-s4b]: [ZIP 248. Extensible Transaction Format, section S.4b: pq_spent_outputs_digest.](https://zips.z.cash/zip-0248#s-4b-pq-spent-outputs-digest)

[^zip-0273]: [ZIP 273. Post-Quantum Transparent Protocol.](zip-0273.md)

[^zip-0274]: [ZIP 274. Bonsai, a Post-Quantum Transparent Signature Scheme.](zip-0274.md)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^sample]: The sample covers Mainnet heights 3,148,990 through 3,615,768
    (November 27, 2025, through November 27, 2026). For each transaction
    with $m$ inputs and $s$ signatures in which all inputs come from one
    address, we retain $\lfloor s/m \rfloor$ signatures. We exclude
    sweeps from the former Zcash Community Grants funding address
    `t3cFfPt1Bcvgez9ZbMBFWeZsskxTkPzGCow`, since the funding stream
    ended at NU8. Sharing saves 1,649,458 of 4,549,694 signatures (36.3%).
    When we include these sweeps, sharing saves the same number of signatures
    out of 5,378,108 (30.7%).
