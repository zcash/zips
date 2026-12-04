    ZIP: Unassigned
    Title: ZCG Committee Organizational Independence and Conflicts of Interest
    Owners: T. S. Felstead <vaspholdings@privat.is>
    Status: Draft
    Category: Process
    Updates: 1015, 1016
    Created: 2026-09-23
    License: MIT
    Discussions-To: <https://github.com/zcash/zips/issues/1374>
    Pull-Request: <https://github.com/zcash/zips/pull/1500>

# Terminology

The key words "MUST", "MUST NOT", "SHALL", "SHALL NOT", "SHOULD", and "MAY" in this document are to be interpreted as described in BCP 14 [^bcp14] when, and only when, they appear in all capitals.

The terms "Zcash Community Advisory Panel" (or "ZCAP"), "Zcash Community Grants" (or "ZCG"), "ZCG Committee", and "Financial Privacy Foundation" (or "FPF") in this document are to be interpreted as defined in ZIP 1015 [^zip-1015]. The terms "Coinholder-Controlled Fund" and "Key-Holder Organizations" are to be interpreted as defined in ZIP 1016 [^zip-1016].

ZCG administrator
:   The organization responsible under ZIP 1015 for the legal, financial, and administrative operation of ZCG. At the time of writing this is FPF, an independent non-profit foundation incorporated in the Cayman Islands and governed by a board of directors and a Supervisor, under which ZCG operates as an Autonomous Entity [^zcg-under-fpf].

Organization
:   A corporation, nonprofit organization, foundation, partnership, association, or other organized body or team that acts under common management or governance.

Control
:   The ability, directly or indirectly, to determine the management or governing decisions of an organization, whether through ownership, voting rights, powers of appointment or removal, contractual rights, or another arrangement conferring equivalent authority.

Common control
:   A relationship between organizations where one controls the other, or where both are controlled by the same person or organization, or by the same group of persons or organizations acting together. Shared funding, shared advisers, overlapping personnel, collaboration on the same project, or voting the same way do not by themselves establish control or common control.

Material financial interest
:   A current ownership, investment, profit-sharing, or similar economic stake in an organization, where either:

    - the stake has a value exceeding USD 10,000; or
    - the stake represents more than one per cent of the organization's equity, voting rights, or governance tokens.

    Stakes held in an organization and in organizations under common control are aggregated. Where a stake's value cannot reasonably be determined, the one per cent test governs. Compensation for work or services is not a financial interest for this purpose; paid work is addressed by the paid-work elements of "material organizational association" and "associated applicant".

Material organizational association
:   A current relationship between a person and an organization arising through any of the following:

    - a material financial interest in that organization;
    - full-time or substantially full-time paid work for it, whether as an employee, contractor, consultant, or under another arrangement;
    - service as its officer, director, trustee, or partner, or in an equivalent governing position in an organization of another legal form; or
    - being an immediate family member of a person having one of those relationships.

Immediate family member
:   A spouse or domestic partner, parent, child, or sibling.

Election administrators
:   The organization or organizations that operate the ZCG Committee-selection process under ZIP 1015 [^zip-1015], as amended, for a given election cycle.

Disclosure deadline
:   The point before voting begins in the first ballot of an election cycle.

Serving member
:   A person who holds a seat on the ZCG Committee, from when that person takes the seat until that person ceases to hold it, however the seat was filled. A candidate who has been elected but has not yet taken a seat is not a serving member.

Period of service
:   The period from when a person becomes a serving member of the ZCG Committee until that person ceases to be one. Consecutive periods, including those arising from re-election, count as one period of service.

# Abstract

The idea is one sentence. The people paid to decide where ZCG funds go should not be the people those funds go to, and no one organization should hold more than one of the five seats that decide.

ZIP 1015 limits the five-seat ZCG Committee to at most one person associated with BP/ECC, at most one with ZF, and at most one with FPF. Those limits descend from ZIP 1014, where organizational independence and transaction-specific recusal were separate safeguards.

The names are now stale: Bootstrap Project is now Sovright, and substantial work previously performed at ECC moved with its former team to Zcash Open Development Lab. This ZIP replaces the named limits with a general rule that no more than one serving member may have a material organizational association with the same organization.

That is deliberately broader than the rule it replaces, which constrains three organizations. Concentration of seats in one organization is a governance risk wherever it arises, and a named list must be amended whenever the institutional map changes, which is the position ZIP 1015 is now in. The definition of association keeps ZIP 1015's categories, while applying the paid-work test by substance rather than legal classification, treating governing positions consistently across organizational forms, and stating the thresholds for a financial interest and for paid work as figures that a reader can check. The rule applies to the ZCG Committee funded under ZIP 1016, but not to the Coinholder-Controlled Fund.

Because a one-per-organization rule alone would permit a Committee on which no member is independent of the institutions that hold the Dev Fund, it also limits to two the number of serving members who may be associated with the ZCG administrator or a Key-Holder Organization. On a fully seated Committee constituted in accordance with both limits, at least three members are therefore free of such associations, which restores the balance the named limits in ZIP 1014 produced.

It also provides that no part of a ZCG grant may reach a serving member, directly or indirectly, during that member's period of service or in the 12 months after it ends. That requirement binds the member and makes no applicant ineligible. In the 12 months after service only the bar on payment continues: a former member may apply and may be named in someone else's application, and discloses that they have. While serving, the member may not apply, be named in an application, or be paid from a grant in any role; the member must take reasonable steps to prevent an organization or family member associated with them from receiving a new grant while they serve; and the Committee may not knowingly approve one.

A grant approved before the member's period of service began may continue to be paid to the grantee and to everyone other than the member, and the member may keep contributing to the funded work unpaid. The principle is that a member is paid to allocate ZCG funds and therefore may not receive them. Recusal is not sufficient for those cases. Payment to the ZCG administrator for administering the program, Committee compensation, and travel reimbursement are outside that bar.

Because the Committee may no longer include people who receive ZCG grants, it states how technical expertise is instead to be obtained: through paid independent review, which ZIP 1015 already authorizes, subject to disclosure by the reviewer, a bar on reviewing one's own application or work that substantially duplicates it, and a bar on any serving member being paid for review.

It also states minimum recusal and onboarding rules. A recusal removes the conflicted member from the decision but does not reduce the number of affirmative votes otherwise required to approve the matter, so a conflict cannot make an action easier to approve merely because fewer members may participate. The ZCG administrator must privately know each member's legal identity, and each member must sign an annual conflict-of-interest declaration. KYC and compensation agreements remain administrative rather than conditions of eligibility.

The length of what follows is not in proportion to the relative simplicity of the idea behind it. Conflicts of interest are tedious to work through properly, which is a large part of why they tend not to be, and most of this ZIP is the enumeration rather than the argument: what counts as an association, which relationships carry money, where the thresholds sit, and what happens at the edges. The idea is the first paragraph above.

# Motivation

This ZIP exists because two things are now true at once. ZCG Committee members are paid at professional rates, out of the same money they hand out as grants. And the rules before this ZIP is implemented still allow them to receive those grants themselves.

Committee compensation is intended to make service by individuals on the Committee financially sustainable. The case for allowing members to supplement that compensation from the grants they are paid to allocate is consequently much weaker than it was when the role was largely unpaid.

Separately, the rules meant to stop one organization holding several seats name particular organizations, and those names have gone out of date. What follows is how both came about, and why the answer belongs in a ZIP rather than in administrative practice.

The association limit and transaction-specific recusal address different risks. Recusal prevents a member from deciding a particular matter in which that member has a conflict. The association limit prevents one organization from occupying multiple seats even where no particular grant creates a direct conflict.

Recusal changes who votes. It should not change how many votes an approval needs. If the threshold fell as the number of members able to vote fell, a conflict would make a grant easier to approve rather than harder. This ZIP therefore treats recusal as taking the conflicted member out of the decision without lowering the number of affirmative votes needed to approve it. The threshold itself is ZCG's own practice and this ZIP does not set it. Where recusal leaves fewer disinterested members than that threshold requires, the Committee does not decide the matter at all.

That distinction runs through the history of the Major Grants Committee. ZIP 1012 emphasized decentralization and avoiding dependence on a single entity [^zip-1012]. While ZIP 1014 was being drafted, the proposed Committee was subject to two separate safeguards: recusal for financial conflicts, and a limit on ECC association. Discussion at the time raised two worries: ECC receiving Major Grants, and ECC-associated reviewers influencing grants that competed with ECC [^major-grants-thread].

The final ZIP 1014 compromise made ECC ineligible for Major Grants but retained a composition safeguard, allowing at most one ECC associate and at most one ZF associate on what was described as a "mostly-independent" committee [^major-grants-thread] [^zip-1014]. ZIP 1015 carried forward the recusal requirement and the named association limits, adding FPF when FPF became ZCG's administrator [^zip-1015].

The institutional map has since changed, and the change shows what naming organizations costs. Bootstrap was renamed Sovright in June 2026 [^sovright-rename]. The former ECC team left in January 2026 and formed ZODL, to which Bootstrap then transferred the wallet technology and related intellectual property, with the ECC entity to wind down and sunset [^zodl-moving-forward].

ECC is reported to have no remaining staff and no longer to operate as Zcash's development company [^blockworks-filing]. ZODL states that it has no relationship with Bootstrap or its board members [^zodl-moving-forward].

So the two names joined in ZIP 1015's first limit now refer to a renamed charity of a few people and an entity being wound down, while the organization holding the engineers, the wallet, the intellectual property and substantial outside funding is named in no limit at all.

A successor-organization clause relying on legal succession would not necessarily have cured it, because continuity of work need not entail continuity of legal identity, and the organization performing the work says it is not a successor. Nor was the ZIP amended: the names were emptied by agreement between the two organizations the rule referred to, without any community process. A rule that names organizations can be rewritten by those organizations' own arrangements.

Conflict onboarding has changed too. Under ZF, published election rules required KYC, a conflict questionnaire, and an independent-contractor agreement [^zf-zomg-2021] [^zf-zcg-2024]. Under FPF, the published rules require FPF to know a member's real identity and require an annual conflict-of-interest declaration, but say that no formal KYC process is needed, and ask for a contractor agreement only from members who are paid [^fpf-zcg-2025] [^fpf-zcg-2026]. This ZIP separates durable governance requirements from administrative practice of that kind.

ZF's election notices went further than recusal. They barred serving members, and entities in which those members held a financial interest, from submitting new grant applications, and they moved milestone decisions on a member-linked grant to the administrator [^zf-zcg-2024] [^zf-zcg-dec-2024].

These were administrator policy rather than part of ZIP 1015, and FPF's June 2026 election notice does not restate them [^fpf-zcg-2026]. ZF published them as a United States tax-exempt charitable organization; nobody restated them after administration moved to a Cayman Islands foundation. Whatever the reason in each case, the effect is that the question has never been decided through the ZIP process.

Member compensation followed the same pattern: the administrator paid first and the ZIPs caught up later. ZIP 1014 provided only for reimbursement of reasonable travel expenses from the Discretionary Budget [^zip-1014]. What was actually paid went like this:

- From August 2020, ZF paid the first committee USD 500 per month, assuming five hours per month at USD 100 per hour, benchmarked against the market rate for a non-technical executive at a non-profit with an annual budget of USD 5 million [^zcg-compensation-2025].
- In September 2021 a community poll asked whether to raise it to USD 2,000 per month for a twenty-hour commitment [^zomg-poll-2021].
- In January 2022 ZF raised it to USD 1,500 per month, now assuming fifteen hours.
- Later that year the ZF Board refused a request for USD 3,000.
- In 2023 ZF adjusted the figure to USD 1,725 for inflation [^zcg-compensation-2025].
- At the end of 2023 ZF stopped paying, and ZCAP approved paying members from the Major Grants slice instead, at USD 115 per hour up to USD 1,725 per month [^zcap-dec-2023-results].

ZIP 1015 then stated the arrangement in general terms: compensation must be reasonable, limited to the hours needed, and aligned with the scope and responsibilities of the role, with the rate and hours set by ZCAP or a successor process [^zip-1015]. In December 2024 ZCAP chose, from five options including one that capped the ZEC component in USD, USD 1,725 per month plus 10 ZEC per month, from 1 January 2025 [^zcap-dec-2024-results].

That move changed the structure and not only the payer. Member compensation and grants are now drawn from the same slice, so compensating members reduces what remains available to grant, and a member who also receives a grant draws from that slice twice.

The level now paid bears directly on the question this ZIP addresses. A seat paid USD 1,725 and 10 ZEC a month is compensated at professional rates for part-time work, and at recent prices that exceeds what many grants pay the people doing the funded work.

Jurisdictions that pay public officials at market rates do so on a stated rationale: an office paid properly leaves its holder neither the need nor the excuse to draw income from the decisions the office makes. The corollary is the one that matters here. The compensation does not create the conflict, and reducing it would not remove the conflict, but it does remove the argument that a member must be permitted a grant in order to afford to serve.

Drawing twice raises a question of legitimacy before it raises one of arithmetic. ZCG's slice exists because the community agreed to direct it there, and the program's claim on that slice rests on the proposition that the funds are allocated for the ecosystem rather than to the people allocating them.

Nothing in this ZIP turns on the present arrangement being unlawful, and members who have disclosed their interests and recused themselves have complied with the rules as those rules stand. But there are ethical risks inherent in the arrangement itself, even where every member acts in good faith and complies with those rules. The authority of a grants program is not legal authority. It is the community's continued willingness to let five people direct a large sum.

ZIP 1015 treats that willingness as conditional in express terms: FPF must contractually commit to the prescribed use of funds, such that substantial violation, not promptly remedied, will result in a modified version of Zcash node software that removes ZCG's Dev Fund slice and allocates it to the Deferred Dev Fund lockbox [^zip-1015]. The sanction for substantial violation is that the funding stops at the protocol level.

A program held on those terms has a practical interest in there being nothing that looks like self-payment, and the appearance is not a lesser concern than the fact, because the appearance is what the community acts on.

ZCG's rules come from two places: the ZIPs that govern it, and the governance of the organization that administers it. Neither requires what this ZIP requires.

The case for it is that a body spending community funds should be seen to decide fairly and without conflict, and that comparable grant-making bodies elsewhere are held to standards stricter than recusal alone. ZCG's present administration permits stricter rules without imposing them, which leaves the choice to the ZIP process rather than to the administrator's jurisdiction.

So this ZIP models its rules on the custom and good practice of comparable committees, as described in the Rationale, and not on any law that binds ZCG.

# Privacy Implications

Candidate eligibility depends on public disclosure of material organizational associations relevant under this ZIP, and the ZCG administrator must know each serving member's legal identity. A member's legal identity need not be public merely because the member serves on ZCG.

That disclosure continues while a member serves: a material change to those associations must be disclosed within 14 days of the member becoming aware of it, and is published subject to the protections below. The same protections apply to a change as to the original disclosure.

Public disclosure need only identify the organization and category of association needed to apply this ZIP. It does not require publication of compensation amounts, identity documents, home addresses, or other KYC information.

The grant-ineligibility rule reaches immediate family members, who hold no office and have not stood for election. Disclosure that would identify an immediate family member may accordingly be made to the ZCG administrator in confidence, or published in a form that does not identify them, and a report of a breach identifies the member but not the family member.

# Requirements

- Preserve the organizational-independence purpose of the existing association limits without maintaining a fixed list of named organizations.
- Keep the definition of association close to ZIP 1015 while applying the paid-work category consistently across employment and contracting forms, applying governing-position categories consistently across organizational forms, excluding immaterial financial interests, and defining immediate family.
- Apply to the ZCG Committee as funded under ZIP 1016, without affecting the Coinholder-Controlled Fund.
- Keep organizational composition limits separate from transaction-specific conflict disclosure and recusal.
- Ensure that recusal does not reduce the number of affirmative votes otherwise required to approve a matter.
- Apply the composition rule equally to organizations under common control while not treating former employment or ordinary collaboration as permanent association.
- Require a serving member to disclose a material change to those associations, so that the public record describes the Committee as it is.
- Make candidate eligibility conditional on public disclosure of each relevant organization and the category of material organizational association, without requiring public legal identity, compensation amounts, or other private financial details.
- Preserve private identity disclosure to the ZCG administrator and an annual signed conflict-of-interest declaration as minimum onboarding rules.
- Keep a majority of the Committee free of material organizational association with the institutions that hold defined roles in the Dev Fund.
- State numerical thresholds where practicable, rather than relying on standards requiring judgement where a figure can serve the same purpose.
- Prevent ZCG grant funds from reaching a serving member, directly or through an associated organization or immediate family member, while the member serves and for a defined period afterwards, rather than relying on recusal alone, and place that duty on the member rather than making any applicant ineligible.
- Draw the grant-ineligibility rule so that it cannot prevent the ZCG administrator from being paid for administering the ZCG program.
- Keep technical expertise available to the Committee by paid independent review rather than by seating people who receive ZCG grants, and subject that review to its own disclosure rules.
- Allow the rules to be applied without assessing any member's good faith, and without cutting off a grant already approved or vacating a seat already held.
- Distinguish those formal governance rules from KYC, contractor agreements, and other administrator procedures that may change without amending ZIP 1015.

# Non-requirements

- This ZIP does not change ZCG funding, Committee size, election method, terms, compensation rates or amounts, voting thresholds, or the Committee's authority to decide which eligible applications to fund. How Committee seats are filled is addressed separately by the draft ZIP "Hybrid Election of the Zcash Community Grants Committee" [^draft-hybrid-election]; this ZIP governs who may hold a seat and what a holder may not do, and the two are intended to operate together in either order of adoption.
- It does not prohibit people associated with ecosystem organizations from serving on ZCG; it limits each organization to one serving member.
- It does not make former employment alone a continuing organizational association.
- It does not change ZCAP's membership criteria or eligibility to vote in ZCG Committee elections. Whether current ZCG grant recipients should participate in electing the Committee is a separate governance question [^zcap-electorate].
- It does not treat proposing a project, or publicly advocating a grant, as a conflict of interest or as an association with the applicant. What it reaches is being named in an application, being paid from a grant, or holding a financial interest or governing position in an applicant.
- It does not require Committee members to disclose their legal identities publicly.
- It does not require formal KYC or an independent-contractor agreement as a condition of holding a ZCG Committee seat.
- It does not decide what kinds of work ZCG should fund.
- Beyond the grant-ineligibility rule it establishes, it does not codify or repeal separate administrator rules about pending applicants, existing grantees, or milestone payouts.
- It does not restrict applications to funding programs other than ZCG, including the Coinholder-Controlled Fund and coinholder-directed retroactive grants.

# Specification

## Amendment to ZIP 1015 and application under ZIP 1016

The BP/ECC-, ZF-, and FPF-specific association limits in ZIP 1015 [^zip-1015] are replaced by the organizational-association rule in this ZIP. The transaction-specific conflict-of-interest requirement in ZIP 1015 is retained and supplemented by this ZIP.

ZIP 1016's [^zip-1016] reference to "all of the same rules currently specified in ZIP 1015" SHALL, for the ZCG funding stream it establishes, be read as including the changes made by this ZIP. The changes made by this ZIP apply to the ZCG Committee only, and SHALL NOT apply to the Key-Holder Organizations' administration of the Coinholder-Controlled Fund under ZIP 1016.

## Organizational association limit

No more than one serving member of the ZCG Committee SHALL have a material organizational association with the same organization.

Organizations under common control SHALL be treated as one organization for this purpose. Collaboration between otherwise independent organizations does not by itself constitute common control.

For example, two members who both do full-time paid work for Acme Labs could not serve together, and nor could one working for Acme Labs and another working for a company Acme Labs owns. Two members could serve together where one works for Acme Labs and the other has a material financial interest in Somecoin Foundation, even if the two organizations collaborate on a project.

A former relationship SHALL NOT, solely because it existed in the past, count as a material organizational association.

Compensation paid solely for service on the ZCG Committee SHALL NOT create a material organizational association with the ZCG administrator.

A grant, reimbursement, or other payment administered or made by an organization on behalf of a funding program, including ZCG and the Coinholder-Controlled Fund, SHALL NOT by itself create a material organizational association with that organization.

## Limit on members associated with Dev Fund institutions

A Dev Fund institution means, for the purposes of this ZIP, the ZCG administrator and a Key-Holder Organization. These are roles created by ZIP 1015 [^zip-1015] and ZIP 1016 [^zip-1016] and held by whichever organizations occupy them at the relevant time.

Where the organizations performing either role differ from those named in an adopted ZIP, this ZIP applies to the organizations performing it, notwithstanding the interpretation of that term under "Terminology" above. A Key-Holder Organization therefore means, for the purposes of this ZIP, an organization that holds a key to the Coinholder-Controlled Fund, or that otherwise takes part in authorizing disbursements from it, at the relevant time, whether or not it is named in an adopted ZIP. An organization named in an adopted ZIP that no longer performs that role is not a Dev Fund institution for the purposes of this ZIP.

No more than two serving members of the ZCG Committee SHALL have a material organizational association with a Dev Fund institution.

Organizations under common control SHALL be treated as one organization for this purpose. A member who has a material organizational association with more than one Dev Fund institution SHALL be counted once.

This limit applies in addition to, and does not displace, the organizational association limit above. Two members associated with two different Dev Fund institutions satisfy the one-per-organization limit and also satisfy this limit; a third such member satisfies the first limit and breaches this one.

## Applying the association limits

Both limits above apply when eligibility is determined for a seat, and continuously while a member serves.

A candidate SHALL be eligible to take a seat only if seating that candidate together with continuing members complies with both limits. Where an existing breach of either limit is expressly permitted to continue under this ZIP, that breach SHALL NOT prevent an otherwise eligible candidate from taking a seat, provided that seating the candidate neither creates a further breach nor increases the extent of the existing breach. This ZIP determines whether a candidate may be seated. It does not determine the ordering or priority by which otherwise winning candidates are replaced where they cannot all be seated together. Unless another ZIP specifies that ordering or priority, the applicable election process SHOULD specify it before the disclosure deadline. If neither does, candidates SHALL be seated in the order of the votes they received, highest first, and a candidate who cannot be seated consistently with both limits SHALL be passed over in favor of the next eligible candidate. Where the candidates concerned were elected by different electorates, or that order cannot otherwise be established, the affected seats remain unfilled until the next election for them.

A serving member who acquires an association that causes the Committee to breach either limit SHALL disclose it to the ZCG administrator within 14 days, and the ZCG administrator SHALL publish that disclosure.

The breach MAY be cured within 30 days after the disclosure is published. If it has not been cured at the end of that period, the seat of the member who acquired the association SHALL become vacant.

Where the association becomes public otherwise than by that member's disclosure, the same period runs from the date on which it first became public, however it became public. Before publishing an association that a member has not disclosed, the ZCG administrator SHOULD notify that member and allow a reasonable opportunity to disclose it.

Where the member states that the association does not meet the definition in this ZIP, the other serving members SHALL determine whether it does, in accordance with "Determinations by other serving members" below. The ZCG administrator SHALL publish the determination. The cure period runs from publication of the determination rather than from the date on which it would otherwise begin. Where the determination is that the association does not meet the definition, no seat becomes vacant on that ground.

If no determination has been published within 30 days after the date on which the cure period would otherwise have begun, the association is treated as not meeting the definition for the remainder of that member's term, and the limits apply normally when eligibility is next determined for that seat. A determination is required only where the member whose association is in question has stated that it falls outside the definition.

Where the association that causes the breach arises solely through an immediate family member of the member, the seat SHALL NOT become vacant under this section. That member SHALL disclose it within 14 days as above and the ZCG administrator SHALL publish the disclosure, and the limits apply normally when eligibility is next determined for that seat.

No affected seat becomes vacant under this section where the members acquired the associations that cause the breach simultaneously, or where it cannot be established which of them was acquired later. Nor does any affected seat become vacant on that ground where the breach arises through a change in the relationship between organizations, or another change in circumstances for which no later-acquired association can be established. In each case the limits apply normally when eligibility is next determined for an affected seat, and the duty to disclose the breach applies notwithstanding that no member acquired the later association.

A seat SHALL NOT become vacant under this section with retroactive effect, and a decision of the Committee is not invalidated by a breach that had not yet caused a seat to become vacant.

## Determinations by other serving members

Where this ZIP requires the other serving members to determine a question, this section applies to that determination.

Any serving member, or the ZCG administrator, MAY raise the question. Before a determination is published, the member whose position is in question SHALL be given notice of the question and a reasonable opportunity to respond, and that member's response SHALL be published together with the determination.

A determination is made by a majority of the serving members entitled to take part in it. A member is not entitled to take part where that member's own position is the question, or where that member's own seat depends on the outcome. A member whose own position is the question MAY nevertheless provide factual information requested by the members making the determination. Where no majority is reached, or where fewer than two members are entitled to take part, no determination is published and the default stated for that question applies.

A determination SHALL state the question, the outcome, and the reasons for it.

The threshold stated in this section applies only to determinations under this ZIP. It does not affect the number of affirmative votes required to approve a ZCG grant or to decide any other matter before the ZCG Committee.

## Disclosure and eligibility

Before the disclosure deadline, each candidate SHALL publicly disclose the organization and category of every material organizational association relevant under this ZIP, and, so far as the candidate is aware after reasonable enquiry, every ZCG grant held, and every pending application for a ZCG grant made, by an associated applicant of that candidate. Each candidate SHALL also publicly disclose every ZCG grant on which the candidate is or was named as an applicant, owner, or team member, and which is active or was approved in the 12 months before the disclosure deadline, whether or not the candidate was the grant's recipient. A candidate SHALL be eligible to take a seat only if that disclosure has been published. A disclosure later found to be incomplete SHALL be corrected within 30 days of the omission becoming public, and a candidate or member who corrects it within that period does not cease to be eligible by reason of the omission. A refusal to correct it is a failure to make the disclosure.

Where anything this ZIP requires to be disclosed or published would identify an immediate family member of a candidate or member, it MAY be disclosed to the ZCG administrator in confidence, or published in a form that does not identify that family member, provided that the existence and category of the interest are stated. This applies to a disclosure or publication under any provision of this ZIP, including a confirmation under "Candidates, disclosure, and breach" below and a disclosure of a relationship that newly makes an applicant or grantee an associated applicant.

The disclosure need not include the candidate's legal identity, compensation amount, or other private financial details solely for this purpose.

Where a material organizational association is with an organization that has no role in the Zcash ecosystem, the public disclosure MAY state the category of the association without naming the organization, provided that the name is disclosed to the ZCG administrator in confidence. The administrator SHALL apply the limits in "Organizational association limit" and "Limit on members associated with Dev Fund institutions" above to the organization so disclosed, and SHALL state publicly, where it applies, that a limit is engaged by an organization whose name is not published.

For example, sufficient public disclosures could state:

- `Acme Labs - full-time paid work as a contractor.`
- `Somecoin Foundation - material financial interest.`
- `Acme Labs - holds a ZCG grant, payments outstanding.`
- `Somecoin Foundation - ZCG application pending.`
- `Shielded Docs - named as a team member on a ZCG grant approved within the last 12 months; not the recipient of any payment.`
- `No other association, grant, or pending application.`

The second could apply where a candidate holds a stake worth more than USD 10,000 in a foundation, or more than one per cent of its governance tokens, even though the foundation has no shareholders and the stake has no market price. Compensation for work or services is not a financial interest, so recurring consultancy that is not substantially full-time does not appear as an association at all. It appears instead through the paid-work limb of "associated applicant": a candidate paid more than USD 10,000 by an organization in the 12 months concerned discloses that organization's ZCG grants and pending applications, as the third and fourth lines illustrate. The compensation amount or contract terms need not be published solely for this purpose. The last line illustrates that a candidate with nothing further to disclose states so, because an omission and a nil return are otherwise indistinguishable. These are illustrations of what the requirement calls for and not a required wording or format.

The ZCG administrator MAY publish a form for disclosures under this section. A disclosure satisfies this section whether or not it uses that form, and a published form does not narrow what this section requires. Eligibility does not depend on the administrator having published one.

A serving member SHALL disclose any material change to the organizational associations required to be disclosed under this section, including the ending of an association or a change in its category, within 14 days of becoming aware of it. The ZCG administrator SHALL publish the disclosure, subject to the privacy provisions of this ZIP. Where the same change has been disclosed under "Applying the association limits" above, it need not be disclosed again under this section.

A relationship disclosed under an applicable election process does not by itself constitute a material organizational association under this ZIP. Eligibility under this ZIP depends on whether the relationship satisfies the definition above.

## No ZCG grant funds to members

**No part of a ZCG grant SHALL reach a serving member of the ZCG Committee, directly or indirectly, during that member's period of service or in the 12 months after it ends.**

That requirement binds the member. No applicant is made ineligible by it. Accordingly, during that period:

- the member SHALL NOT apply for a ZCG grant, be named in an application for one, or be paid from one in any role, including as a contractor, consultant, or adviser;
- the member SHALL take reasonable steps to prevent an associated applicant of theirs from applying for or receiving a new ZCG grant, and SHALL NOT prepare or submit such an application or be named in it; and
- the ZCG Committee SHALL NOT knowingly approve a ZCG grant to an associated applicant of a serving member, and an application by an associated applicant of a serving member that is pending when that member's period of service begins SHALL NOT be approved while the member serves, except as "Applications pending before candidacy" below provides.

Those requirements apply whether an application or payment is made directly or through an intermediary, fiscal sponsor, or other arrangement.

In this section, a reference to the member includes a former member during the 12 months after that member's period of service ends. In that period no part of a ZCG grant SHALL reach the former member, and the other two requirements above do not apply: a former member is not required to take steps to prevent an associated applicant from applying for or receiving a ZCG grant, and the Committee is not prevented from approving a ZCG grant to an associated applicant of a former member.

In that period a former member MAY apply for a ZCG grant, and MAY be named in an application made by another person or organization, notwithstanding the first of those requirements, provided that no part of the grant reaches the former member during the period. A former member who applies, or who becomes aware of having been named, SHALL notify the ZCG administrator within 14 days, and the ZCG administrator SHALL publish the notification. Neither applying nor being named makes an application ineligible, and neither is a ground on which it may be refused.

Recusal under "Transaction-specific conflicts of interest" does not satisfy these requirements, and these requirements do not remove a recusal obligation arising in any other matter.

### Applying this section

A **ZCG grant** is any grant, contract, bounty, retroactive award, or other payment approved by the ZCG Committee and paid from ZCG funds, from any budget, including the Discretionary Budget. It includes an extension, renewal, increase, or new milestone of an existing award. It does not include compensation for service on the ZCG Committee, reimbursement of reasonable travel expenses under ZIP 1015 [^zip-1015], or payment to the ZCG administrator for administering the ZCG program.

Where a grantee holds ZCG grant funds together with funds from other sources, a payment by that grantee to a member is treated as a payment from the ZCG grant unless the grantee establishes otherwise. A member is not required to trace the source of a payment they receive, and MAY rely on the grantee's statement of it.

An **associated applicant** of a person is:

- that person;
- an organization with which that person has a material organizational association;
- a person or organization that has paid that person more than USD 10,000 for work or services in the 12 months preceding the Committee's decision on the application, or, where no application is before the Committee, in the 12 months preceding the time at which the question arises;
- an organization in which that person holds a material financial interest;
- an organization in which that person serves as an officer, director, trustee, or partner or in an equivalent governing position;
- an immediate family member of that person; and
- an organization standing in any of those relationships to an immediate family member of that person.

Organizations under common control are treated as one organization, and payments made by them are aggregated. Compensation for service on the ZCG Committee and reimbursement of reasonable travel expenses are not counted toward the USD 10,000.

### Candidates, disclosure, and breach

Before taking a seat, a candidate who has been elected SHALL confirm to the ZCG administrator, for each ZCG grant held by an associated applicant of that candidate, that one of the following is the case:

- the relationship that makes the grantee an associated applicant has ended;
- the grant has been completed;
- its remaining payments have been cancelled; or
- no part of the grant will reach the candidate during the candidate's period of service.

The ZCG administrator SHALL publish the confirmation. Nothing in this paragraph requires an associated applicant to withdraw, cancel, or vary a grant.

A confirmation under this paragraph concerns the candidate's period of service, because the candidate cannot usefully confirm anything about a period that has not begun. It does not limit the requirement stated at the start of this section, which continues to apply to a ZCG grant reaching the member personally in the 12 months after that period ends, and no further confirmation is required in respect of those 12 months.

A ZCG grant approved before a member's period of service began MAY continue to be paid to the grantee and to persons other than that member, including under milestones already approved, provided no part of it reaches that member. Payment of such a grant in accordance with the award already approved is not a breach of this ZIP by the member, gives rise to no repayment duty, and does not make the member's seat vacant. The member MAY continue to contribute to the funded work, without payment or other financial benefit from the grant.

That does not permit the Committee, while the member serves, to approve a new ZCG grant, or an extension, renewal, increase, or new milestone of an existing one, to an associated applicant of that member. Nor does it permit a grantee to pass any part of a payment to the member during the member's period of service, whenever the grantee received it.

Where the ZCG administrator publishes anything under this ZIP concerning a candidate or a member, that person MAY require their response to be published with it.

A candidate who has not given that confirmation when they would take the seat SHALL be treated as failing a requirement necessary to be elected, and the seat SHALL be filled as the applicable election process provides for that case. If no applicable process provides for it, the seat remains unfilled until the next election for that seat.

A serving member SHALL disclose to the ZCG administrator, within 14 days, any application or payment that this section prohibits, any application for a ZCG grant that is pending and that this section prevents the Committee from approving, and any relationship that newly makes an applicant or grantee an associated applicant of that member. The ZCG administrator SHALL publish the disclosure.

An application that this section prevents the Committee from approving is not thereby refused, and this section makes no applicant ineligible. Such an application MAY be withdrawn, and its withdrawal SHALL NOT prejudice a later application for the same work. It MAY be approved once the relationship that prevented approval has ended.

Where a grant has been applied for, approved, or paid in breach of this section:

- an application SHALL NOT be refused, and a grant already approved SHALL NOT be revoked or treated as invalid, on that ground, and payments already made under it are not affected;
- the member SHALL repay to ZCG the amount of the grant that has reached the member personally;
- the member SHALL repay to ZCG the amount that has reached an associated applicant of the member during the member's period of service and since the member knew, or after reasonable enquiry should have known, of the breach; and
- the member SHALL take reasonable steps to ensure that no further part of the grant reaches the member or an associated applicant of the member.

An amount repaid to ZCG under this section reduces the outstanding repayment obligation in respect of that amount for every person subject to it. No amount is recoverable more than once.

The member's seat SHALL become vacant 30 days after the ZCG administrator publishes the application or payment concerned, or 30 days after the date on which that application or payment first became public, however it became public, whichever is earlier, unless by the end of that period the member has repaid the amount that has reached the member personally and has taken those reasonable steps. The amount that has reached an associated applicant remains repayable to ZCG under this section, but the seat does not become vacant by reason of its non-payment.

Where the member's seat becomes vacant, whether by resignation or otherwise, the obligation to repay the amount that has reached an associated applicant, and the obligation to take reasonable steps, are extinguished as from the date the seat becomes vacant. The obligation to repay the amount that has reached the member personally is not extinguished, and continues to apply to a ZCG grant reaching the former member personally for the period stated at the start of this section.

Whether the member knew of the breach is not relevant to that consequence. A member who repays and takes those steps within that period keeps the seat, and a member who does not loses it. A member does not lose the seat because a person or organization the member does not control has declined to stop receiving a grant.

Where the member states that they have taken the steps this section requires, and whether they have is disputed, the other serving members SHALL determine it, in accordance with "Determinations by other serving members" above. The ZCG administrator SHALL publish the determination, and the period before the seat becomes vacant runs from that publication rather than from the date on which it would otherwise have begun. Where the determination is that the member has taken those steps, the seat does not become vacant on that ground.

If no determination has been published within 30 days after the date on which that period would otherwise have begun, the member is treated as having taken them. Whether the member has repaid the amount that has reached the member personally is a question of fact and is not subject to a determination under this paragraph. Not more than one determination SHALL be made under this paragraph in respect of the same breach, so the period before a seat becomes vacant can be restarted once and not repeatedly.

In the 12 months after a period of service ends, this section applies to a ZCG grant reaching the former member personally. It does not require a former member to repay an amount reaching an associated applicant in that period.

Payments already made under a completed ZCG grant, and a grant that ended before the member's period of service began, are not affected by this section.

### Applications pending before candidacy

An application that was submitted before nominations opened for the election at which the member was elected, and before that member's candidacy was publicly announced, and that is pending when that member's period of service begins, MAY be decided on its merits by the other members of the ZCG Committee. The member SHALL take no part in that decision, including in any deliberation on it, and "Transaction-specific conflicts of interest" below applies to it.

If the application is approved, the resulting ZCG grant is treated for the purposes of this ZIP as a ZCG grant approved before that member's period of service began, and "Candidates, disclosure, and breach" above applies to it accordingly.

This subsection applies only at the beginning of a period of service. Because consecutive terms are one period of service, it does not apply afresh at an election held during an uninterrupted period of service. This subsection does not apply to an application submitted on or after the opening of nominations for that election or the public announcement of the member's candidacy, whichever is earlier, and does not permit the Committee to approve an extension, renewal, increase, or new milestone of the resulting grant while the member serves.

## Paid technical review

Barring a member from receiving ZCG grants does not deprive the ZCG Committee of technical expertise. ZIP 1015 [^zip-1015] authorizes the Discretionary Budget to be used to pay independent consultants for expert review of grant applications, and to develop requests for proposals.

Where the Committee does not have the expertise to assess an application, it SHOULD obtain paid independent review of that application. Engagement for a specific application does not make the reviewer a member, confer any vote, or create any continuing position.

Where ZCG obtains paid review of a grant application, the reviewer SHALL disclose to the ZCG administrator every material organizational association with the applicant, and every ZCG grant held, and every pending application for a ZCG grant made, by the reviewer or by an associated applicant of the reviewer. The reviewer SHALL also disclose any work for which the reviewer, or an associated applicant of the reviewer, has been paid in the 12 months before the review is commissioned, on the software that is the subject of the application or on software derived from the same codebase.

A person SHALL NOT be paid to review an application made by that person or by an associated applicant of that person.

A serving member SHALL NOT be paid for review under this section, whether from the Discretionary Budget or otherwise from ZCG funds. Committee compensation and travel reimbursement remain outside that restriction.

A person SHALL NOT be paid to review an application for work that substantially duplicates work funded by a ZCG grant held by, or proposed in an application pending from, that person or an associated applicant of that person when the review is commissioned. Where a reviewer has disclosed such a grant or pending application that does not substantially duplicate the work under review, the Committee MAY commission the review, and its public record of the decision SHALL state that it did so with knowledge of that grant or application.

The Committee's public record of a decision on an application SHALL state whether paid review was obtained and whether the reviewer disclosed an interest.

## Transaction-specific conflicts of interest

A member who has an actual or possible direct or indirect financial interest in a grant, contract, payment, compensation decision, or other transaction before the Committee MUST disclose it before the Committee decides the matter.

A member who, in the 12 months before the Committee decides a matter, held a ZCG grant, or was named in an application for one, for work on the software or project that is the subject of the matter, or on software derived from the same codebase, MUST disclose that before the Committee decides the matter, and the minutes MUST record the disclosure. That disclosure does not by itself establish a conflict requiring recusal.

The interested member MUST NOT participate in deciding whether the interest constitutes a conflict, except to provide factual information requested by the disinterested members. Where a conflict exists, the member MUST NOT participate in deliberation or vote on the matter after any requested factual presentation has concluded.

Recusal under this section SHALL NOT reduce the number of affirmative votes otherwise required to approve the matter.

Where recusal under this section would leave fewer disinterested members than the Committee's approval threshold for the matter requires, the Committee SHALL NOT decide the matter. The matter remains undecided unless another applicable rule or process supplies a decision-maker.

The Committee's public minutes MUST record the disclosure and recusal, and any decision made by another applicable process, sufficiently to explain the conflict without requiring publication of unnecessary private information.

Where a disinterested member's stated reasons rely on information provided by the interested member, the minutes MUST say so.

For example, a minute of a recusal might read: "Item 4, application from Acme Labs. One member disclosed that they are a director of the applicant. The disinterested members determined that a conflict existed. The member answered questions of fact and then withdrew from the deliberation and from the vote. Approved, three votes in favor of the three required, one member recused." A minute in that form records the interest, who determined that it was a conflict, that the withdrawal covered deliberation as well as the vote, and that the approval threshold was met without being reduced. It does not record the member's compensation, the terms of the directorship, or any other detail not needed to explain the conflict. This is an illustration of what the requirement calls for and not a required wording or format.

These are minimum requirements. The ZCG administrator MAY apply a stricter lawful conflict-of-interest policy. Any additional approval requirement imposed by the administrator's conflict-of-interest policy applies in addition to, and does not reduce, the number of affirmative votes otherwise required by the ZCG Committee. Recusal does not cure a breach of either association limit, and compliance with those limits does not remove a transaction-specific recusal obligation.

## Identity and conditions of holding a seat

Before a member takes office, the ZCG administrator MUST know that member's legal identity and MUST NOT make it public solely because the member serves on ZCG, except with the member's consent or where disclosure is legally required.

An independent-contractor or equivalent compensation agreement SHALL NOT be a condition of holding a ZCG Committee seat under this ZIP. The administrator MAY require one as a condition of receiving Committee compensation.

Before taking office, and at least annually while serving, each member MUST sign a conflict-of-interest declaration provided by the ZCG administrator. Its form and content are for the administrator.

## Transition

This ZIP takes effect when its Status becomes Active. Subject to the provisions below, it applies to applications submitted, decisions made, and payments received on or after that date, including decisions and payments relating to applications submitted or grants approved before that date. It does not apply to payments received before that date.

A person serving on the ZCG Committee when this ZIP takes effect MAY complete the term they are then serving under the rules in force when they were elected to it. A ZCG grant approved under those rules is not affected by this ZIP.

That paragraph protects the member's seat and the awards already made; it does not suspend the requirement in "No ZCG grant funds to members" that the ZCG Committee SHALL NOT knowingly approve a ZCG grant to an associated applicant of a serving member, which applies from the date this ZIP takes effect whether or not the member concerned is completing a term under that paragraph.

The protection of a grant approved under the earlier rules lasts for the term being completed. If the member is elected to a later term, "No ZCG grant funds to members" applies during that later term to payments under such a grant that would reach the member personally, and the confirmation required of a candidate under "Candidates, disclosure, and breach" applies to that grant.

To stand for a later term, a serving or former member SHALL meet the requirements of this ZIP, including those applying to candidates.

The 12-month period in "No ZCG grant funds to members" does not apply to a person who ceases to serve on or before the end of the term they are serving when this ZIP takes effect. It applies to any person whose service continues beyond that term, and to any later period of service, and runs from the end of that person's period of service. Because consecutive periods count as one period of service, a person re-elected without a break is subject to it on finally leaving the Committee.

The association limits apply when eligibility is next determined for a seat. An association that exists when this ZIP takes effect SHALL NOT make a seat then held vacant. An association acquired after that date is subject to "Applying the association limits" above, including where the member holding the seat is completing a term under this section.

## Open questions

These are unresolved while this ZIP is in Draft.

- **Should the Dev Fund institution limit extend further than the two roles it names?** The limit covers the ZCG administrator and the Key-Holder Organizations. It does not cover an organization that has received a Dev Fund funding stream, nor one whose only connection is having received a ZCG grant. A wider version would cap members associated with any organization that has received a ZCG grant, or had an application pending, within a stated period. That would address concentration among recent grantees as well as among institutions, at the cost of restricting a larger and less clearly bounded set of people.

- **Should a subsequent career move make a seat vacant?** Under the current rule, a member who acquires a breaching association must disclose it within 14 days, and has 30 days from publication of the disclosure, or of a determination where the association is disputed, to cure the breach. If it remains at the end of that period, that member's seat becomes vacant without any further decision being required. Under the named list this could only be triggered by joining one of three organizations. Under a general rule it can be triggered by taking a job anywhere a colleague already works, including at an organization with no Zcash role. An association arising only through a relative's position cannot vacate a seat, for the reason given in "Why a relative's position cannot cost a member the seat" below. It is unresolved whether that automatic consequence is preferable to a longer cure period, grandfathering for the remainder of the term, or a narrower scope.

- **Should regular co-applicants of a member be treated as associated applicants?** This ZIP stops ZCG funds reaching a member, including by payment from another applicant's grant, and requires candidates to disclose grants on which they were named as an applicant, owner, or team member. It does not stop a member's collaborators receiving grants in their own right where they have not paid the member. Treating collaborators as associated applicants would close a further route, at the cost of excluding people who hold no seat and who may work independently of the member, and of discouraging the collaboration ZCG exists to fund. "Regular co-applicant" would also have to be defined.

- **Should the integrity rules apply to the Coinholder-Controlled Fund as well?** This ZIP applies to the ZCG Committee only. The composition limits, the grant bar and candidate disclosure have no analogue in a fund decided by coinholder vote, and paid review there would need a budget ZIP 1016 does not provide. But disclosure of interests by the Key-Holder Organizations administering the fund, a check for overlap with work ZCG has already funded, and published reasons for each award require no seats and no candidacies, and could be stated for both funds in the same terms. Whether they should be, and whether this ZIP or an amendment to ZIP 1016 is the right place for them, is unresolved.

- **Should a competing interest in the same software be a conflict?** This ZIP treats only financial interests as conflicts, and requires a member who recently held a ZCG grant on the same software to disclose it without recusing. A member funded for one design of a project may still decide applications for a rival design of the same project. Treating that as a conflict would reach a real interest, but its direction is often unclear, it cannot be stated as a figure, and it would remove technical members from the decisions their knowledge is most needed for.

- **Is the cut-off for a pending application in the right place?** "Applications pending before candidacy" allows an application that predates both the opening of nominations and the announcement of the member's candidacy to be decided on its merits by the other members, with the resulting grant then treated as one approved before the period of service began. An application filed after the earlier of those dates cannot be approved while the member serves, and the delay can run for a full term even though the applicant has no say in the matter. Requiring the application to be decided before the member is seated was rejected because it manufactures a deadline-driven decision on a grant and hands it to an outgoing Committee. It is unresolved whether the two-date cut-off is the right line, whether an application filed during a nomination window by an applicant who had no connection to any candidate at the time should also qualify, whether there should be a time limit on the freeze for applications that do not qualify, and whether the rule should distinguish applicants a member controls from applicants that have merely paid the member.

- **Is 12 months the right period after a period of service ends?** The period is intended to stop a member approving a program of work and then joining the grantee to deliver it. In that period no part of a ZCG grant may reach the former member. They may apply, and may be named in another applicant's application, provided in each case that they notify the administrator and no money reaches them, and they owe no duties in respect of associated applicants. A longer period restricts people who no longer serve and who no longer have any influence over the Committee; a shorter one makes the arrangement easier to time around. What remains open is the length rather than the content. Applying and being named were both prohibitions in an earlier draft and are now disclosures, for the reason given in "Why 12 months after a period of service ends" below, which leaves payment as the only thing the period forbids.

- **Are the other serving members the right body to determine a disputed association?** Where a member states that an association does not meet the definition in this ZIP, the other serving members determine whether it does, and if no determination is published within 30 days the association is treated as not meeting the definition for the remainder of that member's term. That keeps the question inside the Committee and requires no outside adjudicator, but it makes colleagues the judges of each other's eligibility, and the default on inaction favors the member whose seat is at stake. The alternatives are determination by the ZCG administrator, which gives the administrator a say in Committee composition, or leaving the question to the electorate at the next election, which is what the earlier draft did and which left the limit unenforceable mid-term.

- **Should this ZIP specify a minimum content for the annual conflict-of-interest declaration?** The declaration's form and content are left to the ZCG administrator, which is consistent with leaving administration to the administrator. It also means the requirement guarantees a signature rather than information, and can be satisfied by a declaration asking only for confirmation that the policy has been read, where an earlier annual statement required each covered person to list interests, family members, and substantial holdings. A minimum content limited to the matters this ZIP already requires to be disclosed would close that without prescribing a form. It is unresolved whether that is preferable to leaving the content with whichever organization administers the program.

- **Should a successor organization inherit its predecessor's position?** Under a general one-per-organization rule, two organizations are treated as one only where they are under common control. Where a team moves from one organization to a newly formed one, as happened when work previously performed at ECC moved to ZODL [^zodl-about], the two are separate organizations and each may hold a seat. It is unresolved whether organizational succession of that kind should be treated as continuity for the purposes of the limit.

- **Should an interest arising through a family member be published without naming them?** This ZIP permits anything that would identify an immediate family member to be disclosed to the ZCG administrator in confidence, or published without the name, provided the existence and category of the interest are stated. That keeps a person who holds no office, has not stood for election, and did not choose the exposure out of a public record, and it matches the treatment of a member's own legal identity. The cost is that a reader cannot check for themselves whether a particular grantee is an associated applicant, and must rely on the administrator having seen what the reader cannot. The protection is also weaker than it looks where the family member holds a ZCG grant, because ZCG grantees are named publicly, so a disclosure stating that an interest arises through a family member who holds a grant can often be resolved against the published list of grantees. A narrower version would withhold the name only where the family member is not themselves a ZCG grantee.

# Rationale

## Why retain an association limit?

Transaction-specific recusal does not prevent several members from the same organization from influencing priorities, applicant discussions, requests for proposals, or grants that indirectly complement or compete with that organization's work. The historical Major Grants design therefore used recusal and a composition limit together [^major-grants-thread] [^zip-1014]. ZIP 1015 retained both and extended the composition limit to FPF [^zip-1015].

The association limit is consequently a structural independence rule, not a substitute for ordinary conflict recusal.

## Why replace the named list?

The existing list reflected the organizations present when the rule was written. A rename and a reorganization have since shown two different ways such a list fails [^sovright-rename] [^zodl-moving-forward]. The second is the instructive one: the rule was not amended and no community process was involved, yet what it restricts changed, because the organizations it named settled their own affairs between themselves. The key-holding role shows the cost from the other side. An adopted ZIP names the Key-Holder Organizations as the Zcash Foundation, the Electric Coin Company and Shielded Labs [^zip-0271]. The organizations now operating the Coinholder-Controlled Fund are the Zcash Foundation, Shielded Labs and Zcash Open Development Lab [^cdrgp-keyholders], and a draft ZIP has been brought forward to address the Key-Holder Organizations [^keyholder-zip]. That is the position a named list produces: the practice moves, somebody must write a ZIP to catch up, and until it is adopted the adopted text and the operating reality disagree.

A general one-per-organization rule preserves the same principle without repeatedly deciding which current organizations deserve to be named, without requiring an amendment each time one changes, and without leaving the content of the rule in the hands of the organizations it binds.

The rule remains one person, rather than zero, because the existing design deliberately allowed Committee members with ecosystem affiliations while preventing the same organization from occupying multiple seats. The history of that choice is set out below under "Why this definition of association?".

## Why the institutional limit names roles and not organizations

The limit reaches the ZCG administrator and the Key-Holder Organizations, and nothing else.

Those are roles rather than organizations. ZIP 1015 and ZIP 1016 create them, and this ZIP applies the limit to whichever organizations perform them at the time.

That has to be said expressly, because a role whose holders are listed in an adopted ZIP can go stale in exactly the way a named limit does. It already has. An adopted ZIP names the Key-Holder Organizations as the Zcash Foundation, the Electric Coin Company and Shielded Labs [^zip-0271], while the organizations operating the Coinholder-Controlled Fund are the Zcash Foundation, Shielded Labs and Zcash Open Development Lab [^cdrgp-keyholders]. On the adopted list alone, this limit would count an association with an organization that holds no keys and is winding down, and would not count an association with one that holds them, which is the opposite of what the limit is for. Tying it to performance of the role closes that, and means the limit does not wait on another ZIP being written to catch up.

An earlier form of the limit also covered any organization that received a Dev Fund funding stream. That was dropped for three reasons. It had no time limit, so an organization that held a stream once would have remained within the limit permanently, which is the defect the 12-month window elsewhere in this ZIP exists to avoid. Worked through, it resolved to the same four organizations named in ZIP 1015, so it rebuilt by description the list this ZIP removes. And the ZIP 1016 streams end at the third halving, after which the limb would have had nothing left to refer to.

## Why a majority must be free of institutional association

The one-per-organization rule prevents any single organization from holding more than one seat. It does not prevent every seat being held by someone associated with a different organization, and on its own it would permit a Committee on which nobody is independent of the institutions that control the Dev Fund.

That is a loss against the arrangement ZIP 1014 established, not an improvement on it. The named limits allowed at most one ECC associate and at most one ZF associate, so three of five members were associated with neither, and the compromise was presented at the time as producing a mostly independent committee [^major-grants-thread] [^zip-1014]. Replacing named organizations with a general rule preserves the one-per-organization limb and discards that guarantee. The limit in this ZIP restores it, in a form that does not depend on which organizations happen to exist.

The limit is scoped to institutions holding a defined role in the Dev Fund rather than to organizations generally, and the scope is doing necessary work. A cap on members associated with any organization at all would disqualify anyone with a full-time job, a directorship, or a significant holding in anything, which is not a conflicts rule but an unpaid-amateur rule, and ZIP 1015's compensation provisions point the other way. The concern ZIP 1014 addressed was never that members had employers. It was that the organizations receiving and administering the Dev Fund could come to constitute the body deciding how it is spent. Scoping the limit to those organizations addresses that concern and leaves ordinary employment alone.

The risk does not depend on the institutions being under common control or acting in concert. Separate organizations can share institutional interests, preferences about development priorities, and views about which work should be done and by whom. A Committee on which those interests constitute a majority may be more inclined to fund work that complements the existing institutions than work that competes with them or challenges their choices. ZCG was established in part to provide independent teams with a source of funding outside those institutions.

There is a further reason for preserving that independence under ZIP 1016 [^zip-1016]. The Coinholder-Controlled Fund and ZCG are distinct mechanisms for allocating development funds. The Key-Holder Organizations participate in the administration of the former, and the ZCG administrator administers the latter. Without the institutional limit, people associated with those organizations could also constitute a majority of the Committee deciding ZCG grants. The two funding mechanisms would remain distinct in the ZIPs while the institutions exercising authority over them would overlap substantially.

Neither the grant bar nor recusal addresses that risk. A decision may favor an institutional interest without conferring a financial benefit on a member or creating a conflict requiring recusal. Nor does electing members through different electorates necessarily answer it. Both electorates could elect people associated with the same set of institutions. The source of a member's election and their institutional associations are different things.

The objection is that these are separate organizations, whose interests need not coincide, and that the limit may exclude candidates whom the electorate would otherwise choose. Both are true. What distinguishes these organizations from other employers is not an assumption about their interests, but that they already exercise authority over the administration of the Dev Fund. The limit restricts the concentration of that authority rather than the employment of the people concerned.

The institutional limit is therefore a decentralization safeguard rather than a transaction-specific conflict-of-interest rule. It does not presume that the institutions concerned will act together, or that members associated with them will vote together. Its purpose is to preserve a majority free of those associations on a fully seated Committee, subject to the provisions governing transition and breaches arising during service.

Whether the scope should also reach recent recipients of ZCG grants, as distinct from institutions holding a role under the ZIPs, is an open question below.

## Why this definition of association?

"Full-time or substantially full-time paid work" aims at occupying what is in substance a staff position, whatever the contract calls it. The question is the place the work holds in the person's working life and in the organization's, not the size of the fee and not the label on the agreement. A person doing a defined piece of professional work, a report, a review, or advice under a limited retainer, is not materially associated however much they are paid for it, and the paid-work floor in "associated applicant" deals with the payment separately. This ZIP states no number of hours. A number would invite arrangements set just below it, and in an unclear case the better course is that the association is not made out, since the limits remove people from seats and should reach only what they plainly describe.

The definition was introduced as part of the February 2020 ECC-ZF compromise. The January 2020 draft of ZIP 1014 barred anyone with "interest in or association with the ECC" from the committee, because ECC could itself receive Major Grants [^major-grants-thread]. In the ECC-ZF negotiation document, ECC proposed replacing that exclusion with a limit of one ECC and one ZF associate, and the replacement text includes the five-category definition [^ecc-rationale-2020]. The same change appears in the first commit of the mutually agreed modifications [^zip-1014-4f5f2aa] [^zip-1014-pr324].

ECC's rationale in that document separated the association limit from conflict recusal. Excluding ECC and ZF was not needed to handle conflicts of interest, which the recusal rule already covered. Giving the two organizations some visibility into and governing authority over the committee supported transparency, accountability, and good governance. To preserve decentralization and the role of independent teams, however, their governing authority, separately or together, was to remain a minority of the committee [^ecc-rationale-2020]. ECC's public announcement of the agreement added that ECC and ZF members would act as checks on each other, and that three independent members out of five meant neither organization, alone or with the other, could control the committee's decisions [^zip-1014-final-text].

Whether that arrangement went far enough was raised early. A community poll in September 2021 asked whether ZIP 1014 should be amended to make the committee a fully independent third entity, and whether it should be able to engage operational contractors from its own funds under an annual cap [^zomg-poll-2021]. The independence of the committee from the organizations funded alongside it is therefore a question of long standing rather than a new one.

The contemporary sources cited in this ZIP do not explain why the particular categories of financial interest, full-time employment, officer, director, and immediate family were chosen. The rationale does indicate their purpose: to identify people through whom an organization could exercise governing authority on the committee, rather than people with a financial conflict in a particular grant.

Contemporary practice suggests that the underlying concept was alignment with an organization rather than employment status alone. In the first Major Grants Review Committee election, a ZF subcontractor who was not a full-time employee publicly treated his relationship as an association, obtained ZF's agreement to occupy its seat, and said that if elected he would convey ZF's perspective [^shawn-mgrc-2020]. ZF likewise described the limit as allowing at most one ECC and one ZF representative [^zf-mgrc-next-steps].

This ZIP keeps the underlying categories in ZIP 1015 [^zip-1015], but makes two clarifications needed to apply their purpose consistently. First, the paid-work limb looks to the substance of a person's working relationship rather than the legal classification used to engage them. Full-time or substantially full-time paid work therefore counts whether the person is an employee, contractor, consultant, or engaged under another arrangement. Limited or occasional paid work does not by itself satisfy that limb. It may instead satisfy the paid-work limb of "associated applicant", or require disclosure or transaction-specific recusal in a particular matter. This avoids making Committee eligibility depend on whether an organization structures equivalent working relationships as employment or contracting.

Second, the ZIP adds trustees, partners, and equivalent governing positions in organizations of other legal forms. The historical record does not mention partnerships or other legal forms; the addition applies the original principle, that people who help govern an organization count, whatever the organization's legal form. It also brings the list in line with common nonprofit conflict-of-interest drafting, which routinely names partners and trustees alongside directors and officers [^hurwit-coi]. The definition is intentionally general. Together with the definition of "Organization", it can cover structures that ZIP 1014 did not anticipate, such as a DAO, whether unincorporated or held through a legal wrapper, or a Liechtenstein Anstalt. A person with governing authority in such a body, such as a member of a council with executive powers or of an Anstalt's board of directors, holds an equivalent governing position, and the common-control rule treats a DAO and its legal wrapper as one organization.

The financial-interest limb is limited to material interests, measured by the value and proportion thresholds set out in the Terminology and discussed below. A small holding of an organization's tokens or securities falls outside it, while a holding that is a significant position in a small organization falls inside it even if its value is modest. The proportion limb is expressed in terms of equity, voting rights, or governance tokens, which matters more for token-governed organizations than it did for the companies ZIP 1014 had in view. Recurring consultancy is treated as paid work rather than as a financial interest, at the threshold that each rule sets for paid work. ZIP 1014 and ZIP 1015 left "immediate family" undefined. This ZIP defines it as a spouse or domestic partner, parent, child, or sibling, so that its scope does not have to be settled case by case.

## Why current association and common control?

The purpose is current institutional concentration, not permanent classification by professional history. Former employees may later work for independent or competing organizations, so former employment alone does not count. A past relationship may still be relevant to a particular transaction and may be disclosed for that purpose.

The paid-work element of "associated applicant" is limited to the preceding 12 months for the same reason. Without that limit, any organization that had once paid a person more than the threshold would remain an associated applicant for the rest of that person's life, which would contradict the treatment of former employment and would make the rule impossible to apply. Twelve months also matches the period used by the external test the threshold is taken from.

Common control is included to prevent the rule being avoided through subsidiaries or parallel entities. Ordinary collaboration between independent organizations is not enough.

Compensation for Committee service is excluded because otherwise every paid member could be treated as associated with the ZCG administrator, and a one-per-organization limit would make a compensated five-member Committee impossible. Grants and similar payments are excluded because an organization administering a funding program acts for that program rather than engaging the recipient.

## Why compensation bears on independence

Compensation stays where ZIP 1015 puts it. ZCAP or a successor process sets the rate and hours, and this ZIP does not set them, recommend them, or make anything turn on them. How the rate came about still bears on independence, because the pay exists to make the role attractive enough to be done properly. ZF set the first stipend against an outside market benchmark. Each later increase was argued from the hours members were actually working. And the ZEC component was proposed because it ties members' pay to ZEC's price, so that pay falls when the price falls [^zcg-compensation-2025] [^zcap-dec-2024-results]. The fixed-ZEC component also represents a broadly stable fraction of a slice denominated in ZEC, rather than a fraction that grows as the price falls. The dollar component does not have that property. A paid role built on that footing can carry conditions an unpaid one could not.

Pay was also the remedy the community itself argued for when people raised the difficulty of attracting candidates, and the present arrangement is what that discussion produced. In September 2021, when members received USD 500 a month, a proposal to pay members from ZOMG's ZEC funding drew a figure of about 87.5 ZEC per member per month, offered for discussion rather than as a rate, together with a suggestion that compensation be benchmarked against the grant programs of other foundations [^zomg-pay-2021]. A May 2023 proposal would have made the roles full-time at not less than USD 100,000 a year, on the ground that the work needs the skills of company officers, engineers and fund managers, and it asked directly whether better pay would make people more willing to stand [^zcg-pay-2023]. The objection was that people of that calibre are not available full time for that money, and that the community should look for part-time service paid in ZEC instead.

In April 2024 the incentive argument for ZEC was made again: a share of the slice gives a better incentive than a salary fixed in dollars [^zcg-pay-2024]. ZCAP adopted the ZEC component in December 2024 [^zcap-dec-2024-results].

Compensation at the time of the May 2023 proposal came to USD 20,700 a year on an annualized basis. Under the part-time arrangement now in force, annualized compensation passes the full-time figure that proposal asked for whenever ZEC trades above roughly USD 660. So the remedy argued for in public has been applied, although whether it has enlarged the candidate pool is a separate question that this ZIP does not answer. Either way it bears on any suggestion that eligibility must stay wide in order to fill the seats.

As a matter of good practice rather than requirement, candidates and serving members should disclose relationships that a reasonable observer could think relevant to independence, even where those relationships fall outside the definition above. That means:

- former employment, or substantial paid work, that ended recently;
- advisory relationships of any significance, paid or unpaid; and
- pending or recent grants from other Zcash funding programs, such as coinholder-directed retroactive grants.

Disclosure of this kind gives a reader context. It does not make anyone ineligible.
## Why a grant bar rather than recusal alone?

Recusal removes a member's vote on a particular application and nothing else. A member who recuses may still have shaped or encouraged the application before it arrived, sits with the colleagues who decide it and will decide their own matters in turn, and gives the applicant access and standing that other applicants do not have. On a five-seat Committee a recusal also removes a fifth of the decision-makers, so the conflicts that are handled honestly are also the ones that cost the Committee most capacity.

The structural reason is set out in the Motivation. Since the end of 2023 member compensation and grants have come from the same slice, so a compensated member who also receives a grant draws from that slice twice, and the second draw reduces what remains to grant. Compensation exists to make the role attractive enough to be performed properly. A role established on that basis can carry a condition that it is performed instead of being funded, which is what this section does.

Part of the compensation is paid in ZEC, which gives a member some stake in how the ecosystem fares rather than a claim fixed in dollars. That is part of what allows the role to be given latitude rather than procedure. The alignment is partial: a ZEC price reflects many things besides the quality of ZCG's grant-making, and milestone conditions mean a grant does not pay simply because work was promised. But a member who receives grants as well as compensation exchanges part of that stake for a claim on the fund itself, and whatever alignment the ZEC component was designed to create is weakened by it. The bar protects what there is.

The bar also replaces a recurring judgement with a single check. Recusal asks, for every application, whether an interest exists, whether it is material, when the member leaves the room, and how to record it. The bar is checked when a person stands and again before they take a seat, and after that the conflicted application mostly does not arrive at all. Mostly, because a member can acquire an association mid-term, and an application can be pending when a term begins; both are dealt with expressly, and both are single events rather than a question asked at every meeting. Recusal also removes a fifth of a five-seat Committee from the decision without lowering the votes needed to approve it, so a conflict handled honestly makes a grant harder to fund. The bar removes that cost.

The bar covers organizations and immediate family members because otherwise a member could simply apply through a company or a relative, and it covers intermediaries and fiscal sponsors for the same reason. One route would still be open: an unconnected grantee engaging the member. Barring a member from being named in someone else's application, or paid from someone else's grant in any role, closes it.

## Models from comparable conflict-of-interest regimes

ZCG is not subject to any of the regimes described in this section. They are set out as models of good practice for bodies that allocate other people's charitable funds, not as law applying to ZCG.

In the United States, section 501(c)(3) forbids private inurement: no part of a charity's net earnings may benefit a private shareholder or individual. The rule is absolute, allows no de minimis exception, and the penalty is loss of exempt status [^us-inurement]. Private foundations are held to more than that. Because their insiders control the assets, and so are best placed to route them to themselves, section 4941 bans self-dealing with a disqualified person outright, without asking whether the deal was fair or whether the foundation gained by it [^us-crs-inurement]. Public charities fall under section 4958 instead, which taxes excess benefit transactions and does ask whether the transaction was reasonable [^us-crs-inurement]. So the law saves its absolute rule for the case where the people deciding also control the funds. That is the case a grants committee most resembles.

In the United Kingdom, the no-profit rule provides that a charity trustee, or anyone connected to them, must not receive any payment or other material benefit from the charity they manage and administer without explicit authorization [^cc29-farrer]. It descends from Keech v Sandford (1726) and applies whether the benefit is direct or indirect [^cc29-legal]. The Charity Commission revised its guidance on 22 April 2026, after compliance cases involving alleged abuse of charitable status for private benefit rose by 23 per cent in a year, with trustees' private interests a recurring factor [^cc29-press] [^cc29-thirdsector]. The revised guidance also extends conflicts of loyalty to friendships, wider relatives, and connected persons and organizations [^cc29-stoneking].

In Singapore, the Code of Governance for charities relies on recusal: governing board members do not vote or participate in decision-making on matters in which they have a conflict of interest. Where board members are paid, the Code expects that no member is involved in setting his own remuneration and that the remuneration is disclosed [^singapore-code].

That Code governs charities rather than public office, and is cited here for its treatment of conflicts rather than for any jurisdiction's approach to paying officials, which is a separate matter addressed in the Motivation above. The position it states is close to what ZIP 1015 already provides, and it is included for the contrast rather than as the model adopted. It shows that recusal with disclosure is a recognized standard. The United States and United Kingdom positions show that where the body controls the allocation of charitable funds, the stricter rule is not recusal but prohibition, and that it reaches connected persons and controlled organizations as well as the member. That is the model this ZIP follows, and it is the reason the definition of associated applicant extends to immediate family members and to organizations under common control.

One element of the Singapore Code is substantially addressed here and is worth recording. ZIP 1015 assigns the compensation rate and hours to ZCAP rather than to the Committee, and ZCAP receives no compensation itself, so the Committee as a body does not set its own remuneration. That is not the same as saying no member has any indirect part in it: members have proposed increases in public, as the history above records, and the Code's expectation reaches indirect participation as well as direct.

## Why the grant bar reaches further than the association limit

The two rules answer different questions, so their scope differs deliberately.

The association limit asks whether an organization could exercise governing influence through more than one seat. Limited or occasional paid work does not amount to that, which is why the definition of material organizational association requires full-time or substantially full-time paid work. Compensation for work or services is expressly not a material financial interest for that test. Limited paid work may instead satisfy the paid-work limb of "associated applicant", or give rise to a transaction-specific conflict in a particular matter, and any independent stake the person holds is assessed under the financial-interest definition on its own terms.

The grant bar asks whether ZCG money could flow back to a member. That does not require control, so the definition of associated applicant counts paid work well below full time, subject to the floor described next. A member paid occasionally by an applicant does not give that applicant a second voice on the Committee, but a grant to that applicant does put ZCG funds within reach of the member.

For the same reason the paid-work element counts payments from individuals as well as from organizations. Many applicants apply as individuals rather than through an organization. A member who has been paid more than the floor by an individual applicant stands in the same relationship to that applicant as a member paid by an organization, and the distinction would turn on the applicant's legal form rather than on the economic relationship, which is what the definitions in this ZIP otherwise avoid.

## Why the thresholds are figures rather than standards

An earlier form of this ZIP defined a material financial interest as one reasonably capable of influencing a person's economic alignment with an organization. That covered the cases it needed to cover, but it could not be applied by a reader without judging the answer, and it left a candidate unable to know in advance whether a holding counted.

The thresholds are therefore stated as figures: a stake worth more than USD 10,000, or more than one per cent of an organization's equity, voting rights, or governance tokens. The two limbs do different work. The value test catches a holding large in absolute terms in an organization too large for one per cent to be reached. The proportion test catches a holding small in absolute terms that is nonetheless a significant position in a small organization, and it governs where a value cannot reasonably be determined, which is the ordinary case for an unlisted company or an illiquid token.

A figure costs something at the margin. A holding just below both thresholds may still matter a great deal to the person who holds it, and falls outside the rule anyway. This ZIP accepts that, because a rule everyone reads the same way is worth more here than a rule that gets the right answer every time and can be argued either way in most cases. The paid-work floor follows the same reasoning, and uses the same figure, so there is one number to remember rather than several.

Compensation for work is expressly excluded from the definition of a financial interest. Without that exclusion, any paid engagement above USD 10,000 would become a material financial interest, and so a material organizational association, which would collapse the distinction between the association limit and the grant bar that the next section sets out. Paid work is dealt with by the paid-work elements of each definition, at the threshold appropriate to each.

## Why the paid-work floor is set where it is

Counting paid work of any amount would put a member in breach because they had once been paid a trivial sum by an applicant, and would catch organizations a member barely remembers dealing with. A floor is needed, and existing conflict-of-interest regimes supply a range for it.

The closest analogue is the Internal Revenue Service test for whether a member of a nonprofit governing body counts as independent. A member is not independent if the organization, or any organization related to it, paid them more than USD 10,000 as an independent contractor during the year. Reimbursed expenses, and reasonable pay for board service itself, do not count toward that figure [^irs-990-instructions]. The same USD 10,000 appears again as the point at which a business transaction with an interested person must be reported: a single transaction above USD 10,000, or above one per cent of the organization's revenue if that is greater, and likewise pay above USD 10,000 to a family member of such a person [^irs-990-schedule-l].

The listed-company standards sit an order of magnitude higher. Under the New York Stock Exchange's independence test, compensation from the listed company exceeding USD 120,000 to a director, or to an immediate family member, in any twelve-month period within the preceding three years precludes a finding of independence, subject to specified exceptions including remuneration for board service. Nasdaq applies the same threshold and measuring period, with its own exceptions [^nyse-303a] [^nasdaq-5605]. These are classifications of independence rather than bars on serving.

This ZIP takes the nonprofit figure rather than the listed-company one. ZCG gives away funds it holds on restricted terms, the sum at issue is small next to the grants being decided, and the point of the rule is to stop ZCG money returning to the people who decide where it goes. Two features of the Internal Revenue Service test come with the figure: aggregation across organizations under common control, and the exclusion of pay for the governing role itself and of expense reimbursement. Those exclusions already follow from what counts as a ZCG grant. The definition of associated applicant repeats them so that the floor is unambiguous.

The measuring period is deliberately not the same. The Internal Revenue Service test runs on the organization's tax year, and this ZIP uses the twelve months before the relevant date instead. A fixed year boundary can be worked around by splitting payments across it, and ZCG's candidates, members, and the applicants concerned share no tax year with one another, so a rolling period is both harder to time around and the only one that means the same thing for everybody.

Cayman Islands law, which governs the current ZCG administrator, does not supply a floor. It requires a director with a material interest in a contract or arrangement to declare it at the earliest practicable meeting, and articles commonly exclude such a director from voting and from the quorum, resting on the fiduciary rule against placing oneself in a position of conflict [^cayman-directors-duties]. That is a materiality-and-abstention model, and it is the model "Transaction-specific conflicts of interest" above already follows. It answers how a conflict is handled rather than when paid work is large enough to count, so the figure has to come from elsewhere.

The limb counts what has been paid, not what has been promised. A contract is a promise, and a member who has signed one for USD 50,000 but has been paid USD 8,000 has received USD 8,000. Counting the commitment instead would make this ZIP reach into agreements it has no business in, and it would turn a checkable figure into an argument about what a contract is worth. The consequence is that a large contract paid in instalments crosses the floor when the money crosses it, which is the point at which the money has actually reached the member.

The figure is a fixed amount and is not indexed. Fixed amounts erode with inflation, and the Internal Revenue Service has left USD 10,000 alone since it introduced the test. A fixed amount still fits here, because nothing else in this part of ZCG's governance is indexed either. Committee compensation is a fixed amount too, and someone has decided every change to it rather than deriving it from a formula: USD 500 per month, then USD 1,500, then a refused request for USD 3,000, then USD 1,725, then USD 1,725 plus 10 ZEC [^zcg-compensation-2025] [^zcap-dec-2024-results]. Setting the floor as a proportion of that compensation would tie it to the ZEC price rather than to prices in general, which is not what a materiality threshold is meant to track. If the figure stops being the right one, it can be changed the same way the compensation beside it has been changed.

## Defaults rather than duties

A requirement that depends on somebody choosing to act waits on that choice. The key-holding roster is the plainest example available: the organizations operating the fund changed in early 2026 [^zodl-moving-forward], and late in the year the adopted text still named the earlier set while a draft ZIP to address it was being worked through [^zip-0271] [^keyholder-zip]. Nobody did anything wrong. The rule simply could not update itself, and so it was wrong for as long as it took somebody to find the time.

This ZIP is drafted to avoid that wherever it can, and the first rule it follows is about clocks.

Enforcement periods in this ZIP run, wherever possible, from public facts rather than from an official act, so that administrative inaction cannot indefinitely postpone a consequence. Where a determination is necessary, the ZIP provides a default if none is published within the stated period.

That is not universal, and it should not be read as though it were. Where an association becomes public otherwise than by the member's own disclosure, the period runs from the date it first became public, however it became public, rather than from the later date on which the administrator publishes it. But a disputed association and disputed reasonable steps both run from publication of the determination, because until the question is settled there is no fact to run from, and an undisclosed fact may not be public at all. Each of those carries a default after 30 days, so a determination nobody publishes cannot hold the question open indefinitely.

Consequences otherwise follow from facts that can be checked from outside rather than from findings somebody must make. Where a question cannot be reduced to a fact, this ZIP requires a determination by the other serving members rather than leaving it to assertion, and each such determination carries its own default: if none is published within 30 days, a disputed association is treated as falling outside the definition for the remainder of that term, and disputed reasonable steps are treated as having been taken. So even there, nothing waits indefinitely on a decision that may never come.

A prohibition has to be judged by what it prevents and what it costs the people who intend to comply with it. Where it is easily evaded, and its principal effect is to prevent an honest person from doing openly what a dishonest person can still do in private, disclosure may be the better rule. This ZIP uses disclosure in those cases and reserves prohibition for the conduct it is intended to prevent.

Cures are limited to what the affected person controls, so no outcome turns on a third party's cooperation. And where a fact cannot be established, the default is that nothing happens and the question waits for the next election, rather than that someone loses a seat.

That shape has a second benefit. Almost every duty it avoids would otherwise have fallen on the ZCG administrator, which is not party to the ZIP process and has not agreed to any of this. That administrator is also small. FPF has described itself as having two board members and a Supervisor, a role Cayman law requires to be filled by a licensed lawyer, with administrative and operational support from two people whose time it describes as their own, all decisions made by the board, and no executive officers [^fpf-board-2025] [^fpf-support-2025]. A duty that waits on an act by a body of that size is not waiting on indifference. It is waiting on the attention of two volunteers.

This minimizes reliance on administrative action rather than eliminating it. The administrator still checks eligibility against organizations disclosed to it in confidence, publishes disclosures, determinations, confirmations and notifications, holds a member's legal identity without publishing it, and provides the annual declaration. What the drafting avoids is making a right or a consequence depend on the administrator exercising a judgement, or on its acting at all.

The cost is that a default is blunter than a judgement. A rule that cannot weigh the circumstances will sometimes reach a case it need not have, and will sometimes miss one it should have caught. This ZIP accepts that, because the alternative is a rule that is correct in principle and dormant in practice, waiting on somebody's diligence.

## How a mid-term breach is enforced

A mid-term breach has a self-executing consequence, and a self-executing consequence needs a date to run from. It would be possible to give the ZCG administrator the job of determining whether a breach exists and whose association arose later, with a right to be heard first. This ZIP does not, because that would add an adjudication to a body that is not party to the ZIP process. Where a judgement is unavoidable it falls to the other serving members instead.

Three features keep that consequence from becoming a way to remove people on an allegation. The period runs from the date the association first became public rather than from the administrator's act, so a slow or unwilling administrator cannot stop the clock and a member gains nothing by staying silent; without that, disclosure would be the costly act and concealment the safe one, which is the objection this ZIP makes to recusal. Where a member states that the association does not meet the definition, the other serving members determine the question, that member takes no part beyond supplying facts, and if no determination is published within 30 days the association is treated as falling outside the definition for the remainder of that term. And a member may require a response to be published alongside anything the administrator publishes about them, so that the record is not made up only of other people's accounts.

That leaves one judgement which cannot be reduced to a fact: whether a given relationship meets the definition. It is better made by the people who have to sit with the result than by a tribunal this ZIP would have to invent, and the 30-day default means an unmade decision cannot be used to hold a seat hostage in either direction.

A mid-term breach may arise because a sitting member takes a new job or office. The other member was already there. So the member whose association arose later is the member who moved, that member knows it before anyone else, and the rule can simply require them to say so. The cure period then runs from the publication of their disclosure, or from publication of a determination where the definition is disputed, both of which are dates on the public record. Where the association becomes public otherwise than by the member's disclosure, the period runs from the date it first became public, however it became public, subject to the provision for a disputed association.

Two safeguards follow from treating the rule as self-executing. A seat never becomes vacant retroactively, and past decisions of the Committee are not invalidated by a breach that had not yet cost anyone a seat, because a self-executing rule should not cast doubt on grants already made. And where two members acquired the breaching associations at the same time, or the sequence cannot be established, neither seat is removed; the limit applies when eligibility is next determined for either seat. Sequence is a question of fact that a default rule can simply leave alone, and leaving both seats in place for a term is better than removing one on a coin toss.

## Why the duty falls on the member and not on applicants

The bar could be written as a disqualification: an associated applicant is ineligible, an application in breach is refused, an approval in breach is void. An earlier draft of this ZIP did exactly that, and it does not work.

Whether an organization is an associated applicant of a member turns on facts the organization often cannot know. A member's family relationships may be disclosed to the ZCG administrator in confidence. The paid-work limb depends on what a member has been paid and by whom. A directorship or a client acquired mid-term need not be public at all. So an applicant could be ineligible, spend months preparing, and be refused for a relationship nobody told them about, or be funded and then have the award unwound. Fixing that by publishing a register of every member's associations would give up the privacy this ZIP otherwise protects, and would still be incomplete.

A disqualification rule is also open to abuse. A member who wanted a competing project out of the running could make it ineligible for the rest of their term by taking more than USD 10,000 in payments from it, or by joining its board. Casting the rule as a duty on the member does not remove that manoeuvre, because the Committee still may not approve an application from an applicant the member has made themselves associated with. What it changes is where the cost falls. The applicant is not made ineligible, the application is not refused, it may be withdrawn without prejudice to a later one, and it may be approved once the relationship ends; while the member must disclose what they have done and take reasonable steps about it.

So the requirement binds the member. No applicant is made ineligible, no application is refused and no grant revoked on this ground, and payments already made stand. If grant funds reach a member personally, the member repays them. If they reach an organization or relative associated with the member, the member repays what arrived after they knew or should have known, because a member cannot be made to repay money they never received and had no way to learn about. In either case the member must take reasonable steps to stop the rest. The seat turns on the amount that reached the member personally and on those steps; the amount that reached an associated applicant is a debt to ZCG and does not bear on the seat, so no argument about when a member learned of a breach can cost an elected member the seat. The Committee may not knowingly approve such a grant, so the other members carry a preventive duty, but the consequence falls on the member.

The loss of the seat does not depend on what the member knew. An earlier draft vacated the seat where the breach "was knowing", and nothing in this ZIP appoints anyone to decide whether it was. That would have removed an elected member on an assertion about their state of mind, with no finder of fact and no appeal, which is a worse thing than the conduct it was aimed at. The trigger is therefore what the member can actually do: repay what this section requires, and take reasonable steps to stop the rest. A member who does both keeps the seat whatever they knew, and a member who does neither loses it whatever they knew.

Repayment is a question of fact, and an amount either arrived or it did not. Whether reasonable steps were taken is not, and the same objection would apply to it if this ZIP left it unanswered: a member who had done nothing could assert they had done enough, and an opponent could assert the opposite and treat the seat as already vacant. So where that is disputed, the other serving members determine it, the affected member supplies facts but takes no part, the determination is published, and the period before a seat becomes vacant runs from that publication. If no determination is published within 30 days the member is treated as having taken the steps, which keeps the question from being left open indefinitely and leaves the repayment duty untouched. That is the same machinery, and the same default, as a disputed association under "Applying the association limits" above.

What the member cannot do is make somebody else give up a grant. An earlier draft required, as a condition of keeping the seat, that no further part of the grant could reach an associated applicant. A member has no power to deliver that where the grantee is an employer or a relative's company, so the condition would have removed an elected member for a third party's refusal. The condition is therefore what the member controls, and the pressure on the member is financial instead: while payments continue to an associated applicant the member knows about, the amount the member must repay continues to grow, so the member may persuade the grantee to stop, pay for it, or give up the seat, which ends that duty altogether, as "Why giving up the seat ends the duty for other people's money" below explains. That choice is the member's, which the loss of the seat for another party's decision was not.

The repayment duty for amounts reaching an associated applicant ends with the period of service, and the 12-month tail reaches a grant paid to the former member personally. The tail exists to stop a member approving a program of work and then joining the grantee to deliver it, which is a payment to that person. Extending it to an associated applicant would leave a former member liable for a year of payments to an organization they do not control and cannot leave, which resignation would not end, and no one should accept a seat on those terms.

The cost is that a grant could be paid before anyone notices, and be unwound through repayment rather than blocked in advance. That is the better trade. Repayment and loss of a paid seat fall on the member who caused the problem, where a refusal falls on an applicant who did nothing.

## Why giving up the seat ends the duty for other people's money

A member who has repaid what reached them personally, and who cannot persuade an independent grantee to return the rest, has three things they can do about it: pay a sum they never received, persuade someone they do not control, or give up the seat. Only the third is in their own hands.

So the third one ends it. Where the seat becomes vacant, the duty to repay what reached an associated applicant stops, and so does the duty to take steps about a grant the person no longer has any part in deciding. What does not stop is the duty to repay what reached the member personally, which survives the seat and runs on through the period after service. Otherwise the rule would invite a member to take the money and resign.

That line is the same one the rest of this ZIP draws. What you received personally, you repay, whatever happens to your seat. What somebody else received remains a liability while you hold the seat, but that liability ends when you leave. Non-payment of that liability does not by itself vacate the seat; what does is failing to repay your own receipts or to take the steps this section requires. Both of those are acts the member can perform alone, and neither depends on a third party's cooperation, which is what "Defaults rather than duties" above says of every cure in this ZIP.

It also keeps the pressure where the pressure belongs. The clause exists so that a member cannot route funds to a connected organization, keep their own hands clean, and carry on sitting on the body that approved it. Extinguishing the debt on departure does not weaken that. The member still has to disclose the breach within 14 days, and still loses the seat if they do nothing. What they no longer carry is an open-ended personal liability, with no ceiling and no relation to any benefit they received, for a decision another organization made and can refuse to undo.

The cost is that a member willing to give up the seat can let the money stay where it went. That is a real gap, and the answer to it is not this clause. It is that the ZCG Committee may not knowingly approve such a grant at all, and that duty falls on the other members, so the money only moves where they have been deceived or have agreed. The disclosure requirement and the public clocks are what make the first of those expensive, and the composition limits are what make the second harder to arrange.

## Why a relative's position cannot cost a member the seat

"Material organizational association" reaches a person who is an immediate family member of someone holding one of the listed relationships. Without the carve-out above, a member's seat could become vacant because a sibling took a directorship at an organization where another member already works. The member would have done nothing, and the only cure available would be to persuade a relative to give up a job.

That is the defect this ZIP rejects everywhere else. The grant bar was written so that the member's obligations are limited to what the member controls, and so that a seat never turns on a third party's refusal, as "Why the duty falls on the member and not on applicants" above explains. The association limit had been left with the opposite effect, and for a cure the member has no power to deliver.

The carve-out keeps the limit without that consequence. The association must still be disclosed within 14 days and published, so the position is on the record. It still counts when eligibility is next determined, so a member cannot be re-seated while it persists and a candidate cannot be seated into it. What it cannot do is remove a sitting member mid-term for a relative's career decision.

The limit loses little by this. Its purpose is to stop one organization holding more than one seat, which is about an organization's influence over the Committee rather than about kinship, and a relationship held through a relative is the weakest form of that influence. Where a relative's position gives rise to money rather than influence, the grant bar reaches it directly and does not depend on this section at all.

## Why an existing grant may keep running

The pre-seat confirmations let an elected candidate take a seat on the footing that no part of an existing grant will reach them. Without more, the in-service duties would then contradict that footing. The member must take reasonable steps to stop an associated applicant receiving a ZCG grant, and must repay what reaches an associated applicant once the member knows of it, and a member who has just given that confirmation knows of it on the first day. So the confirmation would have been a trap: take the seat on those terms, and start accruing a liability for every milestone the grantee is paid.

The continuation rule above resolves it in the direction the confirmation already pointed. An award approved before the member's service began may be paid out as approved, to the grantee and to everybody except the member, and that payment is not the member's breach and costs the member neither money nor the seat. The member may also keep working on the project, so long as they are not paid for it.

This matters beyond the initial transition. In every later election there will be candidates who lead funded work, and the alternative is that a project loses its funding, or its other contributors lose their payments, because one of its people won a seat. That would punish a grantee and its staff for somebody else's election, which is the result this ZIP has otherwise been written to avoid.

The limits are the ones that matter. Nothing new may be approved for an associated applicant while the member serves, because the earlier approval of one award is not an advance approval of the next. And a grantee may not pass any part of a payment to the member, whenever the grantee received it, so a grant paid in October cannot become the member's salary in February.

## Why an application pending before candidacy may still be decided

Without "Applications pending before candidacy" above, this ZIP would treat two applicants a day apart entirely differently. An award approved the day before a member's period of service begins may be paid out for the whole of that service. An application merely pending on that day could not be approved at all while the member served, so it would fail for a year because of an election result rather than on its merits. That is the outcome "Why an existing grant may keep running" above rejects, and this ZIP should not inflict it in one place while refusing it in another.

The cure is to treat the two alike. An application filed before the person was a candidate was not written by a member, was not shaped from inside the Committee, and arrived with no prospect of office behind it. Deciding it on its merits, with that member taking no part, leaves untouched the thing this ZIP protects, because the member remains barred from any part of the proceeds. The grantee and its other contributors are paid and the member is not.

The date condition does the work, and it takes two dates rather than one. Candidacy announcement alone would be gameable in one direction: file the application, announce a few days later, and the application would qualify as predating the candidacy. The opening of nominations is fixed by the election process rather than by the candidate, so requiring the application to predate both excludes the whole of the cycle in which the person stood. An application submitted after the earlier of those two dates receives no exception at all.

This ZIP says elsewhere that recusal alone is not a sufficient substitute for a bar, and that remains true. The objection to recusal is that it fails as a standing arrangement: a member who recuses may still have shaped the application before it arrived, sits with the colleagues who decide it, and will decide their matters in turn. None of that describes a single application filed before the person stood for election and decided once in their absence. Recusal is inadequate as a permanent substitute for the bar and adequate as a transitional mechanism for an application that predates the candidacy.

## Why the rule is strictest where the member is the grantee

The continuation rule assumes a grantee distinct from the member. It permits an existing award to be paid to the grantee and to everyone except the member, so what it protects is the organization, its staff, and its other contributors. Where the member is the grantee, funded in their own name, that rule gives nothing, because there is nobody else to pay. A person in that position who takes a seat stops being paid from the award.

That asymmetry is deliberate. What this ZIP addresses is ZCG funds reaching a person who decides where ZCG funds go, and that is at its plainest when the grantee and the decision-maker are the same person. There is no organization in between, no other staff, and no separation at all between the award and the decider's income. Where the money stops at an organization, the member can be taken out of the payment while the work carries on, so the rule takes the member out and leaves the work funded. Where the member is the grantee, there is nothing to take out.

The comparison with an organizational association is less favorable to the organization than it first appears. A member associated with a funded organization is restricted too. The restriction simply falls later, and on the organization's next award rather than on the member's own pay: while that member serves, the Committee may not approve a new grant, or an extension, renewal, increase, or new milestone of an existing one, to that organization. Where an organization is funded on annual plans, that is a funding round forgone for the length of the term. So neither position is unrestricted, and the difference lies in what each gives up. An individual grantee gives up payment from an award already made. A member associated with an organization gives up that organization's next one.

In neither case is the choice between the seat and the work. The work can continue, and this ZIP leaves more than one way to fund it. An individual grantee who takes a seat MAY keep contributing to the funded project without payment, and MAY be funded through a program this ZIP does not reach, as "Good work can still be funded" below sets out. What is not available is payment from ZCG funds while sitting on the body that awards them, and that includes payment for review under "Paid technical review" above.

## Why a payment from mixed funds counts

Most grantees hold ZCG grant funds alongside donations, revenue, or awards from other programs, often in one treasury. A rule that turned on whether a particular payment was "part of a ZCG grant" would therefore be unenforceable wherever a grantee has any other income: the payment cannot be traced, and the answer would be whatever the parties found convenient. That is the easiest way around this ZIP, and it does not require anyone to act in bad faith.

The presumption puts the question to the only party that can answer it. A grantee knows what it holds and what it paid out, and can rebut the presumption with its own records. A member cannot audit a grantee's accounts, and requiring them to would impose a duty they have no means of discharging, which is the defect this ZIP avoids elsewhere. So the member's obligation is to ask rather than to establish, and a grantee's answer protects them.

The practical effect is that where nobody can say, the payment counts. That is the conservative result, it is cheap for a member to comply with, and it leaves the incentive in the right place: a grantee that wants to pay a member from non-grant funds has a reason to keep records that show it.

## Why the bar does not reach payment for administering ZCG

ZIP 1015 funds the administration of the ZCG program from the Discretionary Budget, and expressly lists administration services provided by FPF among the expenses it covers [^zip-1015]. ZIP 1015 also permits one serving member to be associated with the ZCG administrator.

A grant bar drawn without care would therefore stop ZCG paying its own administrator whenever an administrator-associated member sits, because the administrator would be an associated applicant of that member. The definition of ZCG grant accordingly excludes payment to the ZCG administrator for administering the program, alongside the existing exclusions for Committee compensation and travel reimbursement. Other Discretionary Budget payments remain within the definition, so a payment to a consultant or vendor that is an associated applicant of a member engages this section in the same way as a grant.

## Why 12 months after a period of service ends

The period addresses the case that recusal and in-service prohibition cannot reach: a member who approves a program of work and then joins the grantee to deliver it. Without it, the bar can be satisfied by waiting until the term expires.

It is the only part of this ZIP that restricts a person who no longer holds a seat, and even there it restricts the former member rather than any applicant, so it is deliberately bounded. It runs from the end of the period of service rather than from each decision. It does not reach a person who leaves at the end of the term they are serving when this ZIP takes effect, and because consecutive periods count as one period of service, a member re-elected without a break becomes subject to it only on finally leaving the Committee. The length is an open question.

Within that period, applying for a grant and being named in somebody else's application are disclosures rather than prohibitions, for the reason given in "Defaults rather than duties" above. Barring either costs the honest the most and the dishonest nothing. A former member who wants to help a project is struck off its team list for a year, and the applicant is left choosing between describing its team accurately and describing it completely, over a relationship it had no part in creating. A former member who wants funding for work beginning after the period ends is stopped from asking, even though no money could reach them within it. Meanwhile an arrangement actually designed to pay a departing member needs neither the name on the form nor an application filed inside the period: it can wait until month thirteen, or be filed by somebody else.

It also puts the observable fact on the record rather than the unobservable one. Applications are public; who is paid inside a grantee is not. A notification published by the administrator tells the community that a person who was deciding grants a month ago is now on a team applying for one, which is the thing worth knowing, and which a prohibition would have hidden by keeping the name off the paper. The limb that describes an actual harm, money reaching the former member, is untouched.

What this does not do is make the notification itself strongly enforceable, because a former member has no seat to lose.

The enforcement is at the door on the way back in. A candidate must disclose every ZCG grant naming them as applicant, owner, or team member that is active or was approved in the 12 months before the disclosure deadline, and a failure to make that disclosure costs eligibility. So a former member who applies without notifying may have deferred the disclosure rather than avoided it. The catch is not complete: it depends on the person standing again, and on the application having become an award that is active or was approved within the 12 months before the disclosure deadline. An application that never becomes an award may never be caught at all. The real choice in this part of the ZIP is which facts become public, and disclosure produces more of them than a prohibition nobody can police.

## Why barring members does not exclude technical expertise

The strongest objection to the grant bar is that it removes the people who understand the work. A committee allocating funds to engineering needs engineering judgement, and the engineers who have it are the people most likely to want ZCG funding. Exclude them and the Committee is left deciding what it cannot assess.

The objection assumes that technical judgement has to occupy a seat. It does not. ZIP 1015 already authorizes the Discretionary Budget to pay independent consultants for expert review of grant applications, and to develop requests for proposals [^zip-1015]. So expertise can be bought for the application that needs it, from the person best placed to give it, at a price set against the work rather than against a seat. What the Committee then needs is enough judgement to commission the right review and to read the result, which is a different and more common skill than the ability to audit a codebase.

The distinction between technical assessment and the allocation of funds was raised in May 2023, when Josh Swihart suggested restructuring ZCG so that separate teams handled engineering evaluation, outreach and alliances, and treasury management and strategic direction [^zcg-restructure-2023]. That supports drawing the distinction, although it is not the arrangement this ZIP adopts, which draws it without creating further standing bodies. The power to buy review has existed throughout. So "Paid technical review" above moves it from permitted to expected where the Committee lacks the expertise to assess an application, while leaving the Committee to judge when that is the case.

Paid review has three further properties that a seat does not. It adds assessment capacity without enlarging the Committee or creating a further body, so it does not dilute the electoral mandate of the seats or add another standing group whose own composition and conflicts would then need governing. The engagement is temporary and specific to one application, so the reviewer acquires no vote, no continuing position, and no influence over later decisions. And it gives a person who builds in the Zcash ecosystem a way to be paid by ZCG for commissioned expert review rather than for work on a project of their own, which matters because the grant bar restricts the seat rather than the profession. A builder who is ineligible to sit remains eligible to hold grants, to apply for more, and to be paid for review of other applicants' work.

Bought expertise also introduces a conflict of its own, since a reviewer may hold grants or be competing for the same work. "Paid technical review" above therefore requires disclosure by the reviewer, prohibits a person reviewing an application made by them or by an associated applicant of theirs, and requires the Committee's record to state whether paid review was obtained and whether an interest was disclosed. Without those, the objection would simply move from the people voting to the people advising them.

A serving member cannot be paid for that review, and the reason is the main rule rather than a separate policy. Review is a contract paid from the Discretionary Budget, so it falls within the definition of a ZCG grant, and no part of a ZCG grant may reach a serving member.

Stated as its own prohibition it would still be right. A commissioned review is a different thing from a grant-funded project: it is sought by the Committee, priced by the Committee, and does not go through an application anyone competes in. Review engagements and their cost do appear in ZCG's public reporting, so this is not a payment nobody can see, but it is a payment the Committee arranges for itself rather than one an applicant asks for. It is also unnecessary. Paid review exists to buy expertise the Committee does not have, and a member who has that expertise applies it from the seat, where they are already paid to assess applications.

This is the one place the rule leaves the Committee worse off, and the cost is accepted rather than hidden. If the best-qualified reviewer in the ecosystem holds a seat, ZCG cannot buy a deep review from them, and the work is done from the seat or not at all. A seat is a paid office for exercising judgement. Where the work exceeds what the office pays, the answer is to change what the office pays, not to top it up from the funds the Committee allocates.

A former member within the 12-month period is in the same position, and for the same reason. Review is a payment from ZCG funds, and the period prohibits ZCG funds reaching the former member whatever the payment is for. Leaving office does not convert a barred payment into a permitted one. Someone who is not a member and is not within that period may be commissioned, subject to the reviewer rules above.

The Specification states the bar on serving members expressly even though the definition of a ZCG grant already produces it, so that narrowing that definition later does not quietly reopen the route.

## Good work can still be funded

This ZIP does not stop work being funded. It stops it being funded by a committee that includes one of the applicant's own officers, directors, staff, or family. Work in that position can be funded through a program this ZIP does not reach, including the Coinholder-Controlled Fund and coinholder-directed retroactive grants, or by ZCG once the relationship ends.

That applies with most force to a person funded in their own name, who gives up payment from an existing award on taking a seat, as "Why the rule is strictest where the member is the grantee" above explains. Such a person retains every route to funding other than ZCG while they serve, and may apply for ZCG funding again once they leave, subject to the 12-month restriction on receiving payment.

Nor does it withdraw funding already granted. Members serving when this ZIP takes effect may complete the term they are serving under the rules they were elected under, and grants approved under those rules are unaffected. The transition protects people who acted within the rules as they stood. It does not carry those rules into a new term.

## Why candidates disclose

A ZCG seat is a paid role that spends other people's money on other people. Those people cannot sit in the Committee's meetings, and most will never meet its members. Disclosure is how they can see that the rules were followed, instead of being asked to trust that they were.

The cost is small and falls in the right place. A candidate writes a short statement, and a reader then has what they need to check the association limit and the grant bar, except where an interest appears by its existence and category rather than by name. That applies to an interest arising through a family member, and to an employer with no role in the Zcash ecosystem. In both cases the name goes to the ZCG administrator, which applies the limits to it, so those parts of the record are checked by the administrator rather than verifiable by a reader.

Nor is it a statement written once and left. A serving member must disclose a material change to those associations within 14 days of becoming aware of it, including an association ending or changing category, and the administrator publishes it. The register is meant to describe the Committee as it is, not as it was at the last election. This ZIP makes mandatory what has so far been voluntary. Disclosure of this kind is nevertheless already treated as good practice: a participant in the 2023 discussion of Committee pay voluntarily disclosed that he was a ZCG grant recipient, and explained why he considered his view unaffected by it [^zcg-pay-2023]. That was a public disclosure made without any public requirement to make one, which is a different thing from there having been no private disclosure obligations at the time. The standard is a recognized one, and meeting it costs a paragraph.

## Why an employer outside Zcash need not be named publicly

The composition limits do not ask what an organization does. Two members employed full-time by the same bank hold one organization's two seats as surely as two members employed by the same wallet team, and the limit has to reach both or it can be walked around by choosing an employer with no Zcash connection.

Requiring the name in public is a different question from requiring the fact. A candidate for an unpaid-to-start, volunteer-governed committee has no obligation to publish their employer to the world, and some have good reasons not to: employers who forbid public association with cryptocurrency, workplaces where the candidate's politics are not safe, and the ordinary wish not to make one's day job part of a public argument. A rule that demands it buys enforcement at the price of candidates, and the candidates it drives away are disproportionately the ones with conventional employment, which is to say the ones least entangled with ZCG money.

So the fact is public and the name is not. A reader sees that the candidate works full-time for an organization outside the ecosystem, which is all the reader needs: it tells them where the person's income comes from without telling them whose payroll it is. The administrator sees the name, which is what applying the limit requires. And where a limit is actually engaged by an unnamed organization, that is published too, so the mechanism cannot hide a breach, only a name.

This is the same trade the ZIP makes for immediate family members, and for the same reason. The information the rule needs and the information the public needs are not the same information.

## Why holdings of ZEC are not disclosed

What this ZIP requires disclosed is a relationship with an applicant: a governing position, a material financial interest in one, substantially full-time paid work for one, payment above the stated floor. It does not require a member or candidate to disclose that they hold ZEC, or how much. No threshold applies to holdings of the currency itself.

The obvious comparison is with the practice in journalism and product review, where a writer discloses a holding in the asset they are covering, or an influencer discloses that the thing being reviewed was supplied free. That disclosure answers a question the reader cannot otherwise answer, which is whether the writer stands to gain if the reader acts on the advice. The interest there is divergent: the writer's gain can come at the reader's expense. A conflict of interest is a divergence of interest, and that is what makes the disclosure informative.

Holding ZEC is a much weaker basis for disclosure, because it is an interest nearly everyone concerned already shares. Members, applicants, and coinholders alike are better off if Zcash succeeds, so the bare fact of holding the currency distinguishes almost nobody and says little about how a member will decide a particular application.

It is not quite nothing. A member whose holdings were large enough that their position as a coinholder outweighed their interest in the ecosystem's development might prefer a treasury conserved rather than granted, and a member holding a position that gains if Zcash fails would have an interest of the opposite kind. Both are real.

But each is an interest in a class of decisions rather than in the application in front of the Committee, and neither can be addressed by a figure without the problem described below. They are answered by the structure of the seat rather than by a published number, as "Why address ZIP 1016?" below explains. What distinguishes one member from another when an application is decided is an interest in that applicant, and a member who holds equity or an investment interest in an applicant organization is caught by "material financial interest" whether or not the holding is denominated in ZEC. The line is an interest in an applicant, not an interest in the currency.

The comparison is weaker than it first appears for a second reason. Where the practice exists it is applied unevenly, and the same publication that requires a disclosure on a critical piece will often omit it on a favorable one. A requirement copied from a norm that is honored selectively adds a formality without adding information.

There is also a safety reason, and it is the stronger one. Publishing the size of a holding exposes the holder to coercion and to being singled out, and it does so most sharply for an asset whose balances are otherwise private. Disclosure of that kind cannot be withdrawn once made, and the people it would expose are the same people this ZIP already protects by keeping legal identity and compliance records private, as "Why candidates disclose" above explains. Requiring a public figure for holdings would undo that protection for the same individuals, in exchange for information that tells a reader little about the decision in front of them. That is why the interests described above are left to the ordinary financial-interest rule and to recusal where a specific decision engages them, rather than met with a published number.

## Why state minimum recusal rules?

ZIP 1015 applies the conflict-of-interest policy governing the FPF Board [^zip-1015]. That policy can change independently of the ZIP process. This ZIP states the core protections directly, namely disclosure, exclusion from deciding whether a conflict exists, recusal from deliberation and voting, and recorded minutes, so that ZCG governance does not depend entirely on the wording of an administrator policy [^fpf-coi].

A conflict-of-interest rule should remove the conflicted member's influence, not reduce the support a decision needs. A recusal therefore does not lower the number of affirmative votes required to approve the matter.

The approval threshold is ZCG's own practice rather than a rule established by ZIP 1015, ZIP 1016, or this ZIP. This ZIP neither sets it nor prevents the Committee from changing it; it prevents only its reduction by recusal.

In current practice the Committee is five members, all elected by ZCAP, approving a grant on three affirmative votes. One recusal leaves four able to participate, and three votes are still required. Two recusals leave three, so approval becomes unanimous among them. Three recusals and the matter cannot be approved. The applicable threshold is unchanged by recusal; recusal changes only how many members are available to meet it. Recalculating it from the number participating would mean a conflicted decision needed less support than an unconflicted one.

Where recusals leave too few disinterested members to meet the threshold, ZCG cannot decide the matter unless another applicable rule supplies a decision-maker; this ZIP creates no referral duty.

If the draft ZIP "Hybrid Election of the Zcash Community Grants Committee" [^draft-hybrid-election] is in force, the same rule applies. Recusal may then also change the balance between community-elected and coinholder-elected members able to participate in a particular matter, but it does not reduce the number of affirmative votes otherwise required for approval.

## Why these requirements are stated in the ZIP

Much of what this ZIP requires could instead be left to the ZCG administrator's own conflict-of-interest policy, which would make for a shorter document. The reason for not doing so is the documented history of protections that lived in administrator policy and did not survive a change of administrator.

ZF's election notices restricted grant applications by serving members and by entities in which those members held a financial interest: a pending application had to be withdrawn before taking a seat, and new applications during service were not permitted. They did not bar everyone holding a grant from standing, and an award approved before service could continue. That was administrator policy rather than part of ZIP 1015, and FPF's notices do not restate it [^zf-zcg-2024] [^zf-zcg-dec-2024] [^fpf-zcg-2026]. FPF has also confirmed the change in terms. Asked during the November 2025 nominations whether grant receivers and proposers were still precluded from running, it answered that "there is no longer a restriction on grantees running and serving", that "any grantee would recuse themselves from voting on their own grant", and that "voters will need to consider whether a candidate that might, or is likely to, submit a grant while serving on ZCG is the best fit to serve on the committee" [^fpf-grantees-2025].

The two policies differ in two further ways. ZF's conflict-of-interest policy named ZCG expressly, treating each member as a key employee and so as an interested person; FPF's policy does not mention ZCG at all, and ZIP 1015 expressly subjects ZCG to the policy governing the FPF Board, though the policy's own terms also reach committees exercising delegated authority [^zf-coi-policy] [^fpf-coi-policy]. And ZF's annual statement made each covered person list their interests, including family members, substantial business or investment holdings, and other affiliations; Article VI of FPF's published policy requires an annual statement affirming receipt of the policy, that the person has read and understands it, and that they agree to comply with it, and does not prescribe a statement of interests [^zf-coi-policy] [^fpf-coi-policy].

That last difference matters, because the annual statement is where FPF says the present arrangement is recorded: it described the recusal arrangement as "memorialized in a conflict of interest statement signed by committee members annually" [^fpf-grantees-2025]. In December 2025 it described that declaration further, setting out the financial interests relevant to recusal [^fpf-coi-dec-2025]. What can be checked from outside is the published policy, whose annual statement under Article VI affirms receipt, understanding and compliance rather than listing interests. A blank copy of the declaration that Committee members actually sign has not been located in the public sources examined for this ZIP, so what else it contains cannot be established from them, and nothing here asserts that it is silent on the matter. The point is narrower and does not depend on the answer: an obligation whose content cannot be read by the people the Committee allocates money to is not a published rule, and a later administrator could change it without anything in a ZIP changing.

Three protections, each of which is weaker on the published record than it was, and none of them changed through the ZIP process. They are not weaker in the same way: the restrictions on grant applications by Committee members were removed, as FPF's November 2025 clarification indicates, while the other two are differences in what the published documents require, which is not the same as proof of how either administrator has behaved in practice. Member compensation shows the same pattern running the other way: it was ZF practice for three years before ZCAP and ZIP 1015 made it an obligation.

This ZIP therefore states directly every requirement that creates or removes a right: who may hold a seat, who may receive a grant, what a candidate must disclose, when a seat falls vacant, and when a payment must stop. The administrator remains free to go further, and the form of its reports, declarations and records remains its own. What it cannot do is remove a protection by rewriting a policy.

## Why address ZIP 1016?

ZCG is now funded through a stream established by ZIP 1016 and made subject to "all of the same rules currently specified in ZIP 1015" [^zip-1016]. The word "currently" could be read as fixing ZIP 1015 as it stood when ZIP 1016 was written, in which case amending ZIP 1015 alone would not reach the Committee that the funding stream actually supports. This ZIP therefore states that the reference includes its changes.

ZIP 1016 also applies ZIP 1015's ZCG provisions to the Key-Holder Organizations' administration of the Coinholder-Controlled Fund, with coinholder voting in place of the ZCG Committee. A limit on the composition of a five-member committee has no meaning for a fund decided by coinholder vote, so this ZIP states that its changes do not apply there.

That is a statement about the instrument and not about the interest. A coinholder voting on a disbursement has an interest in the outcome, and in a weighted vote the holding is the vote, so that interest cannot be removed by disclosure, cannot be recused, and cannot be capped by limiting how many voters are associated with one organization. What answers it in that setting is the scope of what the vote may decide, which ZIP 1016 and any later ZIP determine and which this ZIP does not touch. On the Committee the same kind of interest is answered differently, because a seat is a position rather than a weight: it can be limited to one per organization, its holder can be recused from a particular matter, barred from receiving what the Committee awards, and required to give reasons in public. The rules in this ZIP are shaped by that difference, which is why they do not transfer to a vote.

The carve-out is wider than composition, and the reason is much the same for the rest of it. The grant bar attaches to a seat and to a period of service, and the Coinholder-Controlled Fund has voters rather than members. Candidate disclosure attaches to standing for election, and there is no candidacy in a coinholder vote; requiring it of every voter would be unworkable, and would carry the cost described in "Why holdings of ZEC are not disclosed" above. The paid-review requirement draws on the Discretionary Budget that ZIP 1015 provides, and ZIP 1016 provides no equivalent line, so paid review there would need an amendment rather than a rule.

What remains is a genuine residue, and it should be named rather than left to be found. The Key-Holder Organizations administer the Coinholder-Controlled Fund, and ZIP 1016 applies ZIP 1015's ZCG provisions to that administration. A duty on them to disclose interests, to check whether an award overlaps work ZCG has already funded, and to publish reasons for each award has no seat in it and could be stated without any of the machinery above. This ZIP does not state it, because that would extend a conflicts regime to a body and a process this ZIP has not examined, and because the natural place to ask the question is ZIP 1016's own terms. It is recorded in "Open questions" above.

## Why a later ZIP can make this change

The Dev Fund settlement did not come from the ZIP process alone. ZIP 1014 records that it was shaped by "feedback from the community and the results of the latest Helios poll" [^zip-1014]. So it is fair to ask whether a Process ZIP can change who may sit on the body that allocates the ZCG slice.

Neither ZIP entrenches itself. ZIP 1014 provides that the Dev Fund "will end at the second halving (unless extended/modified by a future ZIP)" [^zip-1014], and ZIP 1015 expressly defers matters to future ZIPs, including the disbursement mechanism for the lockbox it creates [^zip-1015]. Amendment by a later ZIP is the route both documents anticipate.

What this ZIP changes is also narrow. It alters no funding amount, no allocation between slices, no recipient, no Committee size, no voting threshold, and no compensation rate. It changes who may hold a seat and what a holder may not do, which is the subject matter of the ZIP 1015 provision it amends.

Even so, the precedent that substantive Dev Fund changes go to the community is a good one, and the answer to it is not to rely on drafting. The Owner of this ZIP would welcome an advisory vote on it before its Status becomes Active, by ZCAP and, where a mechanism exists to hold one, by coinholders. Asking only the electorate that currently selects the Committee would be asking the electorate most likely to agree. Coinholder voting under ZIP 1016 is presently framed around grant decisions, with its voting model deferred to a further ZIP [^zip-1016], so there may be no means of holding a coinholder vote on a ZIP at all; that is a reason to ask where it is possible, not a reason to ask only ZCAP.

Any such vote should be held after the December 2026 ZCG election rather than during it, so that candidates are not asking the electorate that elects them to endorse rules governing their own eligibility while that election is running. This ZIP does not make activation conditional on a vote, because no process currently provides for one, and a condition nobody is able to satisfy would leave the question unresolved indefinitely.

## Why this ZIP does not regulate the electorate

A Committee member deciding a grant and a voter electing that member exercise different kinds of authority. The former is one of five direct decision-makers; the latter is one of many people choosing who those decision-makers should be. The financial interests of the electorate therefore raise a different question from the conflicts addressed by this ZIP.

Grant recipients may also be among the best-informed voters. Whether their participation creates a material risk to electoral independence depends in part on their proportion of actual voters, rather than merely their proportion of eligible voters. That question should be informed by aggregate participation figures, distinguishing current from former grant recipients, without disclosing how anyone voted.

The question has been raised separately [^zcap-electorate]. This ZIP neither answers it nor prejudges the outcome. Any change to eligibility to vote in ZCG elections should be considered separately from eligibility to participate in ZCAP's advisory polls.

## How this ZIP interacts with election rules

This ZIP supplies the composition and eligibility rule, and a default for seating where an election result would otherwise breach it. An applicable election process may supply its own deterministic rules for resolving such a result, and those rules take precedence over the default. Election rules do not widen or narrow the definition of material organizational association. Where the candidates who cannot all be seated were elected by different electorates, this ZIP does not determine which electorate's seat yields, and the default leaves the affected seats unfilled until the next election for them.

If the draft ZIP "Hybrid Election of the Zcash Community Grants Committee" [^draft-hybrid-election] is in force, its combined result-resolution rules supply that election-specific mechanism. Those rules displace the default. This ZIP remains usable with another Committee-selection process because, where neither another ZIP nor the election process supplies the ordering, the default above applies, so no seat waits on a rule nobody has written.


# Security Considerations

The institutional limit addresses concentration of authority among organizations performing defined Dev Fund roles. It does not prevent coordination among otherwise independent organizations or among members who share financial or institutional interests falling outside the definitions in this ZIP.

Nor does the limit guarantee an independent majority among the members actually sitting where seats are vacant, or during a period in which a breach is permitted to continue under the transition or cure provisions. The limit governs eligibility and composition; it does not change the ZCG Committee's internal voting threshold.

The organizational-association rule reduces one form of institutional capture but cannot prevent informal coordination, undisclosed interests, or bribery. Its operation depends on accurate disclosure.

Recusal can leave too few disinterested members to decide a matter, most predictably where a decision affects every member, such as reimbursement from the Discretionary Budget. It can also change the balance among the members who remain able to participate. The one-per-organization limit reduces recusals that arise together from a single organization. Recusal does not lower the ordinary approval threshold, and where too few disinterested members remain to meet it, the matter stays undecided unless another applicable rule or process already supplies a decision-maker.

An overbroad rule can also reduce the pool of qualified candidates. The definition therefore focuses on current material relationships, treats commonly controlled entities together, and does not turn former employment or ordinary collaboration into permanent disqualification.

Public disclosure can reduce the practical anonymity of a pseudonymous member. This ZIP therefore requires only the organizational information needed to apply the composition and recusal rules, while keeping legal identity and compliance records private unless disclosure is otherwise required.

# Acknowledgements

This ZIP builds on the Major Grants governance design developed through ZIPs 1012, 1014, and 1015 and the associated community discussion.

I thank Alex (FPF) for providing me with an invaluable history of how ZCG has been administered in practice, and how that changed over time. Any errors in its use are this ZIP's author's.

# References

[^bcp14]: [Information on BCP 14 - "RFC 2119: Key words for use in RFCs to Indicate Requirement Levels" and "RFC 8174: Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words"](https://www.rfc-editor.org/info/bcp14)

[^zip-1012]: [ZIP 1012: Dev Fund to ECC + ZF + Major Grants](zip-1012)

[^zip-1014]: [ZIP 1014: Establishing a Dev Fund for ECC, ZF, and Major Grants](zip-1014)

[^zcap-electorate]: [ZCAP: Should Grant Recipients Elect the People Who Fund Them?](https://forum.zcashcommunity.com/t/zcap-should-grant-recipients-elect-the-people-who-fund-them/59426/)

[^zip-1015]: [ZIP 1015: Block Subsidy Allocation for Non-Direct Development Funding](zip-1015)

[^zip-1016]: [ZIP 1016: Community and Coinholder Funding Model](zip-1016)

[^draft-hybrid-election]: [Draft ZIP: Hybrid Election of the Zcash Community Grants Committee](https://github.com/zcash/zips/issues/1360)

[^major-grants-thread]: [Eran Tromer, "Major Grants committee", Zcash Community Forum, 29 January 2020](https://forum.zcashcommunity.com/t/major-grants-committee/35871/)

[^zip-1014-final-text]: [Zooko Wilcox, "Final text of ZIP 1014", Zcash Community Forum, 14 February 2020](https://forum.zcashcommunity.com/t/final-text-of-zip-1014/36002)

[^ecc-rationale-2020]: [ECC rationale comment of 10 February 2020 on the ZIP 1014 negotiation document, reposted as a screenshot in Zooko Wilcox, "Final text of ZIP 1014", Zcash Community Forum, 15 February 2020](https://forum.zcashcommunity.com/t/final-text-of-zip-1014/36002/9)

[^zip-1014-pr324]: [zcash/zips pull request #324, "Mutually agreed modifications to zip-1014", merged 27 February 2020](https://github.com/zcash/zips/pull/324)

[^zip-1014-4f5f2aa]: [zcash/zips commit 4f5f2aa, "mutually agreed modifications to zip-1014", 14 February 2020](https://github.com/zcash/zips/commit/4f5f2aa4c3f06a4be74485443d0735788dbd044e)

[^shawn-mgrc-2020]: [Shawn, "Application for the Major Grants Review Committee", Zcash Community Forum, 27 May 2020](https://forum.zcashcommunity.com/t/application-for-the-major-grants-review-committee/36591)

[^hurwit-coi]: [Hurwit & Associates, "Sample Bylaw Provision: Conflicts of Interest"](https://www.hurwitassociates.com/nonprofit-governance-boards-bylaws/sample-bylaw-provision-conflicts-of-interest/)

[^zf-mgrc-next-steps]: [Zcash Foundation, "Next Steps for the Major Grant Review Committee", 2020](https://zfnd.org/next-steps-for-the-major-grant-review-committee/)

[^zf-zomg-2021]: [Zcash Foundation, "Revised Schedule for ZOMG Elections", 2021](https://zfnd.org/revised-schedule-for-zomg-elections-2/)

[^zf-zcg-2024]: [Zcash Foundation, "Opening Nominations for the Zcash Community Grants Committee (June 2024)", 27 May 2024](https://zfnd.org/opening-nominations-for-the-zcash-community-grants-committee-june-2024/)

[^zf-zcg-dec-2024]: [Zcash Foundation, "Opening Nominations for the Zcash Community Grants Committee", 4 December 2024](https://zfnd.org/opening-nominations-for-the-zcg-committee-dec-2024/)

[^fpf-coi]: [Financial Privacy Foundation, "Conflict of Interest Policy", updated June 2024](https://www.financialprivacyfoundation.org/_files/ugd/9ba471_3469edaa00944ed0bf46deb77e5c56eb.pdf)

[^fpf-zcg-2025]: [FPF, "ZCG Committee Election (June 2025)", Zcash Community Forum](https://forum.zcashcommunity.com/t/zcg-committee-election-june-2025/51267)

[^fpf-zcg-2026]: [FPF, "Zcash Community Grants (ZCG) Nominations Now Open for June Election!", Zcash Community Forum, 18 May 2026](https://forum.zcashcommunity.com/t/zcash-community-grants-zcg-nominations-now-open-for-june-election/55720)

[^fpf-grantees-2025]: [FPF, reply to a candidate's question whether grant receivers and proposers remained precluded from running, "ZCG Nominations Now Open!", post #25](https://forum.zcashcommunity.com/t/zcg-nominations-now-open/53198/25), Zcash Community Forum, 22 November 2025.

[^fpf-coi-dec-2025]: [FPF, "On Conflicts of Interest & When to Recuse", post #4](https://forum.zcashcommunity.com/t/on-conflicts-of-interest-when-to-recuse/54037/4), Zcash Community Forum, 29 December 2025.

[^fpf-board-2025]: [FPF, reply describing its board, Supervisor, and absence of executive officers, "ZCG Nominations Now Open!", Zcash Community Forum, November 2025](https://forum.zcashcommunity.com/t/zcg-nominations-now-open/53198/14)

[^fpf-support-2025]: [FPF, reply stating that the time its administrative and operational supporters give to FPF is their own, "ZCG Nominations Now Open!", Zcash Community Forum, November 2025](https://forum.zcashcommunity.com/t/zcg-nominations-now-open/53198/17)

[^zcg-under-fpf]: [Zcash Community Forum, "Proposal: ZCG under FPF"](https://forum.zcashcommunity.com/t/proposal-zcg-under-fpf/48113)

[^us-inurement]: [Internal Revenue Service, "Overview of Inurement/Private Benefit Issues in IRC 501(c)(3)"](https://www.irs.gov/pub/irs-tege/eotopicc90.pdf)

[^us-crs-inurement]: [Congressional Research Service, "The Prohibitions on Private Inurement and Benefit by Tax-Exempt Organizations and Intermediate Sanctions", report R48873](https://www.congress.gov/crs-product/R48873)

[^cc29-farrer]: [Farrer & Co, "Conflicts of interest in charities: unpacking the Charity Commission's revised CC29"](https://www.farrer.co.uk/news-and-insights/conflicts-of-interest-in-charities-unpacking-the-charity-commissions-revised-cc29/)

[^cc29-legal]: [Charity Commission for England and Wales, "Conflicts of interest: a guide for charity trustees (CC29)", legal underpinning](https://assets.publishing.service.gov.uk/media/5a7f20d0e5274a2e8ab4a49c/CC29_Legal_underpinning.pdf)

[^cc29-press]: [Charity Commission for England and Wales, "Unmanaged conflicts of interest increase risk of financial abuse in charities, regulator warns", 22 April 2026](https://www.gov.uk/government/news/unmanaged-conflicts-of-interest-increase-risk-of-financial-abuse-in-charities-regulator-warns)

[^cc29-thirdsector]: [Third Sector, "Regulator updates conflict of interest guidance after rise in cases", 22 April 2026](https://www.thirdsector.co.uk/regulator-updates-conflict-interest-guidance-rise-cases/governance/article/1955560)

[^cc29-stoneking]: [Stone King, "Conflicts of Interest: updated Charity Commission guidance"](https://www.stoneking.co.uk/literature/conflicts-interest-updated-charity-commission-guidance)

[^singapore-code]: [Charity Council, Singapore, Code of Governance for Charities and IPCs](https://www.charities.gov.sg/PublishingImages/Charities-and-IPCs/Manage-Your-Charity/Documents/Code%20of%20Governance%20for%20Charities%20and%20IPCs%20%282023%29_English.pdf), April 2023, sections 3.2(a), 3.3 and 5.2. The Code applies on a comply-or-explain basis rather than as binding law.

[^irs-990-instructions]: [Internal Revenue Service, Instructions for Form 990, Part VI, line 1b, independent voting members of the governing body](https://www.irs.gov/instructions/i990)

[^irs-990-schedule-l]: [Internal Revenue Service, Instructions for Schedule L (Form 990), "Transactions With Interested Persons", Part IV reporting thresholds](https://www.irs.gov/pub/irs-pdf/i990sl.pdf)

[^nyse-303a]: [New York Stock Exchange, Listed Company Manual Section 303A, Frequently Asked Questions](https://www.nyse.com/publicdocs/nyse/regulation/nyse/FAQ_NYSE_Listed_Company_Manual_Section_303A_7_28_2021.pdf), on section 303A.02(b)(ii), questions 11 and 12.

[^nasdaq-5605]: [Nasdaq, Listing Rule 5605(a)(2)(B)(a)(2), definition of independent director](https://listingcenter.nasdaq.com/rulebook/nasdaq/rules/nasdaq-5600-series)

[^cayman-directors-duties]: [Harneys, "Directors' duties and obligations under Cayman Islands law"](https://www.harneys.com/media/xbklsgg5/guide-directors-duties-and-obligations-under-cayman-islands-law.pdf)

[^zomg-poll-2021]: ["Poll: ZOMG Unofficial Community Poll", Zcash Community Forum, September 2021](https://forum.zcashcommunity.com/t/poll-zomg-unofficial-community-poll/39948)

[^fpf-coi-policy]: [Financial Privacy Foundation, "Conflict of Interest Policy", updated June 2024](https://www.financialprivacyfoundation.org/_files/ugd/9ba471_3469edaa00944ed0bf46deb77e5c56eb.pdf)

[^zf-coi-policy]: Zcash Foundation, "Conflict of Interest Policy" (2023). The Foundation's 2023 Form 990 confirms that it had a written conflict-of-interest policy and describes its procedures, including disclosure, recusal from discussion and voting, approval by disinterested directors, and recording of the decision, at Schedule O, Part VI, Section B, line 12c. The filing is available through the [IRS Nonprofit Explorer record for the Zcash Foundation, EIN 82-0707962](https://projects.propublica.org/nonprofits/organizations/820707962). No public URL for the complete policy document was located; statements in this ZIP about the policy's specific contents rest on the document itself.

[^zcg-pay-2023]: ["ZCG Committee Member Pay", Zcash Community Forum, May 2023](https://forum.zcashcommunity.com/t/zcg-committee-member-pay/44708)

[^zcg-compensation-2025]: [ZCG, "2025 ZCG Compensation", Zcash Community Forum](https://forum.zcashcommunity.com/t/2025-zcg-compensation/49767)

[^zcap-dec-2023-results]: [Zcash Foundation, "Results of the December 2023 ZCAP Poll"](https://zfnd.org/results-of-the-december-2023-zcap-poll/)

[^zomg-pay-2021]: [Zooko Wilcox, "POLL: ZOMG Unofficial Community Poll", post #13](https://forum.zcashcommunity.com/t/poll-zomg-unofficial-community-poll/39948/13), Zcash Community Forum, September 2021. The proposal to pay members from ZOMG's ZEC funding is at [post #12](https://forum.zcashcommunity.com/t/poll-zomg-unofficial-community-poll/39948/12); the opening post of the poll records the stipend then in force.

[^zcg-restructure-2023]: [Josh Swihart, "ZCG Committee Member Pay", post #5](https://forum.zcashcommunity.com/t/zcg-committee-member-pay/44708/5), Zcash Community Forum, 26 May 2023.

[^zcg-pay-2024]: [skyl, "ZCG Committee Member Pay", post #8](https://forum.zcashcommunity.com/t/zcg-committee-member-pay/44708/8), Zcash Community Forum, April 2024.

[^zcap-dec-2024-results]: [Zcash Foundation, "Results of the ZCG Election", December 2024](https://zfnd.org/results-of-the-zcg-election-dec-2024/)

[^sovright-rename]: [Sovright, "Why We Changed Our Name"](https://sovright.com/rename)

[^zodl-about]: [Zcash Open Development Lab, "About ZODL"](https://zodl.com/about/)

[^zodl-moving-forward]: Zcash Open Development Lab, "Moving Forward" (2026). Records that the entire ECC team left in January 2026 to form ZODL, that Bootstrap formally transferred the wallet technology and related intellectual property to ZODL, that the ECC entity would wind down its operations and sunset, and that ZODL has no relationship with Bootstrap or its board members.

[^blockworks-filing]: [Blockworks, "Zcash Token Transparency Filing"](https://blockworks.com/token-transparency/filing/zcash). States that Bootstrap renamed itself Sovright in 2026, that the Electric Coin Company no longer operates as Zcash's development company, and that it has no remaining staff.

[^zip-0271]: [ZIP 271: Dev Fund Extension and One-Time Disbursement](https://zips.z.cash/zip-0271). Specifies the one-time lockbox disbursement to a 2-of-3 multisig "with keys held by the following 'Key-Holder Organizations': Zcash Foundation, the Electric Coin Company, and Shielded Labs".

[^cdrgp-keyholders]: Financial Privacy Foundation, "Q4 2026 Coinholder-Directed Retroactive Grant Program (CDRGP) - Review Period", Zcash Community Forum (2026). States that the Coinholder-Controlled Fund "is held in a 2-of-3 multisig controlled by the Key-Holder Organizations: the Zcash Foundation, Shielded Labs and Zcash Open Development Lab (ZODL)".

[^keyholder-zip]: Draft ZIP concerning the Key-Holder Organizations, brought forward by Jason McGee (`aquietinvestor`); see [zcash/zips pull request 1375](https://github.com/zcash/zips/pull/1375) and the `keyholder-organizations-zip` branch.
