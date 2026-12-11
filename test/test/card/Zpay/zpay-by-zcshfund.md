# ZPay

Contract Adress: Zcas6FHNpJWimE39Ks9P2ADMFVviPTsdc9KLAQv9tfV

### Privacy-aware payments powered by Zcash, with Solana connectivity

**ZPay** is a proposed payment-card experience designed to connect
Zcash-based funding with everyday card payments, using Solana as a
potential interoperability and settlement layer.

The vision: let users fund a payment account from the Zcash ecosystem
and spend through a familiar card experience, while making privacy
boundaries, transaction routing, and compliance requirements explicit.

------------------------------------------------------------------------

## Product vision

-   **Zcash-based funding** --- explore shielded ZEC deposits and
    user-controlled payment flows.
-   **Everyday card acceptance** --- connect the account to a payment
    card issued through an appropriately licensed issuer or banking
    partner.
-   **Solana connectivity** --- evaluate Solana for supported asset
    routing, interoperability, and settlement components.
-   **Clear privacy boundaries** --- explain what is protected on-chain
    and what remains visible to merchants, issuers, processors, and
    compliance providers.
-   **Security by design** --- prioritize custody controls, key
    management, operational resilience, and independent audits.

## How ZPay could work

``` text
     ZCASH NETWORK
  ┌──────────────────────┐
  │ Shielded ZEC funding │
  │ User wallet          │
  └──────────┬───────────┘
             │
             ▼
  ┌──────────────────────┐
  │ ZPAY ACCOUNT LAYER   │
  │ Deposit monitoring   │
  │ Balance & risk checks│
  │ Payment authorization│
  └──────────┬───────────┘
             │
             ▼
  ┌──────────────────────┐
  │ SOLANA CONNECTIVITY  │
  │ Optional routing     │
  │ Settlement services  │
  │ On-chain components  │
  └──────────┬───────────┘
             │
             ▼
  ┌──────────────────────┐
  │ CARD ISSUER / PROCESSOR│
  │ Authorization        │
  │ Clearing & settlement│
  └──────────┬───────────┘
             │
             ▼
       MERCHANT / POS
```

## Payment lifecycle

1.  **Fund** --- The user transfers ZEC from a supported Zcash wallet to
    a supported ZPay funding flow.
2.  **Verify** --- The service detects and verifies the deposit
    according to its confirmation and risk policy.
3.  **Convert or route** --- If required for card settlement, value is
    converted or routed through supported liquidity and settlement
    providers. Solana may support selected interoperability components.
4.  **Authorize** --- A card issuer and processor handle card
    authorization according to available balance and program rules.
5.  **Settle** --- The transaction is cleared and settled through the
    card program's banking and payment partners.
6.  **Reconcile** --- ZPay reconciles the card ledger, blockchain
    activity, fees, exchange rates, and settlement records.

The exact flow, supported assets, fees, confirmation thresholds, and
settlement timing depend on implementation and partner approval.

## Privacy model

Zcash supports shielded transactions using zero-knowledge cryptography.
In shielded transfers, details such as addresses and amounts are
protected from public observation on the Zcash blockchain. Privacy
depends on the transaction path and use of shielded addresses. See the
[Zcash
documentation](https://zcash.readthedocs.io/en/master/rtd_pages/basics.html).

**A payment card does not make a purchase anonymous.** Card transactions
ordinarily expose purchase and payment data to some combination of the
merchant, card issuer, processor, and relevant compliance providers.
Solana transactions and account activity may also be publicly
observable.

ZPay's design should distinguish:

-   **On-chain privacy:** What Zcash shielded transactions protect on
    the Zcash network.
-   **Service-level privacy:** What ZPay collects, stores, processes,
    and shares.
-   **Card-payment data:** What merchants, issuers, processors, and
    payment networks receive.
-   **Compliance disclosures:** What must be disclosed under applicable
    law and what can be supported through appropriately scoped records
    or user-authorized viewing mechanisms.

ZPay must not promise complete anonymity, invisible card purchases, or
end-to-end privacy across systems that do not provide it.

## Role of Solana

Solana is considered a supporting network, not a replacement for Zcash's
privacy protocol.

Potential areas of evaluation include:

-   Interoperability with supported Solana assets and applications.
-   Settlement and liquidity integrations.
-   Programmatic payment-account components.
-   Monitoring and reconciliation tooling.

Any bridge, wrapped asset, token, or Solana program would require a
separately documented trust model, independent security review, and
verified deployment details.

## Card and financial infrastructure

A production card program requires more than a blockchain integration.
ZPay would need to establish appropriate relationships and controls,
which may include:

-   A licensed issuing bank or card issuer.
-   A card network and processing provider.
-   A program manager and settlement arrangements.
-   KYC/KYB, AML, sanctions screening, and transaction monitoring where
    required.
-   Consumer disclosures, dispute handling, refunds, chargebacks, and
    customer support.
-   PCI DSS controls for environments that store, process, or transmit
    cardholder data.

  Item                      Status
  ------------------------- ---------------------------------------
  Category	Details
  Card Type	Visa Debit Card
  Issuing Institution	Licensed Financial Institution
  Card Network	Visa Global Payment Network
  Supported Jurisdictions	International Availability
  Custody Model	Secure Custodial Infrastructure
  Solana Integration	Native Solana Ecosystem Compatibility


## Security principles

-   Keep private keys and recovery material under clearly defined
    security controls.
-   Never request a user's seed phrase or private keys.
-   Separate customer balances, operational funds, and settlement
    accounts.
-   Apply least-privilege access, strong authentication, and auditable
    administrative actions.
-   Document bridge, custody, liquidity, and issuer dependencies.
-   Commission independent audits before production deployment.
-   Publish incident-response and vulnerability-disclosure procedures.
-   Make fees, conversion rates, limits, and settlement timing clear to
    users.

## Development roadmap

-   [ ] Define product scope and supported customer journey.
-   [ ] Select the custody and Zcash integration model.
-   [ ] Specify Solana interoperability and settlement requirements.
-   [ ] Identify issuer, processor, and banking requirements.
-   [ ] Complete privacy impact assessment and threat modeling.
-   [ ] Build a controlled proof of concept.
-   [ ] Complete legal, compliance, and security reviews.
-   [ ] Run a limited pilot with approved partners.
-   [ ] Publish verified product terms and launch information.

## Suggested repository structure

``` text
zpay/
├── README.md
├── docs/
│   ├── architecture.md
│   ├── privacy-model.md
│   ├── security.md
│   └── card-program.md
├── src/
│   ├── zcash/
│   ├── solana/
│   ├── payments/
│   └── ledger/
└── tests/
```

*Suggested starting structure; directories and modules should be added
as implementation begins.*

## Documentation and references

-   [Zcash --- Basics and shielded
    transactions](https://zcash.readthedocs.io/en/master/rtd_pages/basics.html)
-   [Zcash --- Addresses and value
    pools](https://zcash.readthedocs.io/en/master/rtd_pages/addresses.html)
-   [Zcash --- Protocol
    specifications](https://zips.z.cash/protocol/protocol.pdf)
-   [Solana --- Developer documentation](https://solana.com/docs)
-   [PCI Security Standards
    Council](https://www.pcisecuritystandards.org/)

------------------------------------------------------------------------

## ZPay

**Private-by-design funding. Familiar card payments. Connected
infrastructure.**

ZPay is built on Zcash technology by the Zcash Foundation team.


