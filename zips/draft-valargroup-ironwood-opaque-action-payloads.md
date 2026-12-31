    ZIP: Unassigned
    Title: Opaque Output Payloads for Ironwood
    Owners: Dev Ojha <dev@valargroup.dev>
            Roman Akhtariev <roman@valargroup.dev>
            Ryan Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Consensus
    Updates: ZIP 218, ZIP 248, ZIP 317
    Created: 2026-12-19
    License: MIT

# Terminology

The key words "MUST" and "MUST NOT" in this document are to be interpreted as
described in BCP 14 [^BCP14] when, and only when, they appear in all capitals.

This ZIP uses the v7 transaction terminology of ZIP 248 [^zip-0248]. A **JoinSplit**
is an IronwoodJoinSplit (Hinoki) [^ironwood-joinsplit]. Its shape `a × b` gives
the number of inputs and outputs, respectively, including padding. An **opaque
payload** is a fixed-length byte string associated with one JoinSplit output.
Consensus checks its framing and commitment. Wallet protocols determine its meaning.

`compactSize` denotes the canonical unsigned integer encoding in ZIP 248.
Byte offsets and indices start at zero. Byte ranges exclude their upper bound.
Literal byte values are hexadecimal.

**Discovery metadata** is optional data in an opaque payload that helps a recipient’s wallet
find incoming payments. For example, a 32-byte discovery tag may allow a wallet to
privately query a payment index using private information retrieval (PIR). Wallet
standards define the format and length of this metadata.

# Abstract

This ZIP proposes that every output of an Ironwood JoinSplit carry exactly
1,690 bytes of opaque data. The same rule applies to payments and key switches,
including payments to existing addresses, change and zero-valued padding outputs.
Inputs without a corresponding output carry no payload.

The payloads appear together in output order at the end of the variant 1 Ironwood
effecting data. The transaction identifier commits to each payload and its position.
The signature digest in turn commits to the transaction identifier.

Wallets can use these bytes for post-quantum note encryption and payment discovery.
A common size prevents an observer from distinguishing these uses by length alone.
The contents are public, so wallet protocols also need to make real and dummy
outputs and different encryption schemes indistinguishable. This ZIP does not
itself provide post-quantum confidentiality.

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

For example, ML-KEM-1024 produces a 1,568-byte ciphertext [^fips203]. The compact
Kemeleon encoding [^kemeleon] takes 1,658 bytes, leaving 32 bytes for discovery
metadata. The 1,920-byte encoding would exceed the proposed payload size.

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

Consensus enforces a fixed payload length across variant 1 bundles. Wallet standards
define how to achieve these privacy properties across transactions.

This proposal does not itself provide post-quantum confidentiality. The privacy properties
of individual encryption and payment discovery protocols require separate analysis.

# Requirements

* Associate one opaque payload with each Ironwood JoinSplit output and commit to
  the ordered payloads in the transaction identifier and signature digest.
* Account for JoinSplits, key switches and Sapling withdrawals in the ZIP 218
  shielded budget [^zip-0218].
* Extend ZIP 317 [^zip-0317] to account for the additional data carried by opaque payloads.

# Non-requirements

Wallet standards define the encryption scheme, key encapsulation mechanism (KEM), key
derivation, address or receiver format, discovery metadata format, scanning method, PIR protocol
and any wallet type-code registry.

# Non-normative description

A payment containing a 2×2 JoinSplit followed by a 5×5 JoinSplit has seven
outputs. The sender writes both JoinSplits, the payment marker and then 11,830
bytes of payloads. The first two payloads start at offsets 0 and 1,690 within
the payload vector. The first output of the second JoinSplit has its payload
at offset 3,380. The last payload occupies bytes 10,140 through 11,829.

A key switch with one 10×2 JoinSplit has ten nullifiers and two outputs.
After the key switch marker and key commitment, the sender writes just two
payloads (3,380 bytes). A wallet checks all ten nullifiers for spends, even
though only two inputs are paired with outputs.

## Example wallet encoding

A wallet could place a compact Kemeleon encoding of an ML-KEM-1024 ciphertext
in bytes `[0..1658]` and a discovery tag in bytes `[1658..1690]`. The compact
encoding uses rejection sampling. If encoding fails, the sender repeats
encapsulation with fresh randomness and uses the shared secret from the
successful attempt [^kemeleon].

This split fills the entire payload. Consensus reserves no bytes for a tag,
a version or any particular ciphertext encoding.

# Specification

## Activation and scope

This ZIP proposes joint activation of Hinoki and opaque payloads in v7 Ironwood
`bundleType = 4`, `bundleVariant = 1` [^zip-0248]. Before activation, full
validators MUST reject variant 1. From activation, Ironwood bundles MUST use
variant 1. A transaction can contain at most one Ironwood bundle.

This proposal assumes the JoinSplit statement and the proof and key switch rules
of Hinoki [^ironwood-joinsplit]. This ZIP specifies how the bundle carries and
commits to opaque payloads. It leaves the encoding of historical variant 0
transactions unchanged.

## Bundle encoding

The variant 1 effecting data consists of the following fields in order. Let `m`
be the number of JoinSplits and `n` the sum of their output counts.

| Bytes | Field | Encoding |
|-------|-------|----------|
| varies | `nJoinSplits` | `compactSize` encoding of `m` |
| varies | `vJoinSplits` | `m` consecutive JoinSplit records |
| 1 | `operation` | `01` for a payment or `03` for a key switch |
| 0 or 64 | `keyCommitment` | Present only for a key switch |
| `1690 × n` | `vOpaquePayloads` | `n` consecutive 1,690-byte strings |

Each JoinSplit record has the following fields in order.

| Bytes | Field | Encoding |
|-------|-------|----------|
| varies | `nInputs` | `compactSize` encoding of the input count `a` |
| varies | `nOutputs` | `compactSize` encoding of the output count `b` |
| `32 × a` | `nullifiers` | One 32-byte nullifier per input in input order |
| 8 | `valueBalance` | Signed 64-bit little-endian integer |
| `724 × b` | `outputs` | `b` consecutive output records in output order |

Each output record consists of `cmx` (32 bytes), `ephemeralKey` (32 bytes),
`encCiphertext` (580 bytes) and `outCiphertext` (80 bytes), in that order.
Within each JoinSplit, output `j` uses nullifier `j` of that JoinSplit for
its `rho`. This pairing starts over at each JoinSplit boundary.

The bundle MUST contain at least one JoinSplit. If `operation` is `01`, each
JoinSplit MUST be 2×2 or 5×5. If `operation` is `03`, each JoinSplit MUST be
10×2 and the bundle MUST include the 64-byte key commitment. Parsers MUST
reject any other operation byte or combination of shapes and operation.

Every output MUST have exactly one payload, including padding and zero-valued
outputs. Enumerate the outputs in JoinSplit order, then in output order within
each JoinSplit. Payload `i` starts at offset `1690 × i` in `vOpaquePayloads`
and belongs to output `i` in this enumeration. The vector contains no count,
length prefixes or indices. An unpaired input contributes no payload.

The enclosing `nBundleDataLen` counts all bytes of the effecting data.
Parsers that decode variant 1 MUST check, without integer overflow, that the
bytes remaining after `operation` and any `keyCommitment` total exactly
`1690 × n`. They MUST reject both missing and trailing bytes.

Full validators MUST enforce these structural rules and the commitments
below. They MUST NOT impose any condition on the contents of a payload,
including whether it encodes a valid ciphertext or discovery metadata.

## Payload commitments

Write `H(tag, data)` for BLAKE2b-256 with the indicated 16-byte ASCII
personalization string and byte string input `data`. The output is 32 raw
bytes. Write `||` for byte concatenation. For each output, hash its complete
payload without a length prefix or index. Then hash the concatenation of the
resulting digests in the output order defined above.

```
D[i] = H("ZTxIdIrnPaylLeaf", vOpaquePayloads[i])

ironwood_opaque_payloads_digest =
    H("ZTxIdIrnPaylList", D[0] || ... || D[n-1])
```

The list contains exactly `n` digests and no encoded count or length.

## Changes to ZIP 248

### Registration and parsing

Register Ironwood variant 1 in the v7 Transaction Bundle Type Registry
of ZIP 248 [^zip-0248] with the following permissions.

| `bundleType` | `bundleVariant` | `mValuePoolDeltas` | `mEffectBundles` | `mAuthBundles` |
|--------------|-----------------|--------------------|------------------|----------------|
| 4            | 1               | Yes                | Yes              | Yes            |

A variant 1 entry in `mValuePoolDeltas` MUST have a corresponding entry in
`mEffectBundles`. Each variant 1 effecting bundle MUST have a corresponding
entry in `mAuthBundles`. All Ironwood entries in these maps MUST use the same
variant.

The Ironwood value pool delta is the sum of the JoinSplit value balances.
The ZIP 248 rules for omitting zero deltas and framing the maps still apply.

### Transaction identifier

For variant 1, compute three byte strings by processing the JoinSplits in
order. Each starts empty. For each JoinSplit append the following data to
each string, using the encodings above.

* `compact` receives all input nullifiers of this JoinSplit, including unpaired
  ones, followed by `cmx || ephemeralKey || encCiphertext[0..52]` for each of
  its outputs in order.
* `memos` receives `encCiphertext[52..564]` for each output in order.
* `noncompact` receives `nInputs || nOutputs || valueBalance` followed by
  `encCiphertext[564..580] || outCiphertext` for each output in order.

None of these strings includes `nJoinSplits`. Let `operationData` be the single
byte `01` for a payment or `03 || keyCommitment` for a key switch. Compute
the following digests.

```
C = H("ZTxIdIrnJSplCHsh", compact)
M = H("ZTxIdIrnJSplMHsh", memos)
N = H("ZTxIdIrnJSplNHsh", noncompact)

ironwood_effects_digest =
    H("ZTxIdIrnJSpl_Hsh",
      C || M || N || operationData || ironwood_opaque_payloads_digest)
```

The final hash input is 129 bytes for a payment and 193 bytes for a key switch.
The Ironwood entry in T.3 of ZIP 248 is `04 01` followed by
`ironwood_effects_digest`.

### Authorizing data and signatures

The authorizing data contains the 32-byte anchor followed by one proof per
JoinSplit in record order. A key switch also includes its authorization after
the last proof. Prefix each proof and the key switch authorization
with its byte length encoded as `compactSize`. There is no separate proof count.

Compute `ironwood_auth_digest` as `H("ZTxAuthIrnJSpl_H", authorizingData)`
over these bytes, including the length prefixes. The Ironwood entry in A.1
of ZIP 248 is `04 01` followed by `ironwood_auth_digest`.

The Ironwood JoinSplit signature digest MUST use sighash variant 0 with empty
`associatedData`. S.5 and S.6 of ZIP 248 encode the bundle type and variant as
`04` and `01`, respectively. The digest commits to the payloads through
`txid_digest` in S.2.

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

This rule bounds the number of inputs and outputs a wallet needs to scan.
The 148-byte estimate for the compact fields of an ordinary Action excludes
opaque payloads. The bandwidth calculation below accounts for those bytes
separately.

## Changes to ZIP 317

From activation, add four logical actions per Ironwood JoinSplit output to the
ZIP 317 conventional fee calculation [^zip-0317]. Charge one additional logical
action per 500 payload bytes or fraction thereof, rounding up separately for
each output. Count padding outputs. A transaction without these outputs has no
payload charge.

| JoinSplit | Payload bytes | Additional logical actions |
|-----------|--------------:|---------------------------:|
| 2×2 payment | 3,380 | 8 |
| 5×5 payment | 8,450 | 20 |
| 10×2 key switch | 3,380 | 8 |

This contribution is separate from the base cost of a JoinSplit. Exclude the
payload bytes from any size-based calculation of that base cost. Add the
contribution before applying the transaction-wide grace actions.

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

The following examples include a 32-byte discovery tag in the 1,690-byte payload.

| Key exchange and encoding | Ciphertext | Discovery tag | Remaining |
|---------------------------|-----------:|--------------:|----------:|
| ML-KEM-768                |    1,088 B |          32 B |     570 B |
| Xiphos-768                |    1,088 B |          32 B |     570 B |
| ML-KEM-1024               |    1,568 B |          32 B |      90 B |
| ML-KEM-1024 with compact Kemeleon | 1,658 B |     32 B |       0 B |
| Xiphos-1024               |    1,472 B |          32 B |     186 B |

Wallet standards define how to construct the complete payload. Accommodating multiple
key exchange mechanisms within the same payload length does not establish that their
on-chain representations are indistinguishable.

## Intended wallet interoperability

The recipient selects the key exchange mechanism through their payment address.
Wallets may choose different schemes for generating receiving addresses, provided
they can construct payments to each other's receivers.

For example, a wallet standard could define a single Unified Address receiver
typecode with a scheme identifier distinguishing the following constructions.

| Typecode | Scheme | Key exchange |
|----------|--------|--------------|
| `0x05` | `0x00` | ECDH + ML-KEM-1024 with compact Kemeleon |
| `0x05` | `0x01` | ECDH + Xiphos-1024 |

Wallets could initially adopt ML-KEM-1024 and introduce Xiphos later, should it
reach sufficient maturity, without requiring a network upgrade. The scheme
identifier remains off-chain.

This model allows wallets to make independent trade-offs between standardization
maturity, address diversification and trial decryption performance. Wallets
supporting account portability across schemes should also continue discovering
payments to previously issued addresses.

**Payment discovery can evolve independently of the key exchange mechanism.**
A common discovery tag format across schemes would allow PIR services to support
additional key exchange mechanisms without changing their indexing or retrieval
protocols. Wallets could adopt PIR at a later date while retaining the ability to
discover payments through local trial decryption.

## Limits of consensus validation

As with existing Ironwood note encryption, consensus does not establish that the intended
recipient can discover or decrypt a payment. An incorrectly constructed payload may
therefore result in a valid transaction whose recipient cannot recover the note.

## Resource consumption and fees

For a payment, the compact fields comprise 32 bytes per input nullifier and
116 bytes per output (the commitment, ephemeral key and first 52 encrypted
bytes). A 10×2 key switch uses 552 such bytes for ten budget units. Charging
the larger of the two counts keeps these fields within 148 bytes per unit.

Consider a block using the entire ZIP 218 budget for payments. The 330 units
allow at most 330 outputs. The following bounds assume 25-second target spacing,
3,456 blocks per day and one payload per output. They ignore the separate block
size limit, which can bind first, and exclude framing and other transaction data.

| Data | Bytes per block | Bytes per day |
|------|----------------:|--------------:|
| Compact fields | 48,840 | 168,791,040 |
| Opaque payloads | 557,700 | 1,927,411,200 |
| Both | 606,540 | 2,096,202,240 |

At that rate the payloads alone add about 704 GB per 365 days (decimal units).
An output can carry 2,350 bytes in its two ciphertext fields and payload
combined. The proposed charge accounts for the additional propagation, storage
and scanning costs. At 1,000 zatoshis per logical action [^zip-2009], the
payload contribution for 1,140,480 outputs is 45.6192 ZEC per day, excluding
the base fee components and assuming the grace actions have already been used.

## Light wallet synchronization

A compact block service can supply the complete opaque payload alongside the
compact fields of every output. A wallet using this approach needs a service
that provides these bytes, the JoinSplit boundaries and all input nullifiers.
If a service omits required data, the wallet cannot mark the affected range
as scanned.

For each output the wallet uses the corresponding nullifier, commitment,
ephemeral key, 52-byte encrypted note prefix and full payload to try decryption
locally. A discovery tag can help a wallet query a PIR index. A missing or
unexpected tag does not rule out a payment. The wallet also checks every
nullifier against its known notes to detect spends, including transactions
that return no change.

A successful trial identifies a candidate. The wallet retrieves the full
transaction, checks it against the chain and authenticates the note before
crediting it. It can also recover memos, change and sent payment details where
its keys and the transaction permit. Asking a server directly for particular
transaction identifiers reveals which transactions the wallet wants to inspect.

To restore from seed, a wallet can scan from a height known to precede its
first possible payment and replay full transactions when the compact data
does not suffice to reconstruct its history. A wallet without a reliable
starting height can start at activation for this variant. These are wallet
and service design choices. This ZIP specifies no network interface.

## Payload authentication

### Independent authentication of individual payloads

Hashing each payload separately lets a wallet check one payload against a
trusted transaction identifier. For a bundle with 20 outputs, the wallet can
obtain one payload and the other 19 leaf hashes, reducing the data for this
part of the check from 33,800 bytes to 2,298 bytes. The wallet also needs the
other inputs to the transaction identifier calculation.

The ordered hashes bind the payload to its index. To associate that index with
a particular output, the wallet also needs authenticated output ordering and
JoinSplit boundaries. Checking a returned payload cannot establish that a
discovery service returned every payment relevant to the wallet.

### Separation from the compact digest

The compact digest and the payload digest are separate inputs to the effects
digest. This lets a wallet verify the compact fields using just the payload
digest when it obtains the other inputs independently. Trial decryption of
the example hybrid encoding still requires the complete payload.

The leaf hash covers the entire payload. Authenticating a discovery tag by
itself would require another commitment and a consensus-defined boundary
within the payload. Leaving that boundary to wallets lets different protocols
use different layouts.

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

## Fixed length and ordering

A fixed length and a shared output order allow the parser to locate every
payload using the JoinSplit output counts. Neither a second count nor an
index is needed. Keeping the payloads together also lets a parser skip the
entire vector after checking its length.

## No node restriction on pruning

Pruned nodes can already discard historical transaction bodies, including `ephemeralKey`,
`encCiphertext`, `outCiphertext` and opaque payloads. Wallets recovering from
seed therefore depend on infrastructure that retains the historical data.

## Compatibility with shared authorization

The proposed shared authorization for post-quantum transparent inputs [^shared]
and opaque Ironwood payloads can activate independently. The shared transparent
signature uses sighash variant 1, while the Ironwood JoinSplit proof uses
sighash variant 0. Both digests include `txid_digest` in S.2. Changing a payload
therefore changes both messages even though they identify different bundles.

## Compatibility with Hinoki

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

### Partially created transaction workflows

In a partially created Zcash transaction (PCZT), participants finalize all
opaque payloads before computing the transaction signature digest for signing
or proving. Changing any payload afterward invalidates the payment proofs and
any signature over the previous digest.

# Open Questions

**How should wallets allocate the payload?**

The compact Kemeleon example leaves no spare bytes after a 32-byte tag.
Wallet specifications need to account for any additional framing, padding
or discovery metadata and define what to send for classical and dummy outputs.

**How should a recipient communicate support for hybrid key exchange?**

The wallet specification must determine how the recipient communicates the
additional key material and how the sender selects a key exchange when a
payment address contains multiple compatible receiver types.

# Deployment

Proposed for NU9.

# References

[^BCP14]: [BCP 14. Key words for use in RFCs to indicate requirement levels.](https://www.rfc-editor.org/info/bcp14)

[^zip-0248]: [ZIP 248. Extensible Transaction Format.](zip-0248.rst)

[^zip-2005]: [ZIP 2005. Ironwood Quantum Recoverability.](zip-2005.md)

[^ironwood-joinsplit]: [IronwoodJoinSplit. Interim Post-Quantum Protocol.](https://zcash.github.io/pqzcash/interim-pq-protocol/shielded/ironwood-joinsplit.html)

[^zip-0317]: [ZIP 317. Proportional Transfer Fee Mechanism.](zip-0317.rst)

[^fips203]: [NIST FIPS 203. Module-Lattice-Based Key-Encapsulation Mechanism Standard, Table 3.](https://doi.org/10.6028/NIST.FIPS.203)

[^kemeleon]: [Kemeleon Encodings, draft-irtf-cfrg-kemeleon-02, Sections 4.4 and 5.1.](https://www.ietf.org/archive/id/draft-irtf-cfrg-kemeleon-02.html)

[^xiphos]: [Xiphos: Diversifiable Kopis (draft).](https://github.com/zcash/zips/blob/draft-str4d-full-pq-privacy/zips/draft-str4d-xiphos.md)

[^zip-0218]: [ZIP 218. 25-second Block Target Spacing.](zip-0218.md)

[^zip-2009]: [ZIP 2009. Reduce Marginal Fee to 1000 Zatoshis and Raise the Weight Ratio Cap to 10.](zip-2009.md)

[^shared]: [Shared Authorization for Post-Quantum Transparent Inputs (draft).](https://github.com/zcash/zips/pull/1586)
