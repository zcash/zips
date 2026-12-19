
    ZIP: XXX
    Title: Closing the Sapling and Orchard Pools to Note Creation
    Owners: Daira-Emma Hopwood <daira@jacaranda.org>
    Status: Draft
    Category: Consensus
    Created: 2026-12-15
    License: MIT
    Pull-Request: <https://github.com/zcash/zips/pull/1582>


# Terminology

The key words "MUST", "MUST NOT", and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in
all capitals.

The term "Network Upgrade" in this document is to be interpreted as described
in ZIP 200. [^zip-0200]

The character § is used when referring to sections of the Zcash Protocol
Specification. [^protocol]

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]

Following the convention of ZIP 229 [^zip-0229], *Sapling pool*, *Orchard pool*,
and *Ironwood pool* refer to chain value pools, as distinct from the protocols
that operate on them. [^zip-0258]

NU8 refers to the Network Upgrade specified in ZIP 280. [^zip-0280]

A pool is "closed to note creation" from a given block height if:

- no note created in that pool by a block at or after that height, using the
  shielded protocol in effect for the pool at that height, can ever be spent;
  and
- any such note that is created is treated as zero value for the purpose of
  transaction balance.

This does not prevent a later Network Upgrade from deploying another protocol
that creates notes in the same pool.


# Abstract

This document defines consensus rules that can be used to close a shielded pool
to note creation. The block height from which such a closure is enforced can be
defined independently for each of the *Sapling pool*, the *Orchard pool*, and
the *Ironwood pool*.

This draft proposes that the *Sapling pool* and *Orchard pool* be closed to note
creation **as soon as practically possible**.

From a height at which the *Sapling pool* is closed to note creation, no
transaction may contain a Sapling Output description.

From a height at which the *Orchard pool* or the *Ironwood pool* is closed to
note creation, every Action of that pool must have outputs disabled, so that the
note it creates has zero value. Every anchor for that pool must refer to its
note commitment tree as it was before that height, so that no note created
afterward can be spent.

As a result, every note that can be spent in a closed pool has its note
commitment in that pool's note commitment tree as of the block before its
height. The proposal does not prevent spending from any pool.

The change only restricts which transactions are valid. It can therefore be
deployed either as part of a Network Upgrade, or as a soft fork.


# Motivation

The Sapling and Orchard shielded protocols rely on cryptography that is not
secure against an adversary able to compute discrete logarithms on the curves
they use. Such an adversary could forge proofs and signatures, and break
commitment binding, and so could create notes that do not correspond to issued
funds. Neither the *Sapling pool* nor the *Orchard pool* was designed to be
recoverable in that situation, as the *Ironwood pool* was. [^zip-2005]

## Retrospective recoverability

It is nevertheless possible to recover funds from these pools after such an
attack becomes feasible, by statements proven with post-quantum cryptography:
the
[SaplingToIronwood](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/sapling-recovery.html)
[^pqzcash-sapling] and
[OrchardToIronwood](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/orchard-recovery.html)
[^pqzcash-orchard] statements. Each lets the holder of a note in the old pool
move its value to the *Ironwood pool*. They take the old pool's note commitment
tree as the record of who holds funds in that pool.

That record can be relied on only if two things hold.

First, every note in the record that can be spent was created while the old
protocol remained unattacked. Once a pool is closed to note creation, every note
in it that can be spent was created before the closure. An adversary would
therefore have needed an attack *before the closure* in order to create a note
that does not correspond to issued funds. It is not enough for a note created
after the closure to have zero value: it must not be spendable at all. See
[Rationale for defining closure by what can be spent].

Second, an adversary who obtains an attack later cannot reinterpret a note that
is already in the record. The recovery statements are designed to ensure that,
once the record is fixed. See [Rationale for relying on the record after
closure].

Together: before the closure an adversary can add to the record but is assumed
to have no attack, and after it they may have an attack but cannot add to the
record.

## The record and the balance

The conditions above concern the record. They do not protect the pool's balance.
While the old protocol's spends remain valid, an adversary able to forge them
can withdraw up to the pool's chain value pool balance. That holds whether or
not the pool is closed to note creation. So two times matter:

- the record is sound if no adversary had an attack before the closure;
- the balance is sound if no adversary had an attack before the old protocol's
  spends were turned off.

Recovering every holder's funds needs both. Closure is necessary for that, and
is not sufficient.

## Why closing a pool to deposits is not enough

Deposits were disabled for the *Sprout pool* at Canopy [^zip-0211], for the
*Orchard pool* at NU6.3 [^zip-2006], and for the *Sapling pool* at NU8
[^zip-0219]. That limits the value at risk, since the pool's chain value pool
balance can then only fall. [^zip-0209] It does not give the first condition
for the record, because transfers within the pool still create notes.

## Why this should be done early

A pool's old spend protocol would be turned off, by a freeze [^draft-freeze] or
otherwise, in response to evidence of an attack. That evidence may be
circumstantial or contestable: for example, a report that an attack has leaked,
or signs that the pool is being drained slowly.

It then has to be decided whether recovery from the pool is still allowed.
Suppose the pool was closed to note creation, and it remains reasonable to
believe that no adversary had an attack before the closure. Then the record is
sound, and the claims made through the recovery statements are those of
legitimate holders. So recovery can be allowed.

If the closure were later, or were made only by the freeze, the record might
hold counterfeit notes. There would then be an argument against allowing
recovery at all, because it could help the adversary to extract the proceeds of
their attack. Legitimate holders would bear the cost of that.

It is contestable to assume that no adversary had a particular attack before a
given time. The earlier that time is, the more convincing the assumption. This
motivates closing a pool to note creation even before a risk assessment favours
preventing withdrawals from it.

Other reasons to close early, and the reasons that it is practical to do so, are
given in [Rationale for closing early].


# Privacy Implications

After a pool is closed to note creation, a transaction that spends notes from
it cannot create change in the same pool. Its balancing value is then the total
value of the notes it spends from there, and is public. If it spends a single
note, it reveals that note's value.

Holders who move funds out of such a pool, and especially many holders doing so
in a short period, may be easier to identify from the amounts and timing of
their transactions. Similar considerations were discussed for migration from
Sprout to Sapling in ZIP 308 [^zip-0308], and are addressed for the *Orchard
pool* by ZIP 318 [^zip-0318], which ZIP 219 [^zip-0219] extends to the *Sapling
pool*; see [Effect on migration].

Holders who prepare or move their funds before this proposal takes effect for
a pool can still use change outputs within that pool when doing so.

This proposal reveals nothing about notes that remain in a closed pool.


# Requirements

- A note created in a pool, at or after the block height from which that pool is
  closed to note creation, cannot ever be spent, and has zero value for the
  purpose of transaction balance.
- Each pool can be closed independently, and at its own height.
- Every block that is valid after the change would also have been valid before
  it, so that the change can be deployed as a soft fork.
- The rules that close the pools do not alter the encoding of transactions or
  blocks, or any signature hash. When they are deployed as a soft fork, they do
  not alter how treestates are computed.
- No transaction from a pool's height depends on the state of that pool's note
  commitment tree after the block before that height.
- The proposal does not prevent funds in any pool from being spent.


# Non-requirements

- This proposal does not by itself define a mechanism by which funds in any
  pool can be recovered once the protocols currently used to spend them can no
  longer be relied on.
- This proposal does not affect the transparent protocol.


# Specification

Since NU8 has activated on Testnet and Mainnet, the rules of ZIP 219 [^zip-0219]
are in force: no value can enter the *Sapling pool*, and coinbase transactions
contain no Sapling Output descriptions.

For each network, and for each pool $\textit{pool}$ among the *Sapling pool*,
the *Orchard pool*, and the *Ironwood pool*,
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$ is either $\bot$ or
the block height from which $\textit{pool}$ is closed to note creation on that
network, as determined by this proposal's [Deployment]. $\bot$ in this context
means that no closure of the pool to note creation is scheduled.

## Consensus rules

The following rules apply, for each pool $\textit{pool}$ whose
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$ is not $\bot$, to
every transaction (of any version) in a block at a height greater than or equal
to $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$:

- If $\textit{pool}$ is the *Sapling pool*: the transaction MUST NOT contain any
  Sapling Output descriptions.
- If $\textit{pool}$ is the *Orchard pool* or the *Ironwood pool*, and the
  transaction contains any Action descriptions of $\textit{pool}$: the
  `enableOutputs` flag that applies to them MUST be 0, and the anchor that
  applies to them MUST refer to the final treestate of $\textit{pool}$ of a
  block of height less than
  $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$.

In terms of transaction fields, these rules are equivalent to the following:

- For the *Sapling pool*: `nOutputsSapling` MUST be 0.
- For the *Orchard pool*: if `nActionsOrchard` is nonzero, the `enableOutputs`
  bit of `flagsOrchard` MUST be 0, and `anchorOrchard` MUST satisfy the rule on
  anchors above.
- For the *Ironwood pool*: if `nActionsIronwood` is nonzero, the `enableOutputs`
  bit of `flagsIronwood` MUST be 0, and `anchorIronwood` MUST satisfy the rule
  on anchors above.

For version 5 [^zip-0225] and version 6 [^zip-0229] transactions these are the
fields of those names. For version 7 transactions [^zip-0248] they are the
fields of those names in the Sapling bundle (`bundleType` $=$
`SaplingBundleId`), the Orchard bundle (`bundleType` $=$ `OrchardBundleId`), and
the Ironwood bundle (`bundleType` $=$ `IronwoodBundleId`). The count and the
flags are in a bundle's effecting data, and the anchor is in its authorizing
data.

A ZIP that defines a new transaction version; a new variant of the Sapling, the
Orchard, or the Ironwood bundle type; or a new bundle type that can change the
chain value pool balance, nullifier set, or note commitment tree of any of the
Sapling, Orchard, and Ironwood pools, MUST define how the rules for closing a
pool to note creation apply to it.

The rule on anchors is in addition to the existing rule that an Orchard or
Ironwood anchor refers to some earlier block's final treestate of its pool.
[^protocol-actions]

The following rule applies if $\textit{pool}$ is the *Orchard pool* or the
*Ironwood pool*, and only if it is closed to note creation in a Network Upgrade
(see [Deployment]):

- From block height $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$
  onward, the note commitments of Action descriptions of $\textit{pool}$
  MUST NOT be appended to its note commitment tree. The note commitment tree of
  $\textit{pool}$ in every treestate from that height onward is that of the
  final treestate of the block at height
  $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool}) - 1$.

If $\textit{pool}$ is closed to note creation by a soft fork, the note
commitments continue to be appended. This proposal does not specify any later
change to that.

These rules are strictly additive to other consensus rules, except that when a
pool is closed in a Network Upgrade, the computation of treestates for that pool
changes by the rule above. [^protocol-transactions] The encodings of
transactions and blocks, and the signature hashes, are unchanged. This proposal
does not by itself change the consensus branch ID.

## Changes to the Zcash Protocol Specification

The changes below are to the specification as updated for NU8. [^protocol]
They only apply to each pool $\textit{pool}$ when
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool}) \neq \bot$.
In particular, rules referring to *Orchard/Ironwood* may apply only to the
*Orchard pool*, only to the *Ironwood pool*, or to both.

### § 3.4 ‘Transactions and Treestates’

Add the following notes:

From block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$ onward, the
Sapling note commitment tree of every output treestate is that of the final
treestate of the block at height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling}) - 1$.

If the *Orchard/Ironwood pool* is closed by a soft fork, then from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward, its note commitment tree continues to have one note commitment appended
for each *Orchard/Ironwood-pool* Action description. Each of those commitments
is to a note that the Action statement constrains to have zero value, and no
anchor used from that height onward for that pool refers to a treestate that
includes any of them.

Also specify that if the *Orchard/Ironwood pool* is closed in a Network Upgrade,
then from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward its note commitment tree is not appended to, as in [Consensus rules].

### § 3.6 ‘Spend Transfers, Output Transfers, and their Descriptions’

State that from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$ onward a
transaction cannot contain Output descriptions, so that no Output transfer can
be performed. Spend transfers are unaffected.

### § 3.7 ‘Action Transfers and their Descriptions’

State that from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward every Action transfer in the *Orchard/Ironwood pool* has `enableOutputs`
set to 0, so that its output note has zero value.

Add the rule on anchors of [Consensus rules] to the consensus rules of this
section. [^protocol-actions]

### § 3.8 ‘Note Commitment Trees’

Add a note that from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$ onward the
Sapling note commitment tree does not change, and that from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward the Orchard/Ironwood note commitment tree changes only as specified in
§ 3.4. [^protocol-notecommitmenttrees]

### § 4.7.2 ‘Sending Notes (Sapling)’ and § 4.8.2 ‘Dummy Notes (Sapling)’

State that these procedures cannot be used from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$ onward, because
they produce Output descriptions.

### § 4.7.3 ‘Sending Notes (Orchard)’ and § 4.8.3 ‘Dummy Notes (Orchard)’

State that from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward, notes cannot be sent in the *Orchard/Ironwood pool*: every Action's
output note there is a dummy note.

### § 7.1.2 ‘Transaction Consensus Rules’

Add the rules of [Consensus rules] above, each marked as applying from the
height of its pool. [^protocol-txnconsensus]

Add the following non-normative notes:

- The Action statement requires that the output note of an Action has zero value
  unless `enableOutputs` is 1. So from block height
  $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
  onward every *Orchard/Ironwood-pool* Action's output note has zero value.
- An existing rule requires at least one of `enableSpends` and `enableOutputs`
  to be 1 when there are *Orchard/Ironwood-pool* Actions. So from block height
  $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
  onward a transaction with *Orchard/Ironwood-pool* Actions has `enableSpends`
  set to 1 for them.
- A version 6 or version 7 transaction must satisfy at least one of a list of
  output-side conditions, as modified by ZIP 248 [^zip-0248]. A condition that
  needs an output in a pool cannot be satisfied once that pool is closed to note
  creation: `nOutputsSapling > 0`, or `nActionsOrchard > 0` with
  `enableOutputsOrchard = 1`, or `nActionsIronwood > 0` with
  `enableOutputsIronwood = 1`. The transaction then satisfies one of the others.
- A version 5 transaction has neither PQ outputs [^zip-0273] nor an Ironwood
  component, nor an amount removed from circulation as defined in ZIP 233
  [^zip-0233]. So once
  the *Sapling pool* and the *Orchard pool* are both closed to note creation,
  it has at least one legacy transparent output.
- For the *Sapling pool* and/or *Orchard pool*, once the pool is closed to note
  creation, the existing rule that its balancing value is nonnegative holds for
  every transaction that satisfies the rules above, since such a transaction
  cannot add value to the pool.

## Effect on other ZIPs

- ZIP 219 [^zip-0219]: its note that Sapling Output descriptions remain valid in
  non-coinbase transactions holds only before block height
  $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$. Its
  requirement that wallets not create Sapling outputs in transactions with
  inputs from outside the *Sapling pool* is subsumed from that height onward.
- ZIP 221 [^zip-0221], as amended by ZIP 258 [^zip-0258]: the format of chain
  history tree nodes is unchanged, and so are the definitions of their fields.
  The effect on the values recorded is as follows:
    - From block height
      $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$ onward,
      `hashEarliestSaplingRoot` and `hashLatestSaplingRoot` in every leaf node
      are the root of the Sapling note commitment tree at closure.
    - If the *Orchard/Ironwood pool* is closed in a Network Upgrade, then from
      block height
      $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
      onward, the two fields for its root in every leaf node are the root of its
      note commitment tree at closure. Those fields are
      `hashEarliestOrchardRoot` and `hashLatestOrchardRoot`, or
      `hashEarliestIronwoodRoot` and `hashLatestIronwoodRoot`.
    - If it is closed by a soft fork, those two fields continue to change. They
      are roots of trees that no transaction can use as an anchor.
    - `nSaplingTxCount`, `nOrchardTxCount`, and `nIronwoodTxCount` continue to
      count transactions that spend from those pools.

  A deployment as a soft fork does not change the consensus branch ID, so it
  does not start a new chain history tree.
- ZIP 225 [^zip-0225], ZIP 229 [^zip-0229], and ZIP 248 [^zip-0248]: the
  transaction formats are unchanged. In particular, the fields of Orchard and
  Ironwood Action descriptions that are only relevant to outputs are *not*
  removed, regardless of whether those pools are closed to note creation by
  a Network Upgrade or by a soft fork.
- ZIP 316 [^zip-0316]: a Unified Address or other payment request that can only
  be satisfied by creating a note in a pool cannot be paid once that pool is
  closed to note creation.
- ZIP 318 [^zip-0318]: see [Effect on migration].

## Effect on migration

ZIP 318 [^zip-0318] specifies migration from the *Orchard pool* to the *Ironwood
pool*, and ZIP 219 [^zip-0219] extends it to the *Sapling pool*. Funds can still
be moved out of a pool after it is closed to note creation. The procedure is
affected in the same way for both:

- Note preparation within the source pool is not possible once that pool is
  closed to note creation, because it creates notes of nonzero value in that
  pool. Notes that have not been prepared by the closure can only be migrated
  at their existing values.
- A migration transaction cannot produce change in the source pool. The
  canonical migration transaction still has exactly one spend from the source
  pool. For the *Orchard pool*, its two Actions both have dummy output notes.
  For the *Sapling pool*, it has no Output descriptions, and the padding that
  hides whether a change output is present is neither needed nor possible.
- A pre-signed migration transaction that does not satisfy the rules above, and
  has not been mined by the closure height, becomes invalid.
  For the *Orchard pool* this includes every transaction signed with
  `enableOutputs` set to 1, whether or not it has change, because the flags are
  covered by the signature hash. Such transactions need to be re-created.

- A migration transaction from the *Orchard pool* needs an anchor from before
  $\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard})$. The
  anchor-height buckets of ZIP 318 whose boundary is at or after that height
  cannot be used for it. Every note that can be spent is in the tree as of the
  block before that height, so the root of that tree can serve every such
  transaction.

Each migration transaction moves the whole value of the note it spends, less
the fee, and reveals that value; see [Privacy Implications].

If the *Ironwood pool* is closed to note creation, then migration to a shielded
pool is not possible unless and until a new shielded recovery protocol is
deployed. It would still be possible to send funds from the *Orchard pool*
and/or *Sapling pool* to a PQ transparent address before then, for as long as
the source pool is not frozen.

## Configuration and RPC names

This section applies if and only if this proposal is deployed as a soft fork. It
is then a client ZIP of `draft-alchemydc-emergency-shielded-pool-freeze`.
[^draft-freeze-other-rules-deployed-by-this-mechanism]

For each pool $\textit{pool}$, this proposal defines a restriction. Its deployed
rules are the rules of [Consensus rules] that apply to $\textit{pool}$ when it
is closed by a soft fork, and its restriction height is
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$, which is $\bot$ on
each network by default.

A full validator MUST implement these restrictions as that draft specifies for
every restriction. In particular, it MUST allow its operator to configure each
of these restriction heights.

In a TOML configuration file, the configured heights SHOULD be given in a table
`consensus.shielded_pool_closed_to_note_creation_heights`, with an optional key
for each pool: `sapling`, `orchard` and `ironwood`. The value of each key is the
configured height for that pool, as a block height. For example, in the
configuration file of Zebra or of Zakura:

```toml
[consensus.shielded_pool_closed_to_note_creation_heights]
sapling = <block height>
orchard = <block height>
```

A full validator SHOULD report its effective heights in a field
`shieldedPoolsClosedToNoteCreation` in the result of the `getblockchaininfo` RPC
method. The value of the field is an object with a member for each pool that has
an effective height, named `sapling`, `orchard` or `ironwood`. Each member is an
object with two members: `height`, the effective height as a number, and
`source`, which is `"builtin"` for a height built into the software and
`"configured"` for a configured one. The field is omitted when no pool has an
effective height. For example:

```json
"shieldedPoolsClosedToNoteCreation": {
  "sapling": { "height": <block height>, "source": "configured" },
  "orchard": { "height": <block height>, "source": "configured" }
}
```


# Rationale

## Rationale for defining closure by what can be spent

It is not enough for a note created after the closure to have zero value, even
if a circuit enforces that. What the circuit constrains is its witness. For the
note commitment to bind that witness, the commitment scheme must be binding and
the proving system must be knowledge sound. Neither holds for the old protocol
against an adversary that can compute discrete logarithms. The recovery
statements are designed so that both hold against such an adversary, but the
note that they accept for a commitment could then be a different one, with
another value. So a note created after the closure must not be spendable at all,
whatever its value. The argument is given in more detail in [^pqzcash-closing].

The rules of this proposal ensure that no note created after the closure can be
spent. In the *Sapling pool* no such note exists, because Sapling Output
descriptions are disallowed outright. In the *Orchard pool* or the
*Ironwood pool*, the rule on anchors means that no transaction can refer to a
tree that contains such a note.

## Rationale for relying on the record after closure

An adversary who obtains an attack after the closure cannot reinterpret a note
that is already in the record. Note commitments are not binding against such an
adversary, so the statements do not rely on the commitment alone. They require
it to be consistent with the commitment computed deterministically from the note
plaintext, which is decrypted from the ciphertext at the same leaf with the
corresponding incoming viewing key.

After the closure the bytes at each leaf are fixed, so the incoming viewing key
is the only input to that computation left for the adversary to choose. To
reinterpret a note, they would need to find another key under which the
ciphertext decrypts to a plaintext that is consistent with the same note
commitment. That is infeasible if the first block of the ChaCha20 keystream
behaves as a random function of the shared key, even though the commitment
scheme itself is not post-quantum. This argument is not excluded for an
adversary able to compute discrete logarithms. [^pqzcash-sapling] and
[^pqzcash-orchard] give a more detailed explanation.

## Rationale for closing early

The main argument is given in [Why this should be done early]: the earlier the
closure, the more convincing the assumption that the record is sound. This
section gives the other reasons.

Closure limits the harm that an attack can do before spends are turned off.
While notes can be created, an adversary can pay others inside the pool with
counterfeit notes. The total of such claims is not limited by the pool's
balance, and those who accept them bear the loss. After closure, the only way to
extract value is to withdraw it, and withdrawals are limited by the pool
balance.

Early closure is practical because it does not stop holders from spending. It
reduces privacy (see [Privacy Implications]) and it requires wallets to be
updated, but no funds are locked by the consensus rules. It can therefore be
done ahead of any stronger measure.

Three further considerations favour acting early.

- The *Sapling pool* uses significantly different cryptography to the *Orchard*
  and *Ironwood* pools: it uses a pairing-friendly curve, BLS12‑381, with the
  Groth16 proving system. It is reasonable to believe that there might be
  attacks against pairing-friendly curves, or proving systems that use them,
  that do not apply to *Orchard* or *Ironwood*. The possibility of such attacks
  is sufficient reason to consider early closure of the *Sapling pool*, in
  particular, to note creation. [^zakura-sapling]
- It may be necessary to act at short notice. A Network Upgrade can take
  significant time to prepare; a pure restriction of the consensus rules can be
  enforced sooner.
- The change affects migration out of both pools (see [Effect on migration]).
  The earlier it is announced, the more funds can be prepared or migrated
  before it takes effect.

## Rationale for closing Sapling and Orchard to note creation immediately

This proposal is intended to be used first to close the *Sapling pool* and the
*Orchard pool*, leaving the *Ironwood pool* open, for the reasons below. It
defines the rules for the *Ironwood pool* so that it could be closed in the
same way if there were need to do so before the deployment of a post-quantum
shielded protocol.

- The Sapling protocol has no formalization. It could have vulnerabilities
  apart from attacks that compute discrete logarithms.
- The Orchard protocol is known to have been vulnerable [^zip-0257], so such
  attacks are not the only concern there either.
- The *Ironwood pool* has been presented to users as the place to hold funds,
  on the strength of its formal verification, and holds far more of them.
  Closing it would be far more disruptive.
- The *Ironwood pool* has been quantum recoverable from its inception.
  [^zip-2005] The intention is to keep it as the current pool for an [interim
  post-quantum shielded
  protocol](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded.html),
  without creating a new pool. Turning off its pre-quantum protocol is then
  likely to be tied to turning on that protocol.
- The
  [SaplingToIronwood](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/sapling-recovery.html)
  and
  [OrchardToIronwood](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/orchard-recovery.html)
  statements are larger and more complicated than the [corresponding
  statement](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/ironwood-joinsplit.html)
  for the *Ironwood pool*, because they decrypt a note ciphertext inside the
  circuit. So the *Sapling pool* and the *Orchard pool* cannot sensibly be
  used as the *Ironwood pool* will be: all funds need to be moved out of them,
  and the sooner the better.
- The *Ironwood pool* has a possible route to hardware wallet support, which
  would not be pursued for the Sapling or Orchard protocols.
- Closing these pools separately, in advance of a post-quantum shielded
  protocol, is less risky than doing more at once. It exercises wallet support
  for migration without transfers inside the source pool, which is how
  migration will have to work in any case once those protocols are turned off.

## Rationale for closure as a step before a freeze

A freeze of a pool [^draft-freeze] disallows every transaction that uses it. It
is the response to forged withdrawals, and it implies the rules of this proposal
for that pool. It also locks its holders' funds, so it is a last resort.

Closure to note creation costs holders much less, and protects something
different: the record of who holds funds in the pool, rather than the pool's
balance. If the two measures were combined, the record would be only as
trustworthy as the assumption that no adversary had an attack before the
freeze. That is the time at which an attack is suspected. Taking closure first
keeps open the option of allowing recovery after a freeze (see
[Why this should be done early]).

## Rationale for the rule on Actions

As in [Changes to the Zcash Protocol Specification], *Orchard/Ironwood* below
means the *Orchard pool*, the *Ironwood pool*, or both, whichever is closed.

Every Action description contains a note commitment, which consensus appends to
its pool's note commitment tree whatever the Action's flags. So it is not
possible to allow spends from the *Orchard/Ironwood pool* and also stop its tree
from changing, without changing how treestates are computed.

Such a change would be observable. The root of the pool's note commitment tree
as of each block is recorded in that block's node of the chain history tree
[^zip-0221] [^zip-0258], which the block header commits to. Nodes that had not
adopted the change would compute a different root, and would reject the blocks.
So it could not be deployed as a soft fork.

Requiring `enableOutputs` to be 0 is a restriction. When the pool is closed by a
soft fork, the commitments appended from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward are to notes of zero value, and the rule on anchors ensures that no
transaction refers to a tree that includes them. So they do not matter to a
mechanism that uses the tree as of the block before that height. That tree is
fixed.

The root recorded in the chain history tree is then the only use that consensus
makes of the later states of the pool's note commitment tree. To compute it, a
node needs the tree's frontier, and nothing else about the note commitments
appended from that height onward. Wallets do not need to track those
commitments.

When the pool is closed in a Network Upgrade, no note commitments are appended.
The rule is still needed there, so that an Action cannot give value to an output
note that could never be spent.

Disallowing *Orchard/Ironwood-pool* Actions entirely would also be a
restriction, and would stop the tree from changing. However, that would freeze
the pool [^draft-freeze], not only close it to note creation.

## Rationale for the Orchard/Ironwood note commitment tree after closure

The later states of the tree are used by consensus only for the root recorded in
the chain history tree, as explained in [Rationale for the rule on Actions]. So
a Network Upgrade that closes the pool can stop appending note commitments at no
cost, and nodes then do not need to maintain the tree's frontier. A soft fork
cannot do so, because it cannot change how treestates are computed.

After a soft fork, the tree is left to grow. A later Network Upgrade that
stopped it would need to discard the commitments appended since closure, or to
keep them and so leave the tree different from the one that every anchor refers
to. Neither is worth specifying: when the pre-quantum Orchard protocol is turned
off, the note commitment trees for both Orchard and Ironwood are expected to be
discarded and replaced by rehashed trees of the notes created in each pool
before closure.

## Rationale for the rule on Sapling Outputs

The Sapling protocol has no flag corresponding to `enableOutputs`, and an Output
description does not reveal the value of its note. So the only restriction that
ensures no Sapling note of nonzero value is created is to disallow Output
descriptions.

## Rationale for not disallowing spends

Disallowing spends from a pool is not needed in order to close it to note
creation. Whether and when spending with the existing Sapling and Orchard
protocols should be disabled is a separate question, which depends on an
assessment of the availability of attacks and on what recovery mechanism is
available. The loss that forged spends can cause is bounded by each pool's
chain value pool balance. [^zip-0209]

## Rationale for the rule on anchors

This rule is what makes the notes created in the *Orchard/Ironwood pool* from
block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Orchard}/\textit{Ironwood})$
onward unspendable, and so it is as much a part of closing the pool as the rule
on `enableOutputs`.

When the pool is closed by a soft fork, a note commitment continues to be
appended to its note commitment tree for every Action, because a soft fork
cannot change that. Each is a commitment to a note of zero value, which is not
enough (see [Rationale for defining closure by what can be spent]). Restricting
anchors to treestates from before that height means that no transaction can
spend any of them.

It also means that a later mechanism can use, and if necessary rehash, the tree
only up to the point of closure. Restricting which anchors are valid is itself a
restriction, so it does not affect deployability as a soft fork.

When the pool is closed in a Network Upgrade, its note commitment tree does not
change from that height. Every anchor that is otherwise valid then already
satisfies the rule, as for Sapling anchors below.

An alternative would be to require the anchor to be exactly the root of the tree
as of the block before that height. That would conflict, in the blocks just
after closure, with wallets' usual policy of choosing an anchor a certain number
of blocks back from the chain tip. The rule given allows any anchor that was
valid before closure.

No corresponding rule is needed for Sapling anchors. The Sapling note commitment
tree does not change from block height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{Sapling})$ onward, so every
Sapling anchor that is valid then already refers to a tree from before that
height.


## Rationale for configuration and RPC names

The names follow those that `draft-alchemydc-emergency-shielded-pool-freeze`
[^draft-freeze] gives for freeze heights, so that operators configure and check
a closure in the way that they would a freeze. The key is not in that draft's
table of freeze heights, because closure is not a freeze: spending from a pool
that is closed to note creation remains possible.


# Deployment

This proposal is not currently scheduled for deployment. It is written so that
it can be deployed in either of two ways.

**As part of a Network Upgrade.**
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$, for each pool that
the upgrade closes, is the activation height of that upgrade on each network. If
it closes the *Orchard pool* or the *Ironwood pool*, that pool's note commitment
tree does not change from that height, as specified in [Consensus rules].

**As a soft fork.**
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$, for each pool
closed, is a block height announced for each network. The consensus branch ID
does not change. The rules that apply are added to the other consensus rules and
change none of them. So a block or transaction that is valid with them is also
valid without them, and a node that has not adopted the change continues to
follow the chain as long as a majority of hash power enforces the new rules.
Until then, such a node may accept blocks that enforcing nodes reject. Block
producers need to adopt the change by the announced height, and should stop
including the disallowed transactions somewhat before it.

In either case, a transaction created before the change that does not satisfy
the new rules, and has not been mined by the height from which they apply to it,
becomes invalid.

A soft-fork deployment is intended to use the restriction mechanism of
`draft-alchemydc-emergency-shielded-pool-freeze` [^draft-freeze], of which this
proposal is then a client ZIP.
[^draft-freeze-other-rules-deployed-by-this-mechanism] The restriction for each
pool, with restriction height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$, is defined in
[Configuration and RPC names]. The mechanism provides configured and built-in
heights, authenticated announcements, checks at startup, persistence across
Network Upgrades, and a way to retry a height that was not enforced.

That mechanism's rules about checkpoints matter here as they do for a freeze. A
full validator does not apply transaction rules to a block that it verifies
against a checkpoint. So a checkpoint at or above that height, in software that
does not yet enforce the rules of [Consensus rules], would let through blocks
that violate them. A release therefore does not include such a checkpoint until
closure has been enforced.

So that a soft-fork deployment is possible at short notice, full validators are
required to support these restrictions in advance, disabled by default and
enabled by configuring a height: see [Configuration and RPC names].


# Reference implementation

TBD.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.9.1 [NU7] or later](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^protocol-transactions]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 3.4: Transactions and Treestates](protocol/protocol.pdf#transactions)

[^protocol-txnconsensus]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 7.1.2: Transaction Consensus Rules](protocol/protocol.pdf#txnconsensus)

[^protocol-actions]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 3.7: Action Transfers and their Descriptions](protocol/protocol.pdf#actions)

[^protocol-notecommitmenttrees]: [Zcash Protocol Specification, Version 2026.9.1 [NU7]. Section 3.8: Note Commitment Trees](protocol/protocol.pdf#notecommitmenttrees)

[^pqzcash-sapling]: [Post-Quantum Zcash: The SaplingToIronwood Statement](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/sapling-recovery.html)

[^pqzcash-orchard]: [Post-Quantum Zcash: The OrchardToIronwood Statement](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/orchard-recovery.html)

[^pqzcash-closing]: [Post-Quantum Zcash: A sketch of the security argument for the ToIronwood statements. Section: What closing a pool has to mean](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/toironwood-security.html#what-closing-a-pool-has-to-mean)

[^zakura-sapling]: [Zakura, 26 November, 2026. “Riemann is solved. Zcash adapts.” (repost to the Zcash Community Forum)](https://forum.zcashcommunity.com/t/riemann-is-solved-zcash-adapts/59672)

[^draft-freeze]: [Draft ZIP: Emergency Freeze of Shielded Pools](https://github.com/zcash/zips/pull/1540)

[^draft-freeze-other-rules-deployed-by-this-mechanism]: [Draft ZIP: Emergency Freeze of Shielded Pools. Section: Other rules deployed by this mechanism](https://github.com/zcash/zips/pull/1540)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0209]: [ZIP 209: Prohibit Out-of-Range Chain Value Pool Balances](zip-0209.rst)

[^zip-0211]: [ZIP 211: Disabling Addition of New Value to the Sprout Chain Value Pool](zip-0211.rst)

[^zip-0219]: [ZIP 219: Disabling Addition of New Value to the Sapling Chain Value Pool](zip-0219.md)

[^zip-0221]: [ZIP 221: FlyClient - Consensus-Layer Changes](zip-0221.rst)

[^zip-0225]: [ZIP 225: Version 5 Transaction Format](zip-0225.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0233]: [ZIP 233: Network Sustainability Mechanism: Removing Funds From Circulation](zip-0233.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0257]: [ZIP 257: Deployment of the Orchard Temporary Vulnerability Mitigation and NU6.2 Network Upgrade](zip-0257.md)

[^zip-0258]: [ZIP 258: Deployment of the NU6.3 Network Upgrade](zip-0258.md)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0280]: [ZIP 280: Deployment of the NU8 Network Upgrade](zip-0280.md)

[^zip-0308]: [ZIP 308: Sprout to Sapling Migration](zip-0308.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0318]: [ZIP 318: Orchard to Ironwood Migration](zip-0318.md)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)
