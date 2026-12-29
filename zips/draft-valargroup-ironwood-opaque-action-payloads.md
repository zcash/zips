    ZIP: Unassigned
    Title: Opaque Action Payloads for Ironwood
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
            Ryan Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Consensus
    Updates: ZIP 218, ZIP 248, ZIP 317
    Created: 2026-12-19
    License: MIT

# Terminology

The key words "MUST", "MUST NOT" and "SHOULD" in this document are to be
interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

This ZIP uses the v7 transaction terminology of ZIP 248 [^zip-0248].
An **Action** is an Ironwood Action unless otherwise stated. An **opaque payload**
is a byte string associated with one Action. Consensus checks
its framing and commitment. Wallet protocols determine its meaning.
`compactSize` denotes the canonical unsigned integer encoding in ZIP 248.
Byte strings in examples are hexadecimal.

**Discovery metadata** is optional data in an opaque payload that helps a recipient’s wallet
find incoming payments. For example, a 32-byte discovery tag may allow a wallet to
privately query a payment index using private information retrieval (PIR). Wallet
standards define the format and length of this metadata.

# Abstract

This ZIP proposes a new Ironwood bundle variant with one fixed-size opaque payload
per Action. The primary applications are post-quantum note encryption and
payment discovery.

Post-quantum key exchange mechanisms and payment discovery protocols have different data
requirements and may evolve independently. The proposed encoding accommodates both
Xiphos-768 and ML-KEM-768, as well as protocols that require additional discovery
information alongside their ciphertexts.

Each Action carries exactly 1,952 bytes of payload data, including when the recipient
uses an existing address or the output has zero value.

Consensus enforces the encoding, payload size, cryptographic commitments and
association between payloads and Actions. The wallet specification is
reserved for a future proposal that will also select the key exchange protocol.

The existing Action and authorizing data encodings remain unchanged. The bundle variant,
common length and payload bytes are public. This ZIP does not itself provide post-quantum
confidentiality.

# Motivation

An adversary who knows a shielded receiver address can retain encrypted notes published
on-chain today and decrypt them in the future using a sufficiently powerful quantum
computer. This is known as a “harvest now, decrypt later” attack. While ZIP 2005 [^zip-2005]
addressed quantum recoverability of Ironwood funds, it left note confidentiality unchanged.

This proposal aims to establish the consensus foundation for a hybrid key exchange while
leaving the specific protocol choice to the wallet.

Post-quantum key exchange introduces additional data that the sender must make available to
an offline recipient. The amount of data depends on the choice of key exchange and payment
discovery protocol.

For example, ML-KEM-1024 produces a 1,568-byte ciphertext [^fips203]. A wallet
can encode it with Kemeleon [^kemeleon] so that the encoded ciphertext looks
like random bytes. The 1,920-byte encoding leaves 32 bytes for payment discovery.

We propose defining a common encoding for this data while leaving the choice of protocol to
wallet standards. This lets wallets adopt new payment protocols without requiring a network
upgrade, provided they stay within the consensus constraints.

# Privacy Implications

Under the proposed activation plan, all Ironwood payments use the same bundle
variant and payload length. Neither field distinguishes classical from hybrid
payments or real outputs from dummy outputs.

Payload contents remain public. Preserving a common anonymity set also requires
that the complete on-chain representations of these payments be computationally
indistinguishable.

Wallet protocols should preserve recipient key privacy and ensure that an observer without
the relevant private keys cannot distinguish between:

* Payments using classical and hybrid key exchange.
* Payments using different supported hybrid key exchange mechanisms.
* Real and dummy outputs.

These properties apply to the entire payload, including any discovery metadata. They may be
achieved by requiring all supported payload encodings to be computationally indistinguishable
from uniformly random byte strings of the same length, or by co-designing protocols to
produce mutually indistinguishable payload distributions.

Consensus enforces a fixed payload length across variant 2 bundles. Wallet standards are responsible
for specifying how these privacy properties are achieved across transactions.

This proposal does not itself provide post-quantum confidentiality. The privacy properties
of individual encryption and payment discovery protocols require separate analysis.

# Requirements

* Define a new Ironwood bundle variant, the encoding and fixed size of opaque payloads, and
  their commitment to the transaction identifier and signature digests.
* Extend ZIP 317 [^zip-0317] to account for the additional data carried by opaque payloads.

# Non-requirements

Wallet standards define the encryption scheme, key encapsulation mechanism (KEM), key
derivation, address or receiver format, discovery metadata format, scanning method, PIR protocol
and any wallet type-code registry.

# Non-normative description

## Shielded key exchange

The example below illustrates how a wallet could extend Ironwood key exchange using
ML-KEM-768. The choice of key exchange belongs to a future wallet standard.

The sender encrypts a note with a **32-byte key**. The receiver
can be offline when the payment is sent. Their wallet derives the same key later by scanning
the chain.

## How the wallets establish a shared secret

Ironwood uses elliptic-curve Diffie–Hellman (ECDH) today. The hybrid method keeps ECDH and
adds a second shared secret.

| Step             | ECDH today                                              | ML-KEM-768 addition                                |
|------------------|---------------------------------------------------------|----------------------------------------------------|
| Receiver shares  | A diversified transmission key and a diversifier        | A public encapsulation key                         |
| Sender creates   | A fresh ephemeral key pair                              | A shared secret and a ciphertext                   |
| Sender publishes | `ephemeralKey`                                          | `vOpaquePayloads[i]`                               |
| Receiver uses    | The ephemeral public key and their incoming viewing key | The ciphertext and their private decapsulation key |

### ECDH

The receiver’s diversifier determines the curve point `g_d`. Their incoming viewing key
`ivk` determines the transmission key `pk_d = ivk × g_d`.

* **Sender** derives a fresh secret `esk` and publishes `ephemeralKey = esk × g_d`.
* **Sender** computes the shared secret as `esk × pk_d`.
* **Receiver** computes the same secret as `ivk × ephemeralKey`.

### ML-KEM-768

The receiver shares a public encapsulation key `ek` and keeps the decapsulation key `dk`
private.

* **Sender** runs `Encaps(ek)` to obtain a second secret and a ciphertext `ct`.
* **Sender** publishes `ct` in `vOpaquePayloads[i]` for Action `i`.
* **Receiver** recovers the second secret with `Decaps(dk, ct)`.

## How the note is encrypted

Both wallets combine the ECDH-derived key, the ML-KEM secret, and context that binds the key
to the Action and its payload. The sender encrypts the note **once**. The receiver uses the
same key to decrypt `encCiphertext`.

## Data posted on-chain

All four entries below belong to Action `i`. The first three are part of the Action itself.
The bundle stores the 1,088-byte ML-KEM ciphertext separately in `vOpaquePayloads[i]`, at
the same index as the Action. This preserves the existing Action encoding.

| Field                              | What the sender publishes                    | Size    |
|------------------------------------|----------------------------------------------|---------|
| `vActionsOrchard[i].ephemeralKey`  | Ephemeral ECDH public key                    | 32 B    |
| `vActionsOrchard[i].encCiphertext` | Encrypted note and memo                      | 580 B   |
| `vActionsOrchard[i].outCiphertext` | Encrypted sender recovery data, when enabled | 80 B    |
| `vOpaquePayloads[i]`               | Payload containing the ML-KEM-768 ciphertext | 1,952 B |

A 1,088-byte ciphertext leaves 864 bytes for discovery metadata and any other
data required by the wallet encoding. Three Actions occupy 5,856 payload bytes.

```
vOpaquePayloads
├── [0]    bytes 0–1951
├── [1]    bytes 1952–3903
└── [2]    bytes 3904–5855
```

## Where payloads appear in the bundle

```
Ironwood bundle (new variant)
├── Value pool delta
├── Effecting data
│   ├── nActionsOrchard
│   ├── vActionsOrchard
│   ├── flagsOrchard
│   └── vOpaquePayloads        ← 1,952 B per Action
└── Authorizing data
    ├── anchorOrchard
    ├── sizeProofsOrchard
    ├── proofsOrchard
    ├── vSpendAuthSigsOrchard
    └── bindingSigOrchard
```

# Specification

## Activation and scope

This ZIP defines a variant of the Ironwood bundle in v7 transactions [^zip-0248].
It requests `bundleType = 4`, `bundleVariant = 2`. The variant number is
provisional. In this ZIP, “variant 2” refers to this bundle variant.

Before activation, full validators MUST reject transactions containing variant 2.
A v7 transaction can contain at most one Ironwood bundle.

This proposal assumes that `IronwoodJoinSplit` (Hinoki) and opaque payloads
activate together in a single Ironwood bundle variant, replacing variant 0.
From activation, every Ironwood output carries a fixed-size opaque payload,
including payments to existing addresses and zero-valued outputs.

Variant 2 inherits the rules of Ironwood variant 0 except as specified below.

## Bundle encoding

Let `n` be the number of Actions in the Ironwood bundle. The effecting data
of variant 2 consists of the following fields, in order.

| Bytes     | Field              | Type                                      |
|-----------|--------------------|-------------------------------------------|
| varies    | `nActionsOrchard`  | `compactSize` encoding of `n`             |
| `820 × n` | `vActionsOrchard`  | `OrchardActionEffecting[n]`               |
| 1         | `flagsOrchard`     | `byte`                                    |
| `n × 1952` | `vOpaquePayloads`  | `n` consecutive strings of 1,952 bytes each |

The first three fields retain their ZIP 248 encodings and constraints. The
bundle MUST contain at least one Action. Each Action MUST have exactly one
1,952-byte opaque payload, including Actions with zero-valued outputs.

`vOpaquePayloads` immediately follows `flagsOrchard`. It has no count, length
prefixes or indices. For each zero-based index `i` from 0 through `n − 1`,
the 1,952 bytes starting at offset `1952 × i` from the start of the vector
belong to `vActionsOrchard[i]`.

A parser that decodes variant 2 MUST reject the transaction if the number of
bytes remaining in the effecting data after `flagsOrchard` differs from
`1952 × n`. It MUST check this equality without integer overflow.
The enclosing `nBundleDataLen` counts all fields in the table.

Full validators MUST enforce these structural rules and the commitments
below. They MUST NOT impose any condition on the contents of a payload,
including whether it encodes a valid ciphertext or discovery metadata.

## Payload commitments

Write `H(tag, data)` for BLAKE2b-256 with the indicated 16-byte ASCII
personalization string and byte string input `data`. The output is 32 raw
bytes. Write `||` for byte concatenation. For each Action, hash the complete
payload without a length prefix or index. Then hash the concatenation of
the resulting digests in Action order.

```
D[i] = H("ZTxIdIrnPaylLeaf", vOpaquePayloads[i])

ironwood_opaque_payloads_digest =
    H("ZTxIdIrnPaylList", D[0] || ... || D[n-1])
```

The list contains exactly `n` digests and no encoded count or length.

## Changes to ZIP 248

### Registration and parsing

Register Ironwood variant 2 in the v7 Transaction Bundle Type Registry
of ZIP 248 [^zip-0248] with the following permissions.

| `bundleType` | `bundleVariant` | `mValuePoolDeltas` | `mEffectBundles` | `mAuthBundles` |
|--------------|-----------------|--------------------|------------------|----------------|
| 4            | 2               | Yes                | Yes              | Yes            |

A variant 2 entry in `mValuePoolDeltas` MUST have a corresponding entry in
`mEffectBundles`. Each variant 2 effecting bundle MUST have a corresponding
entry in `mAuthBundles`. All Ironwood entries in these maps MUST use the same
variant.

The Action encoding, logical counts, flags, value pool deltas, coinbase
checks and proofs follow the rules for Ironwood variant 0.
Each Action counts once toward the block limits in ZIP 218 [^zip-0218].

Parsers that decode the effecting data MUST enforce the rules in
“Bundle encoding” above. Rule 3 of “Bundle-aware parsing rules” also
applies to the authorizing data of Ironwood variant 2.

### Transaction identifier

For variant 2, the Ironwood branch of the ZIP 248 transaction identifier
digest tree includes the payload digest after `flagsOrchard`.

```
(bundle_type_id || bundle_variant || ironwood_effects_digest)
    ├── ironwood_actions_compact_digest
    ├── ironwood_actions_memos_digest
    ├── ironwood_actions_noncompact_digest
    ├── flagsOrchard
    └── ironwood_opaque_payloads_digest
        └── D[i] (one per Action, in order)
            └── vOpaquePayloads[i]
```

Compute the three Action digests as for Ironwood variant 0, using the
personalization strings in T.3.4 of ZIP 248. Compute
`ironwood_opaque_payloads_digest` as defined in “Payload commitments” above.

For variant 2, `ironwood_effects_digest` (T.3.4) is the BLAKE2b-256 hash
of the following 129 bytes in order, personalized by `ZTxIdIrnV2Effect`.

```
T.3.4a: ironwood_actions_compact_digest    (32 bytes)
T.3.4b: ironwood_actions_memos_digest      (32 bytes)
T.3.4c: ironwood_actions_noncompact_digest (32 bytes)
T.3.4d: flagsOrchard                       (1 byte)
T.3.4e: ironwood_opaque_payloads_digest    (32 bytes)
```

The Ironwood entry in T.3 consists of `04` (T.3a) and `02` (T.3b)
followed by this digest (T.3c).

### Authorizing data and signatures

Variant 2 uses the same authorizing data encoding and `ironwood_auth_digest`
(A.1.4) as Ironwood variant 0, including the commitment to the anchor.
The authorizing data commitment identifies the bundle as `04 02` (A.1a and A.1b).

For Ironwood variant 2, `spendAuthSig` and `bindingSig` MUST use sighash
variant 0 with empty `associatedData`. The signature digest commits to the
payloads through `txid_digest` (S.2). S.5 and S.6 encode the bundle type
and variant as `04` and `02`, respectively. The signature contexts are unchanged.

## Changes to ZIP 218

From NU9 activation, the shielded cost of a block, as defined by ZIP 218
[^zip-0218], also includes the post-quantum shielded bundles below. Every input
and output counts, including padding.

| Bundle part | Inputs | Outputs | Cost |
|-------------|--------|---------|------|
| Ironwood payment JoinSplit, 2×2 | 2 | 2 | 2 |
| Ironwood payment JoinSplit, 5×5 | 5 | 5 | 5 |
| Ironwood key switch JoinSplit | 10 | 2 | 10 |
| Orchard key switch proof | 10 | 0 | 10 |
| Sapling withdrawal | 2 | 0 | 2 |

The cost of each part is the larger of its input and output counts. The total
shielded cost of a block, including these parts, MUST NOT exceed
`GlobalShieldedBudget` (330). These parts do not count toward the per-pool
limits, which are unchanged.

**Rationale:** ZIP 218 charges one unit for an Action, which has one input and
one output and takes 148 bytes in a compact block. Charging the larger count
keeps every part at or below 148 compact bytes per unit, so the bound of 48,840
compact bytes per block still holds. This is a safeguard, and is not expected to
restrict any block at current proof sizes. Under the planned recovery rules,
these parts are valid only once the pools are closed to ordinary Actions, so a
block never contains both. A block of only these parts reaches the block size
limit at about 240 units. The rule keeps the bound if proofs become smaller,
blocks become larger, or a later upgrade allows both kinds in one block. The
budget does not cover opaque payloads, which wallets download separately.

## Changes to ZIP 317

From activation of this ZIP, calculate the Ironwood contribution to the
ZIP 317 conventional fee [^zip-0317] as follows.

Each variant 2 Action contributes five logical actions. One accounts for the
Action itself and four account for the 1,952-byte payload at one additional
logical action per 500 bytes or fraction thereof, rounded up per Action.
Two variant 2 Actions therefore contribute ten logical actions.

A transaction without an Ironwood bundle has no Ironwood contribution.

Wallets use the height at which they expect the transaction to be mined.
Nodes use the height of the next block. The marginal fee, grace actions and
other contributions remain unchanged. This fee policy imposes no consensus
requirement.

# Rationale

## Leaving protocol choice to the wallet

Post-quantum key exchange mechanisms differ in their support for diversified addresses,
ciphertext and public key sizes, and standardization maturity.

Xiphos [^xiphos] extends Kopis with native support for diversified addresses. However, it is
relatively new, and its standardization status remains pending.

ML-KEM [^fips203], while standardized, does not natively support public key diversification.

The proposed payload length accommodates both ML-KEM and Xiphos at the 768 and 1024
parameter sets, including space for payment discovery metadata.

The following examples include a 32-byte discovery tag in the 1,952-byte payload.

| Key exchange and encoding | Ciphertext | Discovery tag | Remaining |
|---------------------------|-----------:|--------------:|----------:|
| ML-KEM-768                |    1,088 B |          32 B |     832 B |
| Xiphos-768                |    1,088 B |          32 B |     832 B |
| ML-KEM-1024               |    1,568 B |          32 B |     352 B |
| ML-KEM-1024 with Kemeleon |    1,920 B |          32 B |       0 B |
| Xiphos-1024               |    1,472 B |          32 B |     448 B |

Wallet standards define how to construct the complete payload. Accommodating multiple
key exchange mechanisms within the same payload length does not establish that their
on-chain representations are indistinguishable.

## No consensus payload validation

As with existing Ironwood note encryption, consensus does not establish that the intended
recipient can discover or decrypt a payment. An incorrectly constructed payload may
therefore result in a valid transaction whose recipient cannot recover the note.

## Resource consumption and fees

At the ZIP 218 [^zip-0218] limit of 330 Ironwood Actions per block and a target block
spacing of 25 seconds, the network can accommodate up to 1,140,480 Actions per day.
At full utilization, variant 2 adds 2.23 GB per day or about 813 GB per year.

| Format | Additional chain data per day | Light wallet bandwidth per day | Conventional fees per day |
|--------|-------------------------------|--------------------------------|---------------------------|
| Variant 0 | 0 | 169 MB | \$7,983 |
| Variant 2 | 2.23 GB | 2.40 GB | \$39,917 |

These estimates assume 148 compact bytes per Action, a wallet that downloads every
payload, 1,000 zats per logical action [^zip-2009] and an illustrative exchange rate
of \$700 per ZEC. They exclude framing and other transaction data. Units are decimal.

### Fee policy

The 500-byte unit accounts for propagation, storage and light wallet synchronization
costs. The fixed size gives every variant 2 Action the same fee contribution regardless
of the recipient's address or the wallet's use of the payload.

### Cost of on-chain spam

An ordinary Ironwood Action can already carry 660 bytes of arbitrary data through
`encCiphertext` and `outCiphertext`. Variant 2 increases that capacity to 2,612 bytes.
Under the assumptions above, conventional fees per MB of arbitrary data rise from
\$10.61 to \$13.40. A wallet downloading every payload would receive 2.84 times as
many bytes per dollar spent on spam.

### Light wallet synchronization

ZIP 218 selected its Action limits to constrain worst-case light wallet synchronization
bandwidth. Downloading every opaque payload would significantly increase that bandwidth for
wallets adopting post-quantum note encryption.

A wallet performing ML-KEM decapsulation for every Action would additionally process up to
1,140,480 ciphertexts per day per scanning key.

Payment discovery protocols can substantially reduce both costs. For example, downloading
a 32-byte discovery tag per Action would increase worst-case daily synchronization
bandwidth from 169 MB to approximately 205 MB, before retrieving candidate payments.
PIR-based discovery can further reduce the amount of data downloaded by individual wallets.

The appropriate fee policy may evolve with observed network usage and the adoption of these
discovery protocols.

## Payload authentication

### Independent authentication of individual payloads

We hash each opaque payload individually before combining the resulting hashes into a single
bundle digest. This allows a light wallet to authenticate an individual payload against a
trusted transaction identifier without downloading the remaining payloads in the bundle.

For example, consider a transaction containing 20 Ironwood Actions with 1,952-byte opaque
payloads. A wallet interested in a single Action can retrieve its payload and the 19
remaining 32-byte payload hashes, along with the other digests required to reconstruct the
transaction identifier. This reduces the opaque payload data required for verification from
39,040 bytes to 2,560 bytes.

A single hash over the concatenated payloads would require downloading all 20 payloads to
perform the same verification.

This property is particularly useful for protocols that rely on selective retrieval, such as
PIR. Authentication establishes that a retrieved payload belongs to a particular Action. It
does not establish that a discovery service has returned every payment relevant to the
wallet.

### Separation from the compact Action digest

Ironwood commits to compact Action data separately from the remaining Action data. This
allows light wallets to authenticate the information required for compact scanning without
downloading complete Actions.

We preserve this property by committing to opaque payloads through a separate digest. A
light wallet can therefore authenticate compact Action data without downloading any opaque
payloads, independently of its payment discovery protocol.

### Authenticated partial scanning

Some discovery protocols may benefit from downloading a small prefix of every opaque payload
and retrieving the remaining bytes only for candidate payments. A separate commitment to
these prefixes would allow wallets to authenticate them independently.

However, this would require consensus to define a prefix boundary, constraining future
payload formats. Discovery protocols that derive expected tags locally and retrieve complete
payloads selectively can already use the individual payload commitments described above.

We therefore commit to each payload in its entirety. If authenticated partial scanning
becomes a requirement, a subsequent network upgrade can introduce a new bundle variant
supporting it.

## No version for the opaque data

Four considerations favor leaving the payload unversioned.

1. **Consensus opacity.** Consensus never interprets the payload, so it has no reason to
   know its version.
2. **Privacy.** A public version byte would distinguish ML-KEM, Xiphos and future schemes,
   fragmenting the anonymity set even if payload lengths are identical.
3. **Existing versioning mechanism.** ZIP 248 already provides `bundleVariant` for future
   changes to the consensus structure.
4. **Wallet-level extensibility.** The recipient's address can communicate the required
   encryption scheme to the sender off-chain.

## Bundle-level encoding

Each opaque payload corresponds to the Action at the same index. We encode the payloads as a
separate vector within the bundle, following the existing convention for spend authorization
signatures.

This preserves the existing 820-byte Action encoding and allows implementations to read or
skip all opaque payloads as a contiguous sequence.

## Number of opaque payloads

To save bandwidth, we could allow wallets to omit opaque payloads for Actions with
zero-valued outputs.

However, Orchard deliberately unified spends and outputs into Actions to hide their
respective counts. Decoupling the number of opaque payloads from the number of Actions could
reintroduce some of that information leakage, even if the payloads are unindexed.

We therefore assign one fixed-size payload to each Action. This prevents the
number and lengths of payloads from revealing which Actions have dummy outputs,
simplifies resource accounting, and gives each Action a corresponding payload
at the same index.

To preserve the existing protection against spend and output count leakage,
the wallet protocol must ensure that payloads for dummy outputs are computationally
indistinguishable from those for real outputs. Uniformly random bytes do not
necessarily satisfy this requirement.

## Fixed payload length

We propose a fixed opaque payload length of 1,952 bytes per Ironwood Action.
A 1,920-byte Kemeleon encoding of an ML-KEM-1024 ciphertext [^kemeleon] and
a 32-byte discovery tag together fill the payload exactly. Wallet protocols
that use a shorter tag can use the remaining space for other metadata or padding.

Consensus fixes only the total payload length. Wallet standards define the
encoding of the entire payload, including any discovery metadata and padding.
This ZIP does not reserve a fixed region for metadata or require a particular
key exchange or discovery protocol.

If payments to existing addresses used shorter payloads than hybrid payments,
observers could distinguish them by length. A fixed length removes this distinction
across variant 2 transactions, at the cost of additional storage and bandwidth
when a wallet needs fewer bytes. Wallet standards must specify how to construct
the entire payload for classical payments, hybrid payments and dummy outputs.

## No node restriction on pruning

Pruned nodes can already discard historical transaction bodies, including `ephemeralKey`,
`encCiphertext` and `outCiphertext`. Wallets recovering from seed therefore depend on
infrastructure that retains historical ciphertexts, as it does today.

## Compatibility with shared authorization

The proposed shared authorization for PQ transparent inputs [^shared] and
opaque Ironwood payloads can activate independently. A transaction using both
has a shared transparent signature with sighash variant 1 and Ironwood
signatures with sighash variant 0. Both algorithms include `txid_digest` in
S.2. Changing a payload therefore changes the message signed by both kinds
of signer. The shared signature still identifies the transparent bundle
(type 0, variant 0), while the Ironwood signatures identify type 4, variant 2.

## Compatibility with IronwoodJoinSplit and Hinoki

Under the joint activation plan, a single Ironwood bundle variant combines
`IronwoodJoinSplit` (Hinoki) and opaque payloads. The Action-based description
above specifies the payload encoding and commitment structure independently of
the final JoinSplit design. Once that design is final, we will update this ZIP
to specify the combined variant. The following discussion is illustrative.

### Recipient binding

The `IronwoodJoinSplit` statement [^ironwood-joinsplit] binds each output to the
recipient's diversified base `g_d` and diversified transmission key `pk_d` through
the note commitment. When the note is spent, the statement checks that
`pk_d = ivk × g_d`, where `ivk` is the spender's incoming viewing key.

Both components also participate in the existing Ironwood key exchange. A hybrid
key exchange can retain them and introduce an additional public encapsulation
key used exclusively for note encryption. Under this approach, the note commitment
and spending conditions remain unchanged. The circuit need not perform the
additional key exchange.

The wallet specification defines how the recipient communicates the additional
key material and how the sender constructs the encrypted note and its opaque
payload. The transaction signature digest commits to both. As with existing
Ironwood payments, the proof does not establish that the intended recipient
can decrypt the note.

### Payloads per output

An Ironwood Action has one output, while an `IronwoodJoinSplit` has multiple outputs. A
future JoinSplit bundle variant would index `vOpaquePayloads` by output, keeping the same
fixed payload size and per-payload digest structure.

Every output gets an entry, including zero-valued outputs. The following
diagram illustrates a payment transaction.

```
-Ironwood bundle (this ZIP)
+IronwoodJoinSplit bundle (Hinoki)
 ├── Value pool delta
 ├── Effecting data
-│   ├── nActionsOrchard
-│   ├── vActionsOrchard
-│   ├── flagsOrchard
-│   └── vOpaquePayloads               ← 1 per Action
+│   ├── JoinSplits                    ← multiple outputs per JoinSplit
+│   └── vOpaquePayloads               ← unchanged format, 1 per output
 └── Authorizing data
     ├── anchorOrchard
-    ├── sizeProofsOrchard
-    ├── proofsOrchard                 ← independent of sighash
-    ├── vSpendAuthSigsOrchard         ← binds sighash
-    └── bindingSigOrchard
+    └── JoinSplit proofs              ← include spend authorization
```

### Partially created transaction workflows

In the proposed Hinoki design, software and hardware wallets use the same
JoinSplit circuit for payments. A software wallet proves knowledge of the
spending key. A hardware wallet signs the transaction signature digest
(`SigHash`) once using its registered Bonsai key. Each JoinSplit proof verifies
the signature privately, so neither the signature nor the Bonsai public key
appears on chain.

Both authorization methods bind the same `SigHash`, which commits to
`vOpaquePayloads`.

In a partially created Zcash transaction (PCZT) workflow, participants must
finalize all opaque payloads before computing `SigHash` for signing or proving.
Changing a payload afterward invalidates the payment proofs and any signature
over the previous digest.

### Fees for future JoinSplit outputs

The proposed fee of one additional logical action per 500 bytes or fraction thereof of
opaque payload data would apply independently to each `IronwoodJoinSplit` output. Larger
proofs do not reduce the incremental propagation, storage, or light wallet synchronization
costs of opaque payloads.

A future ZIP 317 update for `IronwoodJoinSplit` should account for opaque payloads
separately from the base JoinSplit cost, avoiding double counting if payload bytes are
already included in its fee calculation.

# Open Questions

**Can all intended wallet protocols fit within 1,952 bytes?** The 1,920-byte
Kemeleon encoding leaves 32 bytes for all other payload data. Wallet specifications
should account for any discovery metadata, framing and padding, including for
payments to existing addresses and dummy outputs.

**How should a recipient communicate support for hybrid key exchange?**

The wallet specification must determine how the recipient communicates the
additional key material and how the sender selects a key exchange when a
payment address contains multiple compatible receiver types.

**Should activation of nonempty opaque payloads be deferred until the wallet
specification is complete?**

An alternative to the proposed activation plan would introduce parsing support
while initially permitting only empty payloads under consensus. A subsequent
network upgrade could enable the fixed-size payloads once the wallet
specification is complete.

# Deployment

Proposed for NU9.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-2005]: [ZIP 2005. Ironwood Quantum Recoverability.](zip-2005.md)

[^ironwood-joinsplit]: [IronwoodJoinSplit. Interim Post-Quantum Protocol.](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/ironwood-joinsplit.html)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^fips203]: [NIST FIPS 203. Module-Lattice-Based Key-Encapsulation Mechanism Standard, Table 3.](https://doi.org/10.6028/NIST.FIPS.203)

[^kemeleon]: [Kemeleon Encodings, draft-irtf-cfrg-kemeleon-02, 1,920-byte ML-KEM-1024 ciphertext encoding.](https://www.ietf.org/archive/id/draft-irtf-cfrg-kemeleon-02.html)

[^xiphos]: [Xiphos: Diversifiable Kopis (draft).](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)

[^zip-0218]: [ZIP 218. 25-second Block Target Spacing.](zip-0218.md)

[^zip-2009]: [ZIP 2009. Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10.](zip-2009.md)

[^shared]: [Shared Authorization for Post-Quantum Transparent Inputs (draft).](https://github.com/zcash/zips/pull/1586)
