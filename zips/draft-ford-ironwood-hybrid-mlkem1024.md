    ZIP: Unassigned
    Title: Hybrid ML-KEM-1024 Note Encryption for Ironwood
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
            Roman Akhtariev <roman@valargroup.dev>
    Status: Draft
    Category: Standards / Wallet
    Created: 2026-12-23
    License: MIT


# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" in this document are to
be interpreted as described in BCP 14 [^BCP14] when, and only when, they appear
in all capitals.

This ZIP uses the terminology of the Zcash Protocol Specification
[^protocol-networks], ZIP 248 [^zip-0248], ZIP 229 [^zip-0229], ZIP 32
[^zip-0032], and Opaque Action Payloads for Ironwood [^opaque-payloads].

Definitions:

ML-KEM-1024
: FIPS 203 [^fips-203] KEM at parameter set 1024 (1,568-byte encapsulation key
  `ek`, 1,568-byte ciphertext, 32-byte shared secret), with
  `ML-KEM.KeyGen_internal(d, z)`, `ML-KEM.Encaps(ek)`, and
  `ML-KEM.Decaps(dk, c)`.

Refused note
: An ECDH-only note found under the hybrid full viewing key outside the coinbase
  exemption of [Receiving]. It is not spendable balance.

Throwaway payload
: A 1,600-byte payload holding a genuine ML-KEM-1024 ciphertext encapsulated to
  a fresh, discarded key pair, plus 32 uniform auxiliary bytes.

Notation: `||` is concatenation, `BLAKE2b-256(p, x)` and `BLAKE2b-512(p, x)` use 16-byte personalization `p` (unpersonalized `BLAKE2b-256(x)` omits `p`), `[a]xN` is `N` bytes of `a`, and `KA^Orchard`, `KDF^Orchard`, and `PRF^ockOrchard` are from [^protocol-ibsd].


# Abstract

Ironwood notes are currently encrypted using elliptic-curve Diffie-Hellman
(ECDH) on the Pallas curve, leaving payments sent to any exposed address
vulnerable to harvest-now, decrypt-later attacks. This ZIP specifies a hybrid
note encryption standard for the Ironwood pool that combines the Pallas ECDH
shared secret with an ML-KEM-1024 key encapsulation [^fips-203]. Because each
hybrid note key depends on both shared secrets, breaking elliptic-curve key
agreement alone cannot decrypt a note without also breaking ML-KEM-1024.

The resulting ML-KEM-1024 ciphertexts are carried in the fixed 1,600-byte
payloads of Opaque Action Payloads for Ironwood [^opaque-payloads], so wallets
can adopt this standard with no further consensus changes. Hybrid accounts use
a dedicated ZIP 32 key tree so recipient wallets can detect and refuse ordinary
ECDH-only payments to a hybrid address without stored state, and senders can
recover outgoing notes using a hybrid outgoing viewing key together with either
the full payload or its 32-byte commitment digest. Light clients can
trial-decrypt hybrid notes using the opt-in extensions in
[^lwp-opaque-payloads].


# Motivation

Ironwood encrypts each note to its recipient under a key derived from Pallas
ECDH key agreement [^protocol-ibsd]. Anyone who records the chain today and
later obtains a cryptographically relevant quantum computer (CRQC) can compute
discrete logarithms on Pallas, recover the incoming viewing key of any known
address, and decrypt every incoming note sent to that account's external
addresses. In ordinary use, shielded addresses are routinely exposed. Users
post them for donations and invoices, share them with counterparties, and
publish them on transparent blockchains through cross-chain swap protocols such
as NEAR Intents.

Rapid progress in AI-assisted research has driven the Zcash community to
accelerate its post-quantum roadmap. Spend authorization and value balance integrity also
depend on discrete logarithms, with ZIP 2005 [^zip-2005] addressing quantum
recoverability of Ironwood funds. Both of those can still be upgraded before a
CRQC exists to protect funds held on chain. Note confidentiality cannot wait.
Ciphertexts already recorded on the blockchain remain public forever and cannot
be re-encrypted retroactively.

Opaque Action Payloads for Ironwood [^opaque-payloads] reserves a fixed
1,600-byte payload for every action in a bundle and commits to it in consensus.
Separating on-chain transport from the encryption protocol lets wallets adopt
or replace post-quantum KEMs without another network upgrade. Building directly
on that transport, this ZIP specifies an interoperable ML-KEM-1024 wallet
standard covering key derivation, payload layout, sending, and scanning.

ML-KEM-1024 is already standardized in FIPS 203 [^fips-203], but unlike Pallas
ECDH it does not support public-key diversification under a single scanning
secret. Issuing a distinct KEM key pair per address would force trial
decapsulation to scale linearly with the number of issued addresses and require
tracking address history on restore. Sharing one encapsulation key per account
keeps scanning to one decapsulation per account per action, at the cost of
making an account's hybrid receivers linkable to each other (see
[Privacy Implications]). Proposals such as Xiphos [^xiphos] in the Full
Post-Quantum Privacy draft [^full-pq-privacy] target unlinkable diversified
addresses with flat scanning cost, but rely on newer cryptography whose
security has not yet been established. This ZIP provides standardized
post-quantum note confidentiality that wallets can deploy now, while leaving
the shared 1,600-byte payload format ready for a diversifiable scheme later.


# Privacy Implications

Under this ZIP's threat model, when a hybrid receiver is known to a future
quantum adversary, incoming hybrid notes and outgoing ciphertexts under
`ovk_hybrid` stay confidential unless ML-KEM-1024, BLAKE2b, or
ChaCha20-Poly1305 is broken. Under key anonymity (see [Key anonymity]),
neither action fields nor opaque payloads identify which actions pay a known
hybrid receiver.

Remaining privacy boundaries:

* **Receiver linkability.** All hybrid receivers in an account share one `ek`,
  so observing two links them today. Use separate accounts for unlinkable
  receivers.
* **Bundle visibility and payload uniformity.** Among conforming wallets, every
  Variant 2 action holds a genuine ML-KEM-1024 ciphertext (or fresh throwaway)
  plus 32 uniform auxiliary bytes, hiding payment types under key anonymity.
  Parent consensus [^opaque-payloads] allows arbitrary bytes, so
  non-conforming (or active Variant 0) bundles remain distinguishable.
* **Coinbase exposure and sweeping.** Mining to a hybrid receiver publishes its
  address via ZIP 213's all-zero `ovk` [^zip-0213], exposing that scope's
  classical incoming viewing key and refused ECDH-only notes to a CRQC (hybrid
  notes stay confidential). The separate ZIP 32 tree isolates ordinary
  addresses. Refusing a note adds no signal, and sweeping creates a normal
  shielded spend whose nullifier is unlinkable on chain without `nk` (subject
  only to timing and amount correlation).

## Viewing key capabilities

| Holder of | Hybrid notes | Refused notes | Sent outputs | Authorize spends |
| --- | --- | --- | --- | --- |
| Seed, or `sk_hybrid` | Yes | Yes | Yes* | Yes |
| Hybrid viewing key (192 B) | Yes | Yes | Yes* | No |
| Hybrid full viewing key | No | Yes | No | No |
| Hybrid IVK | No | Yes (scope) | No | No |
| `ovk_hybrid` | Change only* | No | Yes* | No |
| Ordinary keys | No | No | No | No (hybrid) |

`*` Only if encrypted with `ovk_hybrid`, given the action and (for hybrid outputs) its payload or leaf digest. Deriving `d`, `z`, and `ovk_hybrid` from `sk_hybrid` separates post-quantum capabilities from exported full viewing keys. Because `ovk_hybrid` covers payments and change, standalone export needs a separate internal key (see [Open Issues]).


# Requirements

* Interoperable hybrid payments in the Ironwood pool using only Opaque Action
  Payloads for Ironwood [^opaque-payloads] and no other consensus change.
* Hybrid note confidentiality against an adversary that knows the receiver and
  can compute Pallas discrete logarithms, with opaque payloads not revealing
  which actions carry hybrid payments among conforming wallets.
* Stateless detection and refusal of ECDH-only payments to hybrid receivers,
  plus full restore from the wallet seed.
* Sender recovery from `ovk_hybrid` alone given either the 1,600-byte payload
  or its 32-byte `ZTxIdIrnPaylLeaf` digest.


# Non-requirements

* Retroactive confidentiality for existing ECDH-only addresses or previously
  mined notes. Recipients must rotate to hybrid receivers.
* Unlinkability across hybrid receivers of one account (use separate accounts
  or a future diversifiable KEM).
* Checksummed user-facing encodings [^zip-0316], light-client transport RPCs
  [^lwp-opaque-payloads], PCZTs, hardware wallets, multi-party signing, and
  discovery by legacy wallets.


# Specification

## Applicability

This ZIP applies to Ironwood opaque-payload bundles [^opaque-payloads] with
fixed 1,600-byte entries `vOpaquePayloads[i]`. Wallets scan other Ironwood
bundles with the same keys, where only ordinary trial decryption can succeed.
Scanning covers Ironwood only. Under ZIP 2006 [^zip-2006], third parties
cannot create new Orchard outputs to an account's addresses, and Sapling uses
separate keys (deposits proposed disabled in NU9).

Each payload is `kem_ct || aux` (1,568-byte ciphertext plus 32 trailing `aux` bytes, random by default). A companion protocol MAY occupy `aux` with a uniform 32-byte field if it uses matching uniform filler on non-hybrid actions and hashes all 1,600 bytes into `ZTxIdIrnPaylLeaf` (see [Note encryption]).

## Constants

* `OPAQUE_PAYLOAD_LEN = 1,600`
* `MLKEM1024_K = 4`
* `MLKEM1024_EK_LEN = 1,568`
* `MLKEM1024_CT_LEN = 1,568`
* `MLKEM1024_SS_LEN = 32`
* `MLKEM1024_SEED_LEN = 64` (`d || z`)
* `HYBRID_AUX_LEN = 32` (`OPAQUE_PAYLOAD_LEN - MLKEM1024_CT_LEN`)
* `HybridContext = "ironwood-hybrid-mlkem1024-v1"`
* `HybridKeyContext = "Zakura Ironwood hybrid ML-KEM-1024 note delivery"`
* `HybridZipNumber = 65535` (placeholder)

| Personalization (16 B) | Out | Use |
| --- | ---: | --- |
| `"ZakuraIwHybKemSd"` | 64 B | KEM seed `d` and `z` |
| `"ZakuraIwHybOvk__"` | 32 B | `ovk_hybrid` |
| `"ZTxIdIrnPaylLeaf"` | 32 B | Entry hash [^opaque-payloads] |
| `"ZcashIwDlvHybCtx"` | 32 B | Context hash |
| `"ZcashIwDlvHybKDF"` | 32 B | Hybrid note key `K` |
| `"ZcashIwDlvHybOck"` | 32 B | Hybrid outgoing cipher key `ock'` |

`HybridZipNumber`, `HybridKeyContext`, `HybridContext`, and personalizations
are provisional (see [Open Issues]).

## Keys

### Hybrid spending key

Given a ZIP 32 seed `S` (32 to 252 bytes), `coin_type < 2^31`, and
`account < 2^31`:

* `(sk, c) = RegKD(HybridKeyContext, S, HybridZipNumber)` [^zip-0032]
* `(sk, c) = CKDreg((sk, c), coin_type + 2^31, [])`
* `(sk, c) = CKDreg((sk, c), account + 2^31, [])`
* `sk_hybrid = sk` (32 bytes)

`sk_hybrid` is used as an Orchard spending key, which Ironwood uses
[^zip-0229]. If it is invalid under [^protocol-orchard-keys], the account has
no hybrid keys. A wallet MUST NOT derive addresses for ordinary (ECDH-only) use
from `sk_hybrid`.

### Hybrid full viewing key and addresses

Derive `(ak, nk, rivk)`, scopes, incoming viewing keys, and addresses from
`sk_hybrid` per [^protocol-orchard-keys] [^zip-0032] with `use_qsk = false`
(pre-2026.8.0 derivation, see [Key hierarchy] and [Test Vectors]). Every
address of either scope is a hybrid receiver address.

### KEM key pair

* `d || z = BLAKE2b-512("ZakuraIwHybKemSd", sk_hybrid)` (32 B each)
* `(ek, dk) = ML-KEM.KeyGen_internal(d, z)` [^fips-203]

One key pair serves both scopes.

### Hybrid outgoing viewing key

* `ovk_hybrid = BLAKE2b-256("ZakuraIwHybOvk__", sk_hybrid)`

One `ovk_hybrid` covers all payment and change outputs built under this ZIP.

### Hybrid viewing key

Raw encoding: `ak || nk || rivk || d || z || ovk_hybrid` (192 bytes exact. `ak || nk || rivk` MUST parse as a canonical Orchard FVK with valid external and internal IVKs [^protocol-orchard-keys]). Parts are unbound on import (see [Security Considerations]). Wallets SHOULD clear secret keys and intermediates from memory when no longer needed.

## Receivers

```text
ECDH-only receiver = 0x00 || address        (44 bytes)
hybrid receiver    = 0x01 || address || ek  (1,612 bytes)
```

`address` is the 43-byte raw Ironwood address [^protocol-orchard-addr] and `ek`
is 1,568 bytes. Parsers MUST read the leading tag and require the exact length.
A truncated hybrid encoding is invalid and never falls back to ECDH-only.

Before accepting or encapsulating to a hybrid receiver, senders MUST validate
`ek` per FIPS 203 § 7.2 [^fips-203]: interpret the leading 1,536 bytes as 1,024
unsigned 12-bit little-endian integers, each strictly less than `3,329` (the
trailing 32-byte seed is unconstrained), and refuse the receiver on failure.

Raw encodings have no checksum and are not user-facing (see [Open Issues]). A
wallet gives payers external-scope hybrid receivers and, by convention, pays
change to internal diversifier index 0 (scanning detects any valid index).

## Note encryption

For an action whose opaque payload is `payload` (1,600 bytes), with
`ephemeralKey`, note commitment `cmx`, net value commitment `cv_net`, and, for
a hybrid note, ML-KEM-1024 shared secret `ss`:

$$\begin{aligned}
\mathsf{native\_key}   &= \mathsf{KDF}^{\mathsf{Orchard}}(\mathsf{sharedSecret}, \mathsf{ephemeralKey}) \\
\mathsf{ock}           &= \mathsf{PRF}^{\mathsf{ockOrchard}}(\mathsf{ovk\_hybrid}, \mathsf{cv\_net}, \mathsf{cmx}, \mathsf{ephemeralKey}) \\
\mathsf{entry\_hash}   &= \mathsf{BLAKE2b\text{-}256}(\text{"ZTxIdIrnPaylLeaf"}, \mathsf{payload}) \\
\mathsf{context\_hash} &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybCtx"}, \mathsf{HybridContext}) \\
\mathsf{K}             &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybKDF"}, \mathsf{native\_key} \mathbin{\|} \mathsf{ephemeralKey} \mathbin{\|} \mathsf{ss} \mathbin{\|} \mathsf{cmx} \mathbin{\|} \mathsf{entry\_hash} \mathbin{\|} \mathsf{context\_hash}) \\
\mathsf{ock}'          &= \mathsf{BLAKE2b\text{-}256}(\text{"ZcashIwDlvHybOck"}, \mathsf{ock} \mathbin{\|} \mathsf{entry\_hash} \mathbin{\|} \mathsf{context\_hash})
\end{aligned}$$

Here `sharedSecret` is `KA^Orchard.Agree(esk, pk_d)` for the sender and
`KA^Orchard.Agree(ivk, epk)` for the recipient [^protocol-ibsd]. `ephemeralKey`
and `cmx` are their 32-byte wire encodings as they appear in the action, `ss`
is 32 bytes, and `payload` is all 1,600 bytes including `aux`.

For a hybrid note, `encCiphertext` encrypts the ordinary note plaintext under `K` with the standard AEAD and all-zero 12-byte nonce. With `ovk_hybrid`, `outCiphertext` encrypts `pk_d || K` (64 bytes) under `ock'` with the same AEAD and nonce. Otherwise it is 80 random bytes. Every other output uses ordinary Ironwood note encryption, with `ovk_hybrid` for payments and random `outCiphertext` for non-payments.

## Sending

Conforming wallets MUST pay hybrid receivers in Ironwood opaque-payload
bundles [^opaque-payloads] and apply this section to every Variant 2 bundle:

* **Hybrid output.** Validate `ek` (FIPS 203 § 7.2), compute
  `(ss, kem_ct) = ML-KEM.Encaps(ek)`, set `payload = kem_ct || aux`, derive `K`
  from `ss`, and encrypt under `K` ([Note encryption]).
* **Every other output** (ECDH-only, padding, zero-value outputs paired with
  a non-dummy spend). Attach a throwaway payload (`payload[0..1568]` MUST be a
  genuine ML-KEM-1024 ciphertext, never uniform random bytes). Encrypt
  ordinarily, except a zero-value dummy paired with a non-dummy spend when
  `enableCrossAddress = 0` keeps uniform random `encCiphertext` per ZIP 2006
  [^zip-2006] and ZIP 326 [^zip-0326].

Sender rules:

* MUST NOT send ECDH-only payments to hybrid receivers (even beside a hybrid
  output).
* MUST draw fresh CSPRNG randomness for each encapsulation, throwaway key pair,
  and default `aux`.
* MUST NOT encrypt the same note, payload, and context twice with different
  `ss` ([Outgoing cipher key and the fixed nonce]).
* SHOULD set the sending account's `ovk_hybrid` on all payments (including
  change) and pay change as a hybrid note to its internal hybrid receiver
  (transparent- or other-pool-funded sends may omit `ovk_hybrid` or choose an
  account).

Coinbase transactions MUST NOT use hybrid encryption (ZIP 213 [^zip-0213]
requires zero-`ovk` recovery), and builders MUST reject hybrid coinbases.
Variant 2 coinbases carry ordinary ECDH outputs with throwaway or chosen
payloads and stay exempt from refusal once verified on the full transaction.
ZIP 317 fees are in [^opaque-payloads].

## Receiving

Given an Ironwood action (full, or compact 52-byte prefix), bundle variant,
optional `payload`, and coinbase status:

1. If Variant 2 with 1,600-byte `payload`, compute `ss = ML-KEM.Decaps(dk, payload[0..1568])`.
2. For external then internal scope (`ivk`):
    1. If `ss` exists, try hybrid decryption under `K` ([Note encryption]: full
       ChaCha20-Poly1305 with zero 12-byte nonce, or compact 52-byte ChaCha20 at
       block 1, offset 64), verifying `ivk`, `cmx`, and `ephemeralKey`. On
       match, return a credited hybrid note (full) or unauthenticated hybrid
       candidate (compact) and stop.
    2. If hybrid decryption missed and no ordinary match exists yet, run ordinary
       trial decryption with `ivk` and retain any match.
3. If ordinary matched, return an unauthenticated candidate (compact). On full
   actions, credit if confirmed coinbase (Variant 0 or ordinary Variant 2),
   else mark refused.
4. Otherwise no match.

Implementations MAY run `ML-KEM.Decaps` once across scopes and reuse
`native_key` per `(scope, action)`.

Per ZIP 307 [^zip-0307], compact 52-byte scanning omits Poly1305 and yields
candidates only. Wallets MUST NOT credit balance or grant coinbase exemption
from block position alone. Confirm every candidate on the full transaction
(coinbase status, height, memo, Poly1305 tag). Failed Poly1305 authentication
rejects the candidate outright (never credited or shown as refused).

Recipient rules:

* MUST NOT credit refused notes or share hybrid viewing keys (or contained
  FVKs/IVKs) with non-implementing scanners.
* SHOULD display refused notes distinctly and allow sweeping with `sk_hybrid`.
* SHOULD use constant-time decapsulation and keep external behavior (requests,
  timing, sender responses) independent of decryption success beyond what
  scanning reveals today. Local scan time may differ due to early exit on
  match.

## Sender recovery

The holder of `ovk_hybrid` recovers an output given the action and either the
full 1,600-byte `payload` or its 32-byte `ZTxIdIrnPaylLeaf` digest
`entry_hash`:

1. If `payload` or `entry_hash` is present, compute `entry_hash` (when given
   `payload`), derive `ock` and `ock'` as in [Note encryption], decrypt
   `outCiphertext` to `pk_d || K`, decrypt `encCiphertext` under `K`, and
   verify `pk_d`, `cmx`, and `ephemeralKey`. On match, return as a hybrid note.
2. Otherwise, or if step 1 fails, attempt ordinary recovery with `ovk_hybrid`.

Recovery reads `K` directly without KEM secrets and MUST NOT be presented as
proof that the recipient can decrypt the note.

## Changes to ZIP 32

When this ZIP is assigned a number, that number replaces `HybridZipNumber`, and
the table of registered subtrees in ZIP 32 [^zip-0032] gains a row for it with
`ContextString = HybridKeyContext` and the use "Hybrid ML-KEM-1024 note
delivery keys for the Ironwood pool".


# Rationale

## Key hierarchy

A separate ZIP 32 subtree (`sk_hybrid`) guarantees every derived address is a
hybrid receiver, enabling stateless refusal after seed restore and isolating
ordinary from hybrid addresses on exposure. The trade-off is two Ironwood
balances per account, registered-derivation support on separate signers, and no
discovery by legacy wallets (see [Non-requirements]).

Deriving `d || z` and `ovk_hybrid` from `sk_hybrid` keeps both post-quantum secrets computationally separated from exported classical full viewing keys. One `ovk_hybrid` suffices because it is private and bundles belong to one sending account. With `use_qsk = false`, `sk_hybrid` is compatible with the provisional `SoK^sk` witness in ZIP 2005 [^zip-2005] (relying on post-quantum zero knowledge and a trusted prover if invoked).

| Choice | Scan cost | Export | Linkability | Restore |
| --- | --- | --- | --- | --- |
| This ZIP (`sk_hybrid`, 1 KEM/acct) | 1 decaps/acct | 192 B key | Within acct | Stateless |
| KEM from FVK [^full-pq-privacy] | 1 decaps/acct | Existing FVK | Within acct (with ML-KEM) | Stateless |
| 1 KEM per address | Linear | New export | Unlinkable | Bounded gap |

## Outgoing recovery in `outCiphertext`

Because `K` depends on `ss`, storing `pk_d || esk` breaks sender recovery. Encrypting `ss` or `K` inside `vOpaquePayloads` would lengthen every action, including throwaway filler. Storing `pk_d || K` under `ock'` preserves an 80-byte `outCiphertext` and `ovk_hybrid`-only recovery (even from a retained 32-byte `ZTxIdIrnPaylLeaf` digest), at the cost of no longer proving recipient delivery (see [Sender recovery]).

## Payload layout, context, and action binding

An ML-KEM-1024 ciphertext uses 1,568 bytes of the 1,600-byte payload, leaving
32 trailing bytes (`aux`). Hashing all 1,600 bytes via `ZTxIdIrnPaylLeaf` binds
`aux` into authenticated decryption and transaction commitments and lets
companion protocols occupy it without altering base decryption. Binding
`ephemeralKey`, `cmx`, `entry_hash`, and `context_hash` into `K` prevents
payload transplantation across actions. `ek` is omitted because ML-KEM already
hashes it into `ss` [^fips-203]. `HybridContext` is fixed so `ock'` is
recomputable by an `ovk_hybrid` holder from `ovk_hybrid` and public action data
during recovery while domain-separating future schemes.

## Genuine throwaway ciphertexts

Uniform random bytes fail on a single payload. Under FIPS 203 [^fips-203], an ML-KEM-1024 ciphertext encodes `ByteEncode_11(Compress_11(u)) || ByteEncode_5(Compress_5(v))` (`1,408 + 160 = 1,568` bytes). Because `2,048` does not divide `q = 3,329`, of the `2,048` possible 11-bit values of `u`, `1,281` have two preimages modulo `3,329` and `767` have one. Under MLWE uniformity of `u`, real ciphertexts hit the two-preimage set with probability `2,562 / 3,329` (about 77.0%), compared with `1,281 / 2,048` (about 62.5%) for uniform random bytes. A count test separates them with accuracy above `99.9999%` (error rate about $2 \times 10^{-7}$). Fresh throwaway ciphertexts are indistinguishable under key anonymity.

## Refusal of ECDH-only payments and coinbase handling

Ignoring valid ECDH-only notes hides user funds, while crediting them silently
drops requested protection. Refusing, displaying, and allowing sweeps keeps
funds reachable and makes exposure visible. Shielded coinbases remain exempt
because ZIP 213 [^zip-0213] requires publicly recoverable ECDH outputs. The
exemption applies to Variant 0 and ordinary Variant 2 coinbases valid under
consensus once verified on the full transaction, while builders reject hybrid
coinbase outputs.


# Security Considerations

## Key anonymity

Composite unlinkability of payloads and ciphertexts requires both IND-CCA security and ML-KEM-1024 key anonymity. Maram and Xagawa [^mx-2023] proved anonymity for round-3 Kyber (resolving barriers identified in [^gmp-2022]), and this ZIP assumes without proof that it carries over to FIPS 203 ML-KEM-1024. Relative to Kyber, FIPS 203 removed the `m` pre-hash and the final ciphertext hash in key derivation, and changed implicit rejection to `J(z || c)`. Both properties and `ss` secrecy also require fresh CSPRNG randomness (see [Sending]).

## Outgoing cipher key and the fixed nonce

Each derived `K` and `ock'` MUST encrypt at most one plaintext under the fixed
all-zero nonce. Because `ock'` omits `ss`, re-encrypting the same note,
payload, and context with a different `ss` would reuse the nonce under `ock'`.
For a given `ek`, an honest ML-KEM-1024 ciphertext determines `ss` (and
collides across distinct keys only negligibly), so fresh encapsulations, fresh
ephemeral keys, and distinct personalizations keep `K` and `ock'` unique and
separated.

## Decapsulation cost and side channels

Senders can force one decapsulation per applicable action per scanning account.
Non-constant-time decapsulation leaks a key-recovery oracle, while
match-dependent network requests leak which actions belong to the wallet (see
[Receiving]).

## Unbound receiver and viewing keys

Neither raw hybrid receivers nor raw hybrid viewing keys bind their fields
cryptographically:

* **Wrong or substituted** `ek` **or ordinary address.** Corruption,
  substitution, or pairing `ek` with an ordinary address prevents the recipient
  from finding or spending the note without out-of-band plaintext. Checksums
  catch corruption only, and substitution exposes notes to the substitute key
  holder after a discrete-logarithm break.
* **Recovery is not proof of delivery.** Reading `K` from `outCiphertext`
  succeeds even when `ek` is wrong or substituted (see [Sender recovery]).
* **Unverified viewing keys.** A view-only wallet cannot verify that imported
  `d || z` and `ovk_hybrid` match the full viewing key without `sk_hybrid`.

Refusal of ECDH-only payments is enforced only by wallets implementing
[Receiving], since consensus accepts ECDH-only outputs.


# Test Vectors

Hexadecimal, in BLAKE2b output order or raw protocol encodings.

## Hybrid spending key vectors

Seed `[0x01]x32`, `HybridKeyContext`, `HybridZipNumber = 65535`:

* coin type 1, account 0: `sk_hybrid = 91ff0db6950a5175709fcf80bccbc3facdb3a59b17eff658373b93c7976bc6c4`
* coin type 133, account 2: `sk_hybrid = d41708fddf7c448849789e59d204b19b83acf770e8a5354483100dc9c6c5421e`

## Hybrid full viewing key and address vectors

For seed `[0x01]x32`, coin type 1, account 0 (`use_qsk = false`):

* `ak || nk || rivk` (96 B):
  `26590811dfcf1dc361b60a27de1c5aa7bea9a2f3d1272298360408a1f995b83674d2ede99b7264ad50da1ad035122fceb8d40e3c48aa729ef0b66515af2cb027d2b687c1c5d62aa462ad04125fb158334469880779b771cc4028e279614c2311`
* external address, index 0 (43 B):
  `bfcc9e2c0ce12fbf36baf55d6f195b1318c39c252bd21cb6b687d079cb448da60a009f127dcba90ce5f98b`
* internal address, index 0 (43 B):
  `9eec2b5480024547c3771e66d38dc5a2944872a11d8fd2b6798f2fa77aa015d0336d5eee7b5351b10b2b3e`

## KEM seed and outgoing viewing key vectors

* `sk_hybrid = [0x01]x32`:
    * `d || z = cf83da5a0f7d74cb695b1049196dd7713cb9ad21cb39b0771527301033fadb9551f7865e294e0c757ab90130a1bd4a2cae530f5f1eddd40c1b907a3c00357c50`
    * `ovk_hybrid = 15d9e029836bb52ccc8e801a1a4195f0385806d8cbf38b92e5a9867428a419bf`
* seed `[0x01]x32`, coin type 1, account 0:
    * `d || z = 485317f931dd2394960f666a715a602d806c75563d97d0f1ef20451afa8a86789194500530ebfd20dc29be9b0b391dcbbe6f7dfc09b73ddc870686afa9dec1e0`
    * `ovk_hybrid = 539fd940cbc089275032dd7fa4b7712138a0af3f77359e079976b38b11a4aee6`

## Context hash vector

* `context_hash`: `3b181266a33d74540165485646d1aa7de51853ea4fd2c85675f470e4bae6384a`

## Note key derivation vectors

Inputs: `native_key = [0x01]x32`, `ephemeralKey = [0x02]x32`, `ss = [0x03]x32`,
`cmx = [0x04]x32`, `payload = 050505` (hash test only), context `0606`,
`ock = [0x07]x32`:

* `entry_hash`: `8441c36025a51e164bfed372d960a1907fa74df442be528e7389d6ab38a10bb6`
* `context_hash`: `18fc7ebf4068117970f42b8dc62d09697e30b4a1d9f1b591730f66117e760a77`
* `K`: `e94803f835003591f5087a2dd61c6e2abae806c6cb7450921ed81e6aa72b6b20`
* `ock'`: `96a188b70e4283d82625d961211a85a60233a78a96368cb3fd0688846a5f908e`

## Whole-action ML-KEM-1024 round-trip digests

Recipient seed `[0x01]x32`, sender seed `[0x02]x32` (both coin type 1,
account 0, external index 0 for receiver digest, unpersonalized BLAKE2b-256 for
key and receiver digests). PR `#1057` asserts 5 known-answer vectors. Full
round-trip vectors live in `ironwood-hybrid-bench`.

* `ek` (1,568 B) BLAKE2b-256: `1f877ecf24d9d9ffee232294a09bed6940dff448e6e9f2b67ba0fc3e5734be1e`
* receiver (1,612 B) BLAKE2b-256: `0d2f0401babcc508452105455a8d08e055ad8fc3d4647c14e1ec11041c6e58bd`
* sender `ovk_hybrid`: `bddcd33ca5ccf85119a32eba61565b657e2c85d43cf77fe42342c5db6fbdf375`

| Case | Value (zat) | `ZTxIdIrnPaylLeaf` | `cmx` | `epk` | Compact / Full / Recovery |
| --- | ---: | --- | --- | --- | --- |
| Fixed 1,600 B (`aux = [0xab]x32`) | 75,000 | `df9d30c6887322f7194412555c0fab912c9cfdce4b4fc13f4f58e7fde3240214` | `ecafd1b79f6f620f308571ffd7f96ea9537bd1be14768d6b28439bef02a3cf24` | `d558c1b9bea103ccd9bffcadcd3deb0cb712aed2bd00e30727b3f760b70e7f03` | Candidate hybrid / Credited hybrid / Hybrid (full & leaf) |
| Refused ECDH-only (1,600 B) | 12,345 | n/a | `19f97a49dba7754d973ee90b823665443d0e42cf4286e33ddaf0c97bf0e4c421` | `cc48d730a9cadf359decfde7fe52b5039a7d93981a32b84280ee8bd12b26489d` | Candidate refused / Refused (not spendable), coinbase credited / Ordinary |

Flipping the final byte of the hybrid case's 1,600-byte payload rejects hybrid
scanning and recovery. Self-contained vectors including `rseed`, `rho`, and `m`
will follow once provisional identifiers are finalized.


# Deployment

Wallets can adopt this standard after activation of Opaque Action Payloads for
Ironwood [^opaque-payloads] (proposed for NU9). No separate network upgrade is
required.


# Reference implementation

* Hybrid note encryption and ML-KEM-1024 helpers (prototype):
  `zakura-core/common` pull request #1057 (rebased on `main` after #1005,
  superseding #1014).


# Open Issues

* **Hinoki `IronwoodJoinSplit` outputs.** This draft follows the provisional
  Action-based encoding in [^opaque-payloads]. Under Hinoki
  `IronwoodJoinSplit` outputs (which have no value commitment `cv`), the base
  `ock` input to `ock'` substitutes the JoinSplit `rho`-based `ock` derivation
  (see `zakura-core/common` pull request #1039) while keeping
  `ZcashIwDlvHybOck` and `out_plaintext = pk_d || K` unchanged.
* **Final identifiers and domain tags.** Finalize `HybridZipNumber`,
  `HybridKeyContext`, `HybridContext`, and BLAKE2b personalizations (replacing
  `"Zakura..."` prefixes), which changes all keys and test vectors.
* **Setting** `use_qsk`. Decide `use_qsk = false` vs. `true` (ZIP 2005
  witnesses, FROST, and hardware-wallet recovery) before issuing receivers.
* **Derivation root.** Compare `sk_hybrid` vs. full viewing key ([Key
  hierarchy], [^full-pq-privacy]) and optional 128-byte bound viewing key.
* **User-facing encodings and standalone** `ovk_hybrid`. Specify checksummed
  encodings for hybrid receivers (without an adjacent ECDH-only receiver for
  the same pool) and viewing keys, plus a separate internal key for standalone
  `ovk_hybrid` export ([Viewing key capabilities]).
* **Private retrieval and PCZT/sweep policy.** Private retrieval (such as PIR),
  PCZT payload support, signer checks, and automatic sweep policy for refused
  notes.
* **Outgoing cipher key binding and KEM migration.** Whether to bind
  `encCiphertext` (or its tag) into `ock'` ([Outgoing cipher key and the fixed
  nonce]), and migrating to a diversifiable KEM such as Xiphos [^xiphos].


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol-networks]: [Zcash Protocol Specification, Version 2026.8.0 [NU6.3] or later](protocol/protocol.pdf#networks)

[^protocol-orchard-addr]: [Zcash Protocol Specification. Section 5.6.4.2: Orchard Raw Payment Addresses](protocol/protocol.pdf#orchardpaymentaddrencoding)

[^protocol-orchard-keys]: [Zcash Protocol Specification. Section 4.2.3: Orchard Key Components](protocol/protocol.pdf#orchardkeycomponents)

[^protocol-ibsd]: [Zcash Protocol Specification. Section 4.19: In-Band Secret Distribution (Sapling and Orchard)](protocol/protocol.pdf#saplingandorchardinband)

[^fips-203]: [NIST FIPS 203: Module-Lattice-Based Key-Encapsulation Mechanism Standard. August 2024.](https://doi.org/10.6028/NIST.FIPS.203)

[^gmp-2022]: [Paul Grubbs, Varun Maram, and Kenneth G. Paterson. "Anonymous, Robust Post-Quantum Public Key Encryption." EUROCRYPT 2022.](https://doi.org/10.1007/978-3-031-07082-2_15)

[^mx-2023]: [Varun Maram and Keita Xagawa. "Post-Quantum Anonymity of Kyber." PKC 2023.](https://doi.org/10.1007/978-3-031-31368-4_1)

[^zip-0032]: [ZIP 32: Shielded Hierarchical Deterministic Wallets](zip-0032.rst)

[^zip-0213]: [ZIP 213: Shielded Coinbase](zip-0213.rst)

[^zip-0229]: [ZIP 229: Version 6 Transaction Format](zip-0229.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-0307]: [ZIP 307: Light Client Protocol for Payment Detection](zip-0307.rst)

[^zip-0316]: [ZIP 316: Unified Addresses and Unified Viewing Keys](zip-0316.rst)

[^zip-0326]: [ZIP 326: NU6.3 Consequences for Wallets](zip-0326.md)

[^zip-2005]: [ZIP 2005: Ironwood Quantum Recoverability](zip-2005.md)

[^zip-2006]: [ZIP 2006: Restricting Transfers into the Orchard Pool](zip-2006.md)

[^opaque-payloads]: [Draft ZIP: Opaque Action Payloads for Ironwood](https://github.com/zcash/zips/pull/1605)

[^lwp-opaque-payloads]: [Draft ZIP: Light Client Protocol Extensions for Ironwood Opaque Action Payloads](draft-ford-lightwallet-ironwood-opaque-payloads.md)

[^full-pq-privacy]: [Draft ZIP: Full Post-Quantum Privacy. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/tree/draft-str4d-full-pq-privacy)

[^xiphos]: [Draft ZIP: Xiphos: Diversifiable Kopis. Jack Grigg. Branch draft-str4d-full-pq-privacy of zcash/zips.](https://github.com/zcash/zips/tree/draft-str4d-full-pq-privacy)
