    ZIP: Unassigned
    Title: Bonsai: A Post-Quantum Transparent Signature Scheme
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Consensus / Wallet
    Created: Pending submission
    License: MIT


# Terminology

The key words "MUST", "MUST NOT" and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they
appear in all capitals.

* **SLH-DSA**: the stateless hash-based signature standard specified in
  FIPS 205 [^FIPS205], derived from SPHINCS+ [^SPHINCS+].
* **Randomizer**: a pseudorandom value hashed together with the message to
  form the message digest.
* **Position**: the bottom-layer one-time key, and the FORS instance under
  it, that the message digest selects.
* **FORS instance**: the k small hash trees of height a at one position,
  which together sign a message digest. FORS is a few-time signature
  scheme.
* **One-time key**: a Winternitz key that signs exactly one value.
* **XMSS tree**: a hash tree whose leaves are one-time keys.
* **Hypertree**: d layers of XMSS trees, in which each one-time key signs
  the root of a tree in the layer below, or a FORS public key in the bottom
  layer. The root of the single top tree is the public key.
* **Hypertree pruning**: a signer-side choice to sign only from a fixed
  subset of positions, retrying the randomizer until the message digest
  selects one. Verifiers accept both kinds of signature the same way (see
  "Hypertree pruning").
* **Regular profile**: the pruned signer, for hardware wallets and phones.
* **High-volume profile**: the unpruned signer, for exchanges, mining pools
  and other very active servers.
* **Public seed**: the first half of a public key. Every tree and chain
  hash of the key takes it as input.
* **Signing budget**: the number of signatures a key may make: 2²¹ for a
  regular key and 2²⁸ for a high-volume key.


# Abstract

This ZIP proposes Bonsai, a stateless hash-based signature scheme derived
from SPHINCS+, for authorizing spends of Zcash transparent outputs once
ECDSA can no longer be trusted. A public key is 40 bytes and a signature is
7,812 bytes. A hardware wallet sets up a key in under 10 seconds and signs
in about 9.

Bonsai keeps the structure of SLH-DSA with parameters sized for Zcash:
160-bit hash values from BLAKE2s and BLAKE2b, 18 FORS trees of height 10,
and a three-layer hypertree of heights 16, 8 and 8 from the top.

Hash-based signatures have a key lifetime property which establishes a
number of signatures threshold at which security starts to gradually
degrade. For this reason, we make one scheme serve two kinds of signer.
A regular signer has a shorter lifetime; it builds only part of the structure,
leading to faster key setup and signing. A high-volume signer performs full hashing;
it is tailored for exchanges, mining pools and other servers. Verifiers treat both the same.

The Post-Quantum Transparent Protocol draft [^draft-pq-protocol] specifies the application of this scheme.


# Motivation

Transparent Zcash spends use ECDSA. A sufficiently capable quantum computer
could derive an ECDSA private key from its public key and sign a spend. An
address can conceal a public key until spending, but a spend can expose the
key while another output remains locked to it. A recipient needs a way to
custody funds whose spending authority survives that exposure.

Hash-based signatures are the conservative choice for this. Their security
rests only on properties of hash functions, and Zcash already relies on
BLAKE2b for its transaction digests and proof of work, and on BLAKE2s in
Sapling [^protocol]. Lattice signatures such as ML-DSA are smaller, but rest on newer assumptions, and the
stateful hash-based schemes XMSS and LMS are unsafe when a wallet is
restored from its seed onto a second device, which wallets do routinely.
A stateless scheme in the SPHINCS+ family needs no record of past
signatures.

The standard SLH-DSA parameter sets do not fit Zcash's constraints. They
plan for 2⁶⁴ signatures per key, far more than any wallet makes. The small
sets take minutes to sign on a hardware wallet, and the fast sets at the
128- and 192-bit levels produce signatures of 17 to 36 kilobytes that every
node would relay and store.
This proposal sizes a SPHINCS+ variant for the signing counts that Zcash
and Ethereum keys have actually shown, and for signing on a hardware wallet
in under 15 seconds (see "Rationale").


# Privacy Implications

* **Profile.** A regular signer uses only positions whose 9 fixed bits are
  zero, and a high-volume signer uses all positions. After a few
  signatures from one key, an observer can tell which profile it uses, and
  so whether it more likely belongs to a hardware wallet or phone or to a
  service. A single signature has a 1 in 512 chance of looking regular when
  it is not.

# Requirements

* Security rests only on properties of BLAKE2s and BLAKE2b. Forging a
  signature costs a classical attacker about 2¹⁶⁰ hash evaluations, the
  margin derived in "Why 160-bit internal hash values?".
* A signer keeps no state: a key restored from its seed on any number of
  devices signs safely.
* A key keeps that security, on average over the signing histories it could
  have, for at least 2²¹ signatures made by a hardware wallet or phone, and
  at least 2²⁸ made by a server.
* On a Ledger Nano S Plus, key setup and 90% of signatures each take at most
  15 seconds, including transfer over USB.
* A key generated on a phone can be imported into a hardware wallet.
* A signature is under 8,500 bytes, and every valid signature on a message
  of a given length costs the verifier the same amount of hashing.

# Non-Requirements

* Transaction formats, scripts, address encodings, fees and limits. Those
  are specified by the Post-Quantum Transparent Protocol draft
  [^draft-pq-protocol].
* Derivation of keys from a wallet's seed phrase, and how a wallet
  generates addresses in advance and scans for them on recovery.

# Overview of the construction

This section is non-normative.

The scheme keeps the structure of SLH-DSA (SPHINCS+), as specified in
FIPS 205: a few-time signature at the bottom, and a stack of
one-time-signature trees above it that ties each signature back to the
public key. It departs from SLH-DSA in four ways. Every hash value except
the message digest is truncated to 20 bytes (see "Why 160-bit internal
hash values?" and "Choice of hash functions"). The one-time signatures use
a fixed digit sum instead of checksum chains (see "Fixed digit sum"). The sizes
are its own (see "Parameter selection"). And a signer may prune the
hypertree, which verifiers do not see (see "Hypertree pruning").

To sign a message, the scheme hashes it into a digest with a randomizer
and uses FORS to sign the digest. A hypertree of one-time-signature XMSS
trees then binds that FORS public key to the public key.

```mermaid
flowchart BT
  MSG["Message + randomizer"]
  FORS["FORS instance"]
  HT["Hypertree of XMSS trees"]
  PK["Public key"]
  MSG -->|"digest"| FORS
  FORS -->|"FORS public key"| HT
  HT -->|"top root"| PK
```

**FORS signs the message.** The message, the randomizer and the public key
are hashed into a digest. The digest is used in two ways:

1. It selects the position: which bottom-layer one-time key, and which
   FORS instance under it, signs.
2. It selects one leaf in each of the instance's 18 FORS trees.

The signature reveals the leaf secrets with the neighbouring hashes needed
to rebuild each tree's root, and the roots hash together into the
instance's FORS public key. FORS is a few-time scheme: an instance stays
safe for a handful of signatures and weakens gradually with more.

**The hypertree authenticates the FORS public key to the root public
key.** It is built from one-time signatures. A one-time key may sign only
one value: signing a second, different value exposes enough of its secret
to forge. So every one-time key in the hypertree has a single fixed job.
In the bottom layer it signs the FORS public key at its position, and in
each layer above it signs the root of one tree below. All of these values
come from the secret seeds, so using a position again produces the same
signature and reveals nothing new. The one-time keys are grouped into XMSS
trees stacked in layers. This lets a single top root, the public key,
cover every FORS instance while signing rebuilds only a few small trees.

**The verifier walks up from the message to the public key.** It rebuilds
the FORS public key from the revealed leaves, recovers the one-time public
key from its signature, rebuilds that tree's root from its neighbouring
hashes, and repeats up the layers until it reaches the public key. It
follows one path per tree and never rebuilds a whole tree. A signature
therefore contains the randomizer, then for each FORS tree the revealed
leaf secret and its neighbouring hashes, then for each layer from the
bottom up one one-time signature with its counter and the neighbouring
hashes of that layer's tree (see "Encoding").

**The scheme is stateless.** Every secret and tree is derived from the
key's secret seeds, and the message digest chooses the position, so the
signer keeps no record of what it has signed. The price is that a busy key
eventually uses some positions more than once, and each extra use reveals
more leaves of that FORS instance (see "Measuring FORS reuse").


# Specification

## Notation

All values are byte sequences unless stated otherwise. $\mathbb{B}^{\mathbb{Y}[n]}$
is the type of byte sequences of length $n$, and $\mathbb{B}^{\mathbb{Y}}$ the type
of byte sequences of any length.

* $x \,\|\, y$ is the concatenation of $x$ and $y$.
* $\mathsf{first20}(x)$ is the first 20 bytes of $x$.
* $\mathsf{be32}(i)$ is the integer $i$, with $0 \leq i < 2^{32}$, as 4 bytes in
  big-endian order. $\mathsf{be64}(i)$ is likewise 8 bytes.
* $\mathsf{zeros}(n)$ is $n$ zero bytes.
* $\mathsf{BLAKE2s}$ and $\mathsf{BLAKE2b}$ are the sequential hash functions
  BLAKE2s and BLAKE2b of RFC 7693 [^RFC7693], with outputs of 32 and 64
  bytes and no salt or personalization. The output length is never
  configured shorter: where 20 bytes are needed, $\mathsf{first20}$ is
  applied to the full output.
* $\mathsf{BLAKE2b}_K(x)$ is $\mathsf{BLAKE2b}$ keyed with $K$, of 20 or 40
  bytes, as RFC 7693 specifies: the length of $K$ is set in the parameter
  block, and $K$ padded with zeros to 128 bytes is processed as the first
  block, before the message $x$. Its output is 64 bytes. Every such $x$ in
  this specification is non-empty.
* An ASCII label is its literal bytes, without a terminator or length.
* Bits of a byte sequence are numbered from 0, most significant bit of
  each byte first. Bit 0 is the most significant bit of the first byte.
* Integers read from bits are unsigned and most significant bit first.

## Parameters

| Name | Value | Meaning |
|------|-------|---------|
| $n$ | 20 | Bytes in every hash value, secret and seed |
| $k$ | 18 | FORS trees per instance |
| $a$ | 10 | Height of each FORS tree |
| $d$ | 3 | Hypertree layers. Layer 0 is the bottom and layer 2 the top. |
| $h_0, h_1, h_2$ | 8, 8, 16 | Height of the XMSS trees in each layer |
| $h$ | 32 | Total height, $h_0 + h_1 + h_2$ |
| $g_0, g_1, g_2$ | 7, 7, 9 | Live height of each layer for a regular key, which builds only the leftmost $2^{g_\lambda}$ leaves of a tree |
| $\ell$ | 53 | Chains per one-time key, each carrying a digit from 0 to 7 |
| $\sigma$ | 232 | Required sum of the 53 digits |

The labels are the following ASCII strings:

| Label | Value | Length |
|-------|-------|-------:|
| $\mathsf{msgLabel}$ | `ZPQ-B2SB-160/FORS/v1` | 20 |
| $\mathsf{dgstLabel}$ | `ZPQ-B2SB-160/DGST/v1` | 20 |
| $\mathsf{digitLabel}$ | `ZPQ-B2SB-160/WOTS/v1` | 20 |
| $\mathsf{siblingLabel}$ | `ZPQ-B2SB-160/pruned-node/v1` | 27 |
| $\mathsf{keyLabel}$ | `ZPQ-B2SB-160/key/v1` | 19 |

$\mathsf{paramHash} : \mathbb{B}^{\mathbb{Y}[64]}$ is the constant
`c8ce70183b045a856d5bcbf135f346e0e3621f78eed239204c5fe17072a119e482ffece19df968d9443ac84164b2f608fa32b04a429de78b5cd286ef93dd63cf`.
It is the $\mathsf{BLAKE2b}$ hash of the parameter block $P$, which encodes
these parameters and labels and names the hash used for tree nodes (see
"Rationale for the secret seeds").

A key has one of two modes, encoded as a byte: $\mathsf{mode} = 0$ for the
regular profile and $\mathsf{mode} = 1$ for the high-volume profile.

## Addresses

An address $A : \mathbb{B}^{\mathbb{Y}[22]}$ names the role of one hash call
within a key:

$A = \mathsf{layer} \,\|\, \mathsf{be64}(\mathsf{tree}) \,\|\, \mathsf{type} \,\|\, \mathsf{be32}(w_1) \,\|\, \mathsf{be32}(w_2) \,\|\, \mathsf{be32}(w_3)$

where $\mathsf{layer}$ and $\mathsf{type}$ are single bytes. This is the
compressed address of FIPS 205 [^FIPS205], with the same type numbers:

| Type | Used for | $(w_1, w_2, w_3)$ |
|-----:|----------|-------------------|
| 0 | One-time chain step, and the digit hash | (leaf, chain, step) |
| 1 | Compressing one-time chain ends into a one-time public key | (leaf, 0, 0) |
| 2 | Hypertree node | (0, height, index) |
| 3 | FORS leaf or node | (hypertree leaf, height, index) |
| 4 | Compressing FORS roots into a FORS public key | (hypertree leaf, 0, 0) |
| 5 | One-time secret | (leaf, chain, 0) |
| 6 | FORS secret | (hypertree leaf, 0, index) |

For types 3, 4 and 6, $\mathsf{layer}$ is 0, $\mathsf{tree}$ and "hypertree leaf"
name the bottom-layer one-time key at the signature's position, and FORS
indices count across all 18 trees: the node at height $j$ and position $i$
of tree $t$ has index $t \cdot 2^{a - j} + i$.

## Hash functions

Let $S : \mathbb{B}^{\mathbb{Y}[20]}$ be the key's public seed.

* $\mathsf{F}(A, X) = \mathsf{first20}(\mathsf{BLAKE2s}(S \,\|\, \mathsf{zeros}(44) \,\|\, A \,\|\, X))$
  for $X : \mathbb{B}^{\mathbb{Y}[20]}$. Its input is 106 bytes.
* $\mathsf{H}(A, L, R) = \mathsf{first20}(\mathsf{BLAKE2s}(S \,\|\, \mathsf{zeros}(44) \,\|\, A \,\|\, L \,\|\, R))$
  for $L, R : \mathbb{B}^{\mathbb{Y}[20]}$. Its input is 126 bytes: the
  padded public seed, then a single block of 62 bytes.
* $\mathsf{T}(A, X) = \mathsf{first20}(\mathsf{BLAKE2b}(S \,\|\, \mathsf{zeros}(108) \,\|\, A \,\|\, X))$
  for $X$ of 18 or 53 values of 20 bytes. Its input is 510 or 1,210 bytes.
* The node at height $j \geq 1$ and index $i$ of a hash tree is
  $\mathsf{H}(A, L, R)$, where $L$ and $R$ are the nodes at height
  $j - 1$ with indices $2i$ and $2i + 1$, and $A$ has words
  $(0, j, i)$ for a hypertree node or (hypertree leaf, $j$, index) for a
  FORS node.

The first block of every $\mathsf{F}$, $\mathsf{H}$ and $\mathsf{T}$ input is the padded
public seed, and it is never the last block. An implementation can compute
the hash state after that block, including BLAKE2's byte counter, once per
key and reuse it. BLAKE2 marks the last block of an input, and each input
has exactly one: the 128-byte input of $D$ below is a single block,
processed as the last one.

**Root from a path.** Given a node $N$ at height 0 and index $x$ of a hash
tree, and its sibling nodes $P_1, \ldots, P_m$ from the bottom up, the node
above it at height $m$ is computed as follows. For each $j$ from 1 to $m$,
the pair is $N \,\|\, P_j$ if $x$ is even and $P_j \,\|\, N$ otherwise; then $x$
becomes $x \gg 1$, and $N$ becomes $\mathsf{H}$ of the pair, its first value
as $L$ and its second as $R$, at the address of the node at height $j$ and
index $x$.

**Message digest.** For a public key $\mathsf{PK} : \mathbb{B}^{\mathbb{Y}[40]}$,
a randomizer $R : \mathbb{B}^{\mathbb{Y}[20]}$ and a message
$M : \mathbb{B}^{\mathbb{Y}}$:

* $I = \mathsf{BLAKE2b}(\mathsf{msgLabel} \,\|\, R \,\|\, \mathsf{PK} \,\|\, M)$,
  with an input of $80 + |M|$ bytes;
* $D = \mathsf{BLAKE2b}(\mathsf{dgstLabel} \,\|\, R \,\|\, S \,\|\, I \,\|\, \mathsf{zeros}(4))$,
  with an input of exactly 128 bytes.

Bits $[10t, 10t + 10)$ of $D$, for $t$ from 0 to 17, are the FORS leaf index
$i_t$ of tree $t$. Bits $[180, 212)$ are the position $J$, an integer with
$0 \leq J < 2^{32}$. The remaining 300 bits are not used.

**Position.** At layer $\lambda$ with height $h_\lambda$, an index $J_\lambda$
names tree $J_\lambda \gg h_\lambda$ and leaf $J_\lambda \bmod 2^{h_\lambda}$.
$J_0 = J$, and $J_{\lambda+1} = J_\lambda \gg h_\lambda$, so that layer 2 has
the single tree 0.

**Digit hash.** For the value $V : \mathbb{B}^{\mathbb{Y}[20]}$ signed by the
one-time key at a layer, tree and leaf, and a counter $c$ with
$0 \leq c < 2^{32}$:

$G = \mathsf{first20}(\mathsf{BLAKE2s}(\mathsf{digitLabel} \,\|\, S \,\|\, A \,\|\, V \,\|\, \mathsf{be32}(c)))$

where $A$ has that layer and tree, type 0 and words (leaf, 0, 0). Its input
is 86 bytes. $G$ is *valid* when its bit 0 is zero and its digits sum to
$\sigma$. Its digits $m_0, \ldots, m_{52}$ are bits $[1, 160)$ read as 53
three-bit integers, $m_i$ being bits $[1 + 3i, 4 + 3i)$.

**Pseudorandom functions.**

* Randomizer candidate $c$:
  $\mathsf{first20}(\mathsf{BLAKE2b}_{\mathsf{SK.prf}}(S \,\|\, \mathsf{msgLabel} \,\|\, M \,\|\, \mathsf{be32}(c)))$.
* Derived sibling at address $A$:
  $\mathsf{first20}(\mathsf{BLAKE2b}_{\mathsf{SK.prf}}(S \,\|\, \mathsf{siblingLabel} \,\|\, A))$.

<details>
<summary>

### Rationale for the hash inputs
</summary>

No two hash calls can share an input. The calls are:

| Call | Hash | Input, in order | Bytes |
|------|------|-----------------|------:|
| $\mathsf{F}$ | $\mathsf{BLAKE2s}$ | $S$, 44 zero bytes, $A$, one value | 106 |
| Digit hash | $\mathsf{BLAKE2s}$ | $\mathsf{digitLabel}$, $S$, $A$, $V$, counter | 86 |
| $\mathsf{H}$ | $\mathsf{BLAKE2s}$ | $S$, 44 zero bytes, $A$, left and right child | 126 |
| $\mathsf{T}$ | $\mathsf{BLAKE2b}$ | $S$, 108 zero bytes, $A$, then 18 or 53 values | 510 or 1,210 |
| $I$ | $\mathsf{BLAKE2b}$ | $\mathsf{msgLabel}$, $R$, $\mathsf{PK}$, $M$ | 80 + length of $M$ |
| $D$ | $\mathsf{BLAKE2b}$ | $\mathsf{dgstLabel}$, $R$, $S$, $I$, 4 zero bytes | 128 |
| Parameter block | $\mathsf{BLAKE2b}$ | $P$ | 182 |
| Secret seeds | $\mathsf{BLAKE2b}$ keyed by $K$, 40 bytes | $\mathsf{keyLabel}$, mode, role, $\mathsf{paramHash}$ | 85 |
| Randomizer | $\mathsf{BLAKE2b}$ keyed by $\mathsf{SK.prf}$, 20 bytes | $S$, $\mathsf{msgLabel}$, $M$, counter | 44 + length of $M$ |
| Derived sibling | $\mathsf{BLAKE2b}$ keyed by $\mathsf{SK.prf}$, 20 bytes | $S$, $\mathsf{siblingLabel}$, $A$ | 69 |

The byte counts leave out the key of a keyed call.

The three $\mathsf{BLAKE2s}$ calls differ in length. Within $\mathsf{F}$, within
$\mathsf{H}$ and within $\mathsf{T}$, the address differs in type or words, and
the two uses of $\mathsf{T}$ also differ in length. The digit hash shares its address with the
first step of the first chain of the same one-time key, so only its label
and length set it apart from $\mathsf{F}$.

A keyed call starts from a different hash state than an unkeyed one,
because BLAKE2 sets the key length in its parameter block [^RFC7693]: 0
for the unkeyed calls, 40 for the seed derivation and 20 for the
randomizer and the derived siblings. The states differ even where two
padded keys are the same bytes. The mode and role bytes separate the four
seed derivations. The two calls under $\mathsf{SK.prf}$ start with $S$ and
then differ in their labels.

Among the unkeyed $\mathsf{BLAKE2b}$ calls, $I$ and $D$ begin with different
labels, and $P$ with the bytes 0, 0, 0, 20. $\mathsf{T}$ is longer than $P$
and $D$. For $I$ to share an input with $\mathsf{T}$, the public seed of
that $\mathsf{T}$ call would have to equal $\mathsf{msgLabel}$, and bytes 20
to 79 of $I$, which hold the randomizer and the public key, would all have
to be zero, since $\mathsf{T}$ pads its seed with zeros up to byte 127.
Within one key that cannot happen: its seed would be both the label and
zero. Across two keys it needs a public key whose root is all zero, and a
valid tree with a fixed root needs a preimage of $\mathsf{H}$.

The randomizer comes before the message in $I$, so two messages whose hash
states collide partway through do not stay collided under a new randomizer.
The public key enters $I$, so one message gets unrelated digests under
different keys. The four zero bytes in $D$ are a digest-grinding counter
fixed at zero, since this parameter set does no grinding (see "Motivation
for each parameter").
They make the input of $D$ exactly one $\mathsf{BLAKE2b}$ block.

$\mathsf{F}$ and $\mathsf{H}$ pad the public seed to one $\mathsf{BLAKE2s}$ block,
and $\mathsf{T}$ to one $\mathsf{BLAKE2b}$ block, so a signer and a verifier
compute each hash state after that block once per key. The rest of an
$\mathsf{H}$ input, a 22-byte address and two 20-byte children, is 62 bytes
and fits the one remaining block. "Security analysis" says why that
matters.
</details>

## Key generation

Key generation takes a secret $K : \mathbb{B}^{\mathbb{Y}[40]}$, the public
seed $S : \mathbb{B}^{\mathbb{Y}[20]}$ and a mode.

$K$ MUST be kept secret. It MUST be either chosen uniformly at random for
each key, or derived from the wallet's secrets by a pseudorandom function
under a derivation path used for no other key.

$S$ MUST be either chosen uniformly at random for each key, independently of
every other key, or derived from the wallet's secrets by a pseudorandom
function under a derivation path used for no other key. No party other than
the key's owner may choose or influence it. A wallet MUST retain the mode
with the secrets from which the key was generated, since the same inputs
give a different key in the other mode.

**Secret seeds.** For $\mathsf{role} = 0$ and $\mathsf{role} = 1$:

$\mathsf{first20}(\mathsf{BLAKE2b}_{K}(\mathsf{keyLabel} \,\|\, \mathsf{mode} \,\|\, \mathsf{role} \,\|\, \mathsf{paramHash}))$

where $\mathsf{mode}$ and $\mathsf{role}$ are single bytes. Role 0 gives
$\mathsf{SK.seed}$ and role 1 gives $\mathsf{SK.prf}$, each of type
$\mathbb{B}^{\mathbb{Y}[20]}$.

A later revision that changes anything $\mathsf{paramHash}$ does not cover,
such as the hash functions, the address layout or how digits are read, MUST
change $\mathsf{keyLabel}$.

<details>
<summary>

### Rationale for the secret seeds
</summary>

**Parameter block.** $\mathsf{paramHash} = \mathsf{BLAKE2b}(P)$, where
$P : \mathbb{B}^{\mathbb{Y}[182]}$ lists every value that decides which value
a one-time key signs and which digits it reveals. Every integer is
$\mathsf{be32}$, and every label, and the name of the tree-node hash, is
$\mathsf{be32}$ of its length followed by its ASCII bytes. Heights are listed
bottom layer first.

| Offset | Bytes | Field | Value |
|-------:|------:|-------|------:|
| 0 | 4 | Hash value size in bytes | 20 |
| 4 | 4 | FORS trees | 18 |
| 8 | 4 | FORS tree height | 10 |
| 12 | 4 | Grinding bits | 0 |
| 16 | 4 | Hypertree layers | 3 |
| 20 | 4 | Layer 0 height | 8 |
| 24 | 4 | Layer 0 live height for a regular key | 7 |
| 28 | 4 | Layer 1 height | 8 |
| 32 | 4 | Layer 1 live height for a regular key | 7 |
| 36 | 4 | Layer 2 height | 16 |
| 40 | 4 | Layer 2 live height for a regular key | 9 |
| 44 | 4 | Bits per digit | 3 |
| 48 | 4 | Chains per one-time key | 53 |
| 52 | 4 | Required digit sum | 232 |
| 56 | 4 | Leading digit-hash bits required to be zero | 1 |
| 60 | 4 | Counter bytes | 4 |
| 64 | 24 | Message label | $\mathsf{msgLabel}$ |
| 88 | 24 | Digest label | $\mathsf{dgstLabel}$ |
| 112 | 24 | Digit label | $\mathsf{digitLabel}$ |
| 136 | 31 | Derived sibling label | $\mathsf{siblingLabel}$ |
| 167 | 15 | Name of the hash for tree nodes | `BLAKE2s-256` |

Several values in $P$, such as the digit sum and the live heights, change
no byte of a signature. Without $P$ in the derivation, a parameter set
retuned in one of them would make the same one-time keys sign different
values or reveal different digits, which breaks a one-time key (see "Fixed
digit sum"). With it, a retuned parameter set has different keys. The hash
used for tree nodes is such a value: this scheme first hashed them with
BLAKE2b under the same labels, and a one-time key shared between the two
would sign roots computed both ways. Naming the hash in $P$ gives the two
unrelated one-time keys from the same secret.

Both secret seeds come from the whole of $K$, and the role byte separates
them. A regular key's derived siblings come from $\mathsf{SK.prf}$ and enter
the roots that one-time keys derived from $\mathsf{SK.seed}$ sign, so the two
seeds must never be paired differently. Deriving both from one secret makes
that impossible. The reference implementation takes $K$ as two 20-byte
halves.

The secret seeds, the randomizer and the derived siblings use BLAKE2b's
own keyed mode rather than HMAC. HMAC pads a short key with zeros, so to
it a 20-byte key and the same key followed by 20 zero bytes are one key.
BLAKE2 sets the key length in its parameter block, so they give different
functions [^RFC7693]. No weakness of HMAC is assumed, and none is known to
affect this scheme. The keyed mode is the one the analysis of BLAKE2's
modes covers [^LMN17], and it takes one pass over its input where HMAC
takes two. Only signers make these calls, so the choice does not affect
verification.
</details>

**One-time keys.** The secret of chain $i$ of a one-time key is
$\mathsf{F}(A, \mathsf{SK.seed})$, with $A$ of type 5 at that key's layer and
tree and words (leaf, $i$, 0). Chain step $s$, for $s$ from 0 to 6, applies
$\mathsf{F}$ with type 0 and words (leaf, $i$, $s$). The end of a chain is its
secret after all seven steps. The one-time public key, a leaf of the
hypertree, is $\mathsf{T}$ over the 53 chain ends in order, with type 1 and
words (leaf, 0, 0).

**Derived siblings.** A regular key does not build the right half of the
hash tree above its live height in any layer. In its place it uses the
derived sibling at the address of type 2, at that layer and tree, with
words $(0, j, 1)$, for each height $j$ from $g_\lambda$ to $h_\lambda - 1$. Its
own nodes at those heights all have index 0.

**Public key.** The top tree is layer 2, tree 0.

* For a high-volume key, the root $\mathsf{PK.root}$ is the root of the full
  top tree of $2^{16}$ leaves.
* For a regular key, build leaves 0 to 511 and fold them into the node at
  height 9 and index 0. Then for each height $j$ from 9 to 15, combine the
  current node, as the left child, with the derived sibling at words
  $(0, j, 1)$, into the node at height $j + 1$ and index 0. The node at
  height 16 is $\mathsf{PK.root}$.

The public key is $\mathsf{PK} = S \,\|\, \mathsf{PK.root}$, of type
$\mathbb{B}^{\mathbb{Y}[40]}$.

## Signing

A signature is computed from $\mathsf{SK.seed}$, $\mathsf{SK.prf}$, $\mathsf{PK}$,
the mode and a message $M : \mathbb{B}^{\mathbb{Y}}$.

The message is signed as given. It is not hashed beforehand, and no
context string or length is added to it. A transparent spend uses the
message defined by the Post-Quantum Transparent Protocol draft
[^draft-pq-protocol]. Any other protocol that uses this scheme defines its
own $M$, and is responsible for keeping the messages it signs for
different purposes distinct.

1. **Randomizer and position.** For $c$ from 0 upward, let $R$ be randomizer
   candidate $c$, and compute $D$, the indices $i_t$ and the position $J$.
   A high-volume signer takes candidate 0. A regular signer takes the first
   candidate for which $J \mathbin{\&} \mathtt{0xFE008080} = 0$, that is, bits
   25 to 31, 15 and 7 of $J$ are zero, counting from the least significant
   bit. If no $c < 2^{32}$ qualifies, signing fails.
2. **FORS.** At the bottom-layer tree $J \gg 8$ and leaf $J \bmod 256$, for each
   tree $t$ from 0 to 17, let $x = 1024t + i_t$. The secret is
   $\mathsf{F}(A, \mathsf{SK.seed})$ with type 6 and words (hypertree leaf, 0, $x$),
   and its leaf is $\mathsf{F}$ of the secret with type 3 and the same words.
   Output the secret and its 10 sibling nodes from the leaf up. Compute the
   18 roots and compress them, in order, with $\mathsf{T}$ at type 4. The result
   is the first signed value $V$.
3. **Hypertree.** For each layer $\lambda$ from 0 to 2, take the tree and leaf
   from $J_\lambda$. Find the smallest counter $c$ for which the digit hash of
   $V$ is valid; if there is none below $2^{32}$, signing fails. Output
   $\mathsf{be32}(c)$, then chain $i$'s secret advanced by $m_i$ steps for each
   $i$, then the $h_\lambda$ sibling nodes from the leaf up. A regular signer
   builds the live subtree of each tree and uses derived siblings above it;
   a high-volume signer builds every tree in full. Set $V$ to the root of
   the tree.

A signer MUST use the smallest qualifying counter in step 3, at every layer
of every signature. A parallel search MUST return the smallest qualifying
counter, not the first one any worker finds, and an interrupted search MUST
NOT resume past a counter it has not checked. Verifiers do not check this
rule (see "Fixed digit sum").

A signer MUST compute $R$ itself as specified in step 1, and MUST NOT sign
with a randomizer chosen by another party.

A signer need not rebuild a tree for every signature. It may keep the nodes
of a tree it has built, in practice the top tree, in a cache, including one
held by another device. A signer that takes sibling nodes from a cache MUST
check that the path they form leads to its own $\mathsf{PK.root}$ before
releasing any part of a signature that depends on them.

**Signing budget.** A signer MUST NOT make more than $2^{21}$ signatures with
a regular key or $2^{28}$ with a high-volume key, counted across all copies
of the key. Nothing in a signature shows how many signatures its key has
made, so no verifier can enforce the budget. A signer that could exceed the
regular budget SHOULD use a high-volume key. A signer that could exceed the
high-volume budget MUST count its signatures in storage that survives
restarts and restores and is shared by every copy of the key, and MUST stop
or move to a new key at the budget.

The budget is not a cliff. Past it a key loses security gradually: a regular
key at eight times its budget still holds about 141 bits (see "Measuring
FORS reuse"). No single signature is unsafe, which is the difference from a
stateful scheme, where signing twice from one state can break the key.

## Verification

Given a public key, a message $M$ and a signature, a verifier:

1. Rejects unless the public key is exactly 40 bytes and the signature
   exactly 7,812 bytes, and splits the public key into $S$ and
   $\mathsf{PK.root}$.
2. Computes $D$ with the signature's first 20 bytes as $R$, the public key
   as given and the exact message $M$, and reads the indices $i_t$ and the
   position $J$.
3. Recovers the FORS public key. Every address in this step has layer 0,
   tree $J \gg 8$ and, as its hypertree leaf, $J \bmod 256$. For each tree
   $t$ from 0 to 17, in order, it reads a secret and 10 siblings. With
   $x = 1024t + i_t$, the leaf is $\mathsf{F}$ of the secret at type 3 with
   words (hypertree leaf, 0, $x$), and the root of tree $t$ is the root
   from the path of that leaf, at index $x$, with those siblings. $V$ is
   $\mathsf{T}$ of the 18 roots in order, at type 4.
4. Recovers each layer's root. For each layer $\lambda$ from 0 to 2, with
   the tree and leaf that $J_\lambda$ names (see "Position"), it reads the
   4-byte counter and rejects unless the digit hash of $V$ is valid. For
   each chain $i$ from 0 to 52, in order, it reads a chain value and
   applies chain steps $m_i$ to 6 to it; a chain value with $m_i = 7$ is
   left as it is. The one-time public key is $\mathsf{T}$ of the 53 results
   in order, at type 1. The new $V$ is the root from the path of that key,
   at the leaf's index, with the layer's $h_\lambda$ siblings.
5. Accepts if and only if the final $V$ equals $\mathsf{PK.root}$.

A verifier MUST NOT reject a signature because its position is not one a
regular signer uses, or because its counter is not the smallest qualifying
one.

Every valid signature costs the verifier 139 chain steps and one digit hash
per layer, $53 \cdot 7 - 232 = 139$.

## Encoding

A public key is $S \,\|\, \mathsf{PK.root}$, 40 bytes. A signature is 7,812
bytes, laid out as follows, with offsets zero-based and the end excluded.
There are no headers, length prefixes, optional fields or trailing bytes.

| Bytes | Field |
|-------|-------|
| 0–20 | Randomizer $R$ |
| 20–3,980 | 18 FORS proofs of 220 bytes: the secret, then 10 siblings |
| 3,980–5,044 | Layer 0: counter, then 53 chain values |
| 5,044–5,204 | Layer 0: 8 siblings |
| 5,204–6,268 | Layer 1: counter, then 53 chain values |
| 6,268–6,428 | Layer 1: 8 siblings |
| 6,428–7,492 | Layer 2: counter, then 53 chain values |
| 7,492–7,812 | Layer 2: 16 siblings |

The size is $20 + 20k(a + 1) + d(4 + 20\ell) + 20h = 20 + 3{,}960 + 3{,}192 + 640 = 7{,}812$.


# Deployment

Deployment of this scheme for transparent spends is specified by the
Post-Quantum Transparent Protocol draft [^draft-pq-protocol]. That draft
schedules it as part of NU8. An external audit of this scheme is in
progress, and deployment depends on its outcome.


# Rationale

## How the timings were taken

Every hardware-wallet time given for Bonsai in this document comes from one
measurement: a physical Ledger Nano S Plus running the complete signer, with
hand-written Thumb-2 code for $\mathsf{F}$ and $\mathsf{H}$. It set up a
regular key in 9.6 s, the median of three setups, and signed ten messages in
8.4 s at the median and 9.5 s at the 90th percentile, including the transfer
over USB
[^Bonsai-measurements]. Key setup builds the 512 one-time keys of the top
tree. The device streams them to the host as it builds them, and before each
signature it checks the path the host returns against its own root (see
"Signing").

Where another scheme or another hash function is compared with Bonsai on
the device, both ran in one benchmark and the result is given as a ratio.
Those benchmarks used earlier builds, whose absolute times differ from the
figures above.

On a laptop, the reference implementation signs in 16 ms with a regular key
and 25 ms with a high-volume key at the median, sets up a high-volume key in
0.2 s on all its cores, and verifies a signature in 62 µs on one
[^laptop-timing].

## Security analysis

The goal is existential unforgeability under chosen-message attack: an
attacker who sees signatures on messages of its choice cannot sign any
other message, while the key stays within its signing budget. The target
is 160 bits against a classical attacker: a forger's single guess succeeds
with probability about 2⁻¹⁶⁰, a 1 in 2.4 trillion chance a year against the
attacker assumed in "Why 160-bit internal hash values?".

SPHINCS+ is proven unforgeable, including against quantum attackers, from
a few properties of its hash functions and of the pseudorandom function
that derives its secrets [^SPHINCS+] [^HK22]. Bonsai keeps that
construction and changes the four things listed in "Overview of the
construction". The argument here is the SPHINCS+ one, with a step added
for each change. It assumes of BLAKE2 what that proof assumes of its
hashes: $\mathsf{F}$, $\mathsf{H}$ and $\mathsf{T}$, with the public seed and address as
part of their input, resist preimages and second preimages when the
attacker has many targets at once, in the forms that proof defines
[^HK22]; the keyed calls and $\mathsf{F}$ on a secret input are
pseudorandom functions; and the message digest behaves as a random
function of its input. Two smaller differences come with the four changes
and are covered where they arise: the randomizer is always derived from
the secret and the message, as in the deterministic variant of FIPS 205,
and a regular signer searches for it; and the secret seeds are derived
with the signer profile as an input.

A verifier walks from the message digest to the public key through FORS
leaves, one-time chains and tree nodes. A forged signature that reaches the
right root must leave the values the signer produced somewhere on that
walk, and where it rejoins them it shows one of the five things below. Each
is sized to cost 160 bits.

* **Output width (second-preimage resistance).** An attacker who can
  choose both inputs to a hash with $b$ output bits can find a collision in about
  $2^{b/2}$ evaluations by comparing every result with every other result.
  Two properties of Bonsai explain why this birthday attack does not help
  a forger against an honest key.

    * **Unpredictability.** The signer derives the tree values from secret
      seeds that the attacker cannot predict. A forger cannot choose both
      sides of a collision. To change a branch while preserving the root,
      the forger must find different children that produce an existing
      parent value.
    * **Separation.** Each node has a unique address. The verifier hashes
      that address together with the children. A match at a different
      address is useless, so each guess can target only the honest value
      at that address [^HRS16].

    Under the ideal compression model, a fresh guess at that address succeeds
    with probability $2^{-b}$. Finding a second preimage therefore takes about
    $2^b$ classical evaluations, or $2^{160}$ for a Bonsai parent. FIPS 205 makes
    the same assumption about its truncated hashes [^FIPS205]. Published
    analyses of BLAKE2 reach reduced-round versions or its compression
    function taken alone [^GKNWW14] [^EFK15].

* **Internal state (DM-SPR).** When a hash processes several blocks, an
    attacker may be able to make inputs with different addresses reach the
    same intermediate state. The attacker can then append the same suffix
    to each and share the search across targets [^PKC22].

    **Why BLAKE2s is sufficient for tree nodes.** After processing the public
    seed, $\mathsf{H}$ hashes the 22-byte address and both 20-byte children
    in one final compression. Those 62 bytes fit in a 64-byte BLAKE2s block.
    The public seed fixes the only state between blocks. The attacker has
    no intermediate state they can vary, collide and then extend. This
    preserves address separation against the attack above. Chain steps and
    FORS leaves ($\mathsf{F}$) already use the same construction with a
    42-byte final input. FIPS 205 likewise uses SHA-256 at 128 bits, where
    a parent fits in one block after the seed block, and SHA-512 at higher
    levels, where it no longer fits [^FIPS205].

    The 18 FORS roots and the 53 chain ends of a one-time key each span
    several blocks. Bonsai uses BLAKE2b for $\mathsf{T}$ to give these
    longer inputs a wider margin [^LMN17]. A generic collision in the
    512-bit chaining state costs about $2^{256}$ evaluations, compared
    with $2^{128}$ for a 256-bit state. The SHA-256 SPHINCS+ parameter
    sets for NIST category 5 lost about 40 bits through their internal
    state [^PKC22].

    Deriving a chain or leaf secret also takes one BLAKE2s compression
    after the public seed block. The digit hash's first block holds a label,
    the public seed, the address and only the first two bytes of the signed
    value. For a fixed seed and address, an attacker can reach at most
    $2^{16}$ states there, too few for a generic collision attack.

* **Interleaved target subset resilience (ITSR) of the message digest.**
  Each signature reveals one leaf in each FORS tree at the position its
  digest selects. The forger has found a message whose digest selects a
  position and leaves that are all already revealed, possibly by different
  earlier signatures for different trees ("interleaved") [^SPHINCS+].
  Unlike the other properties, this one weakens as the key signs. The FORS
  layout keeps it at 160 bits, on average over a key's signing histories,
  up to each profile's signing budget, and lets it fall gradually after
  that (see "Measuring FORS reuse").
* **One set of digits per one-time key.** The forger has found a second
  value whose digit hash agrees with a signed one in all 160 bits: the
  leading zero bit and the 53 digits. Any other valid digits lower at least
  one chain, which needs a preimage of $\mathsf{F}$. This is the argument
  of SPHINCS+C [^SPHINCS+C]. It holds while each one-time key releases a
  single set of digits, which the smallest-counter rule guarantees (see
  "Fixed digit sum").
* **Derived siblings of a regular key.** The forger has signed at a
  position the signer never uses, which takes an input to $\mathsf{H}$
  whose output is a given pseudorandom 160-bit value (see "Hypertree
  pruning").

The scheme is as strong as the weakest of these. Every tree and chain hash
takes the key's public seed, and the digest takes the public key, so one
hash call can aim at only one key. The per-key figure is therefore also
roughly the chance that some key on the chain is forged, provided every
key's public seed is its own and unpredictable and every key stays within
its signing budget (see "Specification"). Secret values come from the
secret seeds through BLAKE2s used as a pseudorandom function, and the
secret seeds and randomizers through keyed BLAKE2b, so guessing them also
costs 2¹⁶⁰.

**The message digest and the randomizer.** The digest is the one hash not
truncated to 20 bytes. It follows the layout of SLH-DSA [^FIPS205]: the
randomizer comes before the message, and the public key is hashed with it.
A chosen-message attacker therefore cannot predict which FORS leaves a
signature will reveal, and cannot prepare two messages in advance that
share a digest. A forger needs a fresh digest whose 212 bits land on
revealed leaves, which is the ITSR bound above, not a collision.

A regular signer publishes the first randomizer candidate whose position
lies in its slice, the 2²³ positions it uses. Each candidate is a
pseudorandom function of the message under $\mathsf{SK.prf}$, and the
candidates it passes over are never published. The one it keeps is therefore
a pseudorandom value conditioned only on where its own digest lands, and an
attacker can predict it no better than it can a high-volume signer's.

**A dishonest key owner.** Unforgeability protects a key owner from
everyone else. Properties against the owner, such as one signature
verifying for only one message [^BUFF], are outside the goal. A key owner
can make one signature valid for two messages by finding two whose digests
agree in the 212 bits that verification reads, about 2¹⁰⁶ work by generic
collision search, however wide the digest's first stage is. ECDSA, which
transparent outputs use today, lacks these properties too, and a
transparent spend does not need them: its output commits to the hash of
the key or script that may spend it, and the signed message is a digest of
the whole transaction.

**Quantum attackers.** The figures above are classical. Against four of the
five links, a forger is searching for an input that meets a condition fixed
in advance: a preimage or second preimage of a 160-bit value, or a digest
that lands on revealed leaves. Grover's algorithm is the generic quantum
tool for such a search and takes about the square root of the classical
tries, 2⁸⁰ hash evaluations, which must run in sequence: a search limited
to depth D costs about 2¹⁶⁰/D evaluations in total. Quantum collision
search has nothing to pair in those four. The fifth, a collision in
BLAKE2b's 512-bit internal state, stays above 2¹⁶⁰ evaluations for a
quantum attacker as well. NIST defines its
category 1 by key search on AES-128, which takes Grover about 2⁶⁴
evaluations in sequence, and FIPS 205 places its parameter sets with
16-byte hash values in that category [^FIPS205]. A 160-bit preimage takes
2¹⁶ times as many sequential evaluations, and 2³² times as many in total at
any fixed depth. The collision open to a dishonest key owner costs a
quantum attacker less than the 2¹⁰⁶ given above, and is outside the goal
either way.

## Why 160-bit internal hash values?

We use 160-bit internal hash values. The analyzed alternatives are 128 and
192 bits.

Based on published data on Bitcoin mining, a yearly expenditure of about
\$10 billion produces about 2⁹⁵·⁶ SHA-2 invocations: about \$8 billion of
electricity and \$2 billion of replacement ASIC manufacturing. The cost of
electricity and of ASIC manufacturing are both expected to fall
substantially over the coming decades. Budgeting an aggressive 100,000-fold
cost improvement, and an attacker spending \$1 trillion a year in today's
dollars, gives about 2¹¹⁸·⁹ SHA-2 invocations a year. As a physical ceiling
we also consider 2¹³³·⁸ a year: all sunlight reaching Earth, spent at the
minimum energy a bit operation can cost [^evidence-attacker-models]. The
model counts SHA-2 invocations because that is what mining hardware
computes. We take it as the measure of what one hash evaluation costs an
attacker, whichever hash is attacked.

Against the assumed attacker, 128-bit values leave about a 1 in 550 chance
per year, which we consider inappropriate once a margin for cryptanalysis
is added. 160-bit values leave a 1 in 2.4 trillion chance per year against
the assumed attacker, and 1 in 76 million against the physical ceiling
[^evidence-attacker-models].

Using 192-bit values adds 32 bits of ideal fixed-target preimage margin,
but grows the signature faster than the width: every hash value gets 20%
longer, and each one-time signature also needs more chains to sign the
longer value. In one candidate layout built at both widths, the signature
grew 31%, from 8,536 to 11,200 bytes [^evidence-ledger-width-18x9].

## Choice of hash functions

BLAKE2b serves where an input spans several blocks: compressing the 18 FORS
roots and the 53 chain ends, where security depends on DM-SPR (see
"Security analysis"), and the message digest, the randomizer and the
derivation of the secret seeds, the last two in its keyed mode. BLAKE2s
serves everywhere else: the chain steps, FORS leaves, tree nodes, secrets
and digit hash. SLH-DSA divides its hashing between a narrow and a wide
hash in the same way at its 192- and 256-bit levels, except that its tree
nodes go to the wide hash there, because they do not fit one block of the
narrow one [^FIPS205]. The reasons for BLAKE2 are:

* **Zcash already depends on both.** BLAKE2b hashes transaction digests
  and the proof of work, and Sapling uses BLAKE2s [^protocol]. Nodes,
  wallets and hardware wallets already carry both, so the scheme adds no
  hash function to any of them.
* **Signatures are meant to be verified inside proofs.** In a design under
  study for post-quantum shielded spends, the signature is made outside
  the transaction's proof and verified inside it [^pqzcash-bonsai].
  Verifying a signature on a 32-byte message takes 654 BLAKE2s and 33
  BLAKE2b compressions, the public seed's block included once for each. By
  that study's cost per compression [^pqzcash-circuits], a BLAKE2s
  compression takes 12% less prover work than a SHA-256 compression, and a
  BLAKE2b compression 17% less than a SHA-512 one. BLAKE2s commits 6% more
  digits than SHA-256, and BLAKE2b the same number as SHA-512 to within
  1%. The comparisons are our arithmetic on its figures.
* **The short calls need a narrow hash.** With BLAKE2b for the short calls
  too, a verification would take 683 BLAKE2b compressions, more than twice
  the prover work and committed digits, and the device would take more
  than twice as long (see the table).
* **Tree nodes fit the narrow hash.** A tree node hashes a 22-byte address
  and two 20-byte children. Those 62 bytes are one BLAKE2s block after the
  public seed's. SHA-256 could not do the same in one compression: its
  padding adds at least 9 bytes, and 71 bytes do not fit its 64-byte block.
  A verification hashes 212 tree nodes. Hashed with BLAKE2b, as this scheme
  first did, they made the count 442 BLAKE2s and 245 BLAKE2b compressions,
  and moving them to BLAKE2s cuts the modeled prover work by 29%. On the
  Ledger the move cut median signing time by a quarter, from 11.25 s to
  8.38 s, and left key setup unchanged [^Bonsai-measurements]. A signature
  hashes 18 × 1,023 FORS nodes, and the device now hashes them with the
  hand-written BLAKE2s code it already used for the chain steps. Both
  figures compare complete signers on one device and the same ten
  messages; their keys differ, and with them the number of tries each
  signature took. The generic work factor for a second preimage at a tree
  node stays at $2^{160}$ (see "Internal state" in "Security analysis").

We compared the options on a Ledger Nano S Plus, in one benchmark with
library code for every option [^Bonsai-hash-comparison]. The benchmark was
run when tree nodes still used BLAKE2b, so that is its baseline, and times
are relative to it:

| Hash option | Key setup | Signing | Conclusion |
|-------------|----------:|--------:|------------|
| **BLAKE2s, with BLAKE2b for tree nodes and the longer inputs** | 1× | 1× | The baseline. The selected scheme also hashes tree nodes with BLAKE2s. |
| BLAKE2b for the short calls too | 2.57× | 2.11× | Rejected. Slower on the device, and more than twice the prover work. |
| BLAKE2s alone | 0.98× | 0.88× | Rejected. Its 256-bit state caps DM-SPR at 128 bits for the hashes that span several blocks. |
| BLAKE3 with BLAKE2b | 1.12× | 1.05× | Rejected. It could only stand in for BLAKE2s, has the same 256-bit state, and was not faster as built. |
| SHA-256 and SHA-512 | 1.28× | 1.40× | What the scheme used first. More prover work inside a proof by the figures above. |

Hand-written assembly brings SHA-2 to 0.64 and 0.69 of the baseline's
library-code times in that benchmark. The complete signer, with
hand-written BLAKE2s code for $\mathsf{F}$ and $\mathsf{H}$, runs at 0.56
and 0.51 of them [^Bonsai-measurements]. SHAKE256 and Keccak-256 were not
candidates: SHAKE256 took 4.47 times as long as SHA-2 in an earlier
comparison on the device [^evidence-ledger-hash-alternatives], and
Keccak-256 is built on the same permutation.

## Fixed digit sum

Each one-time signature turns the value it signs into digits from 0 to 7,
and each digit says how many steps along its own hash chain the signature
reveals. Anyone can take a revealed value and hash it further, so an
attacker could raise a digit without knowing the secret. Standard SLH-DSA
prevents this with 3 extra checksum chains that move the other way. We use
a different rule: the signer hashes the value with a 4-byte counter and
retries until the digits sum to exactly 232. An attacker who raises one
digit must then lower another, which means inverting a hash. It is the
checksum held at a constant, so the checksum chains are dropped.

The counter also forces the top bit of the hashed value to zero, so 53
chains of 3 bits carry the 160-bit value instead of 54. About one counter
in 4,141 meets both conditions, so a signature tries about 12,400 counters
across its 3 layers, each try one BLAKE2s compression. In exchange, each
layer is 76 bytes smaller, and the verifier hashes 140 times per layer
instead of about 202, because a sum above the average leaves fewer steps
to finish each chain.

This construction is WOTS+C from SPHINCS+C, which gives a security proof for
it [^SPHINCS+C]. Our instance differs from that paper's in two details. It
forces one leading bit of the digit hash to zero, where SPHINCS+C may force
whole digits to zero: the same kind of condition on fewer bits. And it
separates the digit hash from $\mathsf{F}$ by a label and by input length,
not by an address type; the two never receive the same input. leanSPHINCS
uses WOTS+C as its one-time signature too. It was presented in NIST's
standardization process but is not part of FIPS 205.

**One counter per one-time key.** Every one-time key always signs the same
value: the FORS public key at its position, or the root of the tree below
it. A signer that takes the smallest qualifying counter therefore releases
the same digits from that key in every signature that passes through it,
on every implementation and every run. This is what keeps the key
one-time. If a key released two different sets of digits, an attacker
would know each chain at the lower of its two digits, and forging under
that key would take about 2⁶² hash evaluations instead of 2¹⁶⁰
[^Bonsai-security]. The rule costs a signer nothing, since a search from
zero upward finds the smallest counter first.

Verifiers do not check the rule. Checking it means recomputing the digit
hash for every smaller counter, about 12,400 BLAKE2s compressions on top of
the 687 that verification takes. It also would not protect anyone: a signer
that breaks the rule weakens only its own key, as a signer with a poor
ECDSA nonce does, and no verifier can check a nonce either. The remedy is
the same in both cases, a deterministic rule that every signer follows.

A fault during signing is the known weakness of this family on hardware:
one corrupted tree computation makes a one-time key sign two different
values, and a few such signatures allow a forgery [^CMP18]. A one-time
signature that splits the checksum into segments, WOTS+CS, has been
proposed against this, together with a signer-side cache of the nodes
below each subtree root [^WOTS+CS]. We keep WOTS+C. A segmented checksum
is still a checksum: it would change what every verifier checks and bring
back checksum chains, which the fixed digit sum removes. Signer-side
defences, such as caching or computing each tree twice and comparing,
leave signatures and verification unchanged [^Genet23], so a signer can
add them without a change to this specification. Computing every tree
twice roughly doubles signing time [^Bonsai-security]. The timings in this
document are for a signer without that defence.

## Signer profiles and signing budget

Most keys sign rarely: 99% of Zcash transparent keys have signed at most
321 times [^evidence-zcash-key-usage]. The keys that sign the most, up to
about 2²⁶ times, belong to exchanges, mining pools and funds, which run
servers [^evidence-zcash-key-usage] [^evidence-ethereum-key-usage]. We
therefore define two signer profiles over one signature format. A regular
signer, for hardware wallets and phones, prunes the hypertree. A
high-volume signer, for exchanges, mining pools and other very active
servers, builds every tree.

Each profile has a signing budget: 2²¹ signatures for a regular key and
2²⁸ for a high-volume key. Up to its budget, a key keeps at least 160 bits
of FORS security, averaged over the signing histories it could have had.
The chosen layout holds 162.8 bits at the regular budget and 163.5 at the
high-volume budget, and reaches 160 at about 2.9 million signatures
(2²¹·⁵) and 462 million (2²⁸·⁸) [^evidence-bonsai-model]. NIST's additional
SLH-DSA parameter sets limit a key in the same way, to 2²⁴ signatures
[^SP800-230]. Past its budget a key loses security gradually rather than
failing. A Ledger signing without pause would need about seven months to
use up the regular budget.

We set each budget by the busiest key within its profile, rather than the
busiest across all wallets. Labelled keys are attributed to a known
organization, such as an exchange, mining pool or fund. Unlabelled keys
are not, so the busiest of them stands for the busiest ordinary wallet.
The bits are those a key with that many signatures would hold in each
profile.

| Key | Signatures | Regular bits | High-volume bits |
|-----|-----------:|-------------:|-----------------:|
| Zcash, median key | 1 | 212 | 212 |
| Zcash, 99th percentile | 321 | 201 | 204 |
| Zcash, 99.99th percentile | 9,280 | 191 | 198 |
| Zcash, busiest key in the last 12 months | 414,148 | 174 | 190 |
| Zcash, busiest unlabelled key, whole history | 467,719 | 173 | 189 |
| Ethereum, busiest unlabelled sender, whole history | 2,539,805 | 161 | 184 |
| Zcash, busiest key ever (development fund) | 4,171,794 | 157 | 182 |
| Ethereum, busiest sender in the last 12 months (OKX Hot Wallet 5) | 7,367,942 | 151 | 180 |
| Ethereum, Ethermine mining pool | 45,658,997 | 127 | 173 |

The regular budget, 2,097,152 signatures, covers every unlabelled Zcash
key, the busiest about 4.5 times over. Four keys in the table are past it.
Three are labelled services: a fund, an exchange hot wallet and a mining
pool. The fourth is an unlabelled Ethereum sender with 2.5 million
transactions, more than any wallet signs by hand, and a regular key with
its history would still hold 161 bits. All four belong on the high-volume
profile, and the busiest of them has used 17% of that budget. Per-address
keys and shared authorization of same-address inputs should keep real
usage far below either budget.

Signature counts come from a full Zcash mainnet scan to height 3,615,768
(2026-11-27), covering 9,306,377 public keys [^evidence-zcash-key-usage],
and from Ethereum mainnet senders over the whole history, covering 328.4
million keys [^evidence-ethereum-key-usage]. The bits are computed with the
formula in "Measuring FORS reuse" [^evidence-bonsai-model].

**Phones share the hardware-wallet profile.** A phone could afford a
larger slice, but we give hardware wallets and phones the same regular
profile by default, unlike leanSPHINCS. A different slice would prevent a
key generated on a phone from being imported into a hardware wallet.

### Hypertree pruning

The top tree's 2¹⁶ one-time keys would take a Ledger Nano S Plus about 20
minutes to build, scaled from the 9.6 s it takes to build 2⁹ of them
[^Bonsai-measurements]. A regular signer therefore fixes some bits of the
position and signs only from positions that have them. It builds only the
parts of the trees those positions use, and retries the randomizer until
the message digest selects one of them.

| Layer | Height | Pruned bits | Keys built | Saves |
|-------|-------:|------------:|-----------:|-------|
| Top | 16 | 7 | 2⁹ of 2¹⁶ | Key setup: 9.6 s instead of about 20 minutes |
| Middle | 8 | 1 | 2⁷ of 2⁸ | Signing time |
| Bottom | 8 | 1 | 2⁷ of 2⁸ | Signing time |

FORS is not pruned. The 9 fixed bits take 2⁹ = 512 randomizer tries per
signature on average. Each try hashes the message, so for the short message
of a transparent spend they take under a second on a Ledger.

**A regular key is a smaller hypertree inside the full one.** Its live part
has heights 9, 7 and 7, with 2²³ positions. Each of its trees is completed
to full height by derived siblings: seven above the live part of the top
tree and one above the live part of each lower tree. A derived sibling
stands where the root of an unbuilt subtree would be. It is the output of
keyed BLAKE2b under the key's secret, so under the pseudorandom-function
assumption it is, to anyone else, indistinguishable from a random 160-bit
value. It is fixed for the life of the key, and the root above it commits
to it as it would to any other node.

A forgery then falls into one of two cases. If its digest selects a position
inside the slice, every hash on its path is at an address the signer uses,
and "Security analysis" applies as it stands, to a hypertree of heights 9, 7
and 7 whose paths carry a few extra fixed siblings. Only the count of FORS
reuse differs, because the forger's digest can still select any of the 2³²
positions (see "The budget is smaller" below). If its digest selects a
position outside the slice, its path starts in a subtree the signer never
built and rises to the place of a derived sibling. To reach the public key
it must either join the signer's own values at or above that place by one of
the links already counted, a second preimage of a published node or a
one-time forgery in a layer above, or it must arrive at the derived sibling
itself: an input to $\mathsf{H}$, at that sibling's address, whose output is
that value. The signer never computes $\mathsf{H}$ at that address, so
nothing it publishes helps, and the forger is left to invert $\mathsf{H}$ on
a random target at about $2^{160}$ tries. One-time chains already rely on
the same property of $\mathsf{F}$. Searching the randomizer until the digest
meets a condition is the technique SPHINCS+C uses to drop a FORS tree
[^SPHINCS+C]. Here the condition is on the position, and verifiers do not
check it, which is what the second case covers.

Pruning has three further consequences:

* **Verification is unchanged.** The result is an ordinary signature.
* **The budget is smaller.** A forger's digest can land on any of the 2³²
  positions, but the key's own signatures fall on only 2²³ of them, so its
  FORS instances are reused sooner: a regular key reaches 160 bits at
  2²¹·⁵ signatures, against 2²⁸·⁸ unpruned.
* **The signing device must choose the randomizer itself.** A host that
  chose it could search for a harmless and a malicious transaction whose
  digests select the same position and leaves, about 2¹⁰⁶ work by
  collision search, and have the device sign the harmless one. The 512
  tries are cheap enough for the device to make itself.

**Regular and high-volume keys are different keys.** Key generation hashes
the profile into the secret seeds, and a regular key's root commits to
derived nodes, so one secret gives a different public key in each profile.
Giving both profiles one key would require a regular signer to build the
whole top tree, which is what pruning avoids.

### Measuring FORS reuse

As a key signs, some of its FORS instances are picked more than once and
expose more of their secrets, and a forger needs a message that lands on
an instance whose needed secrets are all public.

We express it in bits: 160 bits means a forger's single guess succeeds
with probability 2⁻¹⁶⁰. We average over signing randomness, as the
SPHINCS+ specification does when choosing its parameters [^SPHINCS+spec]:
the figure is the expected forgery probability across the signing
histories a key could have had.

Let h be the hypertree's total height, k the number of FORS trees in one
instance, and a the height of each of those trees. For a key that has
signed N messages, let rᵢ be the number of signatures that used position
i, out of 2ʰ positions. A position used r times has revealed each tree's
chosen leaf with probability 1 − (1 − 2⁻ᵃ)ʳ, and a forger's message
landing there needs all k trees revealed. So

**bits = −log₂ E[ 2⁻ʰ · Σᵢ (1 − (1 − 2⁻ᵃ)^rᵢ)ᵏ ]**

For an unpruned signer this is the FORS term of the bit security that the
SPHINCS+ specification uses to choose its parameters [^SPHINCS+spec]
(Section 7.1.1). An unpruned signer spreads its signatures uniformly over
all 2ʰ positions. A signer that prunes p bits uses only 2ʰ⁻ᵖ of them, so
the same N signatures pile up on fewer positions while a forger's message
still lands anywhere. Each used rᵢ is then binomial with N trials and
probability 2⁻⁽ʰ⁻ᵖ⁾, and the others are zero.

For the chosen layout (18 trees of height 10, h = 32), with yearly forgery
odds per key against the two attackers from "Why 160-bit internal hash
values?" [^evidence-bonsai-model] [^evidence-attacker-models]:

| Profile, signatures | Bits | Assumed attacker | Physical ceiling |
|---------------------|-----:|-----------------:|-----------------:|
| Regular, 2²¹·⁵ | 160 | 1 in 2.4 trillion | 1 in 76 million |
| Regular, 2²⁴ | 141.6 | 1 in 7.2 million | 1 in 226 |
| Regular, 2²⁶ | 121.0 | 1 in 5 | Broken in about 75 minutes |
| High-volume, 2²⁸·⁸ | 160 | 1 in 2.4 trillion | 1 in 76 million |
| High-volume, 2³⁰ | 153.8 | 1 in 32 billion | 1 in 1.0 million |

The first row of each profile is where it reaches 160 bits. The budgets,
2²¹ and 2²⁸, lie below those rows, at 162.8 and 163.5 bits. Security falls
fastest past the regular budget: that is the price of its pruned layout.
Against the assumed attacker, a regular key stays below a 1 in 10 million
chance a year up to about 2²³·⁹ signatures, seven times its budget.

These are averages over keys, and each key's history differs: positions
that happen to be used more often dominate a forger's chance. In a
simulation of 100,000 keys per row, the weakest 0.1% of keys hold 158.0
bits (regular) and 161.2 bits (high-volume) at the budget. Past the
budgets the keys converge on the average [^Bonsai-security].

## Parameter selection

The layout was chosen by search. We fixed four limits, kept the layouts that
meet them, and among those picked by signature size and verifier work.

1. A signature under 8,500 bytes and a message digest of at most 512 bits.
2. 160 bits of FORS security up to 2²¹ signatures for a regular signer and
   2²⁸ for a high-volume signer.
3. On a Ledger Nano S Plus, regular key setup within 30 s and 90% of
   signatures within 25 s, including the USB transfer.
4. On a 4-vCPU x86-64 server, high-volume key setup within 10 s and signing
   within 1 s.

The search was run when the scheme used SHA-256 and SHA-512, and limit 3
was set for them. The layout it chose was kept when the hash functions
changed, and with BLAKE2 it meets the tighter requirement of this ZIP: 9.6 s
and 9.5 s against 15 s (see "How the timings were taken"). "The search
with BLAKE2 costs" below repeats the search at that requirement.

### Pricing bandwidth against verification

With the security targets and the hardware-wallet times fixed, the
remaining trade-off is between signature size and verifier work. A wider
Winternitz chain, for example, makes signatures smaller but costs the
verifier more hashing.

We weight bandwidth more heavily, because everyone pays for it. Every node
relays and stores every signature, and every hardware wallet transfers the
full signature over USB or QR. Verifier work is bounded by block size: the
protocol charges each signature check against the bytes of the spend that
carries it, so a 2,000,000-byte block holds at most about 256 checks
[^draft-pq-protocol], which take about 16 ms on one laptop core
[^laptop-timing]. A later protocol could instead verify signatures inside a
proof. In an SP1 experiment comparing two profiles that make exactly this
trade-off, proving cost showed no meaningful difference
[^evidence-sp1-aggregation].

We compare layouts at a 2:1 rate: a signature 10% smaller is worth up to
20% more verifier hashing. A layout's cost against another is its relative
change in bytes plus half its relative change in verifier work; below
zero, it is the better layout. Verifier work is counted in hash blocks, a
wide-hash block weighing 1.7 narrow ones [^evidence-bonsai-model].

### Motivation for each parameter

Each limit pins different settings, and within them each remaining choice
trades bytes against signing time and verifier work:

| Parameter | Value | What sets it |
|-----------|-------|--------------|
| Hash value size | 20 bytes | Second-preimage and DM-SPR margin; see "Why 160-bit internal hash values?" |
| Top layer height | 16 | High-volume budget and key setup: all 2¹⁶ one-time keys build within the server limit. A Ledger builds a 2⁹ slice in 9.6 s. |
| Number of layers | 3 | Size: each layer adds a 1,064-byte one-time signature plus its authentication path. |
| Lower layer heights | 8, 8 | Signing time. A regular signer keeps 2⁷ of each lower tree's 2⁸ keys. |
| FORS | 18 trees of height 10 | With h = 32, meets both signing budgets, at 3,960 bytes. |
| Pruning (regular only) | 7 bits of the top layer, 1 bit of each lower layer | Ledger key setup and signing time, for 512 randomizer tries (under a second) per signature. |
| Grinding | None | The search allowed 0 to 12 bits; the chosen layout meets its targets without it. |
| One-time signatures | Winternitz width 8, 53 chains, digit sum 232, 4-byte counter | See "Fixed digit sum". |

**Search.** We searched 611 million settings, each a layout (2 to 4
layers, top height 6 to 19, lower heights 3 to 9, 10 to 40 FORS trees of
height 6 to 12) at one grinding level (0 to 12 bits) and one digit sum
(188 to 252), at Winternitz width 8 and 160-bit hashes. A regular signer
may also prune up to 2 bits of each lower layer. 38,592 settings pass
every limit, spanning 291 layouts. A layout is on the frontier when no
other is at least as good on bytes, verifier work, regular budget and
regular signing time, and better on one. 23 layouts are on the frontier,
from 7,792 to 8,496 bytes, and the 2:1 rate ranks the chosen one first.
Its neighbours, all with 53 chains:

| Bytes | Layers · FORS | Setting | Regular, 160 bits at | High-volume, 160 bits at | Verifier work | 2:1 cost against the chosen layout |
|------:|---------------|---------|---------------------:|-------------------------:|--------------:|-----------------------------------:|
| 7,792 | 16, 7, 8 · 18×10 | lower prune 0, 1 · grinding 2 · digit sum 227 | 2²¹·⁶ | 2²⁸·² | +1.6% | +0.53% |
| **7,812 (chosen)** | 16, 8, 8 · 18×10 | lower prune 1, 1 · grinding 0 · digit sum 232 | 2²¹·⁵ | 2²⁸·⁸ | | |
| 7,852 | 16, 8, 8 · 20×9 | lower prune 0, 1 · grinding 1 · digit sum 230 | 2²¹·⁶ | 2²⁸·¹ | +1.2% | +1.08% |

The three sign within half a percent of each other in the timing model. The
search runs in the Bonsai workbench [^Bonsai-workbench] from the same model
that gives the figures above [^evidence-bonsai-model]. The implementation
is published separately [^Bonsai-code].

### The search with BLAKE2 costs

We repeated the search with limit 3 set to this ZIP's requirement, 15 s for
setup and 15 s for signing, with the Ledger costs refitted to the 9.6 s and
9.5 s measured for the chosen layout, and with tree nodes counted as narrow
blocks in verifier work. We fitted the costs in two ways: phase by phase,
from the setup time and the ten signing times, and by scaling every earlier
cost to the two measured times [^search-rerun]. Where the two differ, the
phase-by-phase figure is given first. The server costs were left as they
were. About 280,000 settings across more than 1,600 layouts pass, and the
frontier now starts at 7,492 bytes. The 2:1 rate no longer ranks the chosen
layout first: it is ninth, or eighth under the other fit. It ranks this one
first, again with 53 chains:

| Bytes | Layers · FORS | Setting | Regular, 160 bits at | High-volume, 160 bits at | Verifier work | 2:1 cost against the chosen layout |
|------:|---------------|---------|---------------------:|-------------------------:|--------------:|-----------------------------------:|
| 7,492 | 16, 9, 9 · 15×11 | lower prune 1, 2 · grinding 0 · digit sum 234 | 2²¹·¹ | 2²⁸·³ | −3.1% | −5.67% |

It adds a level to each lower tree, which lets FORS use 15 taller trees in
place of 18. Its regular signer prunes one more bit, so it tries 1,024
randomizers for each signature in place of 512, and it builds 384 one-time
keys for each signature in place of 256. The result is 320 bytes smaller
with 3% less verifier work, and slower to sign: the model puts 90% of its
signatures within 14.8 s, or 15.0 s under the other fit, where the chosen
layout measures 9.5 s.

What the search ranks first depends on how long a signature may take. The
requirement is an upper limit, and the search treats any time under it as
free, so it spends every second of it on bytes. The chosen layout is first
for any signing limit up to about 10.3 s, or 10.8 s under the other fit. At
12 s a 7,612-byte layout is first (16, 8, 9 · 17×10), and by 14.5 s the
7,492-byte one.

We keep the chosen layout, which is the search's first choice when a
hardware wallet must sign within about 10 s. Following the search to the
limit is a poor exchange for the person signing: 320 bytes is 4.1% of the
signature, and the added 5.3 s makes the wait on every signature over half
again as long. Both budgets would also have less room. The 7,492-byte layout
reaches 160 bits at 2²¹·¹ and 2²⁸·³ signatures against 2²¹·⁵ and 2²⁸·⁸,
which for a regular key is about 9% past its budget where the chosen layout
is 39% past. And the timing model is fitted to the one layout that has been
measured. The 7,492-byte layout passes the limit by about 0.2 s or less, so
it would have to be built and measured on the device before it could be
relied on to meet the requirement.

The digit sum is kept at 232 for the same reason. With 15 s to spend, the
chosen layout could raise it to 239, or 242 under the other fit, for 3 to 4%
less verifier work and a modelled signing time of 13.3 s or 14.3 s.

## Alternatives considered

We measured the standard SLH-DSA parameter sets and leanSPHINCS on the same
Ledger Nano S Plus [^evidence-site-benchmarks] [^evidence-ledger-slh-dsa-sha2]
[^evidence-ledger-hash-alternatives]:

| Parameter set | Hash bits | Signature bytes | Ledger signing | Verifier work |
|---------------|----------:|----------------:|---------------:|--------------:|
| **Bonsai** | 160 | 7,812 | 9.5 s | 1× |
| SLH-DSA-SHA2-128s | 128 | 7,856 | 332 s | 3.3× |
| SLH-DSA-SHA2-192s | 192 | 16,224 | 652 s | 4.8× |
| SLH-DSA-SHA2-128f | 128 | 17,088 | 16.7 s | 9.3× |
| SLH-DSA-SHA2-192f | 192 | 35,664 | 29.6 s | 13.7× |
| leanSPHINCS, SHA-256 in place of Keccak-256 | 128 | 7,740 | 76.0 s | 0.7× |

Ledger times include the USB transfer. Bonsai's is the 90th percentile of
the measurement in "How the timings were taken", which hashes
$\mathsf{F}$ and $\mathsf{H}$ with hand-written assembly. The SLH-DSA sets signed once each
and leanSPHINCS ten times, all with library SHA-256. Assembly about halves
such times on this device [^Bonsai-hash-comparison], which leaves the small
sets at minutes and the fast sets no smaller. Verifier work is modeled in
hash blocks [^evidence-bonsai-model]: Bonsai's 650 narrow and 30 wide
blocks weigh 701, with a wide block counted as 1.7 narrow ones.

**SLH-DSA.** The standard sets plan for 2⁶⁴ signatures per key, far more
than any wallet makes. The small sets take five to eleven minutes to sign
on the device. The fast sets signed in 17 and 30 s, and would take less
with assembly, but are 2.2 to 4.6 times Bonsai's size, which every node
would relay and store. The 128-bit sets
are also below the hash width we require (see "Why 160-bit internal hash
values?"). We therefore keep the construction and choose our own sizes:
160-bit values, and a signing budget set by the signature counts keys have
actually made (see "Signer profiles and signing budget").

**leanSPHINCS.** Ethereum's leanSPHINCS also plans for fewer signatures
per key [^leanSPHINCS]. Its parameter sets use 128-bit hash values, and it
is tuned for signatures aggregated into a proof [^leanVM-aggregation]
rather than sent individually, so it favours verifier work over signature
size. For a comparison at equal width, we widened its 2²⁶ configuration to
160-bit values and ran it beside Bonsai, 30 signatures each with one
SHA-256 backend [^evidence-ledger-lean160]. That is a different
configuration and a faster hash backend than the table's row, so its times
are not comparable with the 76.0 s there. Its signature is 8,388 bytes,
7% larger than Bonsai's. Its key setup took 1.7 times as long as Bonsai's
and its signing 0.86 times. Its WOTS forest also relies on a hash-function
property that FIPS 205 does not cover, while FORS is standardized
[^FIPS205]. With FORS in place of the forest, its signature is 9,908
bytes, 27% larger, with key setup again 1.7 times Bonsai's and signing 0.79
times. leanSPHINCS counts its signature limit with its own model, so these
figures compare cost, not an identical security level.

**SPHINCS-G.** Project Eleven's SPHINCS-G prepares signing positions in
advance, and at signing time searches randomizers until the message hash
lands on one of them [^SPHINCS-G]. On a Nano S Plus this cut signing to
0.94 s at the median [^evidence-ledger-sphincs-g]. We do not adopt it, for
three reasons. It keeps state: each prepared position must be used once and
then retired, so the wallet, and every device restored from the same seed,
must track which positions are spent. The work moves rather than shrinks:
preparing a position takes about 22 s on the device, so the pool only hides
the cost during a burst of signatures. And the search needs a proof: it is
too slow for the device, so the host runs it, and a host that chooses the
randomizer can find a harmless and a malicious transaction with the same
message hash for about 2⁹⁸ to 2¹⁰² work. SPHINCS-G closes this with a STARK
that the device checks, which at a 2³⁰ signature limit takes 15.06 s and a
167 KB proof per signature [^SPHINCS-G]. Its measured signature, 10,165
bytes, is also 30% larger than Bonsai's.

**BLINCS.** BLINCS is a SPHINCS-style scheme built on BLAKE3 [^BLINCS].
Its BLINCS-48-X suite produces 3,990-byte signatures, about half Bonsai's
size, and targets 128 bits up to 2⁴⁸ signatures per key. Like Bonsai, it
uses one-time signatures with a fixed digit sum [^SPHINCS+C]. Its smaller
size comes from a lower security target and from the verifier. It uses
128-bit hash values, below what our attacker model allows. BLAKE3 carries a
256-bit chaining value between blocks, and compressing a one-time public
key spans six of them, so DM-SPR is capped at 2¹²⁸, with no margin above
its own target. And it uses Winternitz width 64, which trades hashing for
bytes: a verification takes about 3,400 BLAKE3 compressions, against 654
BLAKE2s and 33 BLAKE2b compressions for Bonsai. At our 2:1 rate, halving
the signature does not pay for that much extra hashing (see "Pricing
bandwidth against verification").


# Reference implementation

The Bonsai repository [^Bonsai-code] holds a Rust implementation, the
`zpq-blake2-160` crate, with reference test vectors.

# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification, Version 2025.6.2 [NU6.1] or later](protocol/protocol.pdf)

[^draft-pq-protocol]: Draft ZIP: Post-Quantum Transparent Protocol. [zcash/zips pull request 1518](https://github.com/zcash/zips/pull/1518).

[^FIPS205]: [FIPS 205: Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology, August 2024.](https://csrc.nist.gov/pubs/fips/205/final)

[^RFC7693]: [RFC 7693: The BLAKE2 Cryptographic Hash and Message Authentication Code (MAC). November 2015.](https://www.rfc-editor.org/rfc/rfc7693)

[^LMN17]: [Atul Luykx, Bart Mennink and Samuel Neves. "Security Analysis of BLAKE2's Modes of Operation". IACR Transactions on Symmetric Cryptology, 2016(1).](https://eprint.iacr.org/2016/827)

[^GKNWW14]: [Jian Guo, Pierre Karpman, Ivica Nikolić, Lei Wang and Shuang Wu. "Analysis of BLAKE2". CT-RSA 2014.](https://eprint.iacr.org/2013/467)

[^EFK15]: [Thomas Espitau, Pierre-Alain Fouque and Pierre Karpman. "Higher-Order Differential Meet-in-the-Middle Preimage Attacks on SHA-1 and BLAKE". CRYPTO 2015.](https://eprint.iacr.org/2015/515)

[^SPHINCS+]: [Daniel J. Bernstein, Andreas Hülsing, Stefan Kölbl, Ruben Niederhagen, Joost Rijneveld and Peter Schwabe. "The SPHINCS+ Signature Framework". ACM CCS 2019.](https://eprint.iacr.org/2019/1086)

[^SPHINCS+spec]: [Jean-Philippe Aumasson, Daniel J. Bernstein, Ward Beullens, Christoph Dobraunig, Maria Eichlseder, Scott Fluhrer, Stefan-Lukas Gazdag, Andreas Hülsing, Panos Kampanakis, Stefan Kölbl, Tanja Lange, Martin M. Lauridsen, Florian Mendel, Ruben Niederhagen, Christian Rechberger, Joost Rijneveld, Peter Schwabe and Bas Westerbaan. "SPHINCS+: Submission to the NIST post-quantum project, v.3.1". June 2022.](https://sphincs.org/data/sphincs+-r3.1-specification.pdf)

[^SP800-230]: [NIST SP 800-230 (Initial Public Draft): Additional SLH-DSA Parameter Sets for Limited Signature Use Cases. National Institute of Standards and Technology, 2026.](https://csrc.nist.gov/pubs/sp/800/230/ipd)

[^SPHINCS+C]: [Andreas Hülsing, Mikhail Kudinov, Eyal Ronen and Eylon Yogev. "SPHINCS+C: Compressing SPHINCS+ With (Almost) No Cost". IEEE Symposium on Security and Privacy 2023.](https://eprint.iacr.org/2022/778)

[^HK22]: [Andreas Hülsing and Mikhail Kudinov. "Recovering the Tight Security Proof of SPHINCS+". ASIACRYPT 2022.](https://eprint.iacr.org/2022/346)

[^HRS16]: [Andreas Hülsing, Joost Rijneveld and Fang Song. "Mitigating Multi-Target Attacks in Hash-based Signatures". PKC 2016.](https://eprint.iacr.org/2015/1256)

[^PKC22]: [Ray Perlner, John Kelsey and David Cooper. "Breaking Category Five SPHINCS+ with SHA-256". PQCrypto 2022.](https://eprint.iacr.org/2022/1061)

[^CMP18]: [Laurent Castelnovi, Ange Martinelli and Thomas Prest. "Grafting Trees: a Fault Attack against the SPHINCS framework". PQCrypto 2018.](https://eprint.iacr.org/2018/102)

[^Genet23]: [Aymeric Genêt. "On Protecting SPHINCS+ Against Fault Attacks". IACR Transactions on Cryptographic Hardware and Embedded Systems, 2023(2).](https://eprint.iacr.org/2023/042)

[^WOTS+CS]: ["Fault Attack Countermeasures for SPHINCS+: WOTS+ with Checksum Segmentation and Subtree Root Children Caching". IACR Transactions on Cryptographic Hardware and Embedded Systems, 2026(3), pp. 1–23.](https://tches.iacr.org/index.php/TCHES/article/view/13073)

[^BUFF]: [Cas Cremers, Samed Düzlü, Rune Fiedler, Marc Fischlin and Christian Janson. "BUFFing signature schemes beyond unforgeability and the case of post-quantum signatures". IEEE Symposium on Security and Privacy 2021.](https://eprint.iacr.org/2020/1525)

[^leanSPHINCS]: [leanSPHINCS specification. leanVM repository, doc/lean_sphincs/main.tex, commit e92bc93.](https://github.com/leanEthereum/leanVM/blob/e92bc9308e08a8aeca361c4b10c29153d168264f/doc/lean_sphincs/main.tex)

[^leanVM-aggregation]: [leanVM: leanSPHINCS aggregation. leanVM repository, README, commit e92bc93.](https://github.com/leanEthereum/leanVM/blob/e92bc9308e08a8aeca361c4b10c29153d168264f/README.md#leansphincs-aggregation)

[^SPHINCS-G]: [Project Eleven. "Benchmarking SPHINCS-like signatures on hardware wallets and MPC".](https://research.projecteleven.com/articles/sphincs-g-benchmarks)

[^BLINCS]: [BLINCS: stateless hash-based signatures on BLAKE3. Specification of BLINCS-48-X, draft 0.6.0. servil-software-factory/blincs repository, SPEC.md, commit b348a51.](https://github.com/servil-software-factory/blincs/blob/b348a51aa387896d6179d0b14c11d142db7a6a4b/SPEC.md)

[^Bonsai-code]: [Bonsai: specification and reference implementation. valargroup/bonsai repository, commit 55798eb.](https://github.com/valargroup/bonsai/tree/55798ebb147b4293c4d7708e15b458645a407941)

[^Bonsai-hash-comparison]: [Compare SHA-2, BLAKE2 and BLAKE3 on the Ledger Nano S Plus. valargroup/bonsai repository, pull request 31.](https://github.com/valargroup/bonsai/pull/31)

[^pqzcash-bonsai]: [Bonsai spend authorization. zcash/pqzcash repository, ragu-pcs/auth-bonsai.md, commit 15c56ec.](https://github.com/zcash/pqzcash/blob/15c56ece95f4dd7d745f87c719612d095c2048a4/ragu-pcs/auth-bonsai.md)

[^pqzcash-circuits]: [Kishu circuits: cost of each hash compression. zcash/pqzcash repository, ragu-pcs/kishu-circuits.md, commit 15c56ec.](https://github.com/zcash/pqzcash/blob/15c56ece95f4dd7d745f87c719612d095c2048a4/ragu-pcs/kishu-circuits.md)

[^Bonsai-workbench]: [Bonsai workbench: layout search and timing model.](https://bonsai.zakura.com/lab/#search)

[^Bonsai-security]: [Bonsai security notes: what is proven, signing lifetimes and unlucky keys. valargroup/bonsai repository, docs/security.md, commit 55798eb.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/security.md)

[^Bonsai-measurements]: [Bonsai: measurements and vectors. valargroup/bonsai repository, docs/measurements.md, commit 55798eb.](https://github.com/valargroup/bonsai/blob/55798ebb147b4293c4d7708e15b458645a407941/docs/measurements.md)

[^laptop-timing]: [Bonsai on a laptop: key setup, signing and verification with the reference implementation on an Apple M4 Max, three runs of 30 signatures with each profile and 1,200 verifications on one core, before and after tree nodes moved to BLAKE2s. The figures are the same within the spread of the runs. valargroup/sphincs-evidence repository, bonsai-laptop-timing/, commit f826f89.](https://github.com/valargroup/sphincs-evidence/tree/f826f89fd5cb83d31522af2c52245ab508d4ba31/bonsai-laptop-timing)

[^search-rerun]: [Bonsai layout search with BLAKE2s tree nodes: the search at 15 s limits, with the Ledger costs fitted in two ways to the measurement in "How the timings were taken" and tree nodes counted as narrow blocks. The two fits pass 277,836 and 284,779 settings across 1,819 and 1,643 layouts. valargroup/sphincs-evidence repository, bonsai-search-blake2s-nodes/, commit f826f89.](https://github.com/valargroup/sphincs-evidence/tree/f826f89fd5cb83d31522af2c52245ab508d4ba31/bonsai-search-blake2s-nodes)

[^evidence-bonsai-model]: [Bonsai model figures: lifetimes, security of real keys, Ledger timing model and verifier work. valargroup/sphincs-evidence repository, bonsai-model/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/bonsai-model)

[^evidence-attacker-models]: [Attacker models: yearly forgery odds per key. valargroup/sphincs-evidence repository, attacker-models/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/attacker-models)

[^evidence-site-benchmarks]: [Bonsai, SLH-DSA and leanSPHINCS signing on a Ledger Nano S Plus and an x86-64 server. valargroup/sphincs-evidence repository, site-benchmarks/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/site-benchmarks)

[^evidence-ledger-slh-dsa-sha2]: [SLH-DSA-SHA2-192f and SHA2-128s signing on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-slh-dsa-sha2/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-slh-dsa-sha2)

[^evidence-ledger-hash-alternatives]: [BLAKE2b, BLAKE3 and SHAKE256 against SHA-2 on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-hash-alternatives/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-hash-alternatives)

[^evidence-ledger-width-18x9]: [192-bit against 160-bit hash values at an 18×9 layout on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-width-18x9/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-width-18x9)

[^evidence-zcash-key-usage]: [Zcash transparent key lifetime usage: a full mainnet scan to height 3,615,768. valargroup/sphincs-evidence repository, key-lifetime-usage/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/key-lifetime-usage)

[^evidence-ethereum-key-usage]: [Ethereum sending key lifetime usage: every mainnet transaction to 2026-11-30. valargroup/sphincs-evidence repository, ethereum-key-usage/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ethereum-key-usage)

[^evidence-sp1-aggregation]: [SP1 signature aggregation: the bandwidth crossover. valargroup/sphincs-evidence repository, sp1-aggregation/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/sp1-aggregation)

[^evidence-ledger-lean160]: [leanSPHINCS at 160-bit hash values on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-lean160/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-lean160)

[^evidence-ledger-sphincs-g]: [SPHINCS-G online signing and slot refill on a Ledger Nano S Plus. valargroup/sphincs-evidence repository, ledger-sphincs-g/, commit 1ff39bf.](https://github.com/valargroup/sphincs-evidence/tree/1ff39bf6527c42b4d593db7d86d516ac81a29a03/ledger-sphincs-g)
