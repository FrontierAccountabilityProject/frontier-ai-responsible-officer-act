# Plain-language guide

This guide explains the draft section by section. It is descriptive only; if the explanation and
the statutory text differ, [`bill_text.txt`](./bill_text.txt) controls.

## The basic idea

The Act asks two separate questions:

1. Did the company comply with the rules governing a covered frontier system?
2. Did a natural person with practical authority fail to perform a personal statutory duty?

A company violation does not automatically prove individual liability. The Attorney General
must prove the elements applicable to the particular person, including the person's authority,
duty, conduct, culpability, and any required causation.

## SEC. 0 - Findings and purpose

> "place personal responsibility ... upon the natural persons who hold practical authority"

The opening section states the legislature's reason for acting and the state connection that
supports it. The Act concerns systems deployed, operated, released, or made available in or into
the adopting state. It says expressly that out-of-state research or development alone creates no
duty when it has no connection to a covered system reaching the state.

The section also says the law regulates conduct and factual submissions, not opinions or model
viewpoints.

## SEC. 1 - Classification, definitions, and jurisdiction

> "exceeds 10^26 integer or floating-point operations"

The compute threshold is the principal coverage line. A model below it may be covered only after
prospective capability designation through the statutory process. The Act also defines the
deployed system as the model together with its tools, memory, retrieval, credentials, and
permissions, because those features can materially change risk.

Personal, noncommercial use is excluded. The provision protecting lawfully obtained weights
means the Act does not generally prohibit public use, study, or modification after a lawful
release.

Jurisdiction is conduct-based: the Act applies to specified conduct in the state, systems made
available to state residents, and conduct intended to produce and actually producing substantial
effects there. Conduct outside the state is not itself enough.

## SEC. 2 - Public-welfare duty

> "Each duty under this Act attaches to the actor who controls the relevant risk"

Before covered deployment or material expansion, each controlling person must exercise due care
within that person's actual authority. Duties are divided by function: developers answer for
model evaluation and weight security; providers and deployers answer for configuration, tools,
permissions, and monitoring; releasing providers answer for the pre-release work the text lists.

A non-modifying downstream deployer can rely on an upstream validation when it stays within the
validated configuration, documents what it attaches, monitors as required, and reports matters
within its knowledge. That reliance ends if it materially changes the system or consciously
avoids a known nonconformity.

SEC. 2(c) creates a controlled research pathway for authenticated, contained, and monitored
research that denies autonomous external access and persistent external effects.

## SEC. 3 - Agency, standards, and commencement

> "technically feasible and evidence-based"

The adopting state chooses an agency. That agency establishes safety, authorization, monitoring,
incident-reporting, and deployment standards through ordinary rulemaking. It may adopt an
identified external standard only after independent state review, and incorporated material must
be publicly available.

The section separates immediate duties from duties that need technical standards. It uses a
provisional period based on identified, already enacted state frontier-AI frameworks until final
state rules become effective. Agency approval is not a precondition to deployment; the regulated
persons must validate and comply without turning the agency into a product-approval board.

## SEC. 4 - Controlling persons

> "Substance controls over title. Status is never a substitute for authority."

This is the Act's control map. A controlling person is a natural person with final material
independent authority over deployment, expansion, compute, infrastructure, budgets, risk policy,
management, ownership, voting, governance, or comparable rights that supply practical power to
prevent or correct the conduct.

The exclusions matter. Technical skill, system access, job title, seniority, advice, analysis,
and implementation of someone else's decision do not by themselves create controlling-person
status. This protects engineers, researchers, advisers, and operational staff who lack the
relevant decision power.

Delegation does not protect a person who retains the practical authority. Appointing a safety
officer, committee, subsidiary, or contractor therefore does not create an empty chair above the
people performing the work.

## SEC. 5 - Prohibited acts

> "Deployment of a covered system without validation"

SEC. 5 identifies the conduct that can constitute a violation. It includes deployment without
required validation, operation of externally capable systems without specified controls when the
statutory access consequence occurs, concealment or failure to report a critical incident,
specified interference with controls or enforcement, and failure to create or preserve required
records.

Each prohibition must be read together with SEC. 6, which supplies the individual culpability
rules, and SEC. 3, which determines when standards-dependent offenses begin.

## SEC. 6 - Individual responsibility and culpability

> "failure to exercise due care"

The base individual offense is not automatic liability for a company's violation. The state must
prove that the defendant was a controlling person, had the statutory duty at issue, possessed the
authority relevant to it, and failed to exercise due care.

Actual knowledge is not required for that due-care offense. A person cannot make ignorance a
defense by deliberately avoiding information or by failing to maintain reasonable reporting and
escalation systems. More serious tiers require the knowing, wilful, repeated, or results-based
elements stated in the text. The prosecution retains the burden of proving every criminal
element beyond a reasonable doubt.

## SEC. 7 - Disgorgement and personal payment

> "No person may insure, indemnify, reimburse, or otherwise offset"

An individual adjudicated liable may be required to surrender the economic benefit attributable
to the violation. The company and its affiliates may not absorb an individual's fine, penalty,
or disgorgement through insurance, reimbursement, indemnification, compensation adjustments, or
similar arrangements.

This is what prevents a nominal personal sanction from becoming another corporate expense.
Defense costs may be advanced subject to the repayment rule, and restitution is treated
separately because it is directed toward victims.

## SEC. 8 - Personal certification

> "personally certify compliance ... or disclose identified noncompliance"

Before material deployment and after material change, the required natural persons must certify
after reasonable inquiry. A truthful disclosure of noncompliance satisfies the duty to file a
truthful certification, but does not make the deployment compliant or excuse another violation.

The chief executive's obligation cannot be delegated. If the organization has no chief
executive, the most senior natural persons exercising that authority remain obligated. The form
of the organization cannot leave the law without a natural-person signer.

## SEC. 9 - Incident reporting

> "Preliminary notice ... within 72 hours"

The section defines critical safety incidents and creates reporting clocks. Imminent risk of
death or serious injury shortens the preliminary-notice period to 24 hours. A reporter may state
the facts known at the time and supplement them later; the statute does not compel a contested
characterization or final causation opinion before the investigation is complete.

Events safely contained by controls operating as designed are recorded but are not automatically
treated as external incidents.

## SEC. 10 - Enforcement and penalties

> "Corporate payment ... does not extinguish individual liability"

The Attorney General enforces the Act. Entities face civil penalties. Natural persons face the
separate tiers applicable under SEC. 6, with bracketed classifications and amounts left for the
adopting state. Enhanced results-based penalties require both but-for and proximate causation,
and the identity of each injured or deceased person is an element.

Available remedies also include restitution, injunction, suspension of an unlawful model
configuration, emergency suspension upon probable cause of imminent grave harm, and temporary
disqualification from controlling covered systems.

## SEC. 11 - Whistleblowers

> "No person may take any action to impede an individual from communicating"

People providing original information may receive a percentage of collected sanctions. Reports
may be made anonymously through counsel. Contractual gags are void, retaliation creates a civil
remedy, and the agency must act or publish a reasoned declination within the bracketed period.

## SEC. 12 - Administration, records, and limitations

> "records sufficient for audit"

This section supplies the machinery: effective dates, transition, temporary receipt of filings by
the Attorney General, nonretroactivity, record categories, retention periods, confidentiality,
successor liability, and limitations periods.

The preservation period extends when an incident, investigation, or proceeding is pending. A
merger, dissolution, or reorganization does not erase entity liability, but one natural person's
criminal liability is never transferred to somebody else.

## SEC. 13 - Severability and federal preemption

> "This Act shall be construed and enforced to the maximum extent it may lawfully operate."

If a court invalidates part of the Act, SEC. 13 instructs it to preserve narrower applications
where possible and establishes an order for severance. It also creates a public process for the
Attorney General to identify provisions displaced by later federal law, suspend only the affected
operation prospectively, and revive it prospectively if the federal barrier expires or is
invalidated.

## What the draft does not claim

The draft does not claim that every company violation makes an executive guilty, that titles
alone determine liability, that AI systems possess intentions or legal duties, or that the text
has completed expert or legislative review. Those are precisely the questions the elements,
definitions, open items, and review process are designed to test.
