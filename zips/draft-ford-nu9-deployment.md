    ZIP: Unassigned
    Title: Deployment of the NU9 Network Upgrade
    Owners: Ryan Quinn Ford <ryan@zcashlabs.com>
    Status: Draft
    Category: Consensus / Network
    Created: 2026-12-28
    License: MIT
    Discussions-To: <https://github.com/zcash/zips/issues/1504>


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

This ZIP specifies the deployment of the NU9 network upgrade.


# Motivation

This draft establishes the deployment specification and network constants for
the NU9 network upgrade (following NU8 [^zip-0280]), so that node, library, and
wallet implementations can agree on a single consensus branch ID before
activation heights and the final NU9 consensus feature set are locked in.


# Specification

## NU9 consensus changes

The primary sources of information about NU9 consensus protocol changes are:

* The Zcash Protocol Specification [^protocol].
* ZIP 200: Network Upgrade Mechanism [^zip-0200].
* Additional consensus ZIPs included in NU9 (to be added as they are accepted).

The network handshake and peer management mechanisms defined in ZIP 201
[^zip-0201] also apply to this upgrade.

NU9 uses the network upgrade mechanism defined in ZIP 200. [^zip-0200] On each
network, the block immediately before ACTIVATION_HEIGHT (NU9) is subject to the
pre-NU9 consensus rules. The block at ACTIVATION_HEIGHT (NU9) is the first block
subject to the NU9 rules.

## NU9 network constants

The following network upgrade constants [^zip-0200] are defined for the NU9
upgrade:

CONSENSUS_BRANCH_ID
: `0x3D9F4C21`

ACTIVATION_HEIGHT (NU9)
: Testnet: To be determined.
: Mainnet: To be determined.

MIN_NETWORK_PROTOCOL_VERSION (NU9)
: Testnet: 170220
: Mainnet: 170230

The `MIN_NETWORK_PROTOCOL_VERSION` values are assigned as described in ZIP 204
[^zip-0204], following NU8's `170200` (Testnet) and `170210` (Mainnet) in
ZIP 280 [^zip-0280].

For each network (Testnet and Mainnet), nodes compatible with NU9 activation on
that network MUST advertise a network protocol version that is greater than or
equal to the MIN_NETWORK_PROTOCOL_VERSION (NU9) for that activation.

## Backward compatibility

Prior to the network upgrade activating on each network, NU9 and pre-NU9 nodes
are compatible and can connect to each other. However, NU9 nodes will have a
preference for connecting to other NU9 nodes, so pre-NU9 nodes will gradually be
disconnected in the run up to activation.

Once the network upgrades, even though pre-NU9 nodes can still accept the
numerically larger protocol version used by NU9 as being valid, NU9 nodes will
always disconnect peers using pre-NU9 protocol versions.


# Open issues

* Confirm `CONSENSUS_BRANCH_ID` (`0x3D9F4C21` matches the provisional ID
  currently used by Zakura and Zebra PR #12957, or replace with a freshly
  assigned value).
* Populate the list of consensus ZIPs, transaction version rules, and v7 bundle
  or variant assignments included in NU9.
* Specify the Testnet and Mainnet activation heights.


# References

[^BCP14]: [Information on BCP 14 — "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^protocol]: [Zcash Protocol Specification](protocol/protocol.pdf)

[^protocol-networks]: [Zcash Protocol Specification. Section 3.12: Mainnet and Testnet](protocol/protocol.pdf#networks)

[^zip-0200]: [ZIP 200: Network Upgrade Mechanism](zip-0200.rst)

[^zip-0201]: [ZIP 201: Network Peer Management for Overwinter](zip-0201.rst)

[^zip-0204]: [ZIP 204: Zcash P2P Network Protocol](zip-0204.rst)

[^zip-0280]: [ZIP 280: Deployment of the NU8 Network Upgrade](zip-0280.md)
