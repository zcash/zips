
    ZIP: Unassigned
    Title: Emergency Freeze of Shielded Pools
    Owners: DC <dc@zfnd.org>
            {Zakura owner} <{email}>
    Credits: Daira-Emma Hopwood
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

Restrictable pool
:   One of the *Sapling pool*, the *Orchard pool*, and the *Ironwood pool*.

Restriction
:   A set of consensus rules that only restrict which blocks and transactions
    are valid, with a restriction height, as specified in [Restrictions].

Restriction height
:   For a restriction $R$ and a network, the consensus parameter
    $\textsf{RESTRICTION\_HEIGHT}(R)$ defined in [Restrictions].

Freeze
:   For a restrictable pool $\textit{pool}$, the restriction defined in
    [Restrictions] whose deployed rules are those of [Consensus rules for a
    frozen pool]. Its restriction height is written
    $\textsf{FREEZE\_HEIGHT}(\textit{pool})$.

Frozen pool
:   A restrictable pool $\textit{pool}$ at a block height greater than or equal
    to $\textsf{FREEZE\_HEIGHT}(\textit{pool})$.

Restriction announcement
:   A publication, as specified in [Restriction announcements], that assigns one
    or more restriction heights.

Effective restriction height
:   A full validator's local value for a restriction height, as specified in
    [Effective restriction heights].

Enforced restriction
:   A restriction $R$ is enforced when the chain with the most work, among
    chains that are valid under the consensus rules without $R$, contains no
    block that violates the deployed rules of $R$ at heights from
    $\textsf{RESTRICTION\_HEIGHT}(R)$ to
    $\textsf{RESTRICTION\_HEIGHT}(R) + \textsf{RESTRICTION\_CONFIRMATION\_DEPTH}$.

Closed to note creation
:   A pool is closed to note creation from a given block height if no note
    created in that pool by a block at or after that height, using the shielded
    protocol in effect for the pool at that height, can ever be spent, and any
    such note that is created is treated as zero value for the purpose of
    transaction balance. This is proposed for the *Sapling pool* and the
    *Orchard pool* in `draft-dairaemma-close-note-creation` [^draft-close].


# Abstract

This proposal defines a mechanism to activate consensus changes as soft forks,
and uses it to define a soft fork that would freeze one or more shielded pools.
This soft fork is held in reserve; no restriction height is defined in this ZIP,
on any network. From the height at which a pool is frozen, no transaction may
spend from, send to, or otherwise move value in that pool; spends, outputs and
coinbase outputs are all prohibited. The pool's chain value pool balance and
nullifier set stay as they were, and so does its note commitment tree unless a
later network upgrade redefines it.

If a freeze is needed, a restriction announcement assigns the height. Operators
can adopt it by configuration without installing new software, and later
software releases include it. A freeze persists across network upgrades until a
network upgrade explicitly ends it.

A freeze is intended for use only if attacks that compute discrete
logarithms on the elliptic curves used by the Zcash shielded protocols become
imminent. Such an attack allows arbitrary inflation or theft in every shielded
pool. While a pool is frozen, its holders cannot use their funds.
*Ironwood pool* notes are designed to be recoverable if a future network
upgrade deploys the Recovery Protocol outlined in ZIP 2005. [^zip-2005] The
*Sapling pool* and the *Orchard pool* were not designed to be recoverable, but
funds in them may be recovered into the *Ironwood pool* if a future network
upgrade deploys the proposed SaplingToIronwood and OrchardToIronwood
statements. [^pqzcash-sapling] [^pqzcash-orchard] That recovery is sound only
if the pool was closed to note creation before any adversary could forge notes
in it. [^draft-close] Shielded
transactions are only possible in pools that are not frozen, which reduces the
privacy available to users for the duration of a freeze.


# Motivation

The Zcash shielded protocols depend on the hardness of finding discrete
logarithms on their curves: Jubjub and BLS12‑381 for the Sapling protocol, and
Pallas and Vesta for the Orchard protocol used by the *Orchard pool* and the
*Ironwood pool*. As ZIP 2005 explains, an adversary able to compute a single
discrete logarithm on one of these curves could cause arbitrary inflation or
steal users' funds in the affected pools. [^zip-2005]

Restricting deposits does not prevent this. ZIP 2006 [^zip-2006] already makes
the *Orchard pool* withdraw-only, and ZIP 219 [^zip-0219] does the same for the
*Sapling pool* from NU8 activation. An adversary who can forge
proofs or binding signatures can still withdraw value that was never deposited,
until the pool's chain value pool balance reaches zero under ZIP 209.
[^zip-0209] The only protection for the pool's balance is to stop the pool's
protocol from being used at all.

The balance is not the only thing at stake. Recovering funds from the *Sapling
pool* or the *Orchard pool* through the proposed SaplingToIronwood and
OrchardToIronwood statements [^pqzcash-sapling] [^pqzcash-orchard] relies on the
pool's note commitment tree as the record of who holds funds in it. That record
can be trusted only if no adversary could create notes in it. Closing a pool to
note creation [^draft-close] protects the record without locking its holders'
funds, and is most useful if done well before any evidence of an attack, and so
before any freeze. This proposal does not depend on it; see
[Relationship to closure to note creation].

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
restrictable pool, keeps a restriction in effect across network upgrades, lets
operators adopt a restriction without waiting for and installing new software,
and says what to do if a restriction fails.


# Privacy Implications

While a pool is frozen, users cannot make shielded transactions in it. If every
restrictable pool is frozen, no shielded transactions are possible, and users
who transact at all do so transparently.

An announcement of a freeze that leaves time before its restriction height can
cause many users to move funds out of a pool at about the same time. Movements
made under time pressure, and by users who do not normally move funds, are
easier to link to each other and to their owners. The wallet migration
procedures of ZIP 318 [^zip-0318] were designed for gradual movement and give
weaker protection when compressed into a short period.

If a pool was closed to note creation [^draft-close] before its freeze is
announced, holders moving funds out of it cannot prepare notes or create change
in that pool. Each such transaction reveals the total value of the notes it
spends from the pool, and migration transactions signed in advance that would
create notes in the pool can no longer be mined.

When no shielded pool can receive coinbase value (see
[Coinbase and funding streams]), miners and funding stream recipients cannot
spend their rewards at all until a network upgrade. If that upgrade relaxes the
coinbase shielding requirement, their spending becomes transparent.

This proposal introduces no new data on the block chain.


# Requirements

* A restriction is binding: once the miners producing a majority of the hashrate
  enforce it, no block that violates it becomes part of the best chain.
* Each restrictable pool can be frozen independently, and at its own height.
* The mechanism is dormant by default: with no restriction height assigned, it
  changes no behaviour on any network.
* Operators can adopt a restriction without a new software release, and only
  from an authenticated restriction announcement. Later releases include the
  restriction height.
* Full validators that do not adopt a restriction continue to follow the chain
  of the majority that enforces it. That is, a restriction is a soft fork.
* All full-validator implementations enforce exactly the same rule.
* A restriction that the majority of hashrate does not enforce can be retried.
* A restriction that has been enforced can be ended only by a network upgrade.
* Other ZIPs can use the mechanism to deploy other rules that only restrict.


# Non-requirements

* This proposal does not decide whether, when, or by whom a restriction height
  is assigned.
* It does not define how frozen funds are recovered or re-enabled. ZIP 2005
  outlines a Recovery Protocol for the *Ironwood pool*, and the proposed
  SaplingToIronwood and OrchardToIronwood statements [^pqzcash-sapling]
  [^pqzcash-orchard] would move funds from the *Sapling pool* and the
  *Orchard pool* into the *Ironwood pool*.
* It does not define a restriction that only closes a pool to note creation,
  leaving the funds in it spendable. That is proposed separately for the
  *Sapling pool* and the *Orchard pool*. [^draft-close]
* It does not protect transparent funds. Those are protected separately by the
  post-quantum transparent protocol of ZIP 273 [^zip-0273], which uses the
  Bonsai hash-based signature scheme of ZIP 274 [^zip-0274]. Both are part of
  NU8, which activated at block height 3685000 on Mainnet. [^zip-0280] Funds in
  post-quantum transparent outputs do not depend on discrete logarithms. Funds
  in legacy transparent outputs are still spent with ECDSA signatures over
  secp256k1, and an adversary who can compute discrete logarithms on secp256k1
  can steal those whose public keys have been revealed.
* It does not change the coinbase shielding requirement (see
  [Coinbase and funding streams]).


# Specification

## Restrictions

A *restriction* $R$ consists of consensus rules, called its *deployed rules*,
and for each network a consensus parameter $\textsf{RESTRICTION\_HEIGHT}(R)$
whose value is either $\bot$ or a positive block height. The deployed rules only
restrict: they are added to the other consensus rules, and do not change or
replace any of them. So every block and transaction that is valid with them is
also valid without them.

The deployed rules of $R$ apply at every block height greater than or equal to
$\textsf{RESTRICTION\_HEIGHT}(R)$, when it is not $\bot$.
$\textsf{RESTRICTION\_HEIGHT}(R)$ is by default $\bot$ on every network, meaning
that the deployed rules are not scheduled to apply. A value other than $\bot$ is
assigned only by a restriction announcement, and is recorded in a deployment
ZIP.

For each restrictable pool $\textit{pool}$, this ZIP defines a restriction
called the *freeze* of $\textit{pool}$. Its deployed rules are those of
[Consensus rules for a frozen pool] for $\textit{pool}$, and its restriction
height is written $\textsf{FREEZE\_HEIGHT}(\textit{pool})$. A freeze is said to
be called when a restriction announcement assigns that height.

Other ZIPs can define restrictions, as specified in
[Other rules deployed by this mechanism].

$\textsf{RESTRICTION\_CONFIRMATION\_DEPTH}$ is $1000$ blocks.

## Consensus rules for a frozen pool

The following consensus rules apply, for each restrictable pool $\textit{pool}$
whose $\textsf{FREEZE\_HEIGHT}(\textit{pool})$ is not $\bot$, to every
transaction in a block at a height greater than or equal to
$\textsf{FREEZE\_HEIGHT}(\textit{pool})$, regardless of the transaction's
version, and including coinbase transactions:

* If $\textit{pool}$ is the *Sapling pool*: $\mathtt{nSpendsSapling}$ MUST be
  $0$ and $\mathtt{nOutputsSapling}$ MUST be $0$.

* If $\textit{pool}$ is the *Orchard pool*: $\mathtt{nActionsOrchard}$ MUST be
  $0$.

* If $\textit{pool}$ is the *Ironwood pool*: $\mathtt{nActionsIronwood}$ MUST
  be $0$.

* If ZIP 248 [^zip-0248] is deployed: in a version 7 transaction,
  `mValuePoolDeltas`, `mEffectBundles` and `mAuthBundles` MUST NOT contain an
  entry whose `bundleType` is that of $\textit{pool}$ (`SaplingBundleId`,
  `OrchardBundleId` or `IronwoodBundleId`), for any `bundleVariant`.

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
* When these counts are zero, the transaction's balancing value for
  $\textit{pool}$ ($\mathsf{v}^{\textit{SaplingPoolBalance}}$,
  $\mathsf{v}^{\textit{OrchardPoolBalance}}$ or
  $\mathsf{v}^{\textit{IronwoodPoolBalance}}$) is also zero under the existing
  rules of each transaction version. [^protocol-saplingbalance]
  [^protocol-orchardbalance]
* These rules only restrict: a block that is valid with them is also valid
  without them. Full validators that do not adopt a freeze therefore accept the
  chain of full validators that do.
* The rules imply the value rules of ZIP 2006 for the *Orchard pool* and of ZIP
  219 for the *Sapling pool*. From $\textsf{FREEZE\_HEIGHT}(\textit{pool})$, the
  chain value pool balance of $\textit{pool}$
  [^protocol-chainvaluepoolbalances] and its nullifier set remain constant, so
  ZIP 209's non-negative balance rule for $\textit{pool}$ [^zip-0209] continues
  to hold trivially. No note commitments are added to the note commitment tree
  of $\textit{pool}$, but a later network upgrade can change how that tree is
  defined.
* A transaction that satisfies these rules for $\textit{pool}$ also satisfies
  the rules of `draft-dairaemma-close-note-creation` [^draft-close] for
  $\textit{pool}$. So freezing a restrictable pool closes it to note creation
  from $\textsf{FREEZE\_HEIGHT}(\textit{pool})$, whether or not it was closed
  earlier.

### Rationale for the consensus rules

<details>
<summary>Click to show/hide</summary>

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

When a deployment ZIP first assigns the restriction height of a freeze on any
network, add the following to the list of rules in § 7.1.2 ‘Transaction
Consensus Rules’ [^protocol-txnconsensus], with no network upgrade qualifier:

> Let $\textsf{FREEZE\_HEIGHT}$ be as defined in ZIP NNN. For each of the
> *Sapling pool*, *Orchard pool* and *Ironwood pool* for which
> $\textsf{FREEZE\_HEIGHT}$ is defined on a network, at block heights greater
> than or equal to it:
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

The deployed rules of a restriction $R$ apply at every block height greater than
or equal to $\textsf{RESTRICTION\_HEIGHT}(R)$. The activation of a network
upgrade does not end or suspend them. $R$ ends only at the activation height of
a network upgrade whose deployment ZIP names $R$ and states that it ends.

The deployment ZIP of every network upgrade specified while any restriction
height is assigned, or a restriction announcement is outstanding, MUST state for
each restriction concerned whether it continues. A ZIP that defines a new
transaction version, a new variant of a bundle type that a restriction's
deployed rules refer to, or a new bundle type that can change the chain value
pool balance, nullifier set or note commitment tree of a restrictable pool, MUST
define how the deployed rules of every restriction apply to it.

Implementations MUST test that the deployed rules still apply at a height after
a later network upgrade activates.

### Rationale for persistence across network upgrades

<details>
<summary>Click to show/hide</summary>

The specification of the ZIP 257 mitigation applies "until the activation of
NU6.2", because NU6.2 was the planned upgrade that re-enabled Orchard. The
emergency releases had no such bound; it was added with the releases that
supported NU6.2. [^zip-0257] A freeze under this proposal has no such upgrade
when it is called, and a network upgrade scheduled for other reasons, such as
NU8, must not end it by accident.

Recovery moves value out of a frozen pool, which the freeze prohibits. The
network upgrade that deploys recovery from a frozen *Sapling pool* or *Orchard
pool* therefore has to amend the freeze of that pool. The destination pool also
has to accept the recovered value, so if that is the *Ironwood pool* and it is
frozen too, the same upgrade has to amend its freeze.

A Recovery Protocol using the *Ironwood pool*, such as the proposed interim PQ
shielded protocol [^pqzcash-shielded], will likely require an entirely new
bundle format and therefore a new bundle identifier, rather than reusing
`IronwoodBundleId`. If it did reuse `IronwoodBundleId`, its network upgrade
would need to amend the version 7 rule. A new bundle identifier is not covered
by the version 7 rule at all, which is why a ZIP that defines a new bundle type
able to change a restrictable pool has to say how each restriction applies to
it.
</details>

## Effective restriction heights

A full validator applies the deployed rules of a restriction $R$ with
$\textsf{RESTRICTION\_HEIGHT}(R)$ replaced by its effective restriction height
for $R$, which it determines at startup for the network it follows:

* If its software release has a built-in restriction height for $R$, the
  effective restriction height is the built-in restriction height.
* Otherwise, if the operator configured a restriction height for $R$, the
  effective restriction height is the configured restriction height.
* Otherwise, the effective restriction height is $\bot$.

A full validator MUST allow its operator to configure a restriction height for
each restriction, on Mainnet and on Testnet. A change of configuration takes
effect when the full validator next starts.

If the operator configures a restriction height for $R$ that differs from a
built-in restriction height for $R$, the full validator MUST refuse to start. A
configured restriction height equal to the built-in restriction height is
permitted. A release published after a restriction height has been moved or
withdrawn (see [Restriction announcements]) SHOULD also refuse to start with
that superseded height configured.

If the operator configures a restriction height for $R$ that is less than or
equal to the height of the last checkpoint in its software release, and the
release does not have that restriction height built in for $R$, the full
validator MUST refuse to start.

A software release MUST NOT include a built-in restriction height for $R$ other
than one that a restriction announcement has assigned. Before $R$ has been
enforced at that height, a software release SHOULD NOT include it as a built-in
restriction height unless the developers of full validators have agreed to
deploy $R$ at that height.

A software release MUST NOT include a checkpoint at or above an announced
restriction height for $R$ until $R$ has been enforced.

### Rationale for effective restriction heights

<details>
<summary>Click to show/hide</summary>

Configured restriction heights let a restriction take effect without the time
needed to build, publish and install a release. Built-in restriction heights
make the restriction independent of configuration once it has taken effect, so
that nodes installed later, and operators who never configured it, enforce it
too.

A built-in restriction height cannot be changed by configuration: moving or
withdrawing it needs a new release. For a restriction called at short notice, a
release therefore includes one only after the restriction has been enforced.
This avoids fixing a height that a later restriction announcement moves or
replaces. A planned restriction is different. When the developers of full
validators have agreed on its height in advance, releases can have that height
built in before it is reached. This is how a release already treats the
activation height of a network upgrade, although a planned restriction need not
coincide with one.

Refusing to start on a conflict stops an outdated or mistaken configuration from
silently applying a different rule from the rest of the network. Full validators
do not apply transaction rules to blocks verified against checkpoints, so
checkpoints wait for the restriction to be enforced too. That keeps checkpoints
at or above an announced restriction height out of new releases. A release
published earlier can already have checkpoints at or above a height that an
operator configures, for example one that has already been reached, so a full
validator refuses to start with such a height unless its release builds it in.
Together, these mean that no full validator verifies a block at or above its
effective restriction height against a checkpoint that was not made under that
restriction.
</details>

## Requirements for full validators

### Mempool and block templates

A full validator MUST NOT include, in a block template for a height greater than
or equal to its effective restriction height for a restriction $R$, a
transaction that violates the deployed rules of $R$. Because the rules depend on
the height, a full validator SHOULD re-verify the transactions in its mempool
when the next block height reaches an effective restriction height, as it does
when the next block height reaches a network upgrade activation height.

Adopting a restriction does not by itself change mempool policy before the
effective restriction height.

The rest of this section applies to the freeze of a restrictable pool
$\textit{pool}$.

A block template for a height greater than or equal to the freeze's effective
restriction height MUST NOT have a coinbase transaction that pays into
$\textit{pool}$. If the miner address has no receiver outside the frozen pools
that a coinbase transaction can pay, block template software MUST NOT create a
block template for that address. It SHOULD warn at startup when the effective
restriction height of a freeze would leave the configured miner address without
such a receiver.

Whether a full validator refuses the pool's transactions before that height is a
matter of node policy, such as Zebra's and Zakura's `reject_shielded_pools`
setting.

### Peer handling

Full validators that do not adopt a restriction will relay transactions, and may
relay blocks, that violate it. A full validator SHOULD NOT treat a peer as
misbehaving because it relayed a transaction or block whose only fault is a
violation of a restriction's deployed rules. It MUST still reject such a block.

### Startup checks

A full validator with an effective restriction height for a restriction $R$ MUST
NOT extend, or follow as its best chain, a chain that contains a block at or
above that height that violates the deployed rules of $R$. This applies at all
times, including to blocks that it stored before it adopted the restriction. The
check below is how it finds such blocks when it starts.

When a full validator starts with an effective restriction height for $R$ that
is less than or equal to the height of its best chain tip, it MUST check whether
any block in its best chain at or above that height violates the deployed rules
of $R$. It MAY instead record the effective restriction heights under which its
stored chain was validated, and check only when they change. If it finds a
violating block, it MUST NOT extend that chain, and SHOULD refuse to start and
report the first violating block.

A full validator cannot reorganize away from a violating block that is deeper
than its own reorganization limit. Its operator then needs to synchronize the
chain again from a height before the violating block. If the restriction was not
enforced, see [Failed restrictions].

### Rationale for startup checks

<details>
<summary>Click to show/hide</summary>

An operator might configure a restriction height after it has been reached, for
example after the node was offline. Without this check, the node would keep
following a chain that already violates the restriction while appearing to
enforce it.
</details>

### Reporting

A full validator SHOULD report, through its RPC interface, its effective
restriction height for each restriction, and whether each is built-in or
configured, so that operators and mining pools can confirm their own
configuration.

### Configuration and RPC names

Full validators SHOULD use the names in this section, which Zebra uses from
version 8.0.0. [^zebra-8.0.0]

In a TOML configuration file, the configured restriction heights of freezes
SHOULD be given in a table `consensus.shielded_pool_freeze_heights`, with an
optional key for each restrictable pool: `sapling`, `orchard` and `ironwood`.
The value of each key is the configured restriction height of that pool's
freeze, as a block height. For example:

```toml
[consensus.shielded_pool_freeze_heights]
sapling = 4000000
orchard = 4000000
```

The report described in [Reporting] SHOULD be a field `shieldedPoolFreezes` in
the result of the `getblockchaininfo` RPC method. Its value is an object with a
member for each restrictable pool whose freeze has an effective restriction
height, named `sapling`, `orchard` or `ironwood`. Each member is an object with
two members: `height`, the effective restriction height as a number, and
`source`, which is `"builtin"` for a built-in restriction height and
`"configured"` for a configured one. The field is omitted when no freeze has an
effective restriction height. For example:

```json
"shieldedPoolFreezes": {
  "sapling": { "height": 4000000, "source": "configured" }
}
```

Non-normative notes:

* Zebra also accepts each key from an environment variable, such as
  `ZEBRA_CONSENSUS__SHIELDED_POOL_FREEZE_HEIGHTS__SAPLING`.
* The pool names are those used by Zebra's and Zakura's `reject_shielded_pools`
  setting.

### Rationale for configuration and RPC names

<details>
<summary>Click to show/hide</summary>

A restriction announcement tells operators what to configure, and they may need
to act on it within hours. With common names, one set of instructions serves the
operators of every implementation, and mining pools can check every node they
run in the same way. The names are those that Zebra released, so that Zakura,
which is derived from Zebra, can adopt them directly.
</details>

## Restriction announcements

A restriction is brought into force by a restriction announcement, which assigns
$\textsf{RESTRICTION\_HEIGHT}(R)$ for one or more restrictions on one network.
This proposal does not specify who decides to publish one.

A restriction announcement MUST state:

* the network, and the restrictions and restriction heights that it assigns; and
* the full-validator software releases that support configuring those heights.

A restriction announcement SHOULD also state:

* the end-of-support halt heights of supported full-validator releases, if any
  fall before
  $\textsf{RESTRICTION\_HEIGHT}(R) + \textsf{RESTRICTION\_CONFIRMATION\_DEPTH}$;
* whether the time before the restriction height is intended as a period in
  which users can act before the restriction applies;
* the mempool policy that operators are asked to apply until the restriction
  height;
* for a restriction that affects coinbase outputs, whether it leaves them
  unspendable (for a freeze, see [Coinbase and funding streams]); and
* the network upgrade planned to make coinbase outputs spendable again, if a
  restriction leaves them unspendable.

A restriction announcement MUST NOT assign a restriction height at which the
deployed rules would make every coinbase transaction invalid. For the freeze of
$\textit{pool}$, that is a height at which an active funding stream recipient
is paid by an output in $\textit{pool}$. [^zip-0207]

Operators SHOULD NOT configure a restriction height from a restriction
announcement that they cannot authenticate. The means of authenticating a
restriction announcement is not yet specified (see [Open issues]).

A later restriction announcement MAY move or withdraw a restriction height that
has not yet been reached. It MUST NOT move or withdraw a restriction height
whose restriction has been enforced; only a network upgrade can end such a
restriction. An announcement that moves or withdraws a height SHOULD state the
consequences for operators who do not update their configuration:

* If the height moves later, or is withdrawn, their nodes enforce the
  restriction earlier than the rest of the network. If a block in the interval
  violates the deployed rules, those nodes reject it. Nodes and miners with the
  same configuration then follow each other on a minority chain, where services
  face double-spends; for a withdrawn height this exposure does not end.
* If the height moves earlier, their nodes enforce the restriction later than
  the rest of the network, and miners among them lose blocks that violate the
  deployed rules in the interval. If they hold the majority of hashrate, the
  restriction fails (see [Failed restrictions]).

### Failed restrictions

If $\textsf{RESTRICTION\_HEIGHT}(R)$ is reached but $R$ is not enforced, a later
restriction announcement MAY assign a later restriction height for $R$ in its
place. Operators of full validators that adopted the failed height need to
configure the new height and restart. Their full validators then reorganize onto
the majority chain if it diverged within their reorganization limit, and
otherwise need to synchronize the chain again.

### Rationale for restriction announcements

<details>
<summary>Click to show/hide</summary>

A configured restriction height is not authenticated by a software release in
the way a built-in height is. Without an authenticated announcement, anyone
could persuade some operators to configure a height, and then split those
operators off the network by getting a single violating transaction mined.
Whoever holds the means of authentication effectively decides whether a
restriction can be brought into force, which is why it is left open here.

A freeze protects a pool only if the miners producing a majority of the hashrate
enforce it. If only a minority enforces it, the enforcing nodes reject the
majority's chain as soon as it contains a transaction in the frozen pool. ZIP
219 lists the mining pools that currently shield coinbase value [^zip-0219];
they should be contacted before any restriction height. The ZIP 257 mitigation
shows that heights sometimes have to be retried: its first Mainnet height was
re-attempted 60 blocks later, after some mining pools failed to upgrade in time.
[^zip-0257]

A freeze does not undo inflation or theft that happened before its restriction
height. Value withdrawn from a pool before then is bounded by ZIP 209, since the
pool's balance cannot go below zero. Counterfeit notes that remain inside a
frozen *Ironwood pool* cannot be told apart from honest notes by the Recovery
Protocol outlined in ZIP 2005, so that protocol needs to bound total recoveries
by the pool's chain value pool balance. The time between a restriction
announcement and the restriction height is a window in which an adversary with a
working attack can still act. Applying the `reject_shielded_pools` policy at
miners during that window reduces, but does not remove, this exposure.

Stating whether the lead time is an exit period ties the decision about exits
to the decision about the freeze. Funds left in a frozen *Sapling pool* or
*Orchard pool* can be used again only if a network upgrade deploys a means of
recovering them, which is proposed but not assured (see
[Relationship to closure to note creation]). Holders may therefore need time to
move them, for example into the *Ironwood pool* or, from NU8 activation, into
post-quantum transparent outputs. [^zip-0273] Keeping the pool open for longer
also gives an adversary longer to use it. If the pool was closed to note
creation well before the freeze, the case for allowing recovery from it is
stronger, and the case for a long exit period is weaker, since such a period
mainly gives an adversary more time to withdraw forged value.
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
| NU8 onward                            | *Ironwood pool*                     |

The *Orchard pool* has not accepted deposits since NU6.3 [^zip-2006], and the
*Sprout pool* has not accepted them since Canopy. [^zip-0211] Coinbase
transactions can also pay shielded outputs directly, under the same
restrictions. [^zip-0213]

Coinbase outputs are therefore unspendable at every height at which each pool
that accepts deposits is frozen: whenever both the *Sapling pool* and the
*Ironwood pool* are frozen, and, from NU8 activation, whenever the *Ironwood
pool* is frozen, including by a freeze that began earlier. Those outputs remain
unspendable until a network upgrade ends the
freeze or relaxes the coinbase shielding requirement. The deferred development
fund lockbox balance, and lockbox deposits in version 7 coinbase transactions,
are not outputs and are not affected.

Where the threat allows, a freeze that leaves a pool open for coinbase
shielding is preferable.

### Rationale for coinbase and funding streams

<details>
<summary>Click to show/hide</summary>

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

From the effective restriction height of a freeze, wallets SHOULD NOT create
transactions that violate [Consensus rules for a frozen pool], SHOULD NOT offer
a frozen pool as a destination, and SHOULD show funds in a frozen pool as frozen
rather than as spendable. Transactions with a component in a frozen pool that
were created before that height and have not been mined can no longer be mined,
and wallets SHOULD NOT show them as pending.

## Other rules deployed by this mechanism

Another ZIP, called a *client ZIP* in this section, MAY define restrictions. For
each restriction that it defines, a client ZIP MUST:

* Name the restriction height. It is by default $\bot$ on every network, as for
  every restriction, meaning that the rules defined by the client ZIP are not
  scheduled to apply.
* Identify the deployed rules.
* Establish that the deployed rules only restrict, as defined in
  [Restrictions].
* Give a configuration key and an RPC field for the restriction height,
  corresponding to those of [Configuration and RPC names].

Everything that this ZIP specifies for a restriction then applies to it. What
this ZIP specifies for a freeze, or for a frozen pool, does not.

For example, `draft-dairaemma-close-note-creation` is intended to be a client
ZIP when it is deployed as a soft fork. It defines a restriction for each
restrictable pool $\textit{pool}$, with restriction height
$\textsf{CLOSED\_TO\_NOTE\_CREATION\_HEIGHT}(\textit{pool})$.
[^draft-close] If the same rules are deployed in a network upgrade instead,
they take effect as that upgrade's deployment ZIP specifies, and this mechanism
is not used.

### Rationale for other rules deployed by this mechanism

<details>
<summary>Click to show/hide</summary>

Most of this mechanism does not depend on what a freeze prohibits. It serves any
change that only restricts which blocks and transactions are valid. Closing a
pool to note creation is such a change, and may also be needed at short notice.
So the mechanism is specified once, for a restriction, and a freeze is one
restriction among others.

The third requirement makes the deployment a soft fork: a full validator that
has not adopted the deployed rules still accepts every block that the others
produce.
</details>


# Rationale

The following alternatives were considered:

* **Mempool policy only.** Zebra 7.3.0 and Zakura already provide this, and it
  helps when miners cooperate, but it does not make a violating block invalid.
  See [Motivation].
* **Node-local block rejection with no shared height.** Each node rejects blocks
  with transactions in a pool from the time its operator enables an option.
  Nodes enforcing from different times would disagree about the same blocks
  during the rollout, and could split from each other. A shared restriction
  height avoids this.
* **Built-in restriction heights only.** As with ZIP 257, a restriction is
  brought into force by releasing software with a built-in height. This is
  simpler, and a software release authenticates the height. But each release
  takes time to build, publish and install, and the saving from configured
  restriction heights is largest where operators upgrade infrequently. This
  proposal uses both: configured restriction heights to act quickly, and
  built-in restriction heights for permanence.
* **A deposit-only freeze.** A pool would accept deposits but no spends, so
  that holders in pools with no deployed recovery mechanism could still move
  into the *Ironwood pool*. With a working discrete-logarithm attack, a forged
  binding signature can create notes worth more than was deposited. In the
  *Ironwood pool*, such notes could not be told apart by the Recovery Protocol
  of ZIP 2005.
* **A network upgrade.** A network upgrade needs a new consensus branch ID, a
  minimum protocol version, and normally months of lead time. [^zip-0200] A
  restriction needs none of these, because it only restricts the set of valid
  blocks and transactions.

## Relationship to closure to note creation

A separate draft, `draft-dairaemma-close-note-creation` [^draft-close], proposes
closing the *Sapling pool* and the *Orchard pool* to note creation, while still
allowing spends from them. That protects something different from a freeze. A
freeze protects a pool's balance against forged withdrawals. Closure protects
the pool's note commitment tree as the record of who holds funds in it, which
the proposed SaplingToIronwood and OrchardToIronwood statements rely on.
[^pqzcash-sapling] [^pqzcash-orchard] Recovering every holder's funds needs
both.

If a pool was closed to note creation before it was frozen, the record is sound
provided that no adversary had a discrete-logarithm attack before the closure.
The record that recovery uses is then the pool's note commitment tree as of the
block before the closure height. Under [^draft-close], no note created in the
pool from that height can ever be spent. *Orchard-pool* Actions can still append
commitments, which are to notes of zero value, and no transaction can use an
anchor that includes them. Forged withdrawals between the closure and the freeze
can still reduce the pool's balance, so recoveries from the pool still need to
be bounded by its chain value pool balance.


# Deployment

This proposal assigns no restriction heights. If a freeze is called, a
deployment ZIP, as ZIP 257 was for the Orchard mitigation, records the
restriction announcement and the restriction heights for each network.

Support for configured restriction heights is expected to ship in regular
releases of Zebra and of Zakura, a full validator derived from Zebra, well
before any freeze is needed. ZIP 258 anticipated that zcashd would not implement
NU6.3. [^zip-0258] Implementers are expected to rehearse a freeze with both
implementations on a shared test network, with the coinbase shielding
requirement enforced, before any freeze is called.


# Reference implementation

* Zebra: version 8.0.0 and later. [^zebra-8.0.0]
* Zakura: TBD.


# Open issues

* **Authentication of restriction announcements.** Which keys sign a restriction
  announcement, where it is published, and how operators verify it. Whoever
  holds those keys effectively decides whether a restriction can be brought into
  force, so this may belong in a companion Process ZIP. This must be resolved
  before this ZIP can be Proposed.
* **Minimum lead time.** The smallest number of blocks between a restriction
  announcement and a restriction height that gives mining pools time to adopt
  it, given the ZIP 257 experience.
* **$\textsf{RESTRICTION\_CONFIRMATION\_DEPTH}$.** Whether $1000$ blocks is the
  right depth for a restriction to count as enforced. It matches Zebra's
  reorganization limit.
* **Relief upgrade.** Whether a network upgrade that makes coinbase outputs
  spendable during a freeze should be prepared in advance.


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

[^pqzcash-shielded]: [Post-Quantum Zcash: Shielded Protocol](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded.html)

[^pqzcash-sapling]: [Post-Quantum Zcash: The SaplingToIronwood Statement](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/sapling-recovery.html)

[^pqzcash-orchard]: [Post-Quantum Zcash: The OrchardToIronwood Statement](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/orchard-recovery.html)

[^draft-close]: [Draft ZIP: Closing the Sapling and Orchard Pools to Note Creation (zcash/zips pull request 1582)](https://github.com/zcash/zips/pull/1582)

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

[^zebra-8.0.0]: [Zebra 8.0.0 release](https://github.com/ZcashFoundation/zebra/releases/tag/v8.0.0)

[^zakura-2876]: [Zakura pull request 2876: Add reject_shielded_pools policy setting](https://github.com/zakura-core/zakura/pull/2876)
