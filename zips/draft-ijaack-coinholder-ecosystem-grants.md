    ZIP: Unassigned
    Title: Coinholder Grants for Ecosystem Work
    Owners: Giacomo Barbieri <hey@jaack.me>
    Status: Draft
    Category: Process
    Created: 2026-11-05
    License: MIT
    Discussions-To: <https://forum.zcashcommunity.com/t/coinholder-grants-need-to-fund-ecosystem-work/58764>
    Updates: 1016

# Terminology

The key words "MUST", "MUST NOT", "SHOULD", and "MAY" are interpreted as
specified in BCP 14 [^bcp14] when they appear in all capitals.

The **Fund** and **Keyholders** are the Coinholder-Controlled Fund and its
Key-Holder Organizations under ZIP 1016. The **Administrator** is the existing
organization authorized to administer the coinholder grants program.
A **milestone** is a separately described and priced deliverable or completed
service period. An **assessor** is an Administrator staff member or independent
expert who evaluates delivery against the approved criteria.
A **startup advance** pays part of a prospective grant early to meet a
documented supplier cost. **Related work** comprises deliverables or service
periods of the same project that share costs, depend on one another, or cover
the same output, even if submitted under different names.

# Abstract

This ZIP adds prospective grants alongside retroactive coinholder grants.
Contributors can seek approval before undertaking technical work, business
development, developer relations, merchant onboarding, education, regional
community work, or ongoing support.

Before confirming a prospective grant, the Administrator checks whether
spendable funds would cover the award and earlier commitments if the ZEC
price fell, and whether qualified reviewers can meet the deadlines. These
grants are priced in USD and paid in ZEC at a published payment-time rate.

Contributors ordinarily receive payment for verified milestones. A separately
ratified exception would let voters authorize a limited advance for a supplier
cost due before the first ordinary payment. The advance counts toward the award.
Keyholders retain their signing and veto powers.

Public records distinguish votes, commitments and payments, identify related
work, and explain delays and their resolution. Applicants can seek independent
reconsideration and escalate unresolved disputes. Assessors can verify sensitive
evidence privately, although payment dates and amounts can still identify
participants. The proposal changes no consensus rules, subsidy allocations,
or voting weights.

# Motivation

The retroactive-only program was deliberately ratified in 2025 [^ratification]
and remains explicit in the Q4 2026 call [^q4-call]. It requires contributors to
complete work before knowing whether they will be paid. This limits what
people without substantial reserves can undertake, including sustained
technical support, integration work, education, and merchant onboarding.

ZIP 1016 already anticipates scheduled payments, missed milestones, and
additional votes on continued funding [^zip-1016]. It also refers voters to
ZIP 1015's evaluation factors, including well-specified work, reasonable costs,
and ecosystem growth [^zip-1015]. This proposal supplies a prospective
application and verification process while clarifying access for ecosystem
work discussed in the motivating forum thread [^discussion].

Approval alone cannot pay a venue deposit. Even a team that can deliver a
first milestone quickly has to finance its work through review and payment.
Shorter stages help, but each requires reviewer time. Meanwhile, the Fund
may owe the same number of dollars after a fall in the ZEC price. Both sides
need to know what can be paid, when, and who will act if a payment stalls.

# Privacy Implications

Support records, supplier invoices, and partner confirmations can identify
users or expose commercial relationships. Linking grants and publishing dates,
amounts, or reasons for delays can make those relationships easier to infer,
even under a project alias. Confidential assessment limits disclosure but
requires trust in assessors. The process changes no voting protocol or wallet
behavior. Operational privacy requirements appear in the Specification.

# Requirements

The design aims to provide:

* A funding decision before delivery and a way to meet essential early costs.
* Clear access for technical and nontechnical ecosystem contributions.
* USD compensation settled in ZEC and a check on the Fund's ability to pay.
* Funded verification, timely decisions, and a visible route for disputes.
* Proportionate evidence, privacy protection, and prevention of double funding.
* Compatibility with existing voting, custody, and veto responsibilities.

# Specification

## 1. Scope and eligibility

ZIP 1016's voting thresholds, quarterly grant voting, minimum 30-day community
review, custody requirements, and veto grounds continue to apply. Once this
ZIP is activated, the Administrator MUST accept both retroactive and prospective
applications under the process below. Other operational rules remain applicable
unless expressly modified here.

Applications MUST demonstrate a specific benefit to Zcash and its ecosystem.
Eligible fields MUST explicitly include protocol work, security, infrastructure,
applications, developer tools, BD and integrations, DevRel, merchant onboarding,
education, regional communities, localization, accessibility, and ongoing support
or maintenance. Eligibility establishes a route to apply, not an entitlement
to funding. Coinholders retain discretion to reject proposals.

This ZIP creates no category quotas, separate fund, standing review committee,
or new voting mechanism. It neither determines the outcome of ZCG/ZAP proposals
nor reallocates their grant-selection authority.

## 2. Applications and approval

A retroactive application MUST identify the completed contribution or service
period, requested compensation, attributable work, and evidence. A completed
period of an ongoing service MAY qualify; future periods MUST NOT be presented
as completed work. Existing retroactive denomination and payment rules remain
applicable.

A prospective application MUST specify:

* Its scope, intended benefit, delivery term, and completion evidence.
* Separately priced milestones and acceptance criteria, or one final
  deliverable where staged delivery is unsuitable.
* A total USD amount, gross milestone prices, delivery and payment dates,
  and the earliest feasible date for receiving an ordinary milestone payment
  after review and satisfaction of payment prerequisites.
* Any requested startup advance and the terms set out below.
* The Administrator's verification procedure, required expertise, conflicts,
  and independent alternative if the Administrator itself is conflicted.
* Correction, reconsideration, dispute, expiry, and termination terms.
* Related work, other funding, and any confidential-evidence arrangements.

Criteria MUST distinguish deliverables within the contributor's control from
longer-term outcomes they aim to support. Immediate transaction growth MUST NOT
be the sole mandatory measure for every eligible contribution. Guidance MUST
include evidence examples suitable for technical work and ecosystem services.

Applicants SHOULD propose an early milestone that is useful and can be
verified on its own. A promise to begin work does not qualify.

### Allocation and confirmation

Each prospective proposal put to a vote MUST make confirmation conditional
on full allocation, acceptance of administrative duties, funded verification
under section 3, coverage under section 4, resolution of funding overlaps under
section 6, and the required agreements and compliance checks. The Administrator
MUST report a passing vote separately from a confirmed commitment and publish
the approved scope, amounts, schedule, and effective date on confirmation.
Work undertaken earlier remains at the applicant's risk.

Keyholders determine which proposals compete under ZIP 1016. Only the approved
alternative with the greatest total ZEC in support can win such a contest.
A failure to fund the winner MUST NOT promote another competitor. For the
remaining allocation decisions the Administrator MUST apply the published
round rules in section 8 and account for each allocation before considering
the next.

The agreement MUST make accepted milestones payable under the approved terms,
subject to existing veto rules. The Administrator MUST report a prospective
award as uncommitted until all conditions are met. A proposal reduced in
amount or scope to fit the available funds MUST undergo community review
and a new vote. Partial-funding rules for retroactive grants are unchanged.

### Startup advances

Payment follows verified delivery unless the community has separately
ratified the startup exception under section 8 and coinholders have expressly
approved the advance in this grant. Both authorizations MUST be in force.
The advance MUST be included in the price of an identified milestone.

Only a necessary, itemized supplier cost due after confirmation and before the
first feasible milestone payment qualifies. The Administrator MUST verify a
dated offer or contract, its validity, the due date, other funding, cancellation
terms and any related-party interests. An independent assessor MUST review
any related-party cost before approval. Salaries, general overhead,
contingencies, costs incurred before confirmation and amounts covered by
other funding are ineligible.

The voted terms MUST specify the payee, payment trigger and deadline, proof
of use and its due date, and how to handle cancellation and refunds. They MUST
identify who owes a return, when it is due, the currency, conversion method,
fees, co-funders' shares and any permitted nonrecoverable cost. A change of
payee requires express authority and compliance clearance.

The voted terms MUST make release conditional on a fresh eligibility and
coverage check by the Administrator. The smallest of the following amounts
sets the maximum advance.

* The eligible cost net of other funding.
* The amount voted for that cost.
* The unpaid balance of the designated milestone.
* The unused cumulative limit for related work, counting prior draws even
  after reconciliation.
* The remaining program limit for open advances.
* The amount available on the payment date after protecting other obligations.

The Administrator MUST enforce this maximum, allow at most one open advance
for related work and count pending draws against both limits. An advance
remains open from authorization for transfer until every part is credited,
returned or accounted for as a permitted loss. Keyholders pay under section 4.
Payment does not establish delivery.

On acceptance the Administrator MUST credit the applicable advance once
against the designated line and request payment only of the balance. Any
unapplied amount MUST remain separately recorded. A missing receipt at the
agreed deadline MUST trigger an evidence request and suspend further advances
for related work.

On cancellation, termination, expiry or a later refund, the Administrator
MUST reconcile the original payment against costs allowed by the agreement,
funds actually returned to the Fund and any unresolved balance. A supplier
refund to the grantee alone does not settle a return. The Administrator MUST
preserve earlier entries, record recoveries separately and keep unresolved
amounts open under section 5. A return grants no authority to spend it again.

## 3. Verification and timing

### Funding the review

Before each round the Administrator MUST publish the work already funded,
the additional tasks, their prices, and the authority and budget to cover
them through closure. The budget MUST cover application screening, assessment,
corrections, independent reconsideration, replacements, payment coordination
and disputes that outlast the grant. Reviewer compensation MUST be independent
of the decision and the size of the award. The same service MUST NOT be
charged twice or deducted from an approved milestone.

Before voting and again before confirmation the Administrator MUST show how
qualified, unconflicted reviewers and substitutes can meet each deadline
alongside existing commitments. The schedule MUST count shared time only once,
allow for recusals, and provide independent cover if the Administrator itself
is conflicted. A gap in funding or availability MUST defer new commitments
that depend on it. It does not extend an existing deadline.

### Delivery decisions

The existing Administrator MUST verify delivery against the approved criteria
and obtain independent expert assessment where necessary. Assessors MUST
have their identity, relevant expertise, and material conflicts published before
assessment. Conflicted assessors MUST recuse themselves and be replaced. A
grantee MUST NOT certify its own entitlement to payment. Where the Administrator
itself is materially conflicted, the independent alternative identified in the
voted proposal MUST perform verification.

The following calendar-day deadlines are proposed defaults. Different deadlines
MAY apply only if expressly included in the grant terms approved by coinholders:

* Within 14 days of a milestone submission, the responsible verifier MUST issue an
  acceptance, correction request, or rejection against the approved criteria.
* Correction requests and rejections MUST identify the unmet criteria and
  evidence considered. Corrected submissions receive a new 14-day review period.
  Assessors MUST NOT introduce new acceptance criteria through that process.
* Accepted milestones MUST be paid within 7 days of acceptance and satisfaction
  of the agreed payment prerequisites, subject to the existing legal and veto
  rules. Missing prerequisites MUST be identified promptly to the applicant.

Silence is not acceptance. An applicant MAY invoke reconsideration over an
unexplained delay. Expert availability or internal administration MUST NOT
be used to reopen the merits of the approved grant.

After valid acceptance, the Administrator coordinates payment by Keyholders
under ZIP 1016. Routine milestone payments and assessor replacements under the
approved procedure MUST NOT require another coinholder vote. Assessment does
not confer payment-signing authority or override keyholder veto powers.

## 4. USD compensation paid in ZEC

### Coverage of commitments

Before voting and before each confirmation the Administrator MUST publish a
signed reconciliation of the Fund's holdings, obligations and payment dates,
with balances attested by Keyholders. It MUST give the observation time,
block height, price source, quote time, requested amounts and assumptions.
The following quantities determine coverage.

* $Q$ is released, spendable ZEC. From the gross balance deduct restricted
  funds and existing and proposed obligations fixed in ZEC, including fees. Exclude
  future inflows, unreleased lockbox funds and uncollected returns.
* $P$ is a finite, positive USD price per ZEC under the published pricing rules.
  The published stress assumption $h$ is a fractional price decline with
  $0 < h < 1$ over the stated horizon.
* $U$ is the unpaid USD amount already committed or allocated, including
  conditional, disputed, accepted and overdue amounts.
* $X$ is the additional USD obligation under consideration, including the
  entire prospective award. Include existing and new USD costs of review,
  administration and payment in $U$ and $X$ respectively. Count each cost
  once, in its own currency. At confirmation, count the proposed allocation
  in $X$ only. Include it in $U$ when evaluating subsequent allocations.

For each prospective allocation the Administrator MUST publish the margin
$Q P (1-h) - U - X$ in USD, including any deficit. The Administrator MUST
confirm coverage only if the margin is nonnegative and the payment schedule
is feasible. For each due date the Administrator MUST check that available
funds, the payment route and the required signers can cover all amounts due
together, including fees and rounding. Each amount due is already part of
the commitments. A settled advance reduces the unpaid amount once, even if
its use remains under review.

The Administrator MUST repeat the check on the published schedule, on material
price or payment-route changes and before each payment. For existing obligations
alone, $X$ is zero. The Administrator MUST reserve pending transfers and
reconcile them with their claims. Test both settlement and failure, retaining
the unpaid claim on failure and counting only funds available in each case.
Use the lower margin. The Administrator MUST resolve an uncertain transfer
by its original reference before requesting another payment for that claim.

If inputs are missing or stale, balances cannot be reconciled, or existing
obligations fail either check, the Administrator MUST suspend new commitments
until coverage is demonstrated, disclose the gap under section 7 and seek an
authorized remedy. A failed stress test alone MUST NOT delay an otherwise due
payment or change its USD amount.

### Settlement

Prospective awards MUST be denominated in USD and paid in ZEC. USD amounts
MUST be specified to whole cents. For an authorized advance or the balance
of a milestone after credits, let $D$ be the USD amount due. At a fresh
payment-time rate of $P$ USD per ZEC, Keyholders pay $D/P$ ZEC, rounded up
to the nearest zatoshi (0.00000001 ZEC). A zero balance requires no transfer.
The reference rate MUST be finite and positive. Otherwise the unavailable-price
procedure applies. Exchange-rate changes require no new grant vote. A fixed
ZEC ceiling MUST NOT reduce the USD amount owed.

Before application review begins, the Administrator MUST publish a consistent
price source, valuation time, maximum quote age before broadcast, and fallback
procedure for unavailable prices or payment routes. Stale quotes MUST be
refreshed. Network and payment costs MUST be separately budgeted and MUST NOT
reduce the recipient's approved amount.

Keyholders MAY pay directly from existing ZEC holdings. This ZIP requires no
cash reserve, hedging, asset conversion, or new custodian. The Administrator
MUST track outstanding USD obligations separately from ZEC balances and
executed payments. Payment valuation does not guarantee a recipient's eventual
sale proceeds.

If funds are insufficient for a due payment, the Administrator MUST apply
the agreed payment priorities, report the unpaid balance and seek resolution
through the applicable program process. The USD obligation MUST NOT be
silently reduced or converted into a fixed-ZEC award.

## 5. Reconsideration, disputes, and changes

An applicant MAY request reconsideration within 14 calendar days of notice
of a rejection, contested correction, overlap finding or disputed advance
reconciliation, identifying the disputed criteria or evidence. The grant
terms MUST specify how to document delivery of the decision and reasons,
including an effective date if the agreed private channel fails.
The Administrator MUST obtain a second assessment from an independent expert
who did not make the contested assessment. If the Administrator itself is
conflicted, the independent alternative identified in the voted proposal
handles reconsideration. The responsible verifier MUST issue a reasoned
reconsideration decision within 14 calendar days of the request. A corrected
submission MUST NOT reset or withdraw a pending request for reconsideration.

An applicant MAY escalate missed review, reconsideration, or payment deadlines
without waiting for a rejection. Administrative complaints MUST receive a
reasoned response within 14 days. A missed deadline creates no automatic
acceptance or transfer of funds.

Unresolved substantive disputes MUST be referred to Keyholders with both
assessments and the applicant's response for the next coinholder decision
eligible under the applicable community-review rules, consistent with ZIP
1016's further-vote process. The Administrator MUST publish the expected vote
cycle or explain why no cycle has been scheduled. A quarterly escalation may
therefore extend beyond the ordinary review deadlines.

Unless the law or the approved terms require otherwise, only the separately
priced item in dispute pauses. Accepted, undisputed items remain payable on
schedule. The Administrator MUST NOT invent a price split for an indivisible
milestone or offset a disputed advance against unrelated work. A veto under
ZIP 1016 stops all payments for that grant. Reconsideration cannot override
a veto or legal obligations.

Increases in the USD award, material scope or acceptance changes, and renewals
MUST receive community review and a new coinholder decision. Administrative
variations expressly permitted by the voted terms need no new vote. Expiry
alone MUST NOT cancel an accepted unpaid milestone or extinguish a live dispute.
Closure reports MUST reconcile completed work, payments, open advances,
returns, and remaining or terminated obligations.

## 6. Evidence, privacy, and overlapping funding

Public applications MUST provide enough information to assess the work and
its value. Underlying evidence MAY be reviewed confidentially where necessary,
with public attestations stating what was verified and material limitations.
Confidential arrangements MUST specify access, retention, and deletion duties
and collect no more information than needed.

The process MUST NOT require public disclosure of private keys, seed phrases,
individual wallet histories, or personal beneficiary information as adoption
evidence. Existing lawful recipient-compliance requirements remain applicable.

Applicants MUST identify related work and disclose previous, current and
pending funding, updating the disclosure when another funder decides. The
Administrator MUST maintain a public schedule linking related proposals by
project alias and milestone, subject to the privacy rules above. It MUST
compare deliverables, service periods, dependencies, acceptance tests, shared
costs and funding shares at intake, whenever a disclosure changes, and before
commitment and payment. Applicants MUST have an opportunity to explain what
each proposal adds. A common contributor or pending application alone does
not establish duplicate funding.

The Administrator MUST assess related work together for advance limits,
review capacity and any rewards. Splitting a project MUST NOT create another
allowance or fee for the same work. For overlapping costs the Administrator
MUST establish distinct scope, a documented funding split or withdrawal of
the overlap before commitment or payment. Any unresolved overlap after
confirmation follows section 5.

Coinholders MAY expressly approve a separately disclosed reward for work
already funded. The same authorization MUST NOT pay for a deliverable twice.
Recording a credit against a milestone is not another payment.

## 7. Reporting

The Administrator MUST publish application formats, eligibility and evidence
guidance, grant status, outstanding USD commitments, and executed payment
records. Payment records MUST identify the USD amount settled, ZEC delivered,
reference rate and timestamp, and execution evidence consistent with privacy
obligations. The record MUST distinguish approval, confirmation, acceptance,
pending transfer and settlement. For each funded line it MUST show the gross
price, advances, credits, net payments, returns and any outstanding balance.

For each withheld or delayed decision or payment, including a missed deadline,
the Administrator MUST promptly publish the event time in UTC, affected item,
gross and withheld amounts, applicable criterion, a brief explanation,
responsible role, next action and deadline or expected vote cycle. If a date
cannot be set, the entry MUST explain why and give a date for the next
update. Each change and the resolution MUST be dated and recorded without
erasing earlier entries.

The Administrator MUST provide the applicant with the grounds, required
evidence and available remedies through the agreed private channel to the
extent permitted by law. Public notices MUST respect section 6 and legal
restrictions. Where disclosure is restricted, the Administrator MUST publish
what is permitted and retain the grounds confidentially. A status update
MUST NOT restart or suspend a review, payment or reconsideration period.

Eligibility exclusions MUST receive written reasons. After each round, the
Administrator SHOULD summarize recurring application weaknesses without
attributing motives to anonymous voters or implying that eligibility ensures
approval.

## 8. Compatibility and deployment

This process change requires community acceptance of a change to the previously
ratified retroactive-only program. ZIP publication or an ordinary grant vote
alone does not activate it. Existing grants retain their approved terms.

The related process draft in PR #1112 [^process-draft] requires completed work.
Its owners and ZIP Editors will need to coordinate the prospective exception,
including references to a numbered successor if adopted before this proposal.

Before accepting prospective applications, the Administrator and Keyholders
MUST publish the ratification decision, first affected cycle, amended operative
documents, funded administrative mandate, grant and dispute procedures, and
confirmation that governing agreements permit the commitments and payments.

The ratified rules published before applications open MUST specify how to
order allocations across grant types and rounds, break ties, handle
insufficient funds, expire uncommitted approvals and prioritize due payments.
They MUST also specify pricing and quote validity, the stress decline and
horizon, the review frequency, and what triggers an immediate coverage check.
Changes MUST respect existing commitments and ZIP 1016's competition rules.

Startup advances MUST remain unavailable unless separately ratified rules
and governing agreements permit them. Those rules MUST set the cumulative
limit for related work, the program limit for open advances, and procedures
for evidence, recovery and closure before any advance is offered.

Existing custody and veto responsibilities remain in force. No consensus
software activation is proposed.

# Rationale

A team running a workshop can deliver reusable teaching materials early.
That first payment may still arrive too late to book the venue. A supplier
advance can cover the deposit, but the Fund risks losing it if the event is
cancelled. Agreeing who bears that loss matters even when there will be no
later milestone from which to recover it.

Two grants can each appear affordable when tested against the same starting
balance. Counting the first allocation before testing the second prevents
both from relying on the same ZEC. A larger price fall than the one tested
can still leave a shortfall. No particular reserve asset, hedge or custodian
is assumed.

Shorter stages reduce the time a contributor finances work and increase the
number of reviews. Spare time on the original reviewer's calendar cannot
cover an independent appeal. Pricing that work before the vote makes the
proposed 14-day review and 7-day payment periods easier to assess.

An integration reused on another platform may require new work. Comparing
acceptance tests helps isolate that work and avoids paying for the original
integration again. A dated explanation lets a contributor challenge a hold
without publishing a partner's records or putting other accepted work on hold.

The forum discussion also raises an objection that process reform cannot
provide reliable public-goods funding if voters decline such work. Eligibility
clarity does not solve that willingness problem, and this ZIP establishes no
spending mandate or replacement for ZCG/ZAP.

# Questions for Community Discussion

* Are the proposed 14-day review, 7-day payment, and 14-day reconsideration
  periods practical, and which grants need different terms?
* What expert-selection and conflict procedures will make independent
  reconsideration credible without adding a standing committee?
* Should supplier advances be enabled at all? What limits and recovery terms
  would make the risk acceptable?
* Which price decline and time horizon should the Fund plan for, and how
  should mixed rounds and payment shortfalls be ordered?
* Which organization will undertake and have funding for the administrative
  workload beyond the present arrangement?
* What ratification route and timetable should apply, and how should this
  proposal be coordinated with PR #1112 and keyholder agreements?

# References

[^bcp14]: [BCP 14](https://www.rfc-editor.org/info/bcp14).

[^zip-1016]: [ZIP 1016: Community and Coinholder Funding Model](zip-1016.md).

[^zip-1015]: [ZIP 1015: Block Subsidy Allocation for Non-Direct Development Funding](zip-1015.rst).

[^ratification]: [Zcash Coinholders Approve Retroactive Grants Program](https://shieldedlabs.net/zcash-coinholders-approve-retroactive-grants-program/), 4 September 2025.

[^q4-call]: [Q4 2026 Coinholder-Directed Retroactive Grant Program — Call for Proposals](https://forum.zcashcommunity.com/t/q4-2026-coinholder-directed-retroactive-grant-program-call-for-proposals/58598).

[^discussion]: [Coinholder grants need to fund ecosystem work](https://forum.zcashcommunity.com/t/coinholder-grants-need-to-fund-ecosystem-work/58764). See the comments on [payment timing and price risk](https://forum.zcashcommunity.com/t/coinholder-grants-need-to-fund-ecosystem-work/58764/10) and [authority and verification](https://forum.zcashcommunity.com/t/coinholder-grants-need-to-fund-ecosystem-work/58764/12).

[^process-draft]: [Coinholder-Directed Retroactive Grants Program draft, PR #1112](https://github.com/zcash/zips/pull/1112). [Version reviewed on 30 December 2026](https://github.com/aquietinvestor/zips/blob/f795d42e9c39af62ff7215004e609936a2c70396/zips/draft-aquietinvestor-coinholder-directed-grants.md).
