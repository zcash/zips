    ZIP: Unassigned
    Title: Deployment of the NU8 Network Upgrade
    Owners: Jack Grigg <thestr4d@gmail.com>
    Status: Draft
    Category: Consensus / Network
    Created: 2026-12-04
    License: MIT


# Terminology

The key word "MUST" in this document is to be interpreted as described in
BCP 14 [^BCP14] when, and only when, it appears in all capitals.

The term "network upgrade" is to be interpreted as described in ZIP 200.
[^zip-0200]

The character § is used when referring to sections of the Zcash Protocol
Specification. [^protocol]

The terms "Mainnet" and "Testnet" are to be interpreted as described in
§ 3.12 ‘Mainnet and Testnet’. [^protocol-networks]


# Abstract

This ZIP specifies the deployment of the NU8 network upgrade.


# Motivation

NU8 is deliberately limited to immediate post-quantum mitigations:

* It provides Zcash users with a transparent avenue for securing their funds
  against adversaries (quantum or classical) that the existing transparent and
  shielded protocols might not defend against.
* It disables movement of ZEC into the Sapling pool, starting its deprecation
  process, so that post-quantum security efforts can be focused on the Ironwood
  shielded pool.
* It sets the groundwork for deploying an efficient post-quantum shielded pool,
  and making Zcash fully post-quantum.


# Specification

## NU8 consensus changes

The primary sources of information about NU8 consensus protocol changes are:

* The Zcash Protocol Specification [^protocol].
* ZIP 200: Network Upgrade Mechanism [^zip-0200].
* ZIP 219: Disabling Addition of New Value to the Sapling Chain Value Pool [^zip-0219].
* ZIP 233: Network Sustainability Mechanism: Removing Funds From Circulation [^zip-0233].
* ZIP 248: Extensible Transaction Format [^zip-0248].
* ZIP 2002: Explicit Fees [^zip-2002].

The network handshake and peer management mechanisms defined in ZIP 201
[^zip-0201] also apply to this upgrade.

NU8 uses the network upgrade mechanism defined in ZIP 200. [^zip-0200] On each
network, the block immediately before ACTIVATION_HEIGHT (NU8) is subject to the
pre-NU8 consensus rules. The block at ACTIVATION_HEIGHT (NU8) is the first block
subject to the NU8 rules.

## NU8 network constants

The following network upgrade constants [^zip-0200] are defined for the NU8
upgrade:

CONSENSUS_BRANCH_ID
: `0X42E13092`

ACTIVATION_HEIGHT (NU8)
: Testnet: To be determined.
: Mainnet: To be determined.

MIN_NETWORK_PROTOCOL_VERSION (NU8)
: Testnet: 170200
: Mainnet: 170210

These values are assigned as described in ZIP 204 [^zip-0204].

For each network (Testnet and Mainnet), nodes compatible with NU8 activation on
that network MUST advertise a network protocol version that is greater than or
equal to the MIN_NETWORK_PROTOCOL_VERSION (NU8) for that activation.

## Backward compatibility

Prior to the network upgrade activating on each network, NU8 and pre-NU8 nodes
are compatible and can connect to each other. However, NU8 nodes will have a
preference for connecting to other NU8 nodes, so pre-NU8 nodes will gradually be
disconnected in the run up to activation.

Once the network upgrades, even though pre-NU8 nodes can still accept the
numerically larger protocol version used by NU8 as being valid, NU8 nodes will
always disconnect peers using pre-NU8 protocol versions.


# Open issues

* Select the post-quantum transparent signature scheme and cite the ZIPs
  specifying the scheme and its transaction and script consensus rules.
* Reference the wallet specification for a post-quantum transparent receiver in
  a transparent-only Unified Address.
* Decide whether NU8 replaces the ZCG funding-stream address with a lockbox, to
  remove the last non-PQ address from consensus. If this is done by deploying
  the Future Dev and Legal Defense Fund Lockbox (ZIP 1018) [^zip-1018], specify
  ZIP 233 [^zip-0233] as its removal mechanism on each network.
* Assign the v7 version group ID and specify the bundle types, bundle variants, and
  signature hash variants active at NU8. [^zip-0248]
* Specify which transaction versions remain valid for ordinary and coinbase transactions.
* Specify the Testnet and Mainnet activation heights.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0201]: [ZIP 201: Network Peer Management for Overwinter](zip-0201.rst)

[^zip-0204]: [ZIP 204: Zcash P2P Network Protocol](zip-0204.rst)

[^zip-0219]: [ZIP 219: Disabling Addition of New Value to the Sapling Chain Value Pool](zip-0219.md)

[^zip-0233]: [ZIP 233: Network Sustainability Mechanism: Removing Funds From Circulation](zip-0233.md)

[^zip-0248]: [ZIP 248: Extensible Transaction Format](zip-0248.rst)

[^zip-1018]: [ZIP 1018: Future Dev and Legal Defense Fund Lockbox, and Removal of 50,000 ZEC of ZCG Funds to the Network Sustainability Mechanism](zip-1018.md)

[^zip-2002]: [ZIP 2002: Explicit Fees](zip-2002.rst)
