    ZIP: Unassigned
    Title: Hybrid Election of the Zcash Community Grants Committee
    Owners: T. S. Felstead <vaspholdings@privat.is>
    Credits: Jason McGee
    Status: Draft
    Category: Process
    Updates: 1015, 1016
    Created: 2026-09-15
    License: MIT
    Discussions-To: <https://github.com/zcash/zips/issues/1360>
    Pull-Request: <https://github.com/zcash/zips/pull/1501>

# Terminology

The key words "MUST", "MUST NOT", "SHALL", "SHALL NOT", "SHOULD", and "MAY" in this document are to be interpreted as described in BCP 14 [^bcp14] when, and only when, they appear in all capitals.

The terms "Zcash Community Advisory Panel" (or "ZCAP"), "Zcash Community Grants" (or "ZCG"), "ZCG Committee", and "Financial Privacy Foundation" (or "FPF") in this document are to be interpreted as defined in ZIP 1015 [^zip-1015]. The terms "Coinholder-Controlled Fund" and "Key-Holder Organizations" are to be interpreted as defined in ZIP 1016 [^zip-1016]. References in this ZIP to the association limits and conflict-of-interest requirements of ZIP 1015 are to the then-current versions of those provisions, as amended through the ZIP process.

Community electorate
:   ZCAP, or a successor community-selection process used to select ZCG Committee members under the ZCG Committee-selection provision of ZIP 1015 [^zip-1015].

Community election
:   The election used by the community electorate to select the occupants of community-designated ZCG Committee seats.

Recognized coinholder process
:   A coinholder voting process that has been recognized, through the ZIP process, for the selection of coinholder-designated ZCG Committee seats.

Coinholder electorate
:   Eligible ZEC holders who participate through the recognized coinholder process.

Coinholder election
:   A binding election in which the coinholder electorate selects the occupants of the coinholder-designated ZCG Committee seats defined by this ZIP. "Binding" here is limited to the effect described in [Scope and limits of electoral authority].

Election administrators
:   The organizations responsible for operating the community and coinholder elections for a given cycle. This ZIP identifies them by function; they are named for each cycle under "Activation and readiness".

ZCG administrator
:   The organization responsible under ZIP 1015 [^zip-1015] for the legal, financial, and administrative operation of ZCG. At the time of writing this is FPF.

Production election manifest
:   The published record of the material software, configuration, service, and trust parameters intended for a coinholder election, supplemented as round-specific values are fixed by round creation or its ceremony.

Seat preference
:   A candidate's choice, stated before voting begins, of which seat they will accept if elected through both elections in the same cycle.

Successor process
:   Used in this document only in relation to selection of the ZCG Committee under the ZCG Committee-selection provision of ZIP 1015 [^zip-1015]. It does not refer to any other function that ZIP 1015 assigns to ZCAP or to a successor process, including the determination of the Discretionary Budget and of ZCG Committee compensation.

# Abstract

The idea is one sentence. Three of the ZCG Committee's five seats are elected by the community, as all five are now, and two are elected by ZEC coinholders.

This ZIP updates ZIP 1015 [^zip-1015] to change how the five-seat ZCG Committee is elected and clarifies how that change applies to the ZCG funding stream established by ZIP 1016 [^zip-1016]. Three seats are selected through the community election, currently conducted by ZCAP, and two through the recognized ZEC coinholder election. It modifies the ZCG Committee-selection provision of ZIP 1015, and does not change that ZIP's other provisions except where necessary to implement this election structure.

Each candidate chooses before voting whether to stand in the community election only, the coinholder election only, or both. A candidate who stands in both must state a seat preference before voting begins. If the same candidate would win both elections, the candidate takes the preferred seat and the next-highest eligible candidate in the other election is elected.

All five members have the same authority and responsibilities after election. This ZIP does not change ZCG's funding allocation, grant-making authority, committee size, one-year seat terms, compensation, conflict-of-interest rules, internal voting, or ZCAP's other functions. It retains staggered elections and specifies how seats are allocated between the two electorates within them.

Privacy implications are limited: the proposal relies on whatever voting-power measurement the recognized coinholder process already uses, and requires no disclosure of identities, balances or transaction data.

Nothing happens until the coinholder voting process has been shown to work. The hybrid process cannot activate until that process has shown production reliability, there is credible evidence of broad participation in binding coinholder voting, and a public readiness statement has been issued at least 60 days before the first hybrid election.

Each hybrid election then has its own operational-readiness checkpoint, at least 30 days before voting begins. The intended production election manifest and material trust assumptions must be published, relevant protocol design and implementation must be independently security-reviewed, at least one supported voting client must be publicly obtainable and tested, and the trust model and governance of any distributed election authority must be disclosed.

Round-specific values that do not yet exist at that checkpoint are published as they are fixed by round creation or its ceremony.

# Motivation

ZCG exists to fund independent teams doing work for the public good of the Zcash ecosystem. That purpose comes from the Major Grants framework discussed in ZIP 1012 [^zip-1012] and continues in ZIP 1015 [^zip-1015]. ZIP 1012 also set out, among its requirements, that major funding decisions should be based as far as feasible on input from domain experts and pertinent stakeholders.

ZCG therefore serves a role different from direct voting on individual grants (for example the Coinholder-Directed Retroactive Grants program). ZIP 1015 gives the ZCG Committee discretion to judge proposed work using factors such as impact, ability, risk, team, and cost-effectiveness. The current ZCG process also lets the Committee identify questions and proposed improvements before approval [^zcg-selection]. This ZIP keeps the five-seat Committee as the body that judges and approves ZCG grants.

This ZIP does not proceed from a view that ZCG is failing. The Committee's legitimacy by continuity - an expert body with an established record, selected by people who have followed the work closely - is strong, and this ZIP preserves it. What is proposed is an addition rather than a remedy: a second source of legitimacy alongside the one ZCG already has.

If five people judge ZCG grants, the next question is who chooses them. Today the community electorate selects all five. ZIP 1016 [^zip-1016] gives the community and coinholders distinct voices in development funding. This ZIP extends that principle to ZCG Committee elections so that neither electorate chooses every seat.

The split is deliberate. Three seats remain community-elected and two become coinholder-elected. Under ZCG's current practice of approving grants by three affirmative votes, the two coinholder-elected members cannot approve a grant alone; they need at least one community-elected member. The three community-elected members can approve a grant without coinholder support. That arithmetic assumes five seats filled and the threshold counted as it is counted today. It can change if a seat is vacant, and this ZIP does not set the threshold or say whether it is counted against the five seats or against the members then sitting, which remains an open question. It is in any event arithmetic rather than a rule that members elected the same way should vote together. After election, all five members have the same authority and serve the Zcash community as a whole.

The proposal is intended to deliver:

- **Continuity** - three of five seats remain community-elected.
- **Expert grant-making** - the ZCG Committee continues to decide ZCG grants; this ZIP does not turn those decisions into coinholder votes.
- **Two electorates** - neither the community electorate nor coinholders choose all five members.
- **Limited coinholder power** - two coinholder-elected members cannot form a Committee majority on their own.
- **Regular participation** - at least one seat is assigned to each electorate in every regular two-seat and three-seat election.

ZIP 1015 [^zip-1015] defines ZCG as a five-seat committee selected by ZCAP or a successor process, with staggered one-year terms. This ZIP updates that committee-selection provision and clarifies its application to the ZCG funding stream under ZIP 1016. The remaining ZCG provisions of ZIP 1015 - the funding stream and its constraints, member compensation, the Discretionary Budget, FPF's administration of the program, the conflict-of-interest recusal requirement, and the Committee's grant-making discretion and internal voting - are unaffected.

ZIP 1016 gives ZCG and coinholders separate grant-funding roles. This ZIP does not change those funding allocations or require coinholders to vote on individual ZCG grants.

# Privacy Implications

This ZIP changes committee-selection governance rather than Zcash transaction semantics. It does not require ZCG candidates or ZCAP participants to reveal additional transaction data.

A coinholder election needs a way to prove or measure eligible ZEC voting power. This ZIP relies on the measurement used by the recognized coinholder voting process rather than introducing one of its own. It does not require a count of identifiable human coinholders, public wallet identities, public balances, or use of a particular brand of wallet application.

The readiness assessment described in the Specification creates some tension between two goals: evidence that coinholder participation is broad, and non-disclosure of who participated. Where a privacy-preserving measure of broad participation is available, it can be used in the readiness assessment. Any process later recognized for filling coinholder-designated seats should preserve or improve the privacy properties of the process it replaces, rather than requiring identity disclosure only to satisfy this ZIP.

The Specification requires publication of candidacy choices, seat preferences, the randomness source used for equal placement, the result-resolution procedure, and limited relationships between candidates and election administrators that are relevant to election independence. It also requires publication of the operators and identifiers of any distributed election authority or validator set used by the coinholder process. These disclosures concern candidates, administrators, authorities, and procedure rather than voters, and do not require disclosure of how any voter voted or what any voter holds.

# Requirements

- The ZCG Committee remains five seats, with three filled through the community election and two through the coinholder election.
- All five members have identical authority and duties after taking office, whichever electorate elected them. Regular seat terms remain one year; a member filling a vacancy serves only the remainder of that seat's existing term.
- Staggered one-year seat terms are preserved, no sitting member's term is shortened, and at least one seat is assigned to each electorate in every regular election.
- Both electorates can support the same candidate, and contested results are resolved by rules fixed in advance rather than by a choice made after the result is known.
- The coinholder election decides only who occupies two seats, and becomes usable for that purpose only through the ZIP process.
- The hybrid process does not operate until the coinholder mechanism has demonstrated reliability in production and credible evidence of broad participation, using evidence the recognized process can produce without identifying voters or exposing individual voting weight.
- Each hybrid election has a separate operational-readiness checkpoint at least 30 days before voting begins, covering the intended production election manifest, an independent review of relevant protocol design and implementation, the availability and testing of at least one supported voting client, material trust assumptions, and the governance and expected composition of any distributed election authority on which the coinholder process relies. Round-specific values are published as they are fixed by round creation or its ceremony.
- The two ballots are ordinarily certified together as one hybrid election. A provisional tally may become public before certification, but it is not the final election result. A failure affecting one ballot does not invalidate a completed valid ballot from the other electorate. If one ballot has not produced a valid result by the certification deadline, the other ballot is resolved and certified on its own and the unfilled seats become vacancies under this ZIP.
- The ZCG administrator recognizes the candidates certified under this ZIP as the members occupying the seats concerned, without a further ratification step and without appointing members instead, and makes any change its own binding instruments require in order to give effect to this ZIP.

# Non-requirements

The following are outside the scope of this proposal:

- This ZIP does not change the size of the ZCG Committee. The seven-seat, four-community / three-coinholder variant discussed in the original forum thread [^forum-thread] should be considered separately (see Rationale).
- This ZIP does not change ZCG's funding allocation, member compensation, the Discretionary Budget, or FPF's administration of the ZCG program, which remain in ZIP 1015 [^zip-1015]. Nor does it change the 8% ZCG funding stream or the 12% Coinholder-Controlled Fund stream established by ZIP 1016 [^zip-1016].
- This ZIP does not change how the ZCG Committee evaluates or votes on grants, its grant-making discretion, or its conflict-of-interest recusal requirement. It deliberately does not intend ZCG grants to be approved by coinholder vote, and does not provide for it.
- This ZIP does not change eligibility to vote in ZCG Committee elections through ZCAP, or eligibility to participate in ZCAP's advisory polls. Whether current ZCG grant recipients should be eligible to participate in those elections is a separate governance question [^zcap-electorate].
- This ZIP does not change one-year seat terms, the staggered election structure, ZCAP's existence or membership criteria, or the association limits applicable under ZIP 1015. Who may hold a seat is addressed separately by the draft ZIP "ZCG Committee Organizational Independence and Conflicts of Interest" [^draft-organizational-independence]; this ZIP governs how seats are filled, and the two are intended to operate together in either order of adoption.
- This ZIP does not assign different authority to members based on how they were elected, create community and coinholder caucuses, or require members elected the same way to vote together.
- This ZIP does not hard-code a particular wallet, voting application, election administrator, software implementation, voting-authority roster, or decentralisation formula.
- This ZIP does not require disclosure of individual voting weight or require the recognized coinholder process to implement a new holder-linking, concentration-statistics, or ballot-weight-distribution protocol.
- This ZIP does not replace rough consensus, community polling, or the ZIP process with coinholder voting, and does not change Zcash consensus rules. This limit is specified normatively in "Scope and limits of electoral authority".

# Specification

## Amendment to ZIP 1015 and application under ZIP 1016

In ZIP 1015's [^zip-1015] "Terminology" section, replace the definition of "Zcash Community Grants" with:

> "Zcash Community Grants", also called "ZCG", refers to the committee selected as provided in the "Zcash Community Grants (ZCG)" section below, to decide on the funding of grants intended to fund the Zcash ecosystem.

In "Zcash Community Grants (ZCG)", replace point 5 with:

> ZCG awards are subject to approval by a five-seat ZCG Committee. Three seats SHALL be selected by the ZF's Community Advisory Panel or a successor process (e.g. as established by FPF), and two seats SHALL be selected through the recognized ZEC coinholder election, in each case as specified in the ZIP "Hybrid Election of the Zcash Community Grants Committee" and subject to its activation and transition rules. Elections SHALL be staggered to ensure continuity within the Committee.

Where this ZIP is referred to by title in the replacement for point 5, its assigned ZIP number SHALL be substituted once assigned, and a corresponding entry SHALL be added to ZIP 1015's References section. Both amendments take effect as provided in "Activation and readiness" and "Transition" below.

No amendment to ZIP 1015's Restricted Fund provision is required. That provision requires FPF to be contractually required to recognize the ZCG slice of the Dev Fund as a Restricted Fund donation under the constraints stated in the ZCG section, of which point 5 as replaced is one, and the obligations in that section remain subject to ZIP 1015's enforcement provision. What the ZCG administrator must do to give effect to this ZIP is stated in "Implementation by the ZCG administrator" below.

ZIP 1016's [^zip-1016] reference to "all of the same rules currently specified in ZIP 1015" SHALL, for the ZCG funding stream it establishes, be read as including the changes made by this ZIP. The changes made by this ZIP apply to the ZCG Committee only, and SHALL NOT apply to the Key-Holder Organizations' administration of the Coinholder-Controlled Fund under ZIP 1016.

The provisions of ZIP 1015 under which the amount allocated to the Discretionary Budget, and the compensation rate and hours for ZCG Committee members, are determined by ZCAP or a successor process SHALL remain unchanged. Selection of coinholder-designated seats under this ZIP SHALL NOT be read as replacing or qualifying those functions.

The remaining ZCG provisions of ZIP 1015 are unchanged, including the ZCG funding stream and its other constraints, FPF's administration of the ZCG program, the conflict-of-interest recusal requirement, the association limits, and the Committee's grant-making discretion and internal voting.

## Committee composition

The ZCG Committee SHALL remain a five-seat committee.

Three seats SHALL be community-designated seats and two SHALL be coinholder-designated seats.

A community-designated seat is ordinarily filled through the community election, and a coinholder-designated seat through the coinholder election. Designation is a property of the seat and persists through vacancy and replacement.

The source of a member's election SHALL NOT affect that member's authority after taking office. All five members SHALL have equal voting rights and the same duties, compensation arrangements, conflict-of-interest obligations, and other requirements applicable to ZCG Committee members. Regular seat terms remain one year. A member who fills a vacancy serves only the remainder of that seat's existing term, as specified under "Vacancies".

A member does not become a representative of the electorate that selected them. Once elected, all ZCG Committee members serve the Zcash community as a whole.

This ZIP does not set the ZCG Committee's internal threshold for approving grants, and does not specify whether that threshold is counted against the five seats or against the members then sitting. Those remain matters for the Committee. A prolonged vacancy changes the proportion of the Committee that any group of members represents, and "Vacancies" below fills a seat as soon as it can be filled: from a certified ordering where one applies, and otherwise at the next election at which the affected electorate votes.

## Scope and limits of electoral authority

The coinholder election SHALL determine only which candidates occupy the two coinholder-designated ZCG Committee seats.

Neither electorate's result is conditional on approval by the other. ZCAP, the community electorate, and the community-election mechanism SHALL NOT veto, delay, annul, or decline to recognize a coinholder election or its result. The coinholder electorate and the recognized coinholder process SHALL NOT veto, delay, annul, or decline to recognize the community election or its result.

The following are not vetoes for the purposes of this section:

- the joint readiness statement required by "Activation and readiness", which gates activation of the hybrid process as a whole rather than either electorate's result;
- the operational-readiness notice required by "Operational readiness for each hybrid election", and any postponement arising from it;
- the synchronisation of certification under "Combined certification and failed ballots", which is bounded by the deadline in that section; and
- the replacement of a provisional winner under "Result resolution", including the rule that a coinholder-election winner is replaced where provisional winners from different elections conflict.

A vote conducted by a process that is not the recognized coinholder process SHALL have no effect under this ZIP, whatever it is called and whoever conducts it.

A coinholder election held under this ZIP SHALL NOT determine the status of any ZIP, the content of any network upgrade, or the existence of rough consensus on any other question. Nothing in this ZIP changes the ZIP process or the process by which rough consensus is assessed for other Zcash governance or protocol decisions.

Amendment of this ZIP, including any change to the three/two seat allocation, SHALL proceed through the ZIP process. A coinholder vote or election has no independent authority to amend, suspend, or override this ZIP.

## Community and coinholder successor processes

For as long as ZCAP remains the process used to select community-elected ZCG Committee seats, references to the community electorate in this ZIP mean ZCAP.

If ZCAP is replaced, for the purpose of selecting ZCG Committee members, by a successor community-selection process recognized under the ZCG Committee-selection provision of ZIP 1015 [^zip-1015], that successor SHALL assume the community-election role defined by this ZIP without changing the number of community-designated seats.

Coinholder-designated seats SHALL be filled using the recognized coinholder process. A coinholder voting process is recognized for the purposes of this ZIP only if its recognition has been established through the ZIP process; description of a process as production-ready, recognized, or equivalent by the people who operate it SHALL NOT by itself establish recognition. Recognition identifies both the coinholder voting process and the organization or organizations accountable for operating it and publishing its results. An election conducted by any other party SHALL have no effect under this ZIP, even if conducted using the same software, chain, or eligibility rules. Whether a process that has since been altered remains the recognized process is in the first instance a question for the ZIP that recognized it. Where that ZIP does not answer it and the question is genuinely unclear, the process SHALL be treated as not recognized until the ZIP process resolves the matter.

This ZIP places no obligation on any party to seek recognition of a coinholder process. If none is sought, or one is sought unsuccessfully, no further step is required of anyone: before the hybrid process is first activated the rule in "Transition" governs, and afterwards the rule in "Continuity of the recognized process" governs.

Changing the committee size, the three/two seat allocation, or equal member authority requires a separate governance change. Neither the community-selection process nor the recognized coinholder process may change those rules on its own.

## Staggered elections

The existing staggered election schedule SHALL be retained.

- At an election in which two seats expire, one SHALL be a community-designated seat and one a coinholder-designated seat.
- At an election in which three seats expire, two SHALL be community-designated seats and one a coinholder-designated seat.

After transition, these rules keep the ZCG Committee at three community-elected members and two coinholder-elected members, and assign at least one seat to each electorate in every regular election.

## Candidate nominations and dual candidacy

The existing eligibility and nomination requirements for ZCG Committee candidates SHALL continue to apply unless changed through a separate governance process, as SHALL the existing process by which nominations are invited, received, and published.

Both elections in a cycle SHALL draw on a single set of nominated candidates, produced by that one nomination process. A separate nomination process SHALL NOT be operated for the coinholder election.

Each nominated candidate SHALL state, before voting begins, whether they stand in the community election only, the coinholder election only, or both. That choice SHALL be published before voting begins.

A candidate standing in both elections SHALL also state, before voting begins, their seat preference: which seat they will accept if elected through both processes. Seat preferences SHALL be published before voting begins.

If one or more but fewer eligible candidates stand in an election than there are seats to be filled by that election, the election SHALL nevertheless proceed for the candidates who stand in it. A candidate SHALL NOT be deemed elected solely because the number of candidates does not exceed the number of seats. The applicable election method, including any applicable quorum or minimum-participation requirement, SHALL continue to apply.

If no eligible candidate stands in an election, that election need not be balloted and SHALL be treated as having produced a valid result with no winners for the purposes of combined certification.

If an election produces fewer winners than the number of seats at stake because no eligible candidate stands, too few eligible candidates stand, or a candidate fails a requirement necessary to be elected, each remaining seat SHALL be treated as a vacancy under "Vacancies", retaining its designation.

Separate disclosure requirements governing whether a candidate is eligible to take a seat may apply under another ZIP, and are not restated here.

## Community ballot

Community-designated seats SHALL be filled using the then-current community-election mechanism.

That mechanism SHALL publish, before voting begins, its method of election and the method by which it will derive a deterministic ordering of unelected eligible candidates for use by the result-resolution and vacancy rules below. After the result is determined, the resulting ordering SHALL be published with the result. This ZIP does not prescribe the method.

## Coinholder ballot

Coinholder-designated seats SHALL be filled using the recognized coinholder process.

Eligible voting power SHALL be determined by the rules of the recognized coinholder process.

The recognized coinholder process SHALL publish, before voting begins, a method of election capable of filling the number of coinholder-designated seats at stake in that cycle, together with the method by which it will derive a deterministic ordering of unelected eligible candidates for use by the result-resolution and vacancy rules below. After the result is determined, the resulting ordering SHALL be published with the result. This ZIP does not prescribe that method.

The election SHALL satisfy any minimum participation or quorum requirement applicable to the recognized coinholder process, unless a separate threshold for ZCG Committee elections has been adopted through the appropriate governance process.

The recognized coinholder process SHALL state the basis on which participation is measured against that requirement, including whether the voting power counted as participating comprises all voting power cast or only voting power cast in support. It SHALL also state the unit in which voting power is represented and any quantization, rounding, minimum effective voting weight, or wallet-side selection rule that can materially reduce the voting power represented in the tally relative to the eligible balance from which it is derived. The readiness statement and the operational-readiness notice SHALL state the rules then in use.

For the initially scheduled ballots where both electorates are balloted in the same cycle, the scheduled close of the coinholder voting period SHALL NOT precede the scheduled close of the community voting period, and the community voting period SHALL NOT be extended beyond the close of the coinholder voting period. This timing rule does not prevent a rerun required under "Combined certification and failed ballots" from occurring after the other electorate's voting period has closed.

## Operational readiness for each hybrid election

The 60-day readiness statement determines whether the hybrid process may be used. It does not by itself establish that the particular production election configuration for an election is ready.

No later than 30 days before voting begins, the election administrators SHALL publish an operational-readiness notice for that election. The notice SHALL:

- publish the intended production election manifest, identifying the material software, configuration, services, supported protocol versions, and trust parameters intended to be used, with a version, release, commit, digest, public key, configuration identifier, or other stable identifier where one is available;
- publish an independent security review applicable to the relevant protocol design and implementation represented by that manifest, redacted only so far as necessary to avoid disclosing an unremedied vulnerability, and state that no unresolved finding prevents the election from being conducted safely under the disclosed trust assumptions;
- identify at least one wallet or other voting client announced as supported for that election, including the supported version or build and its normal distribution channel; state that each announced version is publicly obtainable through that channel and has been integrated and tested for the election; state how many supported clients are independently maintained, whether they depend on shared core voting libraries or on client-specific modifications of them, and how each obtains the election's trust configuration; where only one is supported, state why proceeding on that basis is appropriate; and disclose any material unresolved concern about election readiness raised by a maintainer of a supported client;
- state the block height at which eligibility and voting power are intended to be determined, the rule that will determine whether that height is retained or reset if the coinholder ballot is postponed or rerun, the scheduled voting windows for both ballots, and the rule that will be used to determine whether an availability failure has materially reduced an electorate's opportunity to participate;
- state the unit, participation basis, and voting-power rules required by the participation section above;
- identify each member and operator of the eligible or intended distributed election authority or validator set whose participation can materially affect the validity, availability, tallying, decryption, or verification of the coinholder election, together with its public key or validator identifier where available;
- state the rule expected to determine the threshold for each material election function, including the number of authority identities whose cooperation would be sufficient to complete or control that function and, where different, the number whose non-participation or failure could prevent it; disclose any material common ownership, common management, shared operational control, or common key custody among the eligible or intended authorities; state, on the basis of those disclosures and the expected threshold rule, the minimum number of separately controlled operators whose cooperation could satisfy any threshold capable of materially affecting the election; and state the minimum conditions, including any minimum authority size, threshold, and number of separately controlled operators, below which the coinholder ballot will not proceed;
- identify the publicly documented procedure governing admission, removal, suspension, and replacement of members of that authority, including the party or parties authorized to make those decisions, the criteria under which they may be made, and any coordinator, funding, staking, credential-distribution, or similar power that can materially affect admission to the authority set;
- state any material trust assumptions not otherwise disclosed under this section, including applicable consensus or liveness assumptions, coordinator or administrator powers that can materially affect the election, and dependence on historical data or services needed to establish eligibility, cast ballots, tally, or verify the result; and
- disclose, for each election administrator, any candidate standing in that cycle who is employed by or holds office in it, or who has a pending grant from, or has received a grant or other payment administered by, it in the preceding 12 months.

When the coinholder round is created, the administrators SHALL promptly publish the material round-specific values then fixed, and SHALL supplement that publication as any ceremony-derived value becomes fixed. This SHALL include, where applicable, the actual round identifier, snapshot height and round-bound roots, voting close time, actual election-authority or ceremony membership, election-authority public key, final threshold, and any other round-bound value whose alteration could materially affect eligibility, ballot validity, tallying, availability, or verification. Once the actual authority set and threshold are fixed, the supplement SHALL also update the stated minimum number of separately controlled operators whose cooperation could satisfy any material threshold.

Where the recognized coinholder process uses a distributed election authority or validator set whose participation can materially affect the validity, availability, tallying, decryption, or verification of an election, the process SHALL have a publicly documented procedure for admission, removal, suspension, and replacement of its members. That procedure SHALL identify the party or parties authorized to make those decisions and the criteria governing them.

The number of validator identities SHALL NOT by itself be presented as the number of independently controlled voting authorities. Where multiple authority identities are subject to common ownership, common management, shared operational control, or common key custody, that relationship SHALL be disclosed so that an external observer can assess the institutional threshold as well as the cryptographic, safety, availability, and consensus assumptions.

A change is material for the purposes of this ZIP if it could reasonably affect eligibility, voting power, privacy, the construction, submission or tallying of ballots, availability, verification, or a trust assumption stated in the production election manifest. A change resulting solely from the operation of a rule disclosed in the operational-readiness notice is not material where the resulting configuration remains within the bounds and minimum conditions stated in that notice.

The administrators SHALL NOT treat the coinholder ballot as operationally ready under this ZIP if the actual round-specific values fall outside those stated bounds or minimum conditions. A material change to the production election manifest after publication of the operational-readiness notice SHALL be published and SHALL trigger an updated operational-readiness assessment. After the election, the administrators SHALL publish sufficient information for an external observer to verify which announced authorities participated in each threshold election function and that the applicable threshold was satisfied.

A review published for an earlier election satisfies the independent-review requirement to the extent its conclusions remain applicable to the protocol design and implementation represented by the current production election manifest. Review of protocol design need not be repeated unless the relevant design has changed materially. A material implementation, configuration, or deployment change requires further independent review only so far as necessary to address conclusions that the change could invalidate.

The independent security review SHALL cover the relevant protocol design and the implementation components whose failure or compromise could materially affect voter eligibility, voting power, privacy, ballot integrity, availability, tallying, or verification of the election result. This requirement does not by itself require an independent security review of unrelated functionality in a supported wallet, voting client, service, or underlying platform.

A review is independent for the purposes of this section only if the reviewer has no material financial or employment relationship with the election administrators, the authors of the reviewed software, or any announced supported voting client, other than payment for conducting the independent review itself.

The production election manifest identified in the notice SHALL be treated as frozen for the election except as expressly allowed by this section. A change after the notice MAY be made where necessary to remedy a security, integrity, compatibility, or availability problem, but a material change SHALL trigger a new operational-readiness assessment. A material change that could invalidate conclusions of the independent security review SHALL undergo further independent security review sufficient to address the affected conclusions. A material change affecting an announced supported voting client SHALL be re-tested before the updated operational-readiness notice is published.

The administrators SHALL publish any material change and an updated operational-readiness notice. If the changed configuration cannot be reviewed and tested sufficiently for the administrators to publish that notice before voting begins, the coinholder election SHALL NOT begin as scheduled and SHALL be postponed until the applicable operational-readiness requirements have been satisfied.

If no operational-readiness notice has been published for an election by the 30-day deadline, the coinholder ballot SHALL NOT begin as scheduled. Where a postponement under this section leaves that ballot without a valid result by the certification deadline in "Combined certification and failed ballots" below, that section applies and the ballot is treated as producing no winners. Nothing in this section permits a ballot to remain pending indefinitely.

This ZIP does not require use of a particular auditor, wallet, voting application, or software vendor. A voting client is "supported" for this section only if the election administrators have announced that client as supported for that election.

## Result resolution

Each election first produces provisional winners under its own rules. The election administrators SHALL establish a deterministic ordering of those winners and of the unelected eligible candidates within each election, using the method published before voting begins. Where candidates are equally placed, the applicable election's own tie-breaking rules SHALL be used. Where those rules do not establish a unique ordering, the ordering SHALL be determined by lot using a publicly verifiable source of randomness announced before voting begins.

For the purposes of resolving conflicts among provisional winners, community-election candidates take priority over coinholder-election candidates, and candidates within the same election take priority in the order established by that election. No comparison of votes or voting power across the two ballots is required or permitted.

A candidate who fails an applicable eligibility requirement, or who is replaced because of an applicable association limit, is excluded from further consideration in the affected election during resolution of that cycle. A failure of eligibility applicable to both elections excludes the candidate from both. Replacement solely to give effect to a published seat preference is temporary and does not by itself exclude a candidate from either election.

The following steps SHALL be applied in order:

1. **Continuing members.** A provisional winner who cannot be seated consistently with the association limits applicable under ZIP 1015 [^zip-1015], assessed individually together with the continuing members, SHALL be replaced. Where more than one provisional winner must be replaced under this step, the first in the priority order above SHALL be replaced first. A continuing member's term SHALL NOT be shortened to resolve a conflict. Any provision of the applicable association rules permitting an existing breach to continue without preventing an unrelated eligible candidate from taking a seat SHALL be applied.
2. **Duplicate winners.** A candidate provisionally elected in both elections SHALL provisionally retain the seat identified in their published seat preference and be temporarily replaced in the other election. Where more than one candidate is provisionally elected in both elections, duplicates SHALL be resolved in the order in which those candidates are placed in the community election. This step is repeated until each provisional winner is a distinct person.
3. **Remaining association-limit conflicts.** Starting with the continuing members, the distinct provisional winners SHALL be considered individually in the priority order above. Each provisional winner SHALL be included if their inclusion is consistent with all applicable association limits, including any provision permitting an existing breach to continue. The first provisional winner whose inclusion would create a breach, or impermissibly increase an existing breach, SHALL be replaced. This applies equally to a limit on association with a single organization and to a limit on the number of members associated with a defined class of organizations.

A replacement SHALL be drawn from the ordering of the same election, taking the next eligible candidate who is not already a provisional winner in that election and has not been excluded from it. The steps SHALL be reapplied from the beginning whenever a winner changes. A candidate temporarily replaced solely to give effect to their own preference is passed over in that election while they retain the preferred provisional seat. Whenever a provisional winner is excluded for eligibility or association-limit reasons, the procedure SHALL be recalculated from the original election orderings, retaining those exclusions but reconsidering temporary replacements made solely to give effect to seat preferences.

Where the eligible candidates in an election are exhausted, any unfilled seat SHALL retain its designation and SHALL be treated as a vacancy under the section below. It SHALL NOT be reallocated to the other electorate.

The result SHALL be certified only once the procedure produces no further replacements. The election administrators SHALL publish the steps applied, including the reason for each replacement. Because the order is fixed by this ZIP, publication records what happened rather than determining it.

## Combined certification and failed ballots

The community election and the coinholder election are separate ballots, but together they form one hybrid election for certification purposes. A tally, provisional result, or provisional winner exposed by either election process before combined certification MAY be public, but it SHALL be identified as provisional and SHALL NOT be certified or represented as the final occupant of a seat until the combined result-resolution rules have been applied. Where both ballots produce valid results by the certification deadline, final winners SHALL be published and certified only after those rules have been applied. Where one ballot has not produced a valid result by the deadline, the deadline rule below applies.

A temporary outage, client malfunction, or software defect SHALL NOT by itself invalidate ballots already validly cast. Whether an availability failure materially reduces an electorate's opportunity to participate SHALL be determined by the rule stated in the operational-readiness notice.

Where a failure can be remedied without changing the round-bound context on which accepted ballots depend, and without calling the validity of those ballots into question, the administrators MAY preserve those ballots while the failure is remedied and the affected components are tested. If the recognized process can restore a fair opportunity to participate within the same round without invalidating accepted ballots or changing a round-bound value, it MAY do so.

Where an availability failure has materially reduced the opportunity to participate and the recognized process cannot restore a fair opportunity within the same round without invalidating accepted ballots or changing a round-bound value, the affected ballot SHALL be rerun in a new round after the failure has been remedied and the applicable operational-readiness requirements have again been satisfied. Ballots from the superseded round SHALL NOT be carried into the new round.

If the eligibility snapshot height for the coinholder ballot is reset after any coinholder ballots have been cast, the coinholder ballot SHALL be rerun in a new round using the reset snapshot after the applicable operational-readiness requirements have again been satisfied. Ballots, delegation proofs, or other round-bound voting artefacts from the superseded round SHALL NOT be treated as ballots in the new round.

If the election administrators cannot establish with sufficient confidence the validity of voter eligibility, voting power, ballots already cast, or the resulting tally, the affected ballot SHALL NOT be certified. That ballot SHALL be rerun in a new round after the failure has been remedied and the applicable operational-readiness requirements have again been satisfied.

Where the other ballot has completed validly, its ballots and result SHALL be preserved unchanged while the affected ballot is repaired or rerun. The unaffected ballot SHALL NOT be rerun solely because the other ballot failed, whether or not its provisional tally or result has already become public.

No winners from the hybrid election SHALL be certified until a valid pair of ballot results exists, or until the certification deadline below has passed. The administrators SHALL publish the reason for any material failure, invalidation, or rerun and the timetable for completing the election.

If a ballot has not produced a valid result by the certification deadline, it SHALL be treated as producing no winners. The certification deadline is the later of the expiry of the terms the election was to fill and 30 days after the originally scheduled close of the later-closing ballot in that cycle, or, where only one ballot is scheduled, 30 days after its originally scheduled close. The election administrators SHALL publish that date before voting begins. Neither a postponement, an extension, nor a rerun restarts that period. The result-resolution rules SHALL then be applied to the other ballot alone and its winners published and certified. Each seat at stake in the ballot treated as producing no winners SHALL be deemed vacant when the term it was to fill expires, and SHALL be filled under the Vacancies section below, retaining its designation.

## Vacancies

A vacancy retains the designation of the seat and SHALL be filled under this section.

A person who fills a vacancy SHALL serve only the remainder of that seat's existing term. A person already serving on the ZCG Committee SHALL NOT be eligible to fill a second seat.

Where an election fills seats of the same designation with different remaining terms, the seats SHALL be allocated to the elected candidates in the order established by that election, with the longest remaining term allocated first. Seats with identical remaining terms are equivalent for this purpose.

Where a certified ordering of unelected eligible candidates exists from the most recent election for that electorate, the seat SHALL be offered to those candidates in the order of that ordering, and SHALL be filled by the first who accepts and is eligible.

The preceding ordering procedure SHALL NOT be used for a vacancy created because a scheduled election produced fewer winners than the number of seats at stake, was treated as producing no winners, or could not be held. Such a vacancy SHALL NOT be filled from an ordering produced by an earlier election, nor by offering the seat to a candidate who failed to be elected in the election that created the vacancy. It SHALL be contested at the next election at which that electorate votes.

Where more than one ordinary vacancy is to be filled under the preceding ordering procedure, the vacancies SHALL be filled in the order in which they arose. Where vacancies arose simultaneously, community-designated seats SHALL be filled before coinholder-designated seats, and seats of the same designation SHALL be filled in descending order of their remaining terms. Eligibility SHALL be assessed against the ZCG Committee as constituted following each preceding replacement, and an earlier vacancy SHALL be resolved, including by exhausting its ordering, before the next seat is offered.

An offer SHALL state a period of not less than 14 days within which it must be accepted. A candidate who does not accept within that period SHALL be treated as declining, and the seat SHALL be offered to the next candidate in the ordering.

Eligibility, including the association limits, SHALL be assessed as at acceptance rather than as at the election from which the ordering is taken.

When the seat is filled, the number of offers made SHALL be published with the outcome.

If that ordering is exhausted without acceptance, or no such ordering exists, the seat SHALL be contested at the next election at which that electorate votes, for the remainder of its term, in addition to the seats then expiring.

A candidate who withdraws, or who fails an applicable eligibility requirement, before the result is certified SHALL be removed from the election concerned, and result resolution SHALL be applied again to the remaining eligible candidates. A candidate who has withdrawn entirely is not eligible in either election; where the failure of eligibility affects only one election, it applies only to that election.

A candidate who withdraws after certification but before taking office, who refuses the seat, or who fails to satisfy a condition that must be met before taking a seat, SHALL be treated as creating a vacancy in the certified seat, to be filled under this section without reopening the combined result. The resolution rules above SHALL NOT be re-run in consequence of such a withdrawal.

The ZCG Committee SHALL NOT select the occupant of a vacant seat.

A temporary vacancy procedure MUST NOT permanently change the three-community / two-coinholder allocation without a separate governance change.

## Implementation by the ZCG administrator

The ZCG administrator SHALL recognize the candidates certified under this ZIP, and any person who accepts a vacant seat under "Vacancies", as the members occupying the seats and terms concerned, subject to the eligibility requirements applicable to ZCG Committee members and to applicable law. No further ratification by either electorate, by the ZCG Committee, or by the ZCG administrator SHALL be required.

The ZCG administrator SHALL NOT fill a ZCG Committee seat by appointment, and SHALL NOT substitute a discretionary selection for an election or vacancy procedure under this ZIP.

Where the ZCG administrator implements its obligations under the ZCG provisions of ZIP 1015 [^zip-1015] through restricted-fund agreements or other binding instruments, it SHALL make the arrangements necessary for those instruments to give effect to this ZIP. Adoption, numbering, or publication of this ZIP does not by itself amend such an instrument or the administrator's constitutional documents, and this ZIP does not itself confer standing on any person to enforce them.

The ZCG administrator SHOULD publish confirmation that those arrangements are in place and their effect on ZCG Committee selection, withholding privileged advice and confidential information. Where they are not in place, it SHOULD publish what remains outstanding. Whether that confirmation has been given is one of the conditions of the readiness statement required by "Activation and readiness".

After activation, a certified result SHALL NOT be set aside, and a seat SHALL NOT be left unfilled, on the ground that such an instrument has not been amended. The obligations in the ZCG provisions of ZIP 1015, as amended by this ZIP, remain subject to the enforcement provision of that ZIP [^zip-1015].

## Activation and readiness

Publication, numbering, or a change in this ZIP's status SHALL NOT by itself activate the hybrid election process.

Before the first hybrid election, the election administrators SHALL publish a readiness statement no later than 60 days before that election.

The readiness statement SHALL identify the election administrators by name for that election cycle.

The readiness statement SHALL state, for each of the following, whether it is satisfied:

- at least two consecutive production rounds of the recognized coinholder process have been completed without a material security or integrity failure, and any earlier such failure has been resolved. A round conducted before recognition was established counts, provided it was conducted by the process that was subsequently recognized;
- at least one of those rounds was a binding round, in which the outcome of the coinholder vote determined a result rather than serving as advice to another decision-maker (i.e. not an advisory sentiment poll);
- participation in those rounds satisfied the applicable quorum or minimum participation rule;
- the participation evidence described below has been reported for each of those rounds;
- the qualifying binding round or rounds provide, in the administrators' judgement and having regard to that evidence, credible evidence of participation broad enough for the recognized coinholder process to elect a member of the ZCG Committee;
- the recognized coinholder process is, in the administrators' judgement, sufficiently reliable, usable and secure for that purpose;
- the election administrators are able to operate a single nomination pool across both ballots, dual candidacies, published seat preferences, and the result-resolution rules above; and
- the ZCG administrator has confirmed that the arrangements described in "Implementation by the ZCG administrator" are in place, or that no such arrangement is required for this ZIP to be given effect. This condition is also satisfied where the election administrators have publicly requested that confirmation and 90 days have passed since the request without the ZCG administrator stating that such an arrangement is required and is not in place. A statement by the ZCG administrator that such an arrangement is required and is not in place prevents this condition from being satisfied, whenever it is made.

The readiness statement SHALL be published jointly by the election administrators. The hybrid process SHALL NOT be used for an election unless a joint readiness statement published by that deadline states that every one of those conditions is satisfied, and no election administrator has publicly disputed it before that deadline.

The 60-day readiness statement is an activation gate. Every hybrid election, including the first, is also subject to the 30-day operational-readiness requirements in "Operational readiness for each hybrid election". Satisfaction of the 60-day gate does not waive the later security-review, election-manifest, client-readiness, or failed-ballot requirements.

The original forum proposal looked for coinholder participation broad enough to be comparable to ZCAP, measured against binding coinholder grants voting rather than advisory polling [^forum-modest-proposal]. This ZIP preserves that requirement in a form that does not pretend a private stake-weighted process can reliably count unique human voters.

Advisory polls are useful for testing voting software and measuring sentiment, but participants know that the result does not itself determine an outcome. A binding vote creates different incentives: participation has a direct consequence, large holders have more reason to exercise or concentrate their voting power, and anyone seeking to influence or disrupt the process has more reason to do so. A successful binding round therefore provides stronger evidence of how the process behaves when something is actually at stake.

Because elections under this ZIP would themselves be binding, at least one qualifying production round of coinholder voting MUST also have been binding.

For each qualifying round, the readiness statement SHALL report, to the extent the recognized coinholder process can produce the information without identifying voters or revealing individual voting weight:

- the aggregate voting power represented in the tally, the unit in which it is expressed, the basis on which participation is measured, and any quantization, rounding, minimum effective voting weight, or wallet-side selection rule that can materially reduce the voting power represented in the tally relative to the eligible balance from which it is derived;
- the available public counts of voting activity or protocol artefacts on which the administrators rely as evidence of participation breadth, with each count named according to the artefact actually counted and accompanied by an explanation of what it does and does not represent; and
- any additional privacy-preserving evidence of participation breadth or concentration that the recognized process can produce without identifying voters, exposing individual voting weight, or assuming that a protocol artefact corresponds to an independent person or economic holder.

The administrators SHALL consider the available evidence together when assessing whether participation was sufficiently broad. A large amount of voting power represented in the tally alone is not evidence of broad participation. Nor does a large count of transactions, delegations, vote commitments, shares, or other protocol artefacts prove that there were that many independent people or economic holders. Such counts SHALL NOT be described as voter counts unless the recognized process can establish that interpretation.

Where meaningful, the readiness statement SHOULD compare the available participation evidence with participation in recent community elections, while making clear that different electorates and voting systems may expose different units and counts.

This ZIP does not set a fixed artefact-count or concentration threshold and does not cap the voting power any participant may exercise. The purpose of the readiness test is to require a reasoned public judgement, based on evidence the recognized process can actually produce without weakening voter privacy, that binding coinholder voting has developed beyond merely being technically functional before it is used to elect ZCG Committee members.

For purposes of the two-consecutive-round requirement, a qualifying production round conducted before a later material change to the recognized process MAY continue to count only where the election administrators explain why the change does not invalidate what that round demonstrated about the reliability, usability, security, participation, or trust model relevant to a ZCG election. Where the change invalidates that evidence, the earlier round SHALL NOT count toward the two consecutive qualifying rounds and replacement production evidence SHALL be required.

## Transition

No sitting ZCG Committee member SHALL have their term shortened as a consequence of this ZIP.

The December 2026 ZCG Committee election SHALL proceed under the existing election process.

The earliest election to which this ZIP MAY apply is the June 2027 election.

At the first election to which this ZIP applies, the expiring seats SHALL be designated in accordance with "Staggered elections" above, whether that election is a two-seat or a three-seat election. At the following regular election, the remaining seats SHALL be designated in the same manner. The two regular cohorts after transition each include one coinholder-designated seat, producing three community-designated and two coinholder-designated seats overall. No sitting member's term is shortened to achieve that.

The 60-day activation-readiness deadline and the 30-day operational-readiness deadline in "Operational readiness for each hybrid election" above are both measured from the originally scheduled opening of the first ballot in the cycle, or, where only one ballot is to be held, from the originally scheduled opening of that ballot. The election administrators SHALL publish that reference date before voting begins.

If activation readiness has not been established by the 60-day deadline, the existing community-election process SHALL continue for that cycle, and hybrid activation SHALL wait for a later election.

## Continuity of the recognized process

This section applies only after the hybrid process has first been activated; before then, the rule in "Transition" above governs.

If no recognized coinholder process is available at the 60-day deadline for that election, measured from the reference date specified in "Transition" above, any coinholder-designated seat at stake in that cycle SHALL be treated as vacant on the expiry of the term it was to fill, retaining its designation. For the purposes of "Vacancies", this is a vacancy created because the scheduled election could not be held, and it SHALL be contested at the next election at which the coinholder electorate votes rather than filled from an earlier ordering.

## Review

After both a two-seat and a three-seat election have been conducted using the hybrid process, the election administrators SHOULD publish a short review covering participation in both electorates, the available privacy-preserving evidence of coinholder participation breadth, the operation and independence of any distributed election authority, the handling of any contested results, security or operational incidents, and whether the hybrid model improved or impaired ZCG's accountability, legitimacy and functioning.

The community SHOULD consider that experience before deciding the longer-term ZCG governance model associated with funding arrangements beyond the end of the ZIP 1016 funding streams at Zcash's third halving (estimated to be November 2028) [^zip-1016]. ZIP 1016 fixes the end of those streams by block height rather than by date, so the calendar date is an estimate.

## Open questions

These are unresolved while this ZIP is in Draft.

- **When does a post-activation change require full requalification?** Every hybrid election has a 30-day operational-readiness checkpoint, and a material change after that checkpoint triggers a new operational assessment. Review of protocol design and earlier production evidence may carry forward while their conclusions remain applicable. It remains unresolved whether a sufficiently material change to the recognized process, or a material security or integrity failure after activation, should require the full 60-day readiness assessment, including replacement production-round and participation evidence, before a later hybrid election.

- **Is a stale ordering an acceptable basis for filling an ordinary mid-term vacancy?** A mid-term vacancy is now filled from the certified ordering of unelected candidates from that electorate's most recent election, falling back to a contested seat at the next election if that ordering is exhausted. A vacancy created because a scheduled election itself produced too few winners, was treated as producing no winners, or could not be held does not use an earlier ordering. Neither ZIP 1014, ZIP 1015 nor ZIP 1016 specifies a vacancy procedure, and past practice has been inconsistent: a 2021 resignation was filled from the previous election's runners-up, while a 2022 resignation was filled by a fresh ZCAP election. It is unresolved whether an ordering up to six months old should be preferred to a fresh election for an ordinary mid-term vacancy, given that it may no longer reflect the electorate's view.

- **What minimum participation should a ZCG Committee election require?** The draft inherits whatever requirement the recognized coinholder process applies, unless a separate threshold is adopted through governance. That figure was set for a grants program, where failure means funds are not spent. Failure of an election instead leaves a seat empty, so the two cases may warrant different floors. It is unresolved whether a separate election threshold should be adopted, and at what level.

- **How much binding production evidence is enough for activation?** The draft requires two consecutive qualifying production rounds, with at least one binding, and leaves the judgement that participation is sufficiently broad to the election administrators using the privacy-compatible evidence the recognized process can actually produce. It is unresolved whether both qualifying rounds should have to be binding, or whether the ZIP should set any additional fixed participation or activity floor beyond satisfaction of the recognized process's applicable requirement.

- **How independently reproducible must readiness evidence be?** The readiness statement is joint between the election administrators, while the 30-day operational checkpoint separately requires an independent security review. No equivalent independence test applies to the production-round participation evidence, which on the coinholder side may be generated by an administrator that built or operates the process being certified. It remains unresolved how much of that evidence should be independently reproducible from public or independently obtainable data.

- **Who commissions and funds the independent security review?** The ZIP requires a published review applicable to the protocol design and implementation represented by the production election manifest, and carries earlier review forward where its conclusions remain applicable, so the cost falls on materially affected conclusions rather than automatically on every cycle. It does not say who pays. A funding obligation would be outside the scope of an election-mechanics ZIP and would be unenforceable against a party that simply did not pay, and if that party were ZCG it would place the body being elected in the assurance chain of its own election. It is unresolved who should commission and fund the review, and whether that arrangement is stable enough to rely on for a recurring election.

- **Should the ZIP itself prescribe a minimum independent voting-authority floor?** The operational-readiness notice now has to state minimum conditions, including any minimum authority size, threshold, and number of separately controlled operators below which the coinholder ballot will not proceed. It also requires the authority roster, threshold assumptions, material common-control relationships, admission and removal procedure, and post-election participation evidence. It remains unresolved whether those election-specific conditions are sufficient or whether the ZIP itself should impose a universal minimum number of independently controlled voting authorities.

- **Should the ZIP prescribe a minimum voting window or availability floor?** The operational-readiness notice states the scheduled voting windows and the rule for deciding whether an availability failure materially reduced the opportunity to participate. Because the recognized process may be unable to extend an already-created round, that precommitted rule can determine whether an outage forces a complete rerun. It remains unresolved whether publication of that rule is sufficient or whether this ZIP should prescribe a minimum initial voting period, a minimum availability standard, or both.

- **How should the approval threshold be counted while seats are vacant?** This ZIP keeps the Committee at five seats, does not set its internal approval threshold, which is the Committee's own practice rather than a rule of any ZIP, and does not say whether that threshold is counted against the five seats or against the members then sitting. That choice decides what a prolonged vacancy does. ZCG's practice has been to approve grants by three votes. Counted against the five seats, a Committee reduced to three members can approve nothing without unanimity, and a single recusal under ZIP 1015 or under a conflict-of-interest ZIP would leave it unable to decide at all. Counted against the members sitting, two of three suffice. Because a vacancy arising from an election that could not be held is not filled until the next election at which that electorate votes, either position can persist for a term. It is also the reduced Committee itself that would choose the reading, and the reading governs its own power. It is unresolved whether this ZIP should fix the denominator, set a minimum number of sitting members below which the affected seats must be contested sooner, or continue to leave both to the Committee.

- **Should the post-trial review be mandatory and time-bounded?** The draft currently says the election administrators SHOULD publish the review after both a two-seat and a three-seat hybrid election. It is unresolved whether publication should instead be required, and whether the ZIP should set a deadline after the second qualifying hybrid election.

# Rationale

## Defaults rather than duties

A requirement that depends on somebody choosing to act waits on that choice. A rule cannot update itself, so until somebody finds the time it stays as it was, however plainly it has stopped matching the facts. That is nobody's fault and it is not rare. It is the ordinary condition of volunteer governance, and a ZIP drafted without allowing for it will be correct in principle and dormant in practice.

An election ZIP cannot avoid duties altogether. Somebody has to open a poll, publish a manifest, and commission a review, and no default can conjure an election that nobody runs. What a ZIP can do is fix in advance what happens when a step does not happen, so that nothing waits indefinitely on an act that may never come.

This ZIP does that at each point where a step could fail. If activation readiness is not established by the 60-day deadline, the existing community-election process continues and activation waits for a later election. If no recognized coinholder process is available 60 days before an election, the coinholder-designated seat is treated as vacant when the term it was to fill expires and is contested at the next election at which that electorate votes. 
If no operational-readiness notice is published, the coinholder ballot does not begin. If a ballot has not produced a valid result by the certification deadline, it is treated as producing no winners, the other ballot is resolved alone, and the seats it was to fill become vacancies. If a vacancy cannot be filled from a certified ordering, it is contested at the next election rather than waiting for one to be arranged. 
An offer of a vacant seat that is not accepted within the stated period is treated as declined. And the result-resolution rules apply in a fixed order, so that publication records what happened rather than determining it.

Two features of that pattern are deliberate. In every failure case the default is either that the existing process continues or that the seat is decided at the next election, so no failure creates a gap that someone must fill by discretion, and neither the ZCG Committee nor the ZCG administrator may choose who occupies a seat. And where a judgement is required that cannot be reduced to a fact, such as whether coinholder participation has been broad enough, this ZIP states what follows from the absence of that judgement rather than compelling it to be made.

A prohibition has to be judged by what it prevents and what it costs the people who intend to comply with it. Where it is easily evaded, and its principal effect is to prevent an honest person from doing openly what a dishonest person can still do in private, disclosure may be the better rule. This ZIP uses disclosure in those cases and reserves prohibition for the conduct it is intended to prevent.

Enforcement periods in this ZIP run, wherever possible, from public facts rather than from an official act, so that administrative inaction cannot indefinitely postpone a consequence. Periods therefore run from scheduled dates and from facts observable from outside, rather than from an official act that could be deferred. Where a step depends on an act by a party this ZIP does not bind, the ZIP states what happens if that act does not come.

A scheduled round can slip for good reason, as the Q2 2026 coinholder grants vote did following the Orchard vulnerability [^fpf-postponement]. The question a rule has to answer is not whether that will happen, but what the position is while it has. For the same reason, silence by a party that is not bound by the ZIP process does not hold activation open indefinitely, while a statement by that party that it cannot implement this ZIP does prevent activation, as "Why the administrator's implementation is specified" below explains.

The cost is that a default is blunter than a decision. A rule that cannot weigh circumstances will sometimes leave a seat empty for a cycle where a little discretion would have filled it. This ZIP accepts that, because the alternative puts the composition of the Committee in the gift of whoever is willing to exercise the discretion.

## Why keep an expert grants committee?

ZCG evaluates proposed work for the public good of the Zcash ecosystem. ZIP 1012 [^zip-1012] argued that major funding decisions should draw on input from domain experts and pertinent stakeholders as far as feasible. ZIP 1015 [^zip-1015] gives the ZCG Committee discretion to weigh factors such as impact, ability, risk, team, and cost-effectiveness.

The current grant process also gives applicants feedback before a final decision. The Committee can identify outstanding questions or proposed improvements, and applicants can revise milestones, funding tranches, timeframes, and KPIs in response [^zcg-selection].

This ZIP keeps that committee model. It changes who elects ZCG Committee members, not who decides individual ZCG grants.

## Why use two electorates?

No electorate is a perfect proxy for Zcash as a whole. Coinholder voting can concentrate power among large holders, custodians, or coordinated blocs. A community electorate depends on continued participation, and its members are drawn from the same population as the ecosystem organizations, contributors and grant applicants whose work the Committee funds. Neither observation is a criticism of how either group has behaved. They are structural features that any single-electorate model carries.

ZIP 1012 likewise warned against relying on a single entity whose capture or failure could prevent effective use of development funds. An electorate is not the same as a funded entity, but the caution is useful here: one election process should not be the only route onto the ZCG Committee.

The argument set out in the original forum discussion is that governance draws legitimacy from several distinct sources - among them continuity, fairness, process, performance, and participation - and that a selection method resting on one electorate strengthens some of these at the expense of others [^forum-hybrid-legitimacy]. A Committee selected wholly by coinholders maximises the direct role of coinholders, but leaves the outcome open to the influence of the largest holders, which weakens the rest. A Committee selected wholly by a community panel rests on continuity and expertise, but offers coinholders no route at all. Drawing on both is intended to prevent the Committee's legitimacy from resting on a single claim.

Using both electorates means that no single electorate chooses every ZCG Committee member. It does not guarantee different opinions. Candidates may run in both elections, and both electorates may prefer the same people. The safeguard is a second route onto the Committee, not a requirement that the Committee split into permanent factions.


## Why make the coinholder seat election binding?

Coinholder polling on broader governance or protocol questions may be one source of evidence in a process that requires further interpretation and discussion. A seat election under this ZIP is different: the question is which candidate fills a specified seat, and the election rules determine that result directly. The binding effect is therefore narrow and mechanically defined.

## Why three community seats and two coinholder seats?

The community electorate provides continuity and includes people with direct knowledge of Zcash development, governance, grants and ecosystem activity. Keeping three of five seats community-elected preserves that and prevents the two coinholder-elected members from controlling the Committee.

Two coinholder seats give coinholders a meaningful role without control. Under ZCG's current practice of approving grants by three of five votes, two members cannot approve a grant alone but can reach three with one colleague; three community-elected members can approve one without coinholder support. Two is the smallest number with that property. One seat would leave coinholders needing two of four community-elected members, and would fit into only one of the two staggered cohorts, so no coinholder-designated seat would be at stake in the other regular election. Two places one coinholder-designated seat in each cohort, so each electorate has at least one seat at stake in every cycle. Five seats are retained because this ZIP changes the route onto the Committee, not its size; changing both at once would combine two separate questions.

This describes possible votes, not expected blocs. Members elected the same way are not required or expected to vote together. Note also that the three-of-five threshold is ZCG's own practice rather than a rule fixed by this ZIP or by ZIP 1015, and that a vacancy or a recusal changes the proportions; the seat allocation guarantees only that one electorate no longer chooses every member.

### Why not four community seats and three coinholder seats?

The original proposal also considered a seven-member Committee with a 4/3 split. This ZIP keeps five seats because changing the route onto the Committee does not require changing its size, and the two questions are better decided separately.

Expansion from five to seven was proposed in November 2025 and argued against by members of the Committee then serving, including Jason McGee (`aquietinvestor`), a long-serving ZOMG/ZCG member [^mcgee-committee-size]. The objections were that additional voting members would increase coordination costs, slow decisions and dilute responsibility; that FPF already carries much of the operational load; and that a limited pool of strong candidates is better addressed by improving the candidate pool than by creating additional seats.

That candidate-pool concern also matters to this ZIP even though it adds no seats. The hybrid model does not require the pool to be divided: both ballots draw on a single nomination process, candidates may stand in both, and standing in one does not exclude a candidate from the other.

A seven-seat Committee would reduce the proportion replaced in a single election, but the existing 3/2 stagger has itself been defended on continuity grounds. GGuy, a long-serving ZCG member, argued in 2022 that changing too many members at once creates continuity risk and supported alternating three-seat and two-seat elections [^gguy-stagger]. This ZIP leaves that structure unchanged: the same seats are contested, terms are unchanged, and incumbents may stand again.

What changes is only who selects those seats. In a three-seat cycle, the community electorate now chooses two and coinholders one, while a community-elected majority remains. If 60% turnover is considered too high, that is a separate question about committee size or staggering.

## Why ZCAP continues to set compensation for all five seats

ZIP 1015 [^zip-1015] assigns to ZCAP or a successor process both the determination of the Discretionary Budget and the compensation rate and hours for ZCG Committee members, and this ZIP leaves both where they are. Under the existing arrangement the body setting those terms also elects every member, and does so while itself uncompensated. This ZIP preserves the second of those properties and gives up part of the first: ZCAP would set the rate and hours applying to five members while electing three of them.

Leaving it there is not merely the lesser disruption. There is no necessary connection between the electorate that selects a Committee member and the process that determines the compensation attaching to the office. Compensation is set for the role, not for the person holding it, and the five members exercise the same authority whichever electorate selected them. Retaining the existing compensation-setting process preserves that distinction and avoids extending this ZIP from Committee selection into the allocation of ZCG's operating budget. Member compensation is paid from the same ZCG slice that funds grants, so every unit paid to members is a unit not granted, and an electorate setting that rate would be deciding how much of the grants fund goes to the people who administer it. ZCAP is uncompensated for its own role and has no corresponding pull in either direction, which is the most likely reason ZIP 1015 places the question there.

Compensation is in any event set for the role rather than for the person, and "Committee composition" above requires all five members to have the same compensation arrangements, so terms cannot differ according to which electorate elected a member; ZIP 1015 does not require that uniformity on its own. Giving the coinholder electorate authority over the terms applying to its two seats would create two compensation regimes on one Committee and extend coinholder authority into the ZCG budget, which "Scope and limits of electoral authority" exists to prevent. Relocating that authority would also require a change to the Discretionary Budget and compensation provisions of ZIP 1015, which this ZIP does not make.

## Why allow candidates to stand in both elections?

The two elections select members of one equal committee, not representatives of two constituencies. The nomination pool is shared, but candidates are not required to appear on both ballots: each candidate states before voting whether they stand in the community election only, the coinholder election only, or both. This preserves one nomination process without forcing a candidate to seek a seat from an electorate they do not wish to stand before.

A candidate who runs in both elections must state a seat preference before voting. That rule resolves duplicate winners without letting a candidate wait for the results and then choose which runner-up benefits.

## Why an uncontested candidate is not automatically elected

The hybrid model gives each designated electorate the power to select the occupant of its seats. Nomination alone is therefore not enough to take office. Where fewer candidates stand than there are seats, the applicable election still runs for the candidates who stand, including any applicable participation or quorum requirement. Any seat for which the election produces no winner becomes a vacancy while retaining its designation.

An empty candidate field is treated as a completed election with no winners rather than as a failed ballot. This prevents a ballot with nobody to vote for from delaying the other electorate. A vacancy created by an unsuccessful scheduled election is not backfilled from an older ordering, because doing so could install someone whom the electorate did not choose in the current cycle.

## Why resolve contested results this way?

Running two elections for one committee creates outcomes neither election's own rules anticipate: the same person winning twice, or a combined result that breaches association limits neither ballot breached alone. Each rule is fixed before voting, so no participant can improve an outcome by choosing when to act, and none requires either electorate to re-vote. Where a conflict crosses the two ballots the coinholder seat gives way, because approval counts and stake-weighted totals measure different things and any formula ranking one against the other would be a judgement call administrators would have to defend afterwards; it is also consistent with the community-elected majority the three/two split exists to preserve. A seat that cannot be filled stays with its electorate rather than passing to the other, since a reallocation rule would reward driving a candidate pool to exhaustion.

## Why require evidence of broad participation?

A large amount of voting power represented in the tally does not by itself show broad participation. At the same time, a private stake-weighted process may deliberately hide the individual weights and identity linkages that would be needed to calculate holder-level concentration. Protocol activity counts are also imperfect: one economic holder may create several artefacts, while one artefact may aggregate several underlying notes or actions.

The readiness assessment therefore uses the evidence the recognized process can actually produce without weakening voter privacy. It requires the voting power represented in the tally with its unit, participation basis, quantization, rounding, minimum effective voting weight, and any material wallet-side selection rule stated; accurately named public counts of the protocol activity relied on as evidence of breadth; and any additional privacy-preserving evidence the process can produce. Where a process quantizes or rounds voting power at the note, bundle, or other protocol level, an amount displayed in ZEC may therefore be a conversion from voting units rather than an exact sum of the balances held by participants. None of the activity or protocol-artefact counts may be treated as a count of independent voters or economic holders unless the process can establish that interpretation.

This ZIP does not require a new holder-linking or privacy-preserving concentration-statistics protocol merely to satisfy the readiness test. The requirement is instead that the available evidence support a reasoned public judgement that participation is broad enough for the process to elect a ZCG Committee member.

At least one qualifying production round must also have been binding. Advisory polls are useful tests, but they do not show how the system behaves when the result has a direct consequence.

## Why require election-specific operational readiness?

Production use of the recognized coinholder process provides evidence that the mechanism can operate in practice, but it does not by itself establish that the particular production election configuration intended for a ZCG election is ready. The vote chain, voting circuits, wallet integrations, dynamic configuration, service endpoints, historical-data dependencies, and election-authority configuration may change independently. A single version string does not capture that trust and deployment surface.

Zcash already uses staged readiness for consequential software deployments. ZIP 0 requires independent security review before a ZIP with significant security or privacy implications is released, and further independent review where later changes could invalidate the earlier review [^zip-0]. It also describes Consensus ZIP implementation as normally being merged after the network-upgrade specification freeze and before the implementation audit. ZIP 200 provides a defined upgrade window between release of supporting software and network activation so that users have time to upgrade and re-integrate [^zip-200]. ZIP 214 similarly requires Testnet rules so that a design and implementation can be tested and audited with sufficient lead time before Mainnet activation [^zip-214].

This ZIP applies the same general deployment principle at a scale appropriate to a ZCG election. It deliberately applies a higher operational-readiness standard than ZIP 1016 formally requires for ordinary coinholder retroactive grant voting. ZIP 1016 calls for the coinholder-voting mechanism and process to be rehearsed on Testnet, but does not itself require an election-specific independent review, production election manifest, or availability and testing of supported voting clients [^zip-1016].

The difference reflects different recovery constraints rather than a judgement that one use of coinholder voting is more important than another. A recurring grant-voting round can be postponed when the voting mechanism cannot safely establish a result, as occurred when the Q2 2026 coinholder grants vote was postponed following the Orchard vulnerability [^fpf-postponement]. A ZCG election determines who holds Committee office for a fixed term and is resolved together with a separate community ballot until the certification deadline. A failure discovered after voting begins can therefore affect Committee composition, the timing of terms, and the treatment of the other electorate's completed ballot.

The 30-day operational-readiness checkpoint addresses a different question from the 60-day activation test. The activation test asks whether the recognized coinholder process has accumulated enough production evidence to be trusted with a ZCG election at all. The operational checkpoint asks whether the intended production election manifest is stable, whether relevant protocol design and implementation have been independently reviewed, whether at least one supported client version is actually obtainable and tested, and whether the material trust assumptions are exposed. It also discloses relationships between candidates and election administrators so that administrative independence can be evaluated without turning those relationships into automatic disqualifications.

Not every round-specific value necessarily exists 30 days before voting. The notice therefore publishes the intended configuration, eligible or intended authority set, governing rules, and minimum conditions, while the actual round-specific values are published when the round is created. A normal outcome produced by a rule disclosed in the notice does not by itself trigger a new assessment while it stays within the announced bounds. A result outside those bounds does.

Independent review of the protocol design carries forward until that design changes materially. Implementation, configuration, or deployment changes require further review only to the extent they could invalidate earlier conclusions. This keeps the assurance duty tied to changed risk rather than automatically commissioning a new design review for every election.

Freezing the production election manifest does not forbid emergency fixes. It makes late material changes visible and requires renewed review and testing where the change could affect earlier conclusions or supported-client behavior. The 30-day period is specific to this election process; the protocol-deployment precedents support staged readiness and sufficient lead time, not that particular duration.

## Why disclose voting-authority governance?

A distributed election authority can reduce reliance on a single election operator, but a raw validator count does not show how many independent parties actually control the relevant keys or infrastructure. Several validator identities under common control may provide less institutional separation than the same number operated independently.

This ZIP therefore requires the operational-readiness notice to expose both sides of the trust model: the expected safety, availability, cryptographic, and relevant consensus assumptions, and the control relationships among the authorities that can satisfy or frustrate them. It also requires a public admission, removal, suspension, and replacement procedure, including any coordinator or resource-distribution power that materially affects admission, because the power to determine who may join or leave the authority set is itself part of the election's trust model.

The ZIP does not prescribe who those authorities must be or set a fixed decentralisation formula. Implementations may change, and different cryptographic designs may need different thresholds. The 30-day notice identifies the eligible or intended authority set and the rules expected to determine the threshold; the round-creation supplement identifies the actual set, key, and threshold once they exist. The requirement is that an external observer can understand how the set is governed, determine how many separately controlled operators could satisfy a material threshold, and verify after the election which authorities actually participated.

## Why certify the two ballots together?

The two electorates vote separately, but duplicate candidacies, seat preferences, association limits, and the common candidate pool mean that the final Committee result is resolved across both ballots. A tally exposed by one election process can therefore be informative without yet identifying the final occupant of a seat. This ZIP distinguishes a provisional tally or result from certification rather than requiring an implementation to keep an otherwise public tally secret.

The timing rule for the initially scheduled voting periods addresses one predictable information asymmetry. Where both electorates are balloted, the coinholder ballot does not close before the community ballot. Otherwise a completed coinholder tally could become public while community voting remains open, allowing community voters to react to a result that can later interact with the cross-ballot association rule. Administrators can reduce the risk that a late community-side outage forces a rerun by scheduling the coinholder close with a reasonable margin after the community close, leaving room to extend the community ballot, where its process permits, without passing the coinholder close. A rerun may necessarily occur after the other electorate has closed, and a rerun that occurs after a provisional tally has already become public cannot fully restore the information conditions of the first attempt. The ZIP treats that as a limitation of failure recovery rather than requiring a mechanism to conceal public chain state.

Failure handling therefore preserves valid ballots only where the affected round can remain valid. A compatible service or software repair can leave already accepted ballots untouched. If a failure materially reduces the opportunity to participate and that opportunity cannot be restored within the same valid round, or if a fix changes a round-bound value such as the snapshot or election-authority context, the affected ballot is rerun in a new round and voters must recast. The other electorate's completed valid result remains unchanged whether or not its provisional tally is already public.

The certification deadline prevents this synchronisation from becoming a veto. If one ballot still lacks a valid result at the deadline, the completed valid ballot is resolved and certified on its own, the other ballot produces no winners, and the seats it was to fill become vacancies that retain their designation. This avoids both indefinite withholding of certification for a valid result and any assumption that incumbents may hold over beyond the one-year term specified by ZIP 1015.

## Why this ZIP does not prescribe a ballot method

This ZIP does not prescribe either electorate's ballot method. It requires each election mechanism to publish its method before voting begins, including the method used to derive the deterministic ordering of unelected eligible candidates needed by the result-resolution and vacancy rules, and to publish the resulting ordering after the election.

Neither ZIP 1014 [^zip-1014] nor ZIP 1015 [^zip-1015] specifies how ZCG members are elected. Approval voting is an operational choice of the Zcash Foundation, and its origin is practical rather than principled. A Foundation election repository, archived in January 2019, records that Satisfaction Approval Voting was originally intended for the Foundation's own governance elections but was set aside because of concerns about ballot length and the complexity of integrating that method with Helios [^zf-elections].

That decision predates ZCG. The Major Grants Review Committee from which ZCG descends was not established until 2020, under ZIP 1014 [^zip-1014]. So the ballot method now used to elect the body that allocates the ZCG funding stream was settled for a different electorate and a different purpose, before that body existed, and was carried across without being revisited in a ZIP. The Helios constraint no longer applies either, since ZCAP polls now run on SIV.

Approval voting supplies the required ordering directly from approval counts. Methods that eliminate candidates in rounds, such as instant-runoff or single transferable vote, may not leave unelected candidates in any meaningful order, and a mechanism using one would need to state how the ordering is derived.

One interaction is worth noting for anyone revisiting the method later. This ZIP reduces the number of community-designated seats at stake to two in a three-seat election and one in a two-seat election. Proportional methods, including Satisfaction Approval Voting, depend on there being several seats to be proportional across; at a single seat such a method behaves as a plurality contest that rewards concentrating approvals on one candidate. The case for a proportional community ballot is therefore weaker under this ZIP than without it, and is in any event a separate question this ZIP does not decide.

## Why this ZIP specifies a vacancy rule

Neither ZIP 1014 [^zip-1014], ZIP 1015 [^zip-1015] nor ZIP 1016 [^zip-1016] says what happens when a ZCG Committee seat falls vacant mid-term, and past practice has gone both ways: a 2021 resignation was filled from the previous election's runners-up, and a 2022 resignation by a fresh ZCAP election, which was also used to begin staggering the Committee [^zcg-election-process]. Those cases were not offered as precedents at the time.

There is no codified existing ZCG vacancy procedure. Because community and coinholder seat designations are new under this ZIP, historical practice does not provide a rule for preserving them through a vacancy.

The rule adopted prefers continuity for an ordinary mid-term vacancy. Where a certified ordering exists from the designated electorate's most recent election, the vacancy procedure first seeks a replacement from that ordering, which the election mechanism must publish in any event. Where no ordering exists, or the ordering is exhausted, the seat is contested at the next election at which that electorate votes. A vacancy created because the scheduled election itself produced too few winners, was treated as producing no winners, or could not be held is different: it is not backfilled from an older ordering, because doing so could install someone whom the electorate did not choose in the current cycle. These rules ordinarily limit a vacancy to at most one election cycle, but the ZIP does not assume that a seat can always be filled on that timetable if the relevant election cannot be held or produces no eligible replacement.

The Committee is excluded from selecting the occupant of a vacant seat. A Committee that filled a coinholder-designated seat would be choosing a member the coinholders were meant to choose, and a Committee that preferred the existing composition would then benefit from a coinholder ballot failing.

## Why a certification deadline?

Pairing the two ballots for certification prevents an incomplete outcome being treated as final while resolution still depends on both. Without a limit, though, it lets either ballot hold certification of the other indefinitely: a coinholder ballot that is never run, or that cannot run because of a chain problem, would prevent a community ballot that completed properly from taking effect. That gives whoever operates one ballot a veto over the other, and rewards inaction by anyone content with the existing composition.

The deadline is set where the cost of withholding certification changes. Before the expiring terms end, delaying certification does not prevent the sitting Committee from continuing through its existing terms, and a ballot needing repair can use that time without anyone waiting for a seat. Once the terms end, seats stand empty while a valid result may already exist, and the Committee can be reduced to two of five in a three-seat cycle. A fixed period of days would fire early when there is slack in the cycle and late when there is none.

The rule therefore runs to the expiry of the terms concerned, with a floor of 30 days after the close of voting so that a ballot closing shortly before expiry still has a short opportunity to recover. Failing to run a ballot cannot indefinitely prevent certification of the other ballot, and does not transfer the unfilled seats to the other electorate. It does not follow that there is no incentive to disrupt an election at all: a vacancy can change the practical balance of votes on the Committee. What the rule removes is the veto and the direct transfer of a seat's designation. A ballot that has not produced a valid result by then yields no winners, the other ballot is resolved and certified on its own, and the unfilled seats become vacancies that keep their designation. The seat is then contested at the next election at which that electorate votes. Failing to run a ballot blocks nothing and gains nobody anything.

## Why neither electorate may veto the other

If ZCAP could veto, delay, or decline to recognize the coinholder ballot, the coinholder seats would be derivative of ZCAP rather than independent of it, and the point of having two electorates would be lost. The same holds in reverse. The prohibition therefore runs both ways, and the carve-outs name the things that constrain an election without being a veto by one electorate over the other: the joint readiness statement, which gates activation of the hybrid process as a whole; the operational-readiness notice, which concerns software rather than results; the bounded synchronisation of certification; and the replacement of a provisional winner under the result-resolution rules.

The last of those is an asymmetry, and it should be stated plainly rather than left to be discovered. Association limits are assessed across both ballots, and where provisional winners from the two elections conflict, it is the coinholder-election winner who is replaced. The community side wins those conflicts by rule. That follows from the community-elected majority the three/two split exists to preserve, and it is the only cross-electorate result-resolution rule in this ZIP that gives one electorate priority over the other. How often this rule decides a seat depends on how widely association is defined under ZIP 1015 as amended: the broader the definition, the more cross-ballot conflicts arise, and the more often a coinholder-designated seat goes to a lower-placed candidate than the one the coinholder electorate chose.

## Why the election threshold should not simply inherit the grants threshold

The minimum participation requirement applied to a coinholder election is inherited from the recognized coinholder process unless a separate threshold is adopted for ZCG Committee elections. In practice that means a figure originally set for the coinholder-directed retroactive grants program.

A grants threshold and an election threshold are answering different questions. Failing a binding grant vote means the funds are not spent, which is a safe default: the money remains, and the decision can be taken again. Failing a binding election means a seat stands empty until it can be filled, which is not a safe default. The consequences of failure point in opposite directions, and that argues for a lower participation floor on elections than on grants, not the same one or a higher one.

The point is sharper where the recognized process counts only voting power cast in support. Participating power is then the affirmative side alone, a fixed threshold binds much more tightly, and the threshold becomes the only mechanism by which a candidate can be rejected. The breadth and distribution of that supporting power may matter, while the private voting protocol may expose only limited evidence about holder-level concentration. That is another reason not to assume that a grants threshold is automatically suitable for an election.

This ZIP does not set a figure. It requires the basis of measurement to be stated, and treats the choice of threshold as a matter for the process or for a separate governance decision.

## Why coinholder voting does not become a governance mechanism here

A reasonable worry about any binding coinholder ballot is that it becomes a precedent: first two committee seats, then protocol questions, then the ZIP process itself. Stating an intention not to do that is not much of a safeguard, because intentions in a Non-requirements section bind nobody.

Two rules in the Specification do the work instead. "Scope and limits of electoral authority" limits what a coinholder election under this ZIP decides, and reserves amendment of this ZIP to the ZIP process, so the mechanism cannot be used to widen its own remit. The recognition requirement then prevents the same result being reached by substitution: a coinholder process becomes usable for ZCG Committee seats only through the ZIP process, so operators cannot confer authority on themselves by declaring a new process production-ready.

These rules keep that authority narrow. A coinholder process cannot confer additional authority on itself by declaring a new process production-ready. Any widening of the authority given to coinholder voting by this ZIP would require a further change through the ZIP process. This ZIP does not determine how rough consensus on such a change would be assessed.

## Why the administrator's implementation is specified

ZIP 1015 has the ZCG funds received and administered by FPF, and FPF implements its ZIP 1015 obligations through binding instruments of its own. Adopting a ZIP does not amend a contract. A ZIP that changes who elects the ZCG Committee therefore has to say what makes the administrator seat the people elected, or it specifies an election whose result nothing obliges anyone to honour.

This ZIP does not build a separate legal process for that. ZIP 1015 already requires FPF to make a contractual commitment to the obligations in its ZCG provisions, such that substantial violation that is not promptly remedied results in the ZCG funding stream being reallocated to the lockbox [^zip-1015]. It separately requires FPF to be contractually required to recognize the ZCG slice as a Restricted Fund donation under the constraints stated in that section. Committee selection is one of those constraints, so replacing it is incorporated into both requirements without amending either, and the existing enforcement route reaches the amended obligation without this ZIP inventing one. What is added here is the minimum needed to make that operate: the administrator recognizes certified winners without a further ratification step, cannot appoint members instead, and makes whatever change its own instruments require.

Whether those arrangements are in place is a condition of the 60-day readiness statement rather than a free-standing deferral. A rule suspending the transition until an authorization was obtained would give whoever could not obtain it an indefinite hold over the proposal, which is the defect the certification deadline exists to prevent elsewhere in this ZIP. As an activation condition it has the same practical effect before activation, because the fallback is the existing community-election process for that cycle, but it cannot strand a completed election. It does mean the administrator can prevent activation by stating that an arrangement is required and is not in place. That is already true of the joint readiness statement generally, and the alternative is worse: activating a hybrid election that the administrator has no lawful means to implement.

What the condition must not do is let the same result follow from nobody answering. FPF has described itself as having two board members and a Supervisor, a role Cayman law requires to be filled by a licensed lawyer, with administrative and operational support from two people whose time it describes as their own, all decisions made by the board, and no executive officers [^fpf-board-2025] [^fpf-support-2025]. A body of that size can leave a question unanswered for a long time without anyone deciding anything, and a condition that treats silence as refusal would convert that into a permanent veto nobody cast. Hence the public request and the 90 days: refusal still stops activation, whenever it is stated, but it has to be stated.

Refusal and inaction are not the same thing, and only the first should count. An administrator that says it cannot lawfully implement this ZIP has given the community information it needs, and activation should wait. An administrator that simply does not reply has decided nothing, and a condition that treats silence as a permanent negative would leave the proposal dormant for as long as nobody attended to it, which is the failure "Defaults rather than duties" above describes. The condition is therefore satisfied by a public request followed by 90 days of silence, and a statement that an arrangement is required and is not in place defeats it whenever that statement is made, including after the 90 days have run.

After activation the balance changes, because a certified result exists and an electorate has voted on it. A missing contractual amendment is then the administrator's problem to remedy, not a reason to vacate a seat or disregard a result.

## Why future-proof the election mechanisms, but not recognition?

The core rule is a five-seat Committee with a three/two allocation and equal member authority. ZCAP, the coinholder voting implementation, wallets, vendors and administrators may all change over time, and those changes should not require a new ZIP so long as the three/two rule stands.

What should require one is a change in which process is recognized for filling coinholder seats, because that changes what a coinholder seat represents. Recognition therefore runs through the ZIP process rather than through an announcement by the people operating the process.

The Specification identifies administrators by function and requires them to be named in each readiness statement, rather than fixing the administering organizations or the software used.

No party is placed under a duty to seek recognition. A duty would need enforcing, and a governance document cannot compel a party that simply does nothing; making inaction safe achieves the same end without claiming a power this ZIP does not have. The party that wants a process recognized has every reason to ask. The same logic applies to the readiness statement: rather than appointing an arbiter, the statement must be joint, and a dispute from any administrator defeats it, so the absence of agreement resolves to the existing process rather than to a contested election.

# Security Considerations

The allocation of seats to two electorates does not guarantee any particular voting balance among the members actually sitting. The arithmetic described in the Motivation assumes five seats filled and the ZCG Committee's current approval practice; a vacancy, or a different denominator for that threshold, can change it. This ZIP neither sets the threshold nor resolves its denominator.

Coinholder voting can concentrate influence among large holders, custodians, or coordinated voting blocs. This ZIP limits that risk by giving coinholders only two of five seats.

A community electorate has different risks, including insularity, low participation, and overlapping relationships among ecosystem organizations, contributors, and grant applicants. Giving two electorates routes onto the ZCG Committee reduces dependence on either model alone, but it does not remove capture risk.

The proposal does not assume that the two electorates will choose different kinds of people, or that members will vote in blocs. Its narrower safeguard is that one electorate no longer chooses every member of the Committee.

A compromised or unreliable measure of voting power could undermine a coinholder-elected seat. The activation requirements are therefore stricter than the mere availability of voting software. The postponement of the Q2 2026 coinholder retroactive grants vote following the Orchard vulnerability [^fpf-postponement] illustrates why reliability needs to be demonstrated over consecutive rounds rather than assumed.

Production history is not enough if the protocol design, software, configuration, or trust assumptions used for a later election have changed. Each hybrid election therefore has a separate 30-day operational checkpoint requiring a production election manifest, independent review applicable to the relevant design and implementation, publicly obtainable and tested supported clients, and disclosure of material trust assumptions. Earlier review carries forward where its conclusions remain applicable; material late changes require reassessment only to the extent they could invalidate those conclusions.

Where the coinholder process relies on a distributed election authority, collusion or common control among enough authorities can weaken the assumptions provided by the nominal validator count. The readiness notice therefore discloses the intended or eligible authorities, control relationships, threshold rules, admission powers, and membership governance; the round-creation supplement records the actual round-specific set and threshold; and the post-election record identifies which authorities actually participated. These disclosures cannot prove that independent parties will never collude; they make the required coalition and the institutional trust assumptions visible to external observers.

A failure of one ballot can also affect the combined Committee result. A provisional tally may become public before certification, but the final occupants are certified only after the combined resolution rules have been applied or the certification deadline has passed. A compatible repair may preserve accepted ballots; a failure that materially reduces the opportunity to participate and cannot be remedied within the same valid round, or a repair that changes round-bound election context, requires a new round and recasting. The completed valid ballot from the other electorate remains unchanged. If the deadline passes without a valid pair, that ballot is resolved and certified on its own and the unfilled seats become vacancies that retain their designation.

The result-resolution rules are deterministic and published in advance, which limits the scope for disputes about who gained a seat and why.

# Acknowledgements

Thanks to Jason McGee (`aquietinvestor`) for reviewing early versions of this draft, to Josh Swihart for prompting an additional technical review of the draft, and to others who reviewed it privately. Their feedback shaped the operational and readiness requirements, and the handling of elections that do not complete as planned.

# References

[^bcp14]: [Information on BCP 14 - "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^zip-0]: [ZIP 0: ZIP Process](zip-0000)

[^zip-200]: [ZIP 200: Network Upgrade Mechanism](zip-0200)

[^zip-214]: [ZIP 214: Consensus rules for a Zcash Development Fund](zip-0214)

[^zip-1012]: [ZIP 1012: Dev Fund to ECC + ZF + Major Grants](zip-1012)

[^zip-1014]: [ZIP 1014: Establishing a Dev Fund for ECC, ZF, and Major Grants](zip-1014)

[^zf-elections]: [Zcash Foundation, Elections repository](https://github.com/ZcashFoundation/Elections). Archived by its owner on 18 January 2019 and read-only since. Cited for the design history of the Foundation's choice of ballot method, not for current practice.

[^zcap-electorate]: [ZCAP: Should Grant Recipients Elect the People Who Fund Them?](https://forum.zcashcommunity.com/t/zcap-should-grant-recipients-elect-the-people-who-fund-them/59426/)

[^zip-1015]: [ZIP 1015: Block Subsidy Allocation for Non-Direct Development Funding](zip-1015)

[^zip-1016]: [ZIP 1016: Community and Coinholder Funding Model](zip-1016)

[^draft-organizational-independence]: Draft ZIP: "ZCG Committee Organizational Independence and Conflicts of Interest".

[^zcg-selection]: [Zcash Community Grants - Grant Process](https://zcashcommunitygrants.org/selection/)

[^forum-thread]: [Zcash Community Forum: "Proposal to switch ZCG elections to Token Holder Voting"](https://forum.zcashcommunity.com/t/proposal-to-switch-zcg-elections-to-token-holder-voting/53533)

[^forum-modest-proposal]: [vaspholdings, "A modest proposal", 1 December 2025](https://forum.zcashcommunity.com/t/proposal-to-switch-zcg-elections-to-token-holder-voting/53533/37)

[^forum-hybrid-legitimacy]: [vaspholdings, hybrid-legitimacy rationale, 2 December 2025](https://forum.zcashcommunity.com/t/proposal-to-switch-zcg-elections-to-token-holder-voting/53533/73)

[^mcgee-committee-size]: [Jason McGee (`aquietinvestor`), reply in "ZCG Nominations Now Open!", 19 November 2025](https://forum.zcashcommunity.com/t/zcg-nominations-now-open/53198/7)

[^gguy-stagger]: [GGuy, "ZCG 3-2 or 5-0 elections", 14 December 2022](https://forum.zcashcommunity.com/t/zcg-3-2-or-5-0-elections/43504)

[^zcg-election-process]: [Dodger, "Drafting a ZIP to govern ZCG elections", 23 June 2023](https://forum.zcashcommunity.com/t/drafting-a-zip-to-govern-zcg-elections/44934)

[^fpf-board-2025]: [FPF, reply describing its board, Supervisor, and absence of executive officers, "ZCG Nominations Now Open!", Zcash Community Forum, November 2025](https://forum.zcashcommunity.com/t/zcg-nominations-now-open/53198/14)

[^fpf-support-2025]: [FPF, reply stating that the time its administrative and operational supporters give to FPF is their own, "ZCG Nominations Now Open!", Zcash Community Forum, November 2025](https://forum.zcashcommunity.com/t/zcg-nominations-now-open/53198/17)

[^fpf-postponement]: [FPF: Coinholder-directed retroactive grants, Q2 2026 vote postponed to Q3](https://forum.zcashcommunity.com/t/coinholder-directed-retroactive-grants-program-q2-2026-30-day-review-period-now-open-postponed-to-q3/55701/3)

