# Frontier Artificial Intelligence Responsible Officer Act

> **Repository type:** sponsor-facing model state legislation and legal research  
> **Status:** public-domain research draft; never introduced or enacted  
> **Current publication:** draft 0.1, derived from Model Act v3.4

[Read the statutory text](./bill_text.txt) | [Open the reviewer's copy](./reviewers_copy.pdf) | [Read the sponsor memorandum](./SPONSOR_MEMO.md) | [Review the open items](./OPEN_ITEMS.md)

## In one paragraph

This repository contains a model state statute applying the responsible corporate officer
doctrine of *United States v. Dotterweich*, 320 U.S. 277 (1943), and *United States v. Park*,
421 U.S. 658 (1975), to covered frontier artificial-intelligence systems. It places personal,
non-delegable duties on natural persons who possess final material decision authority and the
practical power to prevent, halt, restrict, or correct covered conduct. Coverage begins at a
10^26-operation training-and-lineage threshold, subject to prospective capability designation,
and is limited to deployment, release, operation, or other covered conduct in or directed into
an adopting state. The draft is public domain, AI-assisted, independently maintained, and
presented for expert review and adaptation by legislative counsel. It is not enacted law and
claims no completed legal review.

## The proposed rule

A company can act only through natural persons. Existing frontier-AI statutes primarily impose
duties and monetary penalties at entity level. This draft adds a separate question: which
natural person had the practical authority to prevent or correct the violation?

The draft answers by following authority rather than title. A chief executive, controlling
owner, or other decision-maker may be covered when that person possesses final material
independent authority over deployment, compute, infrastructure, budgets, risk policy, or the
appointment and direction of the people exercising that authority. Engineers, researchers,
advisers, and employees are not covered merely because they have expertise, technical access,
seniority, or responsibility for implementing another person's decision.

## Scope

The draft applies only when all relevant conditions are met:

- the model crosses the 10^26-operation training-and-lineage threshold or is prospectively
  designated frontier-equivalent by capability;
- the relevant system is deployed, released, operated, or made available in or into the
  adopting state, or the conduct has the specified state nexus;
- the individual meets the practical-authority test; and
- the prosecution proves every element and the applicable culpability standard.

Personal, noncommercial use is excluded. Lawfully obtained model weights may be used, studied,
and modified. A controlled research pathway appears in SEC. 2(c). Non-modifying downstream
deployers may rely on an upstream validation when they remain within the validated configuration
and meet the stated documentation, monitoring, and reporting conditions.

## Principal mechanisms

1. **Due care.** A controlling person must exercise due care concerning the safety,
   authorization, monitoring, incident-reporting, and deployment standards applicable to the
   authority that person actually holds.
2. **Validation and certification.** Covered deployment and material change require documented
   validation and personal certification after reasonable inquiry. Supporting work may be
   delegated; the signer's duty may not.
3. **Incident reporting and records.** Critical incidents are reported on fixed clocks, and the
   records needed to test compliance must be preserved.
4. **Separate individual and entity consequences.** Entity liability does not satisfy or erase
   the liability of an individual who independently meets the statutory elements.
5. **No corporate absorption of personal sanctions.** Individual fines, penalties, and
   disgorgement may not be insured, reimbursed, indemnified, or offset by the company, subject to
   the draft's separate treatment of defense costs and restitution.
6. **Whistleblower protection.** The draft provides awards, confidentiality, anti-gag rules,
   and a civil remedy for retaliation.

## Repository contents

| File | Purpose |
|---|---|
| [`bill_text.txt`](./bill_text.txt) | Sponsor-facing statutory text, SEC. 0 through SEC. 13 |
| [`reviewers_copy.pdf`](./reviewers_copy.pdf) | Line-numbered PDF with a wide annotation margin |
| [`SPONSOR_MEMO.md`](./SPONSOR_MEMO.md) | Short legislative handoff memorandum |
| [`PLAIN_LANGUAGE.md`](./PLAIN_LANGUAGE.md) | Section-by-section explanation with selected quotations |
| [`TABLE_OF_AUTHORITIES.md`](./TABLE_OF_AUTHORITIES.md) | Authorities cited and the propositions for which they are used |
| [`REVIEW.md`](./REVIEW.md) | Defined review lanes and submission routes |
| [`OPEN_ITEMS.md`](./OPEN_ITEMS.md) | Known choices and unresolved questions |
| [`SOURCE_AND_PROVENANCE.md`](./SOURCE_AND_PROVENANCE.md) | Derivation, source record, and integrity information |
| [`CITATION.cff`](./CITATION.cff) | Machine-readable citation metadata |
| [`CITATION.md`](./CITATION.md) | Human-readable citation and relationship to the historical source DOI |
| [`SHA256SUMS.txt`](./SHA256SUMS.txt) | Integrity hashes for the publication files |
| [`LICENSE`](./LICENSE) | CC0 1.0 public-domain dedication |

## Status and limits

This is a research draft prepared for criticism and state-specific adaptation. It is not legal
advice, enacted law, or a representation that the text is ready for introduction. Brackets mark
decisions for an adopting state, including the agency, penalty classifications and amounts,
time periods, venue, and fund treatment. Legislative counsel would need to conform terminology,
numbering, constitutional requirements, and enforcement machinery to the adopting jurisdiction.

Known issues are published in [`OPEN_ITEMS.md`](./OPEN_ITEMS.md). Reviewers are asked to identify
errors, impractical provisions, unintended coverage, constitutional defects, and better drafting;
endorsement is neither requested nor presumed.

## Public-domain use

The text is dedicated to the public domain under CC0 1.0. It may be copied, revised, introduced,
or incorporated into another proposal without permission or attribution. Version-specific
citation remains useful to readers because the draft may change.

## Provenance

Draft 0.1 republishes the operative sections of the jacket-clean Model Act v3.4 source without
substantive change. The publication title and explanatory materials are new. The complete public
drafting history, including superseded texts, open cure language, and the archived DOI, is
identified in [`SOURCE_AND_PROVENANCE.md`](./SOURCE_AND_PROVENANCE.md).

The drafting process used AI assistance. Every legal proposition must be checked against the
primary authority before reliance or introduction.
