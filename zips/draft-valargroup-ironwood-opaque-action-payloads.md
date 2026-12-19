    ZIP: Unassigned
    Title: Opaque Action Payloads for Ironwood
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
            Ryan Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Consensus
    Updates: ZIP 248, ZIP 317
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
find incoming payments. Wallets may use this metadata with private information retrieval
(PIR) to query a payment index privately. For example, 32 bytes of discovery metadata may
consist of a 16-byte discovery tag and a 16-byte encrypted recovery hint. Wallet standards
define the format and length of this metadata.

# Abstract

This ZIP proposes a new Ironwood bundle variant that allows senders to attach a bounded,
opaque payload to each Action. The primary applications are post-quantum note encryption and
payment discovery.

Post-quantum key exchange mechanisms and payment discovery protocols have different data
requirements and may evolve independently. The proposed encoding accommodates both
Xiphos-768 and ML-KEM-768, as well as protocols that require additional discovery
information alongside their ciphertexts.

Each payload may contain up to 2,048 bytes. All payloads within a bundle have the same
length, which is encoded once.

This proposal focuses on consensus, enforcing encoding, size bounds, cryptographic
commitments, and the association between payloads and Actions. The wallet specification is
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

For example, ML-KEM-768 produces a 1,088-byte ciphertext [^fips203]. A payment discovery
protocol that attaches 32 bytes of discovery metadata would require 1,120 bytes. Other
constructions may have different requirements.

We propose defining a common encoding for this data while leaving the choice of protocol to
wallet standards. This lets wallets adopt new payment protocols without requiring a network
upgrade, provided they stay within the consensus constraints.

# Privacy Implications

The bundle variant, payload length and payload contents are publicly observable. Although
the encoding introduces no explicit protocol identifier, differences in payload lengths or
contents may reveal the payment protocol or wallet software used to construct a transaction,
reducing the effective anonymity set.

Within a bundle, uniform payload lengths prevent an observer from identifying which Actions
carry real payments by length alone. This property does not extend to payload contents.

Wallet protocols should preserve recipient key privacy and ensure that an observer without
the relevant private keys cannot distinguish between:

* Payments using classical and hybrid key exchange.
* Payments using different supported hybrid key exchange mechanisms.
* Real and dummy outputs.

These properties apply to the entire payload, including any discovery metadata. They may be
achieved by requiring all supported payload encodings to be computationally indistinguishable
from uniformly random byte strings of the same length, or by co-designing protocols to
produce mutually indistinguishable payload distributions.

Consensus enforces structural uniformity within a bundle. Wallet standards are responsible
for specifying how these privacy properties are achieved across transactions.

This proposal does not itself provide post-quantum confidentiality. The privacy properties
of individual encryption and payment discovery protocols require separate analysis.

# Requirements

* Define a new Ironwood bundle variant, the encoding and size bounds of opaque payloads, and
  their commitment to the transaction identifier and signature digests.
* Extend ZIP 317 [^zip-0317] to account for the additional data carried by opaque payloads.

# Non-requirements

Wallet standards define the encryption scheme, key encapsulation mechanism (KEM), key
derivation, address or receiver format, tag or hint format, scanning method, PIR protocol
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
| `vOpaquePayloads[i]`               | ML-KEM-768 ciphertext for this Action        | 1,088 B |

Three unpadded ML-KEM-768 ciphertexts illustrate the encoding. This length is valid under
consensus. For initial standard relay a wallet would add 32 bytes of discovery metadata or
padding to each ciphertext.

```
opaquePayloadLen = 1088 (0xFD 40 04)

vOpaquePayloads # 3 × 1,088 = 3,264 bytes
├── [0]    bytes 0–1087       ML-KEM ciphertext
├── [1]    bytes 1088–2175    ML-KEM ciphertext
└── [2]    bytes 2176–3263    ML-KEM ciphertext
```

Consensus enforces the structure and size of the opaque payloads. Wallets agree on how to
encode and interpret them.

## Where payloads appear in the bundle

```
Ironwood bundle (new variant)
├── Value pool delta
├── Effecting data
│   ├── nActionsOrchard
│   ├── vActionsOrchard
│   ├── flagsOrchard
│   ├── opaquePayloadLen       ← encoded once for all Actions
│   └── vOpaquePayloads        ← new, up to 2,048 B per Action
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
The adopting network upgrade activates variant 2 and determines whether
Ironwood variant 0 remains valid. A v7 transaction can contain at most one
Ironwood bundle.

Variant 2 inherits the rules of Ironwood variant 0 except as specified below.

## Bundle encoding

Let `n` be the number of Actions in the Ironwood bundle and `L` the common
payload length in bytes. Both are nonnegative integers. The effecting data of
variant 2 consists of the following fields, in order.

| Bytes     | Field              | Type                                      |
|-----------|--------------------|-------------------------------------------|
| varies    | `nActionsOrchard`  | `compactSize` encoding of `n`             |
| `820 × n` | `vActionsOrchard`  | `OrchardActionEffecting[n]`               |
| 1         | `flagsOrchard`     | `byte`                                    |
| varies    | `opaquePayloadLen` | `compactSize` encoding of `L`             |
| `n × L`   | `vOpaquePayloads`  | `n` consecutive strings of `L` bytes each |

The first three fields retain their ZIP 248 encodings and constraints. The
bundle MUST contain at least one Action. The sender MUST encode `L` once,
immediately after `flagsOrchard`, using the shortest `compactSize` encoding.
The permitted range is 0 through 2,048 inclusive.

`vOpaquePayloads` has no count prefix, per-entry lengths, indices or other
framing. For each zero-based index `i` from 0 through `n − 1`, the `L` bytes
starting at offset `i × L` from the start of the vector belong to
`vActionsOrchard[i]`. This includes Actions with zero-valued outputs. If `L`
is zero, the length field is the byte `00` and the vector consists of `n`
empty strings occupying zero bytes.

A parser that decodes variant 2 MUST reject the transaction if the length
is absent, noncanonical or out of range, or if the number of bytes remaining
in the effecting data after the length differs from `n × L`. It MUST check
this equality without integer overflow. The enclosing `nBundleDataLen`
counts all fields in the table, including the encoded length.

Full validators MUST enforce these structural rules and the commitments
below. They MUST NOT impose any condition on the contents of a payload,
including whether it encodes a valid ciphertext or discovery metadata.

## Payload commitments

Write `H(tag, data)` for BLAKE2b-256 with the indicated 16-byte ASCII
personalization string and byte string input `data`. The output is 32 raw
bytes. Write `||` for byte concatenation. For each Action, hash the complete
payload without a length prefix or index. Then hash the encoded common
length and the resulting digests in Action order.

```
D[i] = H("ZTxIdIrnPaylLeaf", vOpaquePayloads[i])

ironwood_opaque_payloads_digest =
    H("ZTxIdIrnPaylList", compactSize(L) || D[0] || ... || D[n-1])
```

The list contains exactly `n` digests and no encoded count. For `L = 0`,
each `D[i]` is the digest of the empty byte string. The list still contains
one digest per Action.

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
        ├── opaquePayloadLen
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

## Changes to ZIP 317

From activation of this ZIP, calculate the Ironwood contribution to the
ZIP 317 conventional fee [^zip-0317] as follows.

$$\mathit{contribution}_{\mathsf{Ironwood}} = n \cdot \left(1 + \left\lceil \frac{L}{500} \right\rceil\right)$$

Here $n$ is the number of Ironwood Actions, or zero if there is no Ironwood
bundle. For Ironwood variant 2, $L$ is `opaquePayloadLen` in bytes. In all
other cases $L = 0$.

Round up separately for each Action. Exclude the encoded length field itself.
Two Actions with 1,120-byte payloads contribute eight logical actions.
Two Actions with empty payloads contribute two.

Wallets use the height at which they expect the transaction to be mined.
Nodes use the height of the next block. The marginal fee, grace actions and
other contributions remain unchanged. This fee policy imposes no consensus
requirement.

## Transaction relay policy

For standard relay of a variant 2 transaction, nodes SHOULD initially accept
only `opaquePayloadLen` values of 0 and 1,120, subject to all other relay
checks. Nodes can revise this set independently of network upgrades. A full
validator MUST NOT reject a block solely because a transaction uses a
consensus-valid length outside the local relay set.

# Rationale

## Leaving protocol choice to the wallet

Post-quantum key exchange mechanisms differ in their support for diversified addresses,
ciphertext and public key sizes, and standardization maturity.

Xiphos [^xiphos] extends Kopis with native support for diversified addresses. However, it is
relatively new, and its standardization status remains pending.

ML-KEM [^fips203], while standardized, does not natively support public key diversification.

Both Xiphos-768 and ML-KEM-768 produce 1,088-byte ciphertexts. However, the requirements of
a post-quantum payment protocol may extend beyond the ciphertext itself.

For example, PIR-based payment discovery protocols may benefit from attaching 32 bytes of
discovery metadata to the ciphertext, increasing the payload size to 1,120 bytes. Future
constructions may have different requirements altogether.

Even if Xiphos becomes the preferred key exchange mechanism, fixing the payload size in
consensus would constrain the evolution of these protocols.

We therefore propose that consensus enforce size bounds, Action association, and integrity
for opaque payloads, while leaving their encoding and interpretation to wallet standards.
This lets payment protocols evolve without a network upgrade, as long as they remain within
these constraints.

## No consensus payload validation

As with existing Ironwood note encryption, consensus does not establish that the intended
recipient can discover or decrypt a payment. An incorrectly constructed payload may
therefore result in a valid transaction whose recipient cannot recover the note.

## Resource consumption and fees

At **1,000 zats per logical action** [^zip-2009] and an illustrative exchange rate of
**\$700 per ZEC**, filling every available Ironwood Action with a 2,048-byte opaque payload
would cost approximately **\$47,900 per day** in conventional fees under the proposed
policy. This is six times the cost of filling the same Action capacity today.

For the proposed 1,120-byte payment discovery format, the corresponding cost would be
approximately **\$31,933 per day**, four times the current cost.

At the ZIP 218 [^zip-0218] limit of 330 Ironwood Actions per block and a target block
spacing of 25 seconds, the network can accommodate up to 1,140,480 Ironwood Actions per day.

| Payload per Action | Additional chain data per day | Light wallet bandwidth per day | Conventional fees per day |
|--------------------|-------------------------------|--------------------------------|---------------------------|
| ECDH today         | 0                             | 169 MB (1×)                    | \$7,983 (1×)              |
| 1,088 B            | 1.24 GB                       | 1.41 GB (8.4×)                 | \$31,933 (4×)             |
| 1,120 B            | 1.28 GB                       | 1.45 GB (8.6×)                 | \$31,933 (4×)             |
| 2,048 B            | 2.34 GB                       | 2.50 GB (14.8×)                | \$47,900 (6×)             |

These estimates assume full utilization throughout the day, 148 compact bytes per Action,
and a wallet that downloads every payload. They exclude framing and other transaction data.
MB and GB use decimal units. The conventional fees illustrate the proposed policy. Consensus
does not enforce these amounts, and some lengths shown fall outside the initial relay set.

At maximum utilization, opaque payloads would contribute up to 853 GB of additional archival
storage per year. Consensus validation requires only bounded parsing and hashing,
independently of the encryption scheme.

### Fee policy

We propose charging one additional logical action for every 500 bytes or fraction thereof of
opaque payload data, calculated independently for each Ironwood Action.

For comparison, ZIP 317 Revision 3 counts one logical action per 800 bytes of PQ transparent
inputs. The table also illustrates a smaller 272-byte unit.

Opaque payloads contribute to transaction propagation and archival storage costs. Depending
on the payment discovery protocol, they may also contribute directly to light wallet
synchronization costs.

The table shows the **total number of logical actions** charged for one Ironwood Action
under three pricing policies. Each column uses a different chunk size. Count one logical
action for the Ironwood Action itself, then add one for each full or partial chunk of
payload data.

For example, under the proposed 500-byte policy, a 1,120-byte payload fills two 500-byte
chunks and uses 120 bytes of a third. The table shows **4** because the base Action counts
as one and the payload adds three. At 1,000 zats per logical action, this contributes
**4,000 zats** to the transaction fee.

| Payload size | 272 B per logical action | 500 B per logical action | 800 B per logical action |
|--------------|--------------------------|--------------------------|--------------------------|
| 1,088 B      | 5                        | **4**                    | 3                        |
| 1,120 B      | 6                        | **4**                    | 3                        |
| 1,188 B      | 6                        | **4**                    | 3                        |
| 1,600 B      | 7                        | **5**                    | 3                        |
| 2,048 B      | 9                        | **6**                    | 4                        |

The proposed 500-byte unit accounts for the additional synchronization costs while avoiding
an economic disincentive to adopt more efficient payment discovery protocols. In particular,
adding 32 bytes of discovery metadata to a 1,088-byte ciphertext does not increase the fee.

| Payload format        | Bytes per Action | Logical actions | ZEC     | USD     |
|-----------------------|------------------|-----------------|---------|---------|
| No opaque payload     | 0                | 1               | 0.00001 | \$0.007 |
| ML-KEM-768            | 1,088            | 4               | 0.00004 | \$0.028 |
| PIR payment discovery | 1,120            | 4               | 0.00004 | \$0.028 |
| PIR key registration  | 1,188            | 4               | 0.00004 | \$0.028 |
| Maximum payload       | 2,048            | 6               | 0.00006 | \$0.042 |

Amounts are per Ironwood Action. With these assumptions the minimum conventional fee per
transaction remains 0.00002 ZEC (\$0.014). The 1,088-byte and 1,188-byte examples illustrate
fees outside the initial standard relay set.

### Cost of on-chain spam

An Ironwood Action can already carry 660 bytes of arbitrary data through `encCiphertext` and
`outCiphertext`, whose contents consensus does not validate for ordinary transactions.

Under the proposed pricing, a 1,120-byte opaque payload increases the cost per megabyte of
arbitrary data by 48%. However, a light wallet that downloads every payload would receive
2.14 times as many bytes per dollar spent on spam.

| Payload per Action | Fees per MB of arbitrary data | Wallet bytes per dollar |
|--------------------|-------------------------------|-------------------------|
| ECDH today         | \$10.61 (1×)                  | 1×                      |
| 1,120 B            | \$15.73 (1.48×)               | 2.14×                   |
| 2,000 B            | \$13.16 (1.24×)               | 2.90×                   |
| 2,048 B            | \$15.51 (1.46×)               | 2.47×                   |

The difference between 2,000 and 2,048 bytes results from rounding fees up to the next
500-byte chunk.

We consider this trade-off acceptable given the increased cost of filling the available
Action capacity, the ability to adjust fee policy independently of consensus and the
potential for selective payment discovery to substantially reduce wallet bandwidth.

### Light wallet synchronization

ZIP 218 selected its Action limits to constrain worst-case light wallet synchronization
bandwidth. Downloading every opaque payload would significantly increase that bandwidth for
wallets adopting post-quantum note encryption.

A wallet performing ML-KEM decapsulation for every Action would additionally process up to
1,140,480 ciphertexts per day per scanning key.

Payment discovery protocols can substantially reduce both costs. For example, downloading 32
bytes of discovery metadata per Action would increase worst-case daily synchronization
bandwidth from 169 MB to approximately 205 MB, before retrieving candidate payments.
PIR-based discovery can further reduce the amount of data downloaded by individual wallets.

The appropriate fee policy may evolve with observed network usage and the adoption of these
discovery protocols.

## Payload authentication

### Independent authentication of individual payloads

We hash each opaque payload individually before combining the resulting hashes into a single
bundle digest. This allows a light wallet to authenticate an individual payload against a
trusted transaction identifier without downloading the remaining payloads in the bundle.

For example, consider a transaction containing 20 Ironwood Actions with 1,120-byte opaque
payloads. A wallet interested in a single Action can retrieve its payload and the 19
remaining 32-byte payload hashes, along with the other digests required to reconstruct the
transaction identifier. This reduces the opaque payload data required for verification from
22,400 bytes to 1,728 bytes.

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

We therefore assign one equally sized payload to each Action. When the common length is
zero, the vector occupies no bytes. This preserves the existing protection against spend and
output count leakage, simplifies resource accounting, and provides a straightforward mapping
between Actions and their associated payloads.

We accept the additional bandwidth overhead in exchange for these properties. Consensus
limits bound the worst-case resource consumption, while the fee market provides an economic
disincentive for excessive use.

## Payload size and uniformity

### Consensus byte allowance

We choose the maximum payload size to accommodate the largest post-quantum key exchange
under consideration, with room for payment discovery metadata and future protocol
extensions.

ML-KEM-1024, the largest parameter set standardized in FIPS 203 [^fips203], produces a
1,568-byte ciphertext. Adding 32 bytes of discovery metadata brings the total to 1,600 bytes
per Action.

We set the consensus limit at 2,048 bytes per Action, leaving 448 bytes of headroom.

The consensus limit represents the maximum resource commitment accepted by the network.
Relay policy restricts ordinary transactions to smaller payload lengths until larger formats
are standardized.

### Variable payload lengths

A fixed payload length across transactions would either restrict the choice of encryption
schemes or impose unnecessary padding.

For example, a fixed length of 1,600 bytes would impose 512 bytes of padding on each Action
carrying only a 1,088-byte Xiphos-768 or ML-KEM-768 ciphertext. At maximum utilization under
ZIP 218, this padding alone would contribute approximately 213 GB of additional chain data
per year.

We therefore allow payload lengths to vary across bundles while requiring uniformity within
each bundle.

### Wallet and relay policy

We recommend that wallets coordinate around a small number of standard payload lengths to
simplify relay policy and avoid unnecessarily distinguishing payment protocols by length
alone.

For example, 1,120 bytes accommodates both Xiphos-768 and ML-KEM-768 with or without 32
bytes of discovery metadata, imposing less than 3% padding overhead when the metadata is
omitted. Differences in ciphertext encodings may still distinguish the underlying schemes.

Relay policy restricts accepted payload lengths to these standardized sizes. Both wallet
conventions and relay restrictions can evolve without a network upgrade.

## No node restriction on pruning

Pruned nodes can already discard historical transaction bodies, including `ephemeralKey`,
`encCiphertext` and `outCiphertext`. Wallets recovering from seed therefore depend on
infrastructure that retains historical ciphertexts, as it does today.

## Empty opaque payloads

With `opaquePayloadLen = 0`, wallets can use variant 2 for payments that rely
exclusively on ECDH. Even if the adopting upgrade retires variant 0, wallets
can switch bundle encodings independently of their choice of key exchange.

## Compatibility with shared authorization

The proposed shared authorization for PQ transparent inputs [^shared] and
opaque Ironwood payloads can activate independently. A transaction using both
has a shared transparent signature with sighash variant 1 and Ironwood
signatures with sighash variant 0. Both algorithms include `txid_digest` in
S.2. Changing a payload therefore changes the message signed by both kinds
of signer. The shared signature still identifies the transparent bundle
(type 0, variant 0), while the Ironwood signatures identify type 4, variant 2.

## Compatibility with IronwoodJoinSplit and Hinoki

We assume that `IronwoodJoinSplit` (Hinoki) and opaque payloads will activate in the
same network upgrade as a single Ironwood bundle variant. Once the PQ Ironwood
design is final, we will update this ZIP to match it. The following discussion
is illustrative.

### Payloads per output

An Ironwood Action has one output, while an `IronwoodJoinSplit` has multiple outputs. A
future JoinSplit bundle variant would index `vOpaquePayloads` by output, keeping the same
uniform length encoding and per-payload digest structure.

When payloads are present, every output gets an entry, even if its value is zero. For
example, in the proposed hardware wallet design, a change note can carry the authority to
approve a later spend. The wallet may need to discover and recover this authority note even
when it holds no funds.

```
-Ironwood bundle (this ZIP)
+IronwoodJoinSplit bundle (Hinoki)
 ├── Value pool delta
 ├── Effecting data
-│   ├── nActionsOrchard
-│   ├── vActionsOrchard
-│   ├── flagsOrchard
-│   ├── opaquePayloadLen              ← per Action
-│   └── vOpaquePayloads               ← 1 per Action
+│   ├── JoinSplits                    ← multiple outputs per JoinSplit
+│   ├── opaquePayloadLen              ← unchanged, per output
+│   └── vOpaquePayloads               ← unchanged format, 1 per output
 └── Authorizing data
     ├── anchorOrchard
-    ├── sizeProofsOrchard
-    ├── proofsOrchard                 ← independent of sighash
-    ├── vSpendAuthSigsOrchard         ← binds sighash
-    └── bindingSigOrchard
+    ├── JoinSplit proofs
+    ├── Hardware wallet binding proofs  ← setup spends only
+    └── Bonsai signatures                ← subsequent hardware wallet spends
```

### Partially created transaction workflows

In the proposed Hinoki design, the signature digest (`SigHash`) commits to
`vOpaquePayloads`. The JoinSplit proof and either the binding proof at setup or the Bonsai
signature on subsequent spends would bind the same `SigHash`. This would authenticate the
payloads even when nodes verify the signature outside the circuit.

In a partially created Zcash transaction (PCZT) workflow, the hardware wallet may construct
the change output and its opaque payload. Participants must agree on `opaquePayloadLen`
before the device constructs that output and finalize all payloads before computing
`SigHash` for proving or signing. Changing a payload afterward invalidates any proof or
signature bound to that digest.

### Fees for future JoinSplit outputs

The proposed fee of one additional logical action per 500 bytes or fraction thereof of
opaque payload data would apply independently to each `IronwoodJoinSplit` output. Larger
proofs do not reduce the incremental propagation, storage, or light wallet synchronization
costs of opaque payloads.

A future ZIP 317 update for `IronwoodJoinSplit` should account for opaque payloads
separately from the base JoinSplit cost, avoiding double counting if payload bytes are
already included in its fee calculation.

# Deployment

Proposed for NU9.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-2005]: [ZIP 2005. Ironwood Quantum Recoverability.](zip-2005.md)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^fips203]: [NIST FIPS 203. Module-Lattice-Based Key-Encapsulation Mechanism Standard, Table 3.](https://doi.org/10.6028/NIST.FIPS.203)

[^xiphos]: [Xiphos: Diversifiable Kopis (draft).](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)

[^zip-0218]: [ZIP 218. 25-second Block Target Spacing.](zip-0218.md)

[^zip-2009]: [ZIP 2009. Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10.](zip-2009.md)

[^shared]: [Shared Authorization for Post-Quantum Transparent Inputs (draft).](https://github.com/zcash/zips/pull/1586)
