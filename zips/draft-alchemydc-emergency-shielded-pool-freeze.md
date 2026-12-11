
    ZIP: Unassigned
    Title: Emergency Freeze of Shielded Pools
    Owners: DC <dc@zfnd.org>
            {Zakura owner} <{email}>
    Status: Draft
    Category: Consensus / Wallet
    Created: 2026-12-10
    License: MIT
    Discussions-To: <https://github.com/zcash/zips/issues/1539>
    Pull-Request: <https://github.com/zcash/zips/pull/1540>


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", and "MAY" in this
document are to be interpreted as described in BCP 14 [^BCP14] when, and only
when, they appear in all capitals.

The term "network upgrade" in this document is to be interpreted as described
in ZIP 200. [^zip-0200]

The character § is used when referring to sections of the Zcash Protocol
Specification. [^protocol]

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]

The term "full validator" is to be interpreted as described in § 3.3 ‘The
Block Chain’. [^protocol-blockchain]

Following the convention of ZIP 229 [^zip-0229], *Sapling pool*, *Orchard
pool* and *Ironwood pool* refer to chain value pools, as distinct from the
protocols that operate on them.

The terms below are to be interpreted as follows:

Freezable pool

: One of the *Sapling pool*, the *Orchard pool*, and the *Ironwood pool*.

Freeze height

: For a freezable pool $P$ and a network, the consensus parameter
  FREEZE_HEIGHT($P$) defined in [Freeze parameters].

Frozen pool

: A freezable pool $P$ at a block height greater than or equal to
  FREEZE_HEIGHT($P$).

Freeze announcement

: A publication, as specified in [Freeze announcements], that assigns one or
  more freeze heights.

Effective freeze height

: A full validator's local value for a freeze height, as specified in
  [Effective freeze heights].

Enforced freeze

: A freeze of $P$ is enforced when the chain with the most work, among chains
  that are valid under the consensus rules without this ZIP, contains no block
  that violates [Consensus rules for a frozen pool] for $P$ at heights from
  FREEZE_HEIGHT($P$) to FREEZE_HEIGHT($P$) + FREEZE_CONFIRMATION_DEPTH.


# Abstract

This proposal defines a soft fork, held in reserve, that freezes one or more
shielded pools. From a pool's freeze height onward, no transaction may spend
from, send to, or otherwise move value in that pool; spends, outputs and
coinbase outputs are all prohibited. The pool's chain value pool balance, note
commitment tree and nullifier set stay as they were.

Every freeze height is undefined in this ZIP, so it changes nothing on any
network. If a freeze is needed, a freeze announcement assigns the height.
Operators can adopt it by configuration without installing new software, and
later software releases include it. A freeze persists across network upgrades
until a network upgrade explicitly ends it.

The mechanism is intended for use only if attacks that compute discrete
logarithms on the elliptic curves used by the Zcash shielded protocols become
imminent. Such an attack allows arbitrary inflation or theft in every shielded
pool. While a pool is frozen, its holders cannot use their funds.
*Ironwood pool* notes are designed to be recoverable if a future network
upgrade deploys the Recovery Protocol outlined in ZIP 2005. [^zip-2005] Funds
in a frozen *Sapling pool* or *Orchard pool* can only be used again if a network
upgrade re-enables that pool's protocol, which may never be safe. Shielded
transactions are only possible in pools that are not frozen, which reduces the
privacy available to users for the duration of a freeze.


# Motivation

The Zcash shielded protocols depend on the hardness of finding discrete
logarithms on their curves: Jubjub and BLS12-381 for the Sapling protocol, and
Pallas and Vesta for the Orchard protocol used by the *Orchard pool* and the
*Ironwood pool*. As ZIP 2005 explains, an adversary able to compute a single
discrete logarithm on one of these curves could cause arbitrary inflation or
steal users' funds in the affected pools. [^zip-2005]

Restricting deposits does not prevent this. ZIP 2006 [^zip-2006] already makes
the *Orchard pool* withdraw-only, and ZIP 219 [^zip-0219], if deployed in NU8 as
proposed, will do the same for the *Sapling pool*. An adversary who can forge
proofs or binding signatures can still withdraw value that was never deposited,
until the pool's chain value pool balance reaches zero under ZIP 209.
[^zip-0209] The only protection is to stop the pool's protocol from being used
at all.

Node policy does not bind miners. Zebra 7.3.0 and Zakura added a
`reject_shielded_pools` setting, which stops a node from relaying or mining
transactions of the listed pools. [^zebra-12756] [^zakura-2876] A block that
contains such a transaction is still valid. An adversary therefore needs only
one miner that does not use the setting, or enough hashrate to mine one block
themselves.

There is a precedent. In June 2026, a soundness bug in the Orchard Action
circuit was mitigated by a soft fork that prohibited Orchard Actions from a
fixed height, until NU6.2 deployed a corrected circuit. [^zip-0257] That soft
fork was written and released under time pressure. Its first Mainnet height had
to be re-attempted 60 blocks later, because some mining pools had not upgraded
in time. It covered one pool only.

This proposal prepares the same kind of soft fork in advance. It covers every
freezable pool, keeps a freeze in effect across network upgrades, lets
operators adopt a freeze without waiting for and installing new software, and
says what to do if a freeze fails.


# Privacy Implications

While a pool is frozen, users cannot make shielded transactions in it. If every
freezable pool is frozen, no shielded transactions are possible, and users who
transact at all do so transparently.

A freeze announcement that leaves time before the freeze height can cause many
users to move funds out of a pool at about the same time. Movements made under
time pressure, and by users who do not normally move funds, are easier to link
to each other and to their owners. The wallet migration procedures of
ZIP 318 [^zip-0318] were designed for gradual movement and give weaker
protection when compressed into a short period.

When no shielded pool can receive coinbase value (see
[Coinbase and funding streams]), miners and funding stream recipients cannot
spend their rewards at all until a network upgrade. If that upgrade relaxes the
coinbase shielding requirement, their spending becomes transparent.

This proposal introduces no new data on the block chain.


# Requirements

* A freeze is binding: once the miners producing a majority of the hashrate
  enforce it, no block that violates it becomes part of the best chain.
* Each freezable pool can be frozen independently, and at its own height.
* The mechanism is dormant by default: with no freeze height assigned, it
  changes no behaviour on any network.
* Operators can adopt a freeze without a new software release, and only from an
  authenticated freeze announcement. Later releases include the freeze height.
* Full validators that do not adopt a freeze continue to follow the chain of
  the majority that enforces it. That is, a freeze is a soft fork.
* All full-validator implementations enforce exactly the same rule.
* A freeze that the majority of hashrate does not enforce can be retried.
* A freeze that has been enforced can be ended only by a network upgrade.


# Non-requirements

* This proposal does not decide whether, when, or by whom a freeze is called.
* It does not define how frozen funds are recovered or re-enabled. ZIP 2005
  outlines a Recovery Protocol for the *Ironwood pool*.
* It does not protect transparent funds. Those are protected separately by the
  post-quantum transparent protocol of ZIP 273 [^zip-0273], which uses the
  Bonsai hash-based signature scheme of ZIP 274 [^zip-0274]; both are proposed
  for NU8 [^zip-0280]. Funds in post-quantum transparent outputs do not depend
  on discrete logarithms. Funds in legacy transparent outputs are still spent
  with ECDSA signatures over secp256k1, and an adversary who can compute
  discrete logarithms on secp256k1 can steal those whose public keys have been
  revealed.
* It does not change the coinbase shielding requirement (see
  [Coinbase and funding streams]).


# Specification

## Freeze parameters

For each network and each freezable pool $P$, FREEZE_HEIGHT($P$) is a consensus
parameter whose value is either $\bot$ or a positive block height. This ZIP sets
every FREEZE_HEIGHT($P$) on every network to $\bot$. A value other than $\bot$
is assigned only by a freeze announcement, and is recorded in a deployment ZIP.

FREEZE_CONFIRMATION_DEPTH is $1000$ blocks.

## Consensus rules for a frozen pool

The following consensus rules apply, for each freezable pool $P$ whose
FREEZE_HEIGHT($P$) is not $\bot$, to every transaction in a block at a height
greater than or equal to FREEZE_HEIGHT($P$), regardless of the transaction's
version, and including coinbase transactions:

* If $P$ is the *Sapling pool*: $\mathtt{nSpendsSapling}$ MUST be $0$ and
  $\mathtt{nOutputsSapling}$ MUST be $0$.

* If $P$ is the *Orchard pool*: $\mathtt{nActionsOrchard}$ MUST be $0$.

* If $P$ is the *Ironwood pool*: $\mathtt{nActionsIronwood}$ MUST be $0$.

* If ZIP 248 [^zip-0248] is deployed: in a version 7 transaction,
  `mValuePoolDeltas`, `mEffectBundles` and `mAuthBundles` MUST NOT contain an
  entry whose `bundleType` is that of $P$ (`SaplingBundleId`, `OrchardBundleId`
  or `IronwoodBundleId` respectively), for any `bundleVariant`.

The counts are those defined for each transaction version in § 7.1
‘Transaction Encoding and Consensus’ [^protocol-txnencoding], in ZIP 229
[^zip-0229] for version 6, and in ZIP 248 for version 7. They are zero when the
corresponding fields or bundle are absent.

These rules do not change the consensus branch ID, the transaction format, the
minimum network protocol version, or any other consensus rule.

Non-normative notes:

* No rule is given for the *Sprout pool*: it is already unusable, because
  version 4 transactions, the only ones able to contain JoinSplit descriptions,
  are invalid from NU7. [^zip-2003]
* When these counts are zero, the transaction's balancing value for $P$
  ($\mathsf{v}^{\textit{SaplingPoolBalance}}$,
  $\mathsf{v}^{\textit{OrchardPoolBalance}}$ or
  $\mathsf{v}^{\textit{IronwoodPoolBalance}}$) is also zero under the existing
  rules of each transaction version. [^protocol-saplingbalance]
  [^protocol-orchardbalance]
* A block that satisfies these rules is valid under the rules without them.
  Full validators that do not adopt a freeze therefore accept the chain of
  full validators that do.
* The rules imply the value rules of ZIP 2006 for the *Orchard pool* and of
  ZIP 219 for the *Sapling pool*. From FREEZE_HEIGHT($P$), the chain value pool
  balance of $P$ [^protocol-chainvaluepoolbalances], its note commitment tree,
  and its nullifier set remain constant, so ZIP 209 [^zip-0209] continues to
  hold trivially.

<details>
<summary>

### Rationale for the consensus rules
</summary>

Requiring the counts to be zero is enough for every bundle variant that exists
today: a version 5 or 6 transaction cannot encode an empty bundle, and in a
version 7 transaction an empty bundle of variant 0 must be omitted and a value
pool delta of variant 0 needs a corresponding bundle. [^zip-0229] [^zip-0248]
ZIP 248 defines the logical counts only for variant 0, so the version 7 rule
covers any later variant of the same bundle type.

Coinbase transactions are covered by the same rule, so that a coinbase
transaction cannot create notes in a frozen pool.
</details>

## Changes to the Protocol Specification

When a deployment ZIP first assigns a freeze height on any network, add the
following to the list of rules in § 7.1.2 ‘Transaction Consensus Rules’
[^protocol-txnconsensus], with no network upgrade qualifier:

> Let FREEZE_HEIGHT be as defined in ZIP NNN. For each of the *Sapling pool*,
> *Orchard pool* and *Ironwood pool* for which FREEZE_HEIGHT is defined on a
> network, at block heights greater than or equal to it:
>
> * for the *Sapling pool*, $\mathtt{nSpendsSapling}$ and
>   $\mathtt{nOutputsSapling}$ MUST be $0$;
> * for the *Orchard pool*, $\mathtt{nActionsOrchard}$ MUST be $0$;
> * for the *Ironwood pool*, $\mathtt{nActionsIronwood}$ MUST be $0$;
> * in a version 7 transaction, no entry of `mValuePoolDeltas`,
>   `mEffectBundles` or `mAuthBundles` has the `bundleType` of a pool for which
>   this rule applies.

Until then, the specification is unchanged.

## Persistence across network upgrades

The rules in [Consensus rules for a frozen pool] apply at every block height
greater than or equal to FREEZE_HEIGHT($P$). The activation of a network
upgrade does not end or suspend them. A freeze of $P$ ends only at the
activation height of a network upgrade whose deployment ZIP names $P$ and
states that its freeze ends.

The deployment ZIP of every network upgrade specified while any freeze height
is assigned, or a freeze announcement is outstanding, MUST state for each frozen
pool whether its freeze continues. A ZIP that defines a new transaction version,
or a new variant of a freezable pool's bundle type, MUST define how the rules
in [Consensus rules for a frozen pool] apply to it.

Implementations MUST test that the rules still apply at a height after a later
network upgrade activates.

<details>
<summary>

### Rationale for persistence across network upgrades
</summary>

The specification of the ZIP 257 mitigation applies "until the activation of
NU6.2", because NU6.2 was the planned upgrade that re-enabled Orchard. The
emergency releases had no such bound; it was added with the releases that
supported NU6.2. [^zip-0257] A freeze under this proposal has no such upgrade
when it is called, and a network upgrade scheduled for other reasons, such as
NU8, must not end it by accident.

A Recovery Protocol that reuses `IronwoodBundleId` will need its network
upgrade to amend the version 7 rule.
</details>

## Effective freeze heights

A full validator applies [Consensus rules for a frozen pool] with
FREEZE_HEIGHT($P$) replaced by its effective freeze height for $P$, which it
determines at startup for the network it follows:

* If its software release has a built-in freeze height for $P$, the effective
  freeze height is the built-in freeze height.
* Otherwise, if the operator configured a freeze height for $P$, the effective
  freeze height is the configured freeze height.
* Otherwise, the effective freeze height is $\bot$.

A full validator MUST allow its operator to configure a freeze height for each
freezable pool, on Mainnet and on Testnet. A change of configuration takes
effect when the full validator next starts.

If the operator configures a freeze height for $P$ that differs from a built-in
freeze height for $P$, the full validator MUST refuse to start. A configured
freeze height equal to the built-in freeze height is permitted. A release
published after a freeze height has been moved or withdrawn (see
[Freeze announcements]) SHOULD also refuse to start with that superseded height
configured.

A software release MUST NOT include a built-in freeze height until the freeze
it assigns has been enforced. A software release MUST NOT include a checkpoint
at or above an announced freeze height until that freeze has been enforced.

<details>
<summary>

### Rationale for effective freeze heights
</summary>

Configured freeze heights let a freeze take effect without the time needed to
build, publish and install a release. Built-in freeze heights make the freeze
independent of configuration once it has happened, so that nodes installed
later, and operators who never configured it, enforce it too.

A built-in freeze height cannot be changed by configuration, so a release only
includes one after the freeze has been enforced. This avoids fixing a height
that a later freeze announcement moves or replaces. Refusing to start on a
conflict stops an outdated or mistaken configuration from silently applying a
different rule from the rest of the network. Full validators do not apply
transaction rules to blocks verified against checkpoints, so checkpoints wait
for the freeze to be enforced too.
</details>

## Requirements for full validators

### Mempool and block templates

A full validator MUST NOT include, in a block template for a height greater
than or equal to its effective freeze height for $P$, a transaction that
violates [Consensus rules for a frozen pool]. Because the rules depend on the
height, a full validator SHOULD re-verify the transactions in its mempool when
the next block height reaches an effective freeze height, as it does when the
next block height reaches a network upgrade activation height.

A block template for such a height MUST NOT have a coinbase transaction that
pays into $P$. If the miner address has no receiver outside the frozen pools
that a coinbase transaction can pay, block template software MUST NOT create a
block template for that address. It SHOULD warn at startup when an effective
freeze height would leave the configured miner address without such a
receiver.

Adopting a freeze does not by itself change mempool policy before the
effective freeze height. Whether a full validator refuses a freezable pool's
transactions before then is a matter of node policy, such as Zebra's and
Zakura's `reject_shielded_pools` setting.

### Peer handling

Full validators that do not adopt a freeze will relay transactions, and may
relay blocks, that violate it. A full validator SHOULD NOT treat a peer as
misbehaving because it relayed a transaction or block whose only fault is a
violation of [Consensus rules for a frozen pool]. It MUST still reject such a
block.

### Startup checks

When a full validator starts with an effective freeze height for $P$ that is
less than or equal to the height of its best chain tip, it MUST check whether
any block in its best chain at or above that height violates
[Consensus rules for a frozen pool]. It MAY instead record the effective freeze
heights under which its stored chain was validated, and check only when they
change. If it finds a violating block, it MUST NOT extend that chain, and SHOULD
refuse to start and report the first violating block.

A full validator cannot reorganise away from a violating block that is deeper
than its own reorganisation limit. Its operator then needs to synchronize the
chain again from a height before the violating block. If the freeze was not
enforced, see [Failed freezes].

<details>
<summary>

### Rationale for startup checks
</summary>

An operator might configure a freeze height after it has been reached, for
example after the node was offline. Without this check, the node would keep
following a chain that already violates the freeze while appearing to enforce
it.
</details>

### Reporting

A full validator SHOULD report, through its RPC interface, its effective freeze
height for each freezable pool, and whether each is built-in or configured, so
that operators and mining pools can confirm their own configuration.

## Freeze announcements

A freeze is called by a freeze announcement, which assigns FREEZE_HEIGHT($P$)
for one or more freezable pools on one network. This proposal does not specify
who decides to publish one.

A freeze announcement MUST state:

* the network, and the freezable pools and freeze heights it assigns;
* the full-validator software releases that support configured freeze heights;
* whether the freeze leaves coinbase outputs unspendable (see
  [Coinbase and funding streams]).

A freeze announcement SHOULD also state:

* whether the time before the freeze height is intended as a period in which
  users can move funds out of the pools concerned, and the mempool policy that
  operators are asked to apply until then;
* the network upgrade planned to make coinbase outputs spendable again, if the
  freeze leaves them unspendable;
* the end-of-support halt heights of supported full-validator releases, if any
  fall before FREEZE_HEIGHT($P$) + FREEZE_CONFIRMATION_DEPTH.

A freeze announcement MUST NOT assign a freeze height for $P$ at which an active
funding stream recipient is paid by an output in $P$. Such a freeze would make
every coinbase transaction invalid. [^zip-0207]

Operators SHOULD NOT configure a freeze height from a freeze announcement that
they cannot authenticate. The means of authenticating a freeze announcement is
not yet specified (see [Open issues]).

A later freeze announcement MAY move or withdraw a freeze height that has not
yet been reached. It MUST NOT move or withdraw a freeze height whose freeze has
been enforced; only a network upgrade can end such a freeze. An announcement
that moves or withdraws a height SHOULD state the consequences for operators
who do not update their configuration:

* If the height moves later, or is withdrawn, their nodes enforce the freeze
  earlier than the rest of the network. If a block in the interval contains a
  transaction in the pool, those nodes reject it. Nodes and miners with the
  same configuration then follow each other on a minority chain, where
  services face double-spends; for a withdrawn height this exposure does not
  end.
* If the height moves earlier, their nodes enforce the freeze later than the
  rest of the network, and miners among them lose blocks that contain
  transactions in the pool in the interval. If they hold the majority of
  hashrate, the freeze fails (see [Failed freezes]).

### Failed freezes

If FREEZE_HEIGHT($P$) is reached but the freeze of $P$ is not enforced, a later
freeze announcement MAY assign a later freeze height for $P$ in its place.
Operators of full validators that adopted the failed height need to configure
the new height and restart. Their full validators then reorganise onto the
majority chain if it diverged within their reorganisation limit, and otherwise
need to synchronize the chain again.

<details>
<summary>

### Rationale for freeze announcements
</summary>

A configured freeze height is not authenticated by a software release in the
way a built-in height is. Without an authenticated announcement, anyone could
persuade some operators to configure a height, and then split those operators
off the network by getting a single transaction in the pool mined. Whoever
holds the means of authentication effectively decides whether a freeze can be
called, which is why it is left open here.

A freeze protects a pool only if the miners producing a majority of the
hashrate enforce it. If only a minority enforces it, the enforcing nodes reject
the majority's chain as soon as it contains a transaction in the frozen pool.
ZIP 219 lists the mining pools that currently shield coinbase value
[^zip-0219]; they should be contacted before any freeze height. The ZIP 257
mitigation shows that heights sometimes have to be retried: its first Mainnet
height was re-attempted 60 blocks later, after some mining pools failed to
upgrade in time. [^zip-0257]

A freeze does not undo inflation or theft that happened before the freeze
height. Value withdrawn from a pool before then is bounded by ZIP 209, since
the pool's balance cannot go below zero. Counterfeit notes that remain inside a
frozen *Ironwood pool* cannot be told apart from honest notes by the Recovery
Protocol outlined in ZIP 2005, so that protocol needs to bound total recoveries
by the pool's chain value pool balance. The time between a freeze announcement
and the freeze height is a window in which an adversary with a working attack
can still act. Applying the `reject_shielded_pools` policy at miners during
that window reduces, but does not remove, this exposure.

Stating whether the lead time is an exit period ties the decision about exits
to the decision about the freeze. Funds left in a frozen *Sapling pool* or
*Orchard pool* are at risk of permanent loss, so holders may need time to move
them, for example into the *Ironwood pool* or, once ZIP 273 is deployed, into
post-quantum transparent outputs. Keeping the pool open for longer also gives an
adversary longer to use it.
</details>

## Coinbase and funding streams

A transaction with one or more transparent inputs from coinbase transactions
MUST have no transparent outputs. [^protocol-txnconsensus] This applies on
Mainnet and Testnet; only test networks configured otherwise can disable it.
For version 7 transactions, post-quantum transparent outputs count as
transparent outputs for this rule. [^zip-0248] Miner rewards, transparent
funding stream outputs and lockbox disbursement outputs [^zip-0271] can
therefore only be spent by moving their value into a shielded pool, and only
into one that accepts deposits:

| Height range                          | Pools that accept deposits          |
|---------------------------------------|-------------------------------------|
| NU6.3 to before NU8                   | *Sapling pool*, *Ironwood pool*     |
| NU8 onward, if ZIP 219 is deployed    | *Ironwood pool*                     |

The *Orchard pool* has not accepted deposits since NU6.3 [^zip-2006], and the
*Sprout pool* has not accepted them since Canopy. [^zip-0211] Coinbase
transactions can also pay shielded outputs directly, under the same
restrictions. [^zip-0213]

Coinbase outputs are therefore unspendable at every height at which each pool
that accepts deposits is frozen: whenever both the *Sapling pool* and the
*Ironwood pool* are frozen, and, from NU8 activation if ZIP 219 is deployed,
whenever the *Ironwood pool* is frozen, including by a freeze that began
earlier. Those outputs remain unspendable until a network upgrade ends the
freeze or relaxes the coinbase shielding requirement. The deferred development
fund lockbox balance, and lockbox deposits in version 7 coinbase transactions,
are not outputs and are not affected.

Where the threat allows, a freeze that leaves a pool open for coinbase
shielding is preferable.

<details>
<summary>

### Rationale for coinbase and funding streams
</summary>

The ZIP 257 mitigation did not have this problem: it froze only the *Orchard
pool*, so miners could continue to shield coinbase value into the *Sapling
pool*, and the freeze lasted 1,174 blocks.

Allowing coinbase value to be shielded into a frozen *Ironwood pool* would not
help, because the resulting notes could not be spent until the freeze ended.

Relaxing the coinbase shielding requirement is a hard fork, so it cannot be part
of a soft fork, and is left to the network upgrade that follows a freeze. A
freeze asks miners to enforce a rule that may lock their income until that
upgrade, so planning it in advance matters for the freeze to be enforced at all.
</details>

## Requirements for wallets

From an effective freeze height, wallets SHOULD NOT create transactions that
violate [Consensus rules for a frozen pool], SHOULD NOT offer a frozen pool as
a destination, and SHOULD show funds in a frozen pool as frozen rather than as
spendable. Transactions with a component in a frozen pool that were created
before the freeze height and have not been mined can no longer be mined, and
wallets SHOULD NOT show them as pending.


# Rationale

The following alternatives were considered:

* **Mempool policy only.** Zebra 7.3.0 and Zakura already provide this, and it
  helps when miners cooperate, but it does not make a violating block invalid.
  See [Motivation].
* **Node-local block rejection with no shared height.** Each node rejects blocks
  with transactions in a pool from the time its operator enables an option.
  Nodes enforcing from different times would disagree about the same blocks
  during the rollout, and could split from each other. A shared freeze height
  avoids this.
* **Built-in freeze heights only.** As with ZIP 257, a freeze is called by
  releasing software with a built-in height. This is simpler, and a software
  release authenticates the height. But each release takes time to build,
  publish and install, and the saving from configured freeze heights is
  largest where operators upgrade infrequently. This proposal uses both:
  configured freeze heights to act quickly, and built-in freeze heights for
  permanence.
* **A deposit-only freeze.** A pool would accept deposits but no spends, so
  that holders of non-recoverable pools could still move into the *Ironwood
  pool*. With a working discrete-logarithm attack, a forged binding signature
  can create notes worth more than was deposited. In the *Ironwood pool*, such
  notes could not be told apart by the Recovery Protocol of ZIP 2005.
* **A network upgrade.** A network upgrade needs a new consensus branch ID, a
  minimum protocol version, and normally months of lead time. [^zip-0200] A
  freeze needs none of these, because it only restricts the set of valid
  transactions.


# Deployment

This proposal assigns no freeze heights. If a freeze is called, a deployment
ZIP, as ZIP 257 was for the Orchard mitigation, records the freeze
announcement and the freeze heights for each network.

Support for configured freeze heights is expected to ship in regular releases
of Zebra and of Zakura, a full validator derived from Zebra, well before any
freeze is needed. ZIP 258 anticipated that zcashd would not implement NU6.3.
[^zip-0258] Implementers are expected to rehearse a freeze with both
implementations on a shared test network, with the coinbase shielding
requirement enforced, before any freeze is called.


# Reference implementation

* Zebra: TBD.
* Zakura: TBD.


# Open issues

* **Authentication of freeze announcements.** Which keys sign a freeze
  announcement, where it is published, and how operators verify it. Whoever
  holds those keys effectively decides whether a freeze can be called, so this
  may belong in a companion Process ZIP. This must be resolved before this ZIP
  can be Proposed.
* **Minimum lead time.** The smallest number of blocks between a freeze
  announcement and a freeze height that gives mining pools time to adopt it,
  given the ZIP 257 experience.
* **FREEZE_CONFIRMATION_DEPTH.** Whether $1000$ blocks is the right depth for a
  freeze to count as enforced. It matches Zebra's reorganisation limit.
* **End-of-support halts.** Zebra releases halt on Mainnet a fixed time after
  they are published. Whether Zakura has a similar halt, and how such halts
  interact with freeze heights.
* **Relief upgrade.** Whether a network upgrade that makes coinbase outputs
  spendable during a freeze should be prepared in advance.
* **Configuration names.** The configuration keys and RPC fields should be the
  same in Zebra and Zakura, as they are for `reject_shielded_pools`. They are
  implementation details, and are not specified here.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.9.1 or later](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.9.1. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^protocol-blockchain]: [Zcash Protocol Specification, Version 2026.9.1. Section 3.3: The Block Chain](protocol/protocol.pdf#blockchain)

[^protocol-saplingbalance]: [Zcash Protocol Specification, Version 2026.9.1. Section 4.13: Balance and Binding Signature (Sapling)](protocol/protocol.pdf#saplingbalance)

[^protocol-orchardbalance]: [Zcash Protocol Specification, Version 2026.9.1. Section 4.14: Balance and Binding Signature (Orchard)](protocol/protocol.pdf#orchardbalance)

[^protocol-chainvaluepoolbalances]: [Zcash Protocol Specification, Version 2026.9.1. Section 4.17: Chain Value Pool Balances](protocol/protocol.pdf#chainvaluepoolbalances)

[^protocol-txnencoding]: [Zcash Protocol Specification, Version 2026.9.1. Section 7.1: Transaction Encoding and Consensus](protocol/protocol.pdf#txnencoding)

[^protocol-txnconsensus]: [Zcash Protocol Specification, Version 2026.9.1. Section 7.1.2: Transaction Consensus Rules](protocol/protocol.pdf#txnconsensus)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0207]: [ZIP 207: Funding Streams](zip-0207.rst)

[^zip-0209]: [ZIP 209: Prohibit Out-of-Range Chain Value Pool Balances](zip-0209.rst)

[^zip-0211]: [ZIP 211: Disabling Addition of New Value to the Sprout Chain Value Pool](zip-0211.rst)

[^zip-0213]: [ZIP 213: Shielded Coinbase](zip-0213.rst)

[^zip-0219]: [ZIP 219: Disabling Addition of New Value to the Sapling Chain Value Pool](zip-0219.md)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0257]: [ZIP 257: Deployment of the Orchard Temporary Vulnerability Mitigation and NU6.2 Network Upgrade](zip-0257.md)

[^zip-0258]: [ZIP 258: Deployment of the NU6.3 Network Upgrade](zip-0258.md)

[^zip-0271]: [ZIP 271: Dev Fund Extension and One-Time Disbursement](zip-0271.md)

[^zip-0273]: [ZIP 273: Post-Quantum Transparent Protocol](zip-0273.md)

[^zip-0274]: [ZIP 274: Bonsai: A Post-Quantum Transparent Signature Scheme](zip-0274.md)

[^zip-0280]: [ZIP 280: Deployment of the NU8 Network Upgrade](zip-0280.md)

[^zip-0318]: [ZIP 318: Orchard to Ironwood Migration](zip-0318.md)

[^zip-2003]: [ZIP 2003: Disallow version 4 transactions](zip-2003.rst)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)

[^zebra-12756]: [Zebra pull request 12756: Add a setting to refuse chosen shielded pools](https://github.com/ZcashFoundation/zebra/pull/12756)

[^zakura-2876]: [Zakura pull request 2876: Add reject_shielded_pools policy setting](https://github.com/zakura-core/zakura/pull/2876)
