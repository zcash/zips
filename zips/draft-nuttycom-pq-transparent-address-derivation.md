    ZIP: Unassigned
    Title: Post-Quantum Transparent Key and Address Derivation
    Owners: Kris Nuttycombe <kris@nutty.land>
    Credits: Roman Akhtariev
             Evan Forbes
    Status: Draft
    Category: Wallet
    Created: 2026-12-06
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", "SHOULD NOT", "RECOMMENDED" and
"MAY" in this document are to be interpreted as described in BCP 14
[^BCP14] when, and only when, they appear in all capitals.

The terms "Mainnet", "Testnet", "Regtest", "block chain" and "expiry height"
are to be interpreted as described in the Zcash Protocol Specification
[^protocol].

The terms "wallet seed", "account" and "registered key derivation" are to be
interpreted as described in ZIP 32 [^zip-0032]. The terms "Unified Address",
"Unified Incoming Viewing Key" (UIVK), "Unified Full Viewing Key" (UFVK),
"Receiver" and "diversifier index" are to be interpreted as described in
ZIP 316 [^zip-0316]. This document writes "receiver" for a ZIP 316 Receiver.

The following terms come from other draft ZIPs:

Bonsai

: The hash-based signature scheme specified in the draft ZIP "Bonsai: A
  Post-Quantum Transparent Signature Scheme" [^draft-bonsai].

Mode

: The input to Bonsai key generation that selects the regular or the
  high-volume parameters [^draft-bonsai].

Signing budget

: The number of signatures that one Bonsai key can make at its stated
  security level [^draft-bonsai].

PQ receiver

: A receiver with typecode `0x04`, as specified in the draft ZIP
  "Post-Quantum Transparent Protocol" [^draft-pq-protocol]. Its data is a
  `scheme` byte and a 32-byte `commitment`.

Body

: The script that a PQ output commits to, as specified in the draft ZIP
  "Post-Quantum Transparent Protocol" [^draft-pq-protocol].

Single-key body

: The body $\mathtt{0x28} \,\|\, \mathsf{pk} \,\|\, \mathtt{0xba}$ for a
  Bonsai public key $\mathsf{pk}$ [^draft-pq-protocol].

PQ list

: The UIVK item with typecode `0x04` [^draft-pq-protocol]. It holds
  $N \geq 1$ entries $e_0, \ldots, e_{N-1}$. Each entry is the data of one
  PQ receiver.

This document defines the following terms:

Signer

: A party that holds a wallet seed, derives keys from it and signs
  transactions with those keys. A wallet application can be its own signer,
  or it can use a separate device as its signer.

Full wallet

: A wallet that has a signer for an account. A full wallet obtains the
  Bonsai public keys of the account from its signer.

Watch-only wallet

: A wallet that holds a UIVK for an account and has no signer for that
  account.

Signing request

: The data that a full wallet gives its signer so that the signer can sign
  a transaction.

Scope

: A number that separates the keys of an account by their use. Keys in
  scope 0, the *external scope*, are for receivers that a wallet gives out.
  Keys in scope 1, the *internal scope*, are for receivers that a wallet
  pays change to.

Key index

: The number of a key within one account and scope, from $0$ to
  $2^{31} - 1$ inclusive.

Key origin

: The tuple of network, account, scope, key index, scheme and mode that
  identifies one PQ key.

Watch

: A wallet watches a receiver when it looks for payments to that receiver.

Confirmations

: For a block in the block chain that a wallet has scanned, the number of
  blocks from that block to the last block of that chain. The count
  includes both of those blocks. A mined transaction has the confirmations
  of the block that contains it.

Settled payment

: A payment to a receiver by a transaction with at least
  $\mathsf{SettlementDepth}$ confirmations.

Window

: For one account and scope, the range of key indices
  $[\mathit{start}, \mathit{start} + W)$ that the section [Window] defines.
  The *window end* is $\mathit{start} + W$.

Issued

: An external key index is issued once the wallet has displayed or sent its
  receiver to any person or party, or once the wallet has seen a
  transaction, mined or not, that pays its receiver.

Reserved

: An internal key index is reserved from the time a wallet creates a
  transaction that pays change to the index, until a release condition in
  [Reservation of internal key indices] holds.

Signed

: A transaction is signed once any signer has signed any of its inputs.


# Abstract

This ZIP specifies how a Zcash wallet derives post-quantum (PQ) transparent
keys from a wallet seed. It also specifies how the wallet derives a PQ
receiver from each key, and how the wallet chooses which keys to give out
and to watch.

Keys come from a ZIP 32 registered subtree. The derivation path separates
the keys of an account into an external scope and an internal scope. The
wallet gives out receivers of the external scope, and pays change to
receivers of the internal scope. The Unified Address at diversifier index
$j$ holds the receiver of external key $j$. Entry $j$ of an exported PQ
list holds the same receiver, so a full wallet and a watch-only wallet
derive the same address at each index.

No party can derive a Bonsai public key from public data. A wallet that
restores an account from the seed therefore cannot search an unbounded
range of keys. Under this ZIP, a wallet gives out keys only below the end of
a window. Only settled payments determine where the window starts. A wallet
restored from the seed then watches every key that the original wallet gave
out.

Key generation takes several seconds on some hardware signers. This
version of the ZIP therefore adds the rules in [Initial restrictions]. Under
those rules, a wallet uses no key in the internal scope, and pays change to
an external receiver that it has already issued. A wallet that follows the
recommendation in [Initial restrictions] issues only external key index 0
of each account. The owners of this ZIP intend to remove these rules in a
later revision.


# Motivation

The draft ZIP "Post-Quantum Transparent Protocol" [^draft-pq-protocol]
defines transparent outputs that only a Bonsai signature can spend. It also
defines a Unified Address receiver and a UIVK item for such outputs. The
draft ZIP "Bonsai: A Post-Quantum Transparent Signature Scheme"
[^draft-bonsai] defines key generation from secret inputs. It does not
specify how a wallet derives those inputs from a seed. Without a common
derivation, a wallet that restores a seed with a different implementation
does not find the funds that the original wallet received.

Four properties of these keys need rules that ZIP 32 and BIP 44 [^bip-0044]
do not give:

* No party can derive a Bonsai public key from public data. A full wallet
  holds only the public keys that its signer has given it. A watch-only
  wallet holds only the receivers in its PQ list. A restore therefore needs
  a bound on the keys that the original wallet gave out, and the restore
  must be able to compute that bound from the block chain.
* Suppose that a wallet computes such a bound from mined payments. A chain
  reorganization can remove a mined payment. The wallet may already have
  given out receivers beyond the bound that the remaining payments give,
  and a later restore does not watch those receivers.
* A wallet that holds funds in PQ outputs pays change to its own PQ
  receivers. A hardware signer shows its user each payment to the user's
  own external receivers. The signer needs a way to tell change apart from
  such a payment.
* Under the draft ZIP "Post-Quantum Transparent Protocol", diversifier index
  $j$ selects entry $j$ of a PQ list. A full wallet and a watch-only wallet
  show the same address for index $j$ only if the full wallet places the
  receivers of its keys at the same indices.


# Privacy Implications

* A party that holds a PQ list can link all of its entries to one account,
  and so can link the payments to those receivers.
* Internal-scope receivers never appear in a Unified Address or a PQ list.
  A watch-only wallet sees the spends of the coins that it watches, because
  outpoints are public. It does not see change that returns to the wallet.
* An Orchard receiver in a Unified Address with a PQ receiver uses the same
  diversifier index as the PQ receiver. Suppose the wallet has also shown
  the Orchard receiver at that index in another address. An observer who
  holds both addresses can then link them.
* A wallet that asks a server for the payments to each watched receiver
  reveals its watched receivers to that server. The window bounds the
  number of receivers that the server can link in this way.
* Every party can link the payments to one reused receiver, because the
  block chain records each payment publicly.
* Under the rules in [Initial restrictions], a wallet that issues only
  external key index 0 of an account also pays the account's change to the
  receiver of that index. Every party can then link each payment to that
  receiver and each change output to that receiver to each other. A
  watch-only wallet with a PQ list for the account sees those change
  outputs.


# Requirements

* A software wallet and a hardware signer derive the same key and the same
  receiver from the same seed and key origin.
* No party can compute a key at one key origin from keys at other key
  origins without the seed. The one exception is a Testnet origin and a
  Regtest origin that agree in every other field: they give the same key.
* A signer can recognize a change output from its key origin.
* A full wallet and a watch-only wallet derive the same Unified Address at
  each diversifier index below the length of the watch-only wallet's PQ
  list.
* A wallet restored from the seed watches every receiver that the original
  wallet gave out or paid change to.
* A change of the window size or the settlement depth changes no key.


# Non-requirements

* Bodies other than the single-key body, such as threshold bodies for
  multisignature wallets.
* The protocol by which a wallet finds payments to its receivers.
* Accounting for the signing budget of a Bonsai key. The draft ZIP
  "Post-Quantum Transparent Wallets: Rules and Conformance Properties"
  [^draft-pq-wallet] covers it.
* Keys that do not come from a wallet seed, such as imported keys.


# Specification

## Parameters

A provisional value in the following table can change before this ZIP
leaves Draft status.

| Name | Value |
|------|-------|
| $\mathsf{ContextString}$ | The 25 ASCII bytes `Zcash PQ transparent keys`, with no terminating zero byte. Provisional. |
| $\mathsf{ZipNumber}$ | The number of this ZIP. Not yet assigned. |
| $\mathsf{SettlementDepth}$ | 100 blocks. Provisional. |
| $W_\mathsf{external}$ | 10. Provisional. |
| $W_\mathsf{internal}$ | 5. Provisional. |

## Key origin

A key origin has the following fields. This ZIP assigns the numeric values
of $\mathit{scope}$, $\mathit{scheme}$ and $\mathit{mode}$.

| Field | Values |
|-------|--------|
| $\mathit{network}$ | Mainnet, Testnet or Regtest |
| $\mathit{account}$ | The ZIP 32 account, from $0$ to $2^{31} - 1$ inclusive |
| $\mathit{scope}$ | 0 for the external scope, 1 for the internal scope |
| $\mathit{index}$ | The key index, from $0$ to $2^{31} - 1$ inclusive |
| $\mathit{scheme}$ | 1, for Bonsai |
| $\mathit{mode}$ | 0 for regular, 1 for high-volume |

The coin type $\mathit{coin\_type}$ of a key origin is the SLIP 44 coin type
[^slip-0044] of its network: 133 on Mainnet, and 1 on Testnet and Regtest.

A wallet MUST give the PQ keys of an account the same account number as the
shielded keys of that account.

All keys of one account use one mode. The following rules apply to the mode
of an account:

* A wallet MUST use the regular mode for an account unless its user has
  chosen the high-volume mode for that account.
* A wallet MUST record the mode of each account.
* A wallet that restores an account from the seed MUST use the regular mode
  for that account unless its user states that the account uses the
  high-volume mode.

## Key derivation

A signer derives the key-generation inputs of one key from a wallet seed
$\mathit{seed}$ and a key origin as follows:

1. Let $(\mathsf{sk}_\mathit{root}, \mathsf{c}_\mathit{root}) =
   \mathsf{RegKD}(\mathsf{ContextString}, \mathit{seed}, \mathsf{ZipNumber})$
   [^zip-0032-registered].
2. Let $(\mathsf{sk}_\mathit{coin}, \mathsf{c}_\mathit{coin}) =
   \mathsf{CKDreg}((\mathsf{sk}_\mathit{root}, \mathsf{c}_\mathit{root}),
   \mathit{coin\_type} + 2^{31}, [\,])$ [^zip-0032-registered-ckd].
3. Let $(\mathsf{sk}_\mathit{account}, \mathsf{c}_\mathit{account}) =
   \mathsf{CKDreg}((\mathsf{sk}_\mathit{coin}, \mathsf{c}_\mathit{coin}),
   \mathit{account} + 2^{31}, [\,])$.
4. Let $(\mathsf{sk}_\mathit{scope}, \mathsf{c}_\mathit{scope}) =
   \mathsf{CKDreg}((\mathsf{sk}_\mathit{account}, \mathsf{c}_\mathit{account}),
   \mathit{scope} + 2^{31}, [\,])$.
5. Let $\mathit{tag}$ be the 2 bytes $[\mathit{scheme}, \mathit{mode}]$,
   in that order.
6. Let $C = \mathsf{derive\_child\_cryptovalue}((\mathsf{sk}_\mathit{scope},
   \mathsf{c}_\mathit{scope}), \mathit{index} + 2^{31}, \mathit{tag})$
   [^zip-0032-cryptovalue]. $C$ is 64 bytes.
7. Let $K$ be bytes 0 to 39 of $C$, and let $S$ be bytes 40 to 59 of $C$.
   Discard bytes 60 to 63.

In the path notation of ZIP 32, the key is at
$m_\mathit{ctx} / \mathsf{ZipNumber}' / \mathit{coin\_type}' /
\mathit{account}' / \mathit{scope}' / \mathit{index}'[\mathit{tag}]$.

The signer then generates the Bonsai key from the secret $K$, the public
seed $S$, and the mode of the key origin, as specified in the draft ZIP
"Bonsai: A Post-Quantum Transparent Signature Scheme" [^draft-bonsai].

A signer MUST refuse to derive a key in each of the following cases:

* The seed is shorter than 32 bytes or longer than 252 bytes, the bounds
  that ZIP 32 gives for a wallet seed [^zip-0032].
* The account or the key index is $2^{31}$ or more.
* A field of the key origin has a value that the table in [Key origin] does
  not list.

A signer MUST keep $\mathit{seed}$, every intermediate $\mathsf{sk}$ and
$\mathsf{c}$, $C$ and $K$ secret.

## Provisional constants

While $\mathsf{ContextString}$ or $\mathsf{ZipNumber}$ is provisional, a
signer MUST NOT derive a Mainnet key under this ZIP, and a wallet MUST NOT
give out a Mainnet receiver for a key derived under this ZIP.

## Initial restrictions

The following rules apply under this version of this ZIP. The owners of
this ZIP intend to remove them in a later revision.

* A signer MUST NOT derive a key with $\mathit{scope} \geq 1$. A wallet
  MUST NOT request a key with $\mathit{scope} \geq 1$ from a signer.
* The rules in [Window] apply to the external scope only, with $W = 1$ in
  place of $W_\mathsf{external}$.
* It is RECOMMENDED that a wallet issue no external key index other than 0.
* When a wallet pays change to a PQ receiver, the wallet MUST pay it to the
  receiver of an issued external key index. That key MUST belong to the
  account of a PQ output that the transaction spends.

## Receiver derivation

A full wallet derives the PQ receiver of a key from the key's Bonsai public
key $\mathsf{pk}$ as follows:

1. Let $\mathsf{body}$ be the single-key body of $\mathsf{pk}$.
2. The receiver data is the byte $\mathit{scheme}$ followed by the 32 bytes
   $\mathsf{SHA256}(\mathsf{body})$ [^FIPS180].

A full wallet MUST derive in this way every receiver that it gives out for
a key derived under this ZIP.

## Unified Addresses

For each account and each diversifier index $j < 2^{31}$, a full wallet
derives the Unified Address at index $j$ that contains a PQ receiver as
follows:

* The PQ receiver is the receiver of the external key with key index $j$.
* The address MAY also contain an Orchard receiver. If it does, the Orchard
  receiver MUST be the account's Orchard receiver at diversifier index $j$.
  ZIP 316 requires every receiver of such an address to use the same
  diversifier index [^zip-0316].
* A wallet MUST NOT include an Orchard receiver at diversifier index $j$ if
  the wallet has shown that Orchard receiver in any other address.

A wallet MUST NOT include the receiver of an internal key in a Unified
Address.

## PQ list export

When a full wallet exports a UIVK with a PQ list for an account, the wallet
MUST set entry $e_j$ to the receiver of the external key with key index
$j$, for each $j$ from $0$ to $N - 1$. A wallet MUST NOT include the
receiver of an internal key in a PQ list. A full wallet SHOULD export every
entry below the window end of the external scope.

## Window

A wallet keeps one window for each account and scope. Let $W$ be
$W_\mathsf{external}$ for the external scope and $W_\mathsf{internal}$ for
the internal scope. Let $P$ be the set of key indices in the scope whose
receivers have received a settled payment. The wallet computes the window
start as follows:

1. Let $\mathit{start} = 0$.
2. If no index $p \in P$ satisfies
   $\mathit{start} \leq p < \mathit{start} + W$, the window start is
   $\mathit{start}$. Stop.
3. Otherwise, let $\mathit{start}$ be one more than the largest such $p$,
   and go to step 2.

The window is $[\mathit{start}, \mathit{start} + W)$.

A full wallet MUST follow these rules in each scope:

* The wallet MUST NOT issue an external key index, or reserve an internal
  key index, at or beyond the window end.
* The wallet MUST watch the receiver of every key index below the window
  end.
* A wallet that restores an account from the seed MUST watch the receiver
  of every key index below the window end. It MUST compute the window again
  each time it finds a settled payment.

A watch-only wallet MUST watch every entry of its PQ list.

## External key indices

A full wallet MUST store the record of each issued key index before it
shows the receiver of that index to any person or party. The record MUST
survive a restart of the wallet.

If every external key index below the window end is issued, a wallet has
no new receiver to give out. The wallet SHOULD tell its user that it can
give out a new receiver only after a payment settles. A wallet MUST NOT
show an issued receiver again unless the wallet has told its user that
payments to that receiver are publicly linked, and the user has agreed.

## Reservation of internal key indices

A wallet that creates a transaction which pays change to a PQ receiver
MUST pay that change to the receiver of an internal key, except while the
rules in [Initial restrictions] apply.

A signer MUST NOT present an output to its user as change unless both of
the following hold:

* The signing request contains a key origin with scope 1 for the output.
* The signer derives a receiver from that key origin, and that receiver's
  scheme and commitment equal the output's scheme and commitment.

When a wallet creates a transaction that pays change to an internal key
index, the wallet reserves that index. The index stays reserved until one
of the following release conditions holds:

* The wallet discards the transaction, and the transaction is not signed.
* The transaction is signed, it has a non-zero expiry height $E$, and the
  block at height $E$ has at least $\mathsf{SettlementDepth}$
  confirmations.

A signed transaction with an expiry height of zero meets neither release
condition, so its index stays reserved.

A wallet MUST NOT pay change to an internal key index in either of the
following cases:

* The index is reserved for another transaction.
* A mined transaction pays the receiver of the index.

A wallet MUST store the record of each reserved key index before it gives a
signing request for the transaction to a signer. The record MUST survive a
restart of the wallet.

## Test vectors

Test vectors will be added once $\mathsf{ContextString}$ and
$\mathsf{ZipNumber}$ are fixed.


# Rationale

<details>
<summary>

## Rationale for registered key derivation
</summary>

Registered key derivation gives PQ keys a subtree of their own, apart from
every other ZIP 32 tree [^zip-0032-registered]. Every level is hardened.
No public derivation exists for Bonsai keys, so a level without hardening
would offer nothing.

The derivation path ends in a tag. The tag holds the scheme and the mode.
A scheme that a later ZIP defines in the same output format gives new keys
under the same path. The full-width cryptovalue supplies all 60 bytes of
key-generation input in one operation.

Bonsai key generation already gives different public keys in the two modes
from the same inputs $K$ and $S$ [^draft-bonsai]. The mode is in the tag to
keep the public seed $S$ apart. A Bonsai public key is
$S \,\|\, \mathsf{PK.root}$. Without the mode in the tag, one key index
would give the same $S$ in both modes. The two public keys would then share
their first 20 bytes, and any observer could link them. The Bonsai draft
also requires the public seed of each key to be chosen independently of
every other key [^draft-bonsai].

The tag holds no derivation version. Registered key derivation gives each
ZIP number its own subtree [^zip-0032-registered]. A different derivation
would come from a new or revised ZIP, and so would use a different
subtree. A revision of Bonsai key generation changes the keys without any
change to this derivation, because the Bonsai draft requires such a
revision to change its own key label [^draft-bonsai]. A version byte would
also be one more field of the key origin. A wallet that restores a seed
would have to record that field for each account, or try every value.

The coin type level gives Mainnet keys a subtree apart from the keys of the
test networks. Testnet and Regtest share coin type 1, so one seed gives the
same PQ keys on both networks. ZIP 32 keys and BIP 44 keys of one seed are
also the same on Testnet and Regtest. Neither network holds value, so the
shared keys put no funds at risk. A signature does not carry over from one
network to the other unless the two networks use the same consensus branch
ID, because the transaction digest that a signature covers includes that
ID. A wallet therefore needs no network-specific value beyond the coin
type, and a local test network needs no value of its own.

The path and the tag follow the closed draft valargroup/zips#27
[^zips-27], with three changes: a scope level, and neither a version byte
nor a network byte in the tag. The derivation in the draft ZIP
"Post-Quantum Transparent Wallets: Rules and Conformance Properties"
[^draft-pq-wallet] has none of these changes, and so gives different keys.
</details>

<details>
<summary>

## Rationale for the default mode
</summary>

A verifier cannot tell the two modes apart, and a receiver hides its public
key. A wallet that restores an account from the seed therefore cannot learn
the account's mode from the block chain.

Watching a key requires its public key. A hardware signer sets up a regular
key in about 10 seconds. The same device needs about 20 minutes for a
high-volume key [^draft-bonsai]. A restore that watched the windows of both
modes would be impractical on such a device.

A regular key can make $2^{21}$ signatures within its signing budget
[^draft-bonsai]. Each spend of a coin uses one signature from the key of
the coin's receiver. A wallet that gives out a new receiver for each payment
therefore stays far below that budget. The high-volume mode serves a
receiver that takes a very large number of payments, such as the deposit
receiver of an exchange or the payout receiver of a mining pool. The
operators of such wallets keep the configuration of their accounts.

The regular mode is therefore the default, and a restore uses it unless the
user states otherwise.
</details>

<details>
<summary>

## Rationale for the scope level
</summary>

BIP 44 [^bip-0044] has a change level in its path. ZIP 32 [^zip-0032] has
external and internal scopes. The scope level of this ZIP follows both.
The scope level gives change keys of its own, for three reasons:

* A hardware signer can verify that an output is change. The signer derives
  a receiver from the key origin in the signing request and compares it
  with the output. A signer that finds scope 1 in a matching key origin can
  treat the output as change. The signer can then show each payment to the
  user's own external receivers, and hide change.
* Each scope has its own window. Change therefore cannot fill the window of
  the external scope while the wallet waits for payments to settle.
* A party that holds a PQ list learns no change receivers, because a PQ
  list holds external receivers only.

A wallet restored from the seed watches two windows instead of one. The
cost is small, because each window holds few keys.
</details>

<details>
<summary>

## Rationale for the address index
</summary>

Under the draft ZIP "Post-Quantum Transparent Protocol", diversifier index
$j$ selects entry $j$ of a PQ list [^draft-pq-protocol]. Suppose a full
wallet put the receiver of key $j$ in the address at some other diversifier
index. A watch-only wallet would then show a different address for key $j$
than the full wallet. Both wallets would still find the payments, but they
would disagree on the address of each payment. Under this ZIP, external key
$j$, entry $e_j$ and diversifier index $j$ always name the same receiver.

Under ZIP 316, an Orchard receiver in the same address uses diversifier
index $j$ too [^zip-0316]. A wallet may already have shown the Orchard
receiver at index $j$ in another address, such as a Unified Address that
also holds a P2PKH receiver. A wallet that showed that Orchard receiver
again would let an observer link the two addresses.
</details>

<details>
<summary>

## Rationale for the window and settlement
</summary>

A restore watches only the indices that the payments on the block chain
justify. Suppose that a payment without enough confirmations could move the
window, and that $W = 2$. After a payment to index 1, a wallet could issue
index 3. A reorganization could then remove the payment to index 1, and a
later payment could pay index 3. A restore would watch indices 0 and 1
only, and would never find the payment to index 3. A settled payment stays
on the block chain. A restore that follows settled payments therefore
reaches at least the window of the original wallet.

A restore can search for payments, compute the window again, and repeat
until it finds no new settled payment below the window end. The procedure
in [Window] gives the same window start as that search. The window start is
also the start of the first run of at least $W$ indices without a settled
payment, as in the address gap limit of BIP 44 [^bip-0044]. Consider a
settled payment to an index beyond such a run. That payment does not move
the window, because a restore would not find that payment.

The settlement depth of 100 blocks equals the depth at which the protocol
lets a coinbase output be spent [^protocol-txnconsensus]. The protocol
uses that depth so that a chain reorganization is unlikely to remove the
coinbase transaction after a transaction spends its output. The zebrad node accepts reorganizations of
up to 1,000 blocks (`MAX_BLOCK_REORG_HEIGHT` [^zebra-reorg]). After a
reorganization between 100 and 1,000 blocks deep, a wallet may have issued
receivers beyond the window that a restore watches. A restore with a larger
window still finds the payments to those receivers, so the funds are not
lost.

Once a wallet has issued every index in a window, it
issues no new index in that scope until a payment to an index in the window
has $\mathsf{SettlementDepth}$ confirmations.

The window and the settlement depth do not enter the derivation. A later
change to either value therefore changes no key.
</details>

<details>
<summary>

## Rationale for the window sizes
</summary>

The external window bounds the number of receivers that a server can link
when a wallet asks it for the payments to each receiver. The external window
also bounds how many receivers a wallet can give out before a payment
settles.

The internal window is small because a wallet pays an internal receiver in
a transaction that the wallet creates itself. An internal index receives no
payment only if that transaction is never mined. The release conditions in
[Reservation of internal key indices] let the wallet pay change to such an
index again.
</details>

<details>
<summary>

## Rationale for reservation of internal key indices
</summary>

Suppose a wallet never released an internal index after it created a
transaction that pays change to the index. The indices of abandoned
transactions would then fill the internal window. No payment to those
indices would ever settle, so the window would never move, and the wallet
could no longer pay change. Abandoned transactions are common with hardware
signers, where a user can decline to sign.

A wallet can pay change to an index again once no transaction that pays the
index can be mined. Nobody can mine an unsigned transaction. A signed
transaction can be mined in a block at or below its expiry height. After
that height, a reorganization of up to $\mathsf{SettlementDepth}$ blocks
can still include it. A signed transaction with an expiry height of zero
never expires, so it keeps its reservation.

An unsigned transaction reveals its change receiver to no party except the
signer. A signed transaction that expires unmined may have revealed its
change receiver to the nodes that relayed it. A later payment to the same
receiver then links two transactions, of which the block chain holds only
one. A wallet therefore pays change to a released index without asking its
user. A wallet never releases an external index, because another person may
hold its receiver.
</details>

<details>
<summary>

## Rationale for refusing to reuse an external receiver
</summary>

The block chain records every payment to a transparent receiver publicly
and permanently, so every party can link the payments to one reused
receiver. Under ZIP 315, a wallet obtains its user's consent before it
reveals such information [^zip-0315].
</details>

<details>
<summary>

## Rationale for the initial restrictions
</summary>

A signer computes the Bonsai public key of each key that a wallet issues,
watches or pays change to. On some hardware signers, the computation of one
regular-mode key can take more than 8 seconds [^draft-bonsai]. A wallet
that issued a new external key index for each payment, or paid change to a
new internal key in each transaction, would make its user wait that long
for each new key.

Under the rules in [Initial restrictions], a wallet derives no internal
key. The wallet pays change to an issued external receiver, so the wallet
derives no new key for a transaction.

The window of size 1 bounds the keys that a wallet watches. A wallet that
follows the recommendation watches external key index 0. Once a payment to
index 0 settles, the window end moves to 2, and the wallet also watches
index 1. Its signer therefore computes at most 2 keys for the account. A
wallet that restores the account from the seed computes the same keys. A
wallet that does not follow the recommendation can issue one new external
key index each time a payment to its last issued index settles. A signing request then holds no key
origin with $\mathit{scope} \geq 1$, so the signer presents no output as
change. The signer
shows the change output as a payment to the account's own external
receiver.

The rules in [Initial restrictions] have the following costs:

* A wallet that follows the recommendation pays every payment and every
  change output of an account to the receiver of external key index 0.
  Every party can link those outputs to each other.
* All spends of such an account use the signing budget of one key. A
  regular-mode key can make $2^{21}$ signatures [^draft-bonsai].
* Under [External key indices], a wallet shows an issued receiver again
  only after its user has agreed to the reuse of that receiver.
* A signer cannot tell change apart from a payment to its user's own
  external receiver.
* A watch-only wallet with the account's PQ list sees the account's
  change.

The derivation takes no input from these rules. The removal of these rules
in a later revision therefore changes no key. A receiver that a wallet
issued under these rules remains the receiver of the same key.
</details>


# Open questions

* **Constants.** $\mathsf{ContextString}$ and $\mathsf{ZipNumber}$ are
  provisional. Every change to either one changes every key.
* **Public seed.** valargroup/zips#38 [^zips-38] proposes that Bonsai key
  generation derive $S$ from $K$ and the mode. If that proposal is adopted,
  a signer derives only $K$ under [Key derivation].
* **Settlement depth.** A wallet that has issued every index in a window
  waits $\mathsf{SettlementDepth}$ blocks after the next payment before it
  can issue another index in that scope. A larger depth lengthens that
  wait. A smaller depth makes a restore miss payments after shallower
  reorganizations. The value of 100 blocks is below the 1,000-block
  reorganization limit of zebrad [^zebra-reorg].
* **Confirmations from the server.** A wallet that takes the chain tip
  height from its server can treat a recent payment as settled if the
  server reports a false tip. The draft ZIP "Post-Quantum Transparent
  Wallets: Rules and Conformance Properties" requires a wallet to count
  confirmations only over blocks that it has scanned itself, each block
  naming the block below it as its parent [^draft-pq-wallet]. It is open
  whether this ZIP should require the same.
* **Window sizes.** The values of $W_\mathsf{external}$ and
  $W_\mathsf{internal}$ await review.
* **Location of the window rule.** ZIP 315 [^zip-0315] specifies no gap
  limit for transparent addresses. The window and settlement rules of this
  ZIP could move to ZIP 315, which would apply them to legacy transparent
  addresses as well.
* **End of the initial restrictions.** The owners of this ZIP have not
  decided when to remove the rules in [Initial restrictions]. One possible
  condition is faster key generation on hardware signers.
* **Full viewing capability.** A UFVK may not hold a PQ item
  [^draft-pq-protocol], and under this ZIP a PQ list holds no internal
  receivers. A watch-only wallet therefore cannot see change from any key
  that a full wallet exports. A later proposal could add a list of internal
  receivers to the UFVK.


# Deployment

This ZIP specifies no consensus change. A wallet can use it on a network
once the draft ZIP "Post-Quantum Transparent Protocol" [^draft-pq-protocol]
is active there. [Provisional constants] restricts the use of this ZIP on
Mainnet until its constants are fixed. Every wallet and signer that
implements this version of this ZIP follows the rules in
[Initial restrictions].


# Reference implementation

None yet.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf)

[^protocol-txnconsensus]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later. Section 7.1.2: Transaction Consensus Rules](protocol/protocol.pdf#txnconsensus)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0032-registered]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section: Registered subtree root key generation](zip-0032.rst#registered-subtree-root-key-generation)

[^zip-0032-registered-ckd]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section: Registered child key derivation](zip-0032.rst#registered-child-key-derivation)

[^zip-0032-cryptovalue]: [ZIP 32: Shielded Hierarchical Deterministic Wallets. Section: Full-width child cryptovalue derivation](zip-0032.rst#full-width-child-cryptovalue-derivation)

[^zip-0315]: [ZIP 315: Best Practices for Wallet Implementations](zip-0315.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^draft-pq-protocol]: [Draft ZIP: Post-Quantum Transparent Protocol (zcash/zips#1518)](https://github.com/zcash/zips/pull/1518)

[^draft-bonsai]: [Draft ZIP: Bonsai: A Post-Quantum Transparent Signature Scheme (valargroup/zips#25)](https://github.com/valargroup/zips/pull/25)

[^draft-pq-wallet]: [Draft ZIP: Post-Quantum Transparent Wallets: Rules and Conformance Properties (valargroup/zips#45)](https://github.com/valargroup/zips/pull/45)

[^zips-27]: [Draft ZIP: Post-Quantum Transparent Key Derivation (valargroup/zips#27, closed)](https://github.com/valargroup/zips/pull/27)

[^zips-38]: [Derive the public seed in key generation (valargroup/zips#38)](https://github.com/valargroup/zips/pull/38)

[^zebra-reorg]: [Zebra: `MAX_BLOCK_REORG_HEIGHT` in `zebra-chain/src/parameters/constants.rs`](https://github.com/ZcashFoundation/zebra/blob/main/zebra-chain/src/parameters/constants.rs)

[^bip-0044]: [BIP 44: Multi-Account Hierarchy for Deterministic Wallets](https://github.com/bitcoin/bips/blob/master/bip-0044.mediawiki)

[^slip-0044]: [SLIP 44: Registered coin types for BIP-0044](https://github.com/satoshilabs/slips/blob/master/slip-0044.md)

[^FIPS180]: [FIPS 180-4: Secure Hash Standard (SHS). National Institute of Standards and Technology, August 2015.](https://csrc.nist.gov/pubs/fips/180-4/upd1/final)
