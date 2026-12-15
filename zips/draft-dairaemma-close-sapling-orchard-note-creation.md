
    ZIP: XXX
    Title: Closing the Sapling and Orchard Pools to Note Creation
    Owners: Daira-Emma Hopwood <daira@jacaranda.org>
    Status: Draft
    Category: Consensus
    Created: 2026-12-15
    License: MIT
    Pull-Request: <https://github.com/zcash/zips/pull/1582>


# Terminology

The key words "MUST", "MUST NOT", and "MAY" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear in
all capitals.

The term "network upgrade" in this document is to be interpreted as described
in ZIP 200. [^zip-0200]

The character § is used when referring to sections of the Zcash Protocol
Specification. [^protocol]

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]

Following the convention of ZIP 229 [^zip-0229], *Sapling pool*, *Orchard pool*,
and *Ironwood pool* refer to chain value pools, as distinct from the protocols
that operate on them. [^zip-0258]

NU8 refers to the network upgrade specified in ZIP 280. [^zip-0280]

A pool is "closed to note creation" from a given block height if no note of
nonzero value is created in that pool by any block at or after that height.


# Abstract

This proposal defines a consensus change that closes the *Sapling pool* and the
*Orchard pool* to note creation. From a given block height, no transaction may
contain a Sapling Output description, and every *Orchard-pool* Action must have
outputs disabled, so that the note it creates has zero value.

As a result, every note of nonzero value in either pool has its note commitment
in that pool's note commitment tree as of the block before that height. An
Orchard anchor is also required to refer to the tree as it was before that
height, so that nothing appended to the tree afterward affects any later
transaction. Spending from both pools remains possible.

The change only restricts which transactions are valid. It can therefore be
deployed either as part of a network upgrade, or as a soft fork. It is assumed
to be deployed after NU8, at which the *Sapling pool* is closed to deposits by
ZIP 219. [^zip-0219]


# Motivation

<!-- Outline only, to be refined. -->

- The Sapling and Orchard shielded protocols rely on cryptography that is not
  secure against an adversary that can compute discrete logarithms. A flaw in
  their proof systems or circuits would have a similar effect.
- A pool's note commitment tree is the record of who holds funds in that pool.
  It can be relied on only for notes that were created while the protocol was
  secure.
- A later recovery mechanism, such as one building on the approach of
  ZIP 2005 [^zip-2005], has to treat that record as authoritative.
- Closing a pool to note creation before an attack is practical fixes the
  record: the tree as of the closure height holds every note of nonzero value,
  and nothing added afterward counts.
- A fixed tree also makes a recovery mechanism simpler and cheaper than one that
  has to follow a growing tree.
- It may be necessary to act at short notice. A network upgrade can take
  significant time to prepare; a pure restriction of the consensus rules can be
  enforced sooner.
- The change affects migration out of both pools, so the earlier it is
  announced, the more funds can be migrated before it takes effect.


# Privacy Implications

After this change, a transaction that spends notes from the *Sapling pool* or
the *Orchard pool* cannot create change in that pool. Its balancing value for
the pool is then the total value of the notes it spends there, and is public.
If it spends a single note, it reveals that note's value.

Holders who move funds out of either pool after the change, and especially many
holders doing so in a short period, may be easier to identify from the amounts
and timing of their transactions. Similar considerations were discussed for
migration from Sprout to Sapling in ZIP 308 [^zip-0308], and are addressed for
these pools by ZIP 318 [^zip-0318]; see [Effect on migration].

Holders who prepare or move their funds before this change takes effect can
still use change outputs when doing so.

The change reveals nothing about notes that remain in either pool.


# Requirements

- From the block height at which this proposal takes effect, no note of nonzero
  value is created in the *Sapling pool* or the *Orchard pool*.
- Every block that is valid after the change would also have been valid before
  it, so that the change can be deployed as a soft fork.
- The rules that close the pools do not alter the encoding of transactions or
  blocks, any signature hash, or how treestates are computed.
- No transaction from that height depends on the state of either pool's note
  commitment tree after the block before that height.
- Funds in either pool can still be spent.


# Non-requirements

- This proposal does not prevent spending from either the *Sapling pool* or the
  *Orchard pool*.
- This proposal does not by itself define a mechanism by which funds in either
  pool can be recovered once the protocols that spend them are no longer secure.
- This proposal does not affect the *Ironwood pool* or the transparent protocol.


# Specification

This proposal assumes that NU8 has activated, so that the rules of ZIP 219
[^zip-0219] are in force: no value can enter the *Sapling pool*, and coinbase
transactions contain no Sapling Output descriptions.

Let $\mathsf{NoteCreationClosureHeight}$ be the block height from which this
proposal takes effect on a given network, as determined by its [Deployment].
It MUST be greater than or equal to the NU8 activation height on that network.

Below, "from *Sapling* and *Orchard* closure onward" refers to blocks of height
greater than or equal to $\mathsf{NoteCreationClosureHeight}$, and to the
transactions in them.

## Consensus rules

The following rules apply from *Sapling* and *Orchard* closure onward to every
transaction, of every transaction version that is otherwise valid:

- A transaction MUST NOT contain any Sapling Output descriptions.
- If a transaction contains any *Orchard-pool* Action descriptions, the
  `enableOutputs` flag that applies to them MUST be 0.
- If a transaction contains any *Orchard-pool* Action descriptions, the anchor
  that applies to them MUST refer to the final *Orchard-pool* treestate of a
  block of height less than $\mathsf{NoteCreationClosureHeight}$.

In version 5 [^zip-0225] and version 6 [^zip-0229] transactions, these rules are
equivalent to requiring that `nOutputsSapling` is 0, and that if
`nActionsOrchard` is nonzero then the `enableOutputs` bit of `flagsOrchard`
is 0 and the third rule applies to `anchorOrchard`.

In version 7 transactions [^zip-0248], they are equivalent to requiring that
the Sapling bundle, if present, has no Output descriptions, and that the
`enableOutputs` flag of any bundle of *Orchard-pool* Action descriptions is 0
and the third rule applies to that bundle's anchor.

The third rule restricts the existing rule that an Orchard anchor refers to some
earlier block's final *Orchard-pool* treestate. [^protocol-actions]

No other consensus rule is changed by these rules. The encodings of
transactions and blocks, the signature hashes, and the computation of
treestates [^protocol-transactions] are unchanged. This proposal does not by
itself change the consensus branch ID.

## Freezing the Orchard note commitment tree

The rules above leave the Orchard note commitment tree growing, because a soft
fork cannot change how treestates are computed. A network upgrade can. This
section specifies an additional change that a network upgrade MAY make, either
together with the rules above or after them. It is not a restriction, and MUST
NOT be deployed as a soft fork.

Let $\mathsf{OrchardTreeFreezeHeight}$ be the activation height of that network
upgrade. It MUST be greater than or equal to
$\mathsf{NoteCreationClosureHeight}$.

From $\mathsf{OrchardTreeFreezeHeight}$ onward, the note commitments of
*Orchard-pool* Action descriptions are not appended to the Orchard note
commitment tree. The Orchard note commitment tree of every treestate from that
height onward is that of the final treestate of the block at height
$\mathsf{NoteCreationClosureHeight} - 1$.

If $\mathsf{OrchardTreeFreezeHeight}$ is greater than
$\mathsf{NoteCreationClosureHeight}$, this discards the note commitments that
were appended between the two heights, and the root recorded for the *Orchard
pool* in the chain history tree [^zip-0221] returns to its value at closure. If
the two heights are equal, no such commitments exist.

No transaction is affected by this change. By the rule on anchors, no
transaction from $\mathsf{NoteCreationClosureHeight}$ onward refers to a
treestate that includes a discarded commitment.

## Changes to the Zcash Protocol Specification

The changes below are to the specification as updated for NU8. [^protocol]

### § 3.4 ‘Transactions and Treestates’

Add a note: from *Sapling* and *Orchard* closure onward, the Sapling note commitment
tree of every output treestate is that of the final treestate of the block at
height $\mathsf{NoteCreationClosureHeight} - 1$. The Orchard note commitment
tree continues to have one note commitment appended for each *Orchard-pool*
Action description. Each of those commitments is to a note that the Action statement
constrains to have zero value. No anchor used from *Sapling* and *Orchard*
closure onward refers to a treestate that includes any of them.

### § 3.6 ‘Spend Transfers, Output Transfers, and their Descriptions’

State that from *Sapling* and *Orchard* closure onward a transaction cannot contain
Output descriptions, so that no Output transfer can be performed. Spend
transfers are unaffected.

### § 3.7 ‘Action Transfers and their Descriptions’

State that from *Sapling* and *Orchard* closure onward every Action transfer in
the *Orchard pool* has `enableOutputs` set to 0, so that its output note has zero
value. Action transfers in the *Ironwood pool* are unaffected.

Add the third rule of [Consensus rules] to the consensus rules of this section,
after the existing rule on the `anchorOrchard` field. [^protocol-actions]

### § 3.8 ‘Note Commitment Trees’

Add a note that from *Sapling* and *Orchard* closure onward the Sapling note
commitment tree does not change, and the Orchard note commitment tree changes
only by the addition of commitments to notes of zero value.
[^protocol-notecommitmenttrees]

### § 4.7.2 ‘Sending Notes (Sapling)’ and § 4.8.2 ‘Dummy Notes (Sapling)’

State that these procedures cannot be used from *Sapling* and *Orchard* closure
onward, because they produce Output descriptions.

### § 4.7.3 ‘Sending Notes (Orchard)’ and § 4.8.3 ‘Dummy Notes (Orchard)’

State that from *Sapling* and *Orchard* closure onward, notes can be sent only in
the *Ironwood pool*. In the *Orchard pool* every Action's output note is a dummy
note.

### § 7.1.2 ‘Transaction Consensus Rules’

Add the first two rules given in [Consensus rules] above, each marked as
applying from *Sapling* and *Orchard* closure onward. [^protocol-txnconsensus]

Add the following non-normative notes:

- The Action statement requires that the output note of an Action has zero value
  unless `enableOutputs` is 1. So from *Sapling* and *Orchard* closure onward every
  *Orchard-pool* Action's output note has zero value.
- An existing rule requires at least one of `enableSpends` and `enableOutputs`
  to be 1 when there are *Orchard-pool* Actions. So from *Sapling* and *Orchard*
  closure onward a transaction with *Orchard-pool* Actions has `enableSpends`
  set to 1 for them.
- A version 6 or version 7 transaction must satisfy at least one of a list of
  output-side conditions, as modified by ZIP 248 [^zip-0248]. From *Sapling*
  and *Orchard* closure onward, two of them cannot be satisfied:
  `nOutputsSapling > 0`, and `nActionsOrchard > 0` with
  `enableOutputsOrchard = 1`. So such a transaction satisfies at least one of
  the others:
    - `tx_out_count > 0` or `pq_out_count > 0`; that is, it has a legacy
      transparent output or a PQ output [^zip-0273];
    - `nActionsIronwood > 0` and `enableOutputsIronwood = 1`;
    - `zip233_amount > 0`, as defined in ZIP 233 [^zip-0233].
- A version 5 transaction has neither PQ outputs nor an Ironwood component, so
  from *Sapling* and *Orchard* closure onward it has at least one legacy
  transparent output.
- From *Sapling* and *Orchard* closure onward, the existing rules that the Sapling
  and Orchard balancing values are nonnegative hold for every transaction that
  satisfies the rules above, since such a transaction cannot add value to either
  pool.

## Effect on other ZIPs

- ZIP 219 [^zip-0219]: its note that Sapling Output descriptions remain valid in
  non-coinbase transactions holds only before *Sapling* and *Orchard* closure. Its
  requirement that wallets not create Sapling outputs in transactions with
  inputs from outside the *Sapling pool* is subsumed from *Sapling* and *Orchard*
  closure onward.
- ZIP 225 [^zip-0225], ZIP 229 [^zip-0229], and ZIP 248 [^zip-0248]: the
  transaction formats are unchanged.
- ZIP 316 [^zip-0316]: a Unified Address or other payment request that can only
  be satisfied by creating a Sapling or *Orchard-pool* note cannot be paid from
  *Sapling* and *Orchard* closure onward.
- ZIP 318 [^zip-0318]: see [Effect on migration].

## Effect on migration

ZIP 318 [^zip-0318] specifies migration from the *Orchard pool* to the *Ironwood
pool*, and ZIP 219 [^zip-0219] extends it to the *Sapling pool*. Funds can still
be moved out of either pool from *Sapling* and *Orchard* closure onward. The
procedure is affected in the same way for both:

- Note preparation within the source pool is not possible from *Sapling* and
  *Orchard* closure onward, because it creates notes of nonzero value in that
  pool. Notes that have not been prepared by
  $\mathsf{NoteCreationClosureHeight}$ can only be migrated at their existing
  values.
- A migration transaction cannot produce change in the source pool. The
  canonical migration transaction still has exactly one spend from the source
  pool. For the *Orchard pool*, its two Actions both have dummy output notes.
  For the *Sapling pool*, it has no Output descriptions, and the padding that
  hides whether a change output is present is neither needed nor possible.
- A pre-signed migration transaction that does not satisfy the rules above, and
  has not been mined by $\mathsf{NoteCreationClosureHeight}$, becomes invalid.
  For the *Orchard pool* this includes every transaction signed with
  `enableOutputs` set to 1, whether or not it has change, because the flags are
  covered by the signature hash. Such transactions need to be re-created.

- A migration transaction from the *Orchard pool* needs an anchor from before
  $\mathsf{NoteCreationClosureHeight}$. The anchor-height buckets of ZIP 318
  whose boundary is at or after that height cannot be used for it. Every note
  of nonzero value is in the tree as of the block before that height, so the
  root of that tree can serve every such transaction.

Each migration transaction moves the whole value of the note it spends, less
the fee, and reveals that value; see [Privacy Implications].


# Rationale

## Rationale for the rule on *Orchard-pool* Actions

Every Action description contains a note commitment, which consensus appends to
the note commitment tree whatever the Action's flags. So it is not possible to
allow spends from the *Orchard pool* and also stop its tree from changing,
without changing how treestates are computed.

Such a change would be observable. The root of the Orchard note commitment tree
as of each block is recorded in that block's node of the chain history tree
[^zip-0221], which the block header commits to. Nodes that had not adopted the
change would compute a different root, and would reject the blocks. So it could
not be deployed as a soft fork.

Requiring `enableOutputs` to be 0 is a restriction. The commitments appended
from *Sapling* and *Orchard* closure onward are to notes of zero value, and the
rule on anchors ensures that no transaction refers to a tree that includes them.
So they do not matter to a mechanism that uses the tree as of the block before
$\mathsf{NoteCreationClosureHeight}$. That tree is fixed.

The root recorded in the chain history tree is then the only use that consensus
makes of the later states of the Orchard note commitment tree. To compute it, a
node needs the tree's frontier, and nothing else about the note commitments
appended from *Sapling* and *Orchard* closure onward. Wallets do not need to
track those commitments.

This is also why the tree can later be frozen at no cost; see
[Rationale for freezing the Orchard note commitment tree].

Disallowing *Orchard-pool* Actions entirely would also be a restriction, and
would stop the tree from changing. It was rejected because it would prevent
funds from leaving the *Orchard pool*.

## Rationale for freezing the Orchard note commitment tree

With the rule on anchors in force, nothing in a transaction can distinguish an
Orchard note commitment tree that keeps growing from one that stopped at
closure. Only the root recorded in the chain history tree differs. A network
upgrade is able to change how that root is computed, so it can stop appending
note commitments and fix the recorded root at its value at closure, and no
transaction would be able to tell.

If this proposal is deployed in a network upgrade, that can be done at once, by
setting the two heights equal. The *Orchard pool* is then treated just as the
*Sapling pool* is: its note commitment tree does not change from closure
onward, and the rule on anchors follows from the existing rule that an anchor
refers to an earlier block's final treestate.

If this proposal is deployed as a soft fork, the same can be done at the next
network upgrade. Nodes then no longer need to maintain the frontier of the
Orchard note commitment tree.

The freeze is specified as optional because the rules that close the pools do
not depend on it, and so that deploying those rules as a soft fork does not wait
for it.

## Rationale for the rule on Sapling Outputs

The Sapling protocol has no flag corresponding to `enableOutputs`, and an Output
description does not reveal the value of its note. So the only restriction that
ensures no Sapling note of nonzero value is created is to disallow Output
descriptions.

## Rationale for not disallowing spends

Disallowing spends is not needed in order to close either pool to note
creation. Whether and when spending with the existing
Sapling and Orchard protocols should be disabled is a separate question, which
depends on how far an attack has progressed and on what recovery mechanism is
available. The loss that forged spends can cause is bounded by each pool's chain
value pool balance. [^zip-0209]

## Rationale for the rule on Orchard anchors

The requirement that this change be deployable as a soft fork is the reason
that note commitments continue to be appended to the Orchard note commitment
tree. It is nevertheless desirable for a later mechanism to be able to use, and
if necessary rehash, the tree only up to the point of closure. Restricting
anchors to treestates from before $\mathsf{NoteCreationClosureHeight}$ makes
the later changes to the tree irrelevant: no transaction can refer to them.
Restricting which anchors are valid is itself a restriction, so it does not
affect deployability as a soft fork.

The notes appended from *Sapling* and *Orchard* closure onward cannot then be
spent. They have zero value, so nothing is lost.

An alternative would be to require the anchor to be exactly the root of the tree
as of the block before $\mathsf{NoteCreationClosureHeight}$. That would
conflict, in the blocks just after closure, with wallets' usual policy of
choosing an anchor a certain number of blocks back from the chain tip. The rule
given allows any anchor that was valid before closure.

No corresponding rule is needed for Sapling anchors. The Sapling note commitment
tree does not change from *Sapling* and *Orchard* closure onward, so every
Sapling anchor that is valid then already refers to a tree from before
$\mathsf{NoteCreationClosureHeight}$.


# Deployment

This proposal is not currently scheduled for deployment. It is written so that
it can be deployed in either of two ways.

**As part of a network upgrade.** $\mathsf{NoteCreationClosureHeight}$ is the
activation height of that upgrade on each network. The upgrade can also freeze
the Orchard note commitment tree from the same height, as specified in
[Freezing the Orchard note commitment tree].

**As a soft fork.** $\mathsf{NoteCreationClosureHeight}$ is a block height
announced for each network. The consensus branch ID does not change. A block or
transaction that satisfies the new rules also satisfies the previous ones, so a
node that has not adopted the change continues to follow the chain as long as a
majority of hash power enforces the new rules. Until then, such a node may
accept blocks that enforcing nodes reject. Block producers need to adopt the
change by the announced height, and should stop including the disallowed
transactions somewhat before it. A later network upgrade can freeze the Orchard
note commitment tree.

In either case, a transaction created before the change that does not satisfy
the new rules, and has not been mined by $\mathsf{NoteCreationClosureHeight}$,
becomes invalid.

So that a soft-fork deployment is possible at short notice, it would be useful
for node implementations to support these rules in advance, disabled by default
and enabled by setting the height.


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

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0209]: [ZIP 209: Prohibit Out-of-Range Chain Value Pool Balances](zip-0209.rst)

[^zip-0219]: [ZIP 219: Disabling Addition of New Value to the Sapling Chain Value Pool](zip-0219.md)

[^zip-0221]: [ZIP 221: FlyClient - Consensus-Layer Changes](zip-0221.rst)

[^zip-0225]: [ZIP 225: Version 5 Transaction Format](zip-0225.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0233]: [ZIP 233: Network Sustainability Mechanism: Removing Funds From Circulation](zip-0233.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0258]: [ZIP 258: Deployment of the NU6.3 Network Upgrade](zip-0258.md)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0280]: [ZIP 280: Deployment of the NU8 Network Upgrade](zip-0280.md)

[^zip-0308]: [ZIP 308: Sprout to Sapling Migration](zip-0308.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0318]: [ZIP 318: Orchard to Ironwood Migration](zip-0318.md)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)
