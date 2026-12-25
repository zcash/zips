Draft: window commitments over consecutive block ranges
=======================================================

Status: draft, not assigned a ZIP number.

This draft describes committing to a fixed range of 4,096 consecutive
blocks and deriving a 64x64 indexed bitmap from the range, one pixel per
block, with a BLAKE3 fingerprint per pixel and a Merkle root over the
bitmap. Ownership is bound by a detached STARK receipt over the root
rather than by a secp256k1 signature.

The draft does not change consensus. It only defines a reproducible
off-chain artifact and the commitment it produces.
