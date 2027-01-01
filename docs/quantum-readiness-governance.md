# Neelkanth Protocol: Quantum Readiness and Post-Quantum Governance

**Document type:** Architecture and governance specification  
**Protocol:** Neelkanth Enterprise Pilot  
**Baseline context:** V4.4  
**Status:** Proposed extension — design specification; not an implemented or independently validated control  
**Document owner:** Neelkanth Governance Initiative  
**Last updated:** 21 December 2026

---

## 1. Purpose

This document defines how the Neelkanth Protocol should govern enterprise readiness for the quantum era, with immediate emphasis on cryptographic resilience and post-quantum cryptography (PQC).

It does **not** claim that quantum computers currently provide a general operational advantage for BPM/BPS, banking operations, or enterprise workflow automation. Nor does it claim that the Neelkanth pilot currently implements quantum algorithms or PQC.

The practical near-term requirement is to identify where future cryptographic capability could undermine confidentiality, authentication, digital signatures, trusted records, system-to-system communication, and long-retention data.

The protocol's role is to make that transition governed, authorised, traceable, testable, and recoverable.

## 2. Executive position

Quantum readiness is not simply a technology refresh. It is an enterprise governance and operational-resilience programme.

The Neelkanth Protocol should apply five principles:

1. **Discover before migrating.** Maintain an inventory of cryptographic assets, dependencies, owners, data lifetimes, trust relationships, and vendor-managed components.
2. **Prioritise by exposure and consequence.** Consider data confidentiality lifetime, system criticality, exploitability, external connectivity, regulatory impact, and migration complexity.
3. **Design for cryptographic agility.** Avoid hard-coded dependence on one algorithm, key size, certificate profile, protocol version, or vendor implementation.
4. **Preserve accountable authority.** A cryptographic migration, key rotation, certificate change, or trust-policy change must have an authorised owner, approved policy, controlled execution, and evidence.
5. **Prove transition integrity.** Record what changed, why it changed, who authorised it, what was tested, what failed, what was rolled back, and what remains exposed.

The governing principle remains:

> Monitoring is not authorisation. A cryptographic-health dashboard does not prove that a consequential change was approved, correctly implemented, or independently verified.

## 2A. Neelkanth programme workstreams

The broader Neelkanth Quantum Readiness & Cryptographic Governance Programme uses eight proposed workstreams: **Q1 Regulatory Intelligence; Q2 Cryptographic Discovery; Q3 Risk Intelligence; Q4 Migration Governance; Q5 Vendor Assurance; Q6 Operational Resilience; Q7 Workforce Capability; and Q8 Accountable Evidence**.

These are Neelkanth's proposed operating workstreams, not RBI-prescribed workstreams and not a restatement of RBI's SETU pillars. Their intended deliverables and boundaries are maintained in the [canonical programme README](https://github.com/dipankar1055-sketch/neelkanth-quantum-governance#neelkanth-quantum-readiness--cryptographic-governance-programme).

Each workstream remains a proposed programme structure unless its individual deliverables are evidenced at a higher maturity level. Apply the [Neelkanth Claims Maturity and Evidence Standard](https://github.com/dipankar1055-sketch/neelkanth-quantum-governance/blob/main/docs/claims-maturity-and-evidence-standard.md).

## 3. Quantum risk model

### 3.1 Cryptographic exposure

A sufficiently capable fault-tolerant quantum computer could threaten widely deployed public-key cryptographic systems based on integer factorisation or discrete logarithms. The timing and practical capability of such systems remain uncertain.

The enterprise risk is not limited to data stolen after a cryptographically relevant quantum computer becomes available. Sensitive data intercepted today may be retained for later decryption — commonly described as **harvest now, decrypt later**.

Potentially exposed assets include:

- Public-key key establishment and key transport.
- Digital signatures, code signing, document signing, and certificate trust.
- Authentication, identity federation, and privileged access.
- Payment, interbank, treasury, and market infrastructure communications.
- Long-retention customer, employee, financial-crime, legal, and commercial records.
- Backups, archives, data lakes, replicated datasets, and third-party data exchanges.
- Embedded devices, legacy platforms, appliances, and vendor-managed services.

### 3.2 Do not overstate the threat

Quantum computing does not make every cryptographic primitive equally vulnerable.

- Shor's algorithm is relevant to factoring and discrete-logarithm problems and therefore to important classes of public-key cryptography.
- Grover's algorithm can provide a quadratic search speed-up against idealised brute-force search; it does not mean that SHA-256 or symmetric cryptography is simply “broken”.
- Hash functions, symmetric algorithms, key sizes, signature schemes, and protocol constructions require separate cryptographic assessment.
- Migration decisions must follow current standards, authoritative guidance, validated implementations, and competent cryptographic review.

The protocol must not introduce home-grown cryptography or treat a governance token as a cryptographic primitive.

## 4. Neelkanth governance architecture

The quantum-readiness extension uses the existing governance anchors. It does not replace them.

### 4.1 Authority Anchor

Every material cryptographic change must identify:

- The accountable business/system owner.
- The authorised security or cryptography authority.
- The change approver and separation-of-duties requirements.
- The deployment operator and independent verifier.
- The emergency authority, rollback authority, and escalation route.
- Whether the change is permitted in production, test, recovery, or vendor environments.

A model, automation, agent, scanner, or dashboard may identify a migration need or recommend a change. It cannot confer authority on itself.

### 4.2 Policy Anchor

Each change must bind to the approved policy and version that governs:

- Permitted cryptographic algorithms and parameters.
- Approved PQC standards and implementation profiles.
- Key generation, custody, rotation, revocation, backup, and destruction.
- Certificate issuance, validation, trust stores, and expiry.
- Data classification, retention, residency, and confidentiality lifetime.
- Vendor, cloud, third-party, and inter-organisational dependencies.
- Testing, exception handling, rollback, and risk acceptance.

Policy references must be versioned. A control must not silently rely on an obsolete or superseded policy.

### 4.3 Model Anchor

Where AI, analytics, scanners, orchestration agents, or automated tooling support the programme, the record must identify:

- The tool, model, software component, and version.
- The data and inventory snapshot used.
- The recommendation or finding generated.
- Confidence or limitations, where applicable.
- Human review, correction, rejection, or override.
- The approved action and resulting evidence.

A Model Anchor is provenance and accountability information. It is not proof that a cryptographic implementation is secure.

### 4.4 Trace-ID

Every assessment, exception, migration, test, deployment, rollback, and closure event should be linked to a unique Trace-ID.

The existing pilot describes SHA-256-linked traceability. This document does not assert that SHA-256 is quantum-proof or that the current Trace-ID implementation is PQC-ready.

The implementation must separately assess:

- Hash use and security margin.
- Digital signatures used to authenticate or protect evidence.
- Timestamping and trusted time sources.
- Log integrity, storage immutability, replication, and access control.
- Evidence export and long-term verification requirements.

Where evidence must remain verifiable over long periods, define a standards-based cryptographic agility and re-attestation strategy. Do not assume that a hash chain alone proves who authorised an event.

### 4.5 HAT-ID

HAT-ID records the human accountability associated with a governed action. It must not be treated as a cryptographic key, digital signature, authentication credential, or substitute for enterprise identity and access management.

For a high-impact cryptographic change, the HAT record should bind to the authorised person's verified identity, role, approval context, policy version, and Trace-ID. The underlying approval must use approved enterprise authentication and signing mechanisms.

## 5. Quantum-readiness lifecycle

The protocol should govern the following lifecycle:

1. **Discover** — identify cryptographic assets, algorithms, certificates, keys, protocols, applications, data stores, vendors, and dependencies.
2. **Classify** — record business criticality, data sensitivity, confidentiality lifetime, trust impact, and operational consequences.
3. **Assess** — identify quantum-vulnerable cryptographic use, migration constraints, interoperability risks, and exposure windows.
4. **Prioritise** — rank assets using documented risk criteria, not a generic “quantum-ready” label.
5. **Approve** — bind scope, architecture, algorithm profile, budget, owner, test plan, rollback plan, and exception conditions to Authority and Policy Anchors.
6. **Pilot** — test in controlled environments, including interoperability, performance, resilience, and vendor dependencies.
7. **Migrate** — deploy through controlled change management with key and certificate lifecycle controls.
8. **Verify** — independently test configuration, trust paths, protocol negotiation, evidence integrity, and business continuity.
9. **Reconcile** — have DELTA compare approved scope, deployed state, exceptions, and evidence.
10. **Monitor and re-attest** — continuously track cryptographic drift, expiring certificates, newly discovered dependencies, vendor changes, and standards updates.

No migration is complete merely because a project plan is marked green. Closure requires verified coverage, residual-risk acceptance by an authorised owner, and evidence.

## 6. Proposed Neelkanth function responsibilities

These are proposed responsibilities for the quantum-readiness workstream. They do not imply that the functions currently perform these activities in a production environment.

| Function | Proposed responsibility |
|---|---|
| TIGER | Executive risk ownership, strategic prioritisation, escalation, and authorised risk acceptance |
| ALPHA | Exposure analytics, asset criticality, risk scoring, and early-warning indicators |
| BETA | Business/service coordination, change orchestration, continuity, and operational readiness |
| CHARLIE | Governance engineering, cryptographic configuration drift detection, and technical control monitoring |
| DELTA | Independent reconciliation of inventory, approvals, deployment evidence, exceptions, and closure |
| IT, AI & Compliance | Security architecture, cryptographic expertise, standards tracking, vendor coordination, and implementation assurance |
| QA/QC | Independent test design, regression testing, performance validation, and evidence-quality checks |
| PMO | Milestones, dependencies, funding, decision log, delivery risks, and executive reporting |
| WFM / Talent & Training Academy | Role-impact assessment, skills mapping, training plans, and workforce transition readiness |
| QRT / ERT | Incident response and continuity support under approved activation procedures |

## 7. CHARLIE, DELTA, Shadow Sentinel, and Kill-Switch integration

### CHARLIE — governance engineering and drift

CHARLIE should monitor for conditions such as:

- Unapproved algorithm, protocol, certificate, or key-parameter changes.
- Newly discovered systems or vendors missing from the cryptographic inventory.
- Expired, weak, deprecated, or policy-nonconforming cryptographic configurations.
- Failed certificate validation or unexpected trust-path changes.
- Migration coverage falling behind approved milestones.
- Changes to cryptographic libraries, firmware, APIs, or managed services without review.

Detection thresholds must be risk-calibrated and approved. Existing pilot drift thresholds must not automatically be reused as cryptographic security thresholds.

### DELTA — audit and reconciliation

DELTA should reconcile:

- Inventory records against discovered and deployed assets.
- Approved algorithms and configurations against observed configurations.
- Change approvals against deployment records.
- Key and certificate lifecycle evidence against policy.
- Test results against acceptance criteria.
- Exceptions against named owners, expiry dates, and approved compensating controls.
- Rollback and recovery evidence against the change record.

A green summary metric must not override an unresolved critical asset or an unauthorised change.

### Shadow Sentinel — AI-free fallback

Where the primary monitoring or orchestration service fails, the Shadow Sentinel concept may provide a deterministic fallback for essential governance checks, provided that:

- The fallback rules and data sources are independently specified.
- Its authority is limited to approved detection, alerting, and safe containment actions.
- It does not invent cryptographic policy or perform unapproved key operations.
- Its events remain separately identifiable and auditable.
- Recovery includes reconciliation of events missed during the outage.

The current Shadow Sentinel specification does not, by itself, establish PQC capability.

### Kill-Switch Engine

A kill-switch may be considered for a narrowly defined high-risk condition, such as an unauthorised trust-store change or a critical integrity failure. It must not indiscriminately disable enterprise encryption or authentication and thereby create a larger outage.

Every automated containment action must have:

- A documented trigger and scope.
- An approved authority and policy basis.
- A safe-state definition.
- A human escalation and recovery route.
- A tested rollback or continuity procedure.
- A Trace-ID and accountable HAT record where a human authorises the action.

## 8. Risk prioritisation model

The programme should score assets using documented dimensions rather than treating every system equally.

| Dimension | Assessment question |
|---|---|
| Confidentiality lifetime | How long must the information remain confidential? |
| Data sensitivity | What harm follows from disclosure or manipulation? |
| Cryptographic dependency | Which algorithms, protocols, keys, certificates, and trust services are used? |
| Exposure | Can the data or service be intercepted, accessed, or influenced externally? |
| Business criticality | What happens if authentication, signing, or secure communication fails? |
| Migration complexity | How dependent is the asset on legacy systems, embedded technology, or third parties? |
| Vendor visibility | Can the organisation identify and verify the cryptography used by its suppliers? |
| Recovery capability | Can the service recover safely if migration or interoperability fails? |

A proposed prioritisation order is:

1. Long-lived sensitive data exposed to external collection.
2. Critical public-key infrastructure, identity, authentication, signing, and trust services.
3. Payments, interbank communications, treasury, and other high-consequence financial infrastructure.
4. Critical vendor and cloud dependencies with limited cryptographic visibility.
5. Long-lived archives, backups, and records requiring future authenticity or confidentiality.
6. Remaining systems according to documented risk and migration feasibility.

This is a prioritisation framework, not a claim that every organisation should follow an identical sequence.

## 9. Cryptographic inventory — minimum record

Each asset record should include, at minimum:

| Field | Description |
|---|---|
| Asset ID | Unique inventory identifier |
| System / service | Application, platform, device, API, or service |
| Business owner | Accountable business function |
| Technical owner | Responsible technology team |
| Vendor / dependency | Supplier, cloud service, library, appliance, or external trust service |
| Data classification | Approved information classification |
| Data lifetime | Required confidentiality and integrity period |
| Cryptographic purpose | Key establishment, encryption, signing, authentication, hashing, etc. |
| Algorithm / profile | Actual algorithm, parameter set, and protocol version |
| Key / certificate lifecycle | Custody, rotation, expiry, revocation, and recovery |
| Exposure | Network, external party, data exchange, and access conditions |
| PQC status | Not assessed, assessed, planned, pilot, migrated, verified, or exception |
| Migration owner | Named accountable owner |
| Policy reference | Policy identifier and version |
| Trace-ID / HAT-ID | Evidence and human accountability references |
| Last verified | Date and independent verification evidence |

Do not mark an asset “PQC-ready” solely because a vendor uses that phrase. Require technical evidence, interoperability testing, and a documented scope.

## 10. Proposed leading governance indicators

The following are proposed indicators for design and pilot validation. They are not existing locked V4.4 targets or regulator-prescribed thresholds.

- Percentage of critical assets with verified cryptographic inventory.
- Percentage of assets with identified business and technical owners.
- Percentage of critical assets with documented data confidentiality lifetime.
- Percentage of cryptographic dependencies with vendor evidence.
- Percentage of high-priority assets with approved migration plans.
- Percentage of migration changes with complete Authority, Policy, Model (where applicable), Trace-ID, and HAT-ID evidence.
- Number and age of unapproved cryptographic exceptions.
- Number of policy-nonconforming configurations.
- Percentage of migrated assets independently tested and verified.
- Number of interoperability, performance, and recovery test failures.
- Percentage of critical services with tested rollback and continuity procedures.
- Number of unresolved critical findings beyond approved remediation dates.

Every indicator must have a defined numerator, denominator, measurement window, owner, source system, and evidence trail.

## 11. Migration assurance and operational testing

PQC transition is not only an algorithm substitution. It may affect certificate and signature sizes, bandwidth, latency, memory, CPU, hardware security modules, protocol negotiation, application compatibility, logging, and vendor interoperability.

A controlled test plan should include:

- Functional and cryptographic conformance testing.
- Interoperability across internal systems and external counterparties.
- Performance and capacity testing under peak workloads.
- Authentication, signing, certificate validation, and revocation tests.
- Key generation, custody, rotation, backup, recovery, and destruction tests.
- Secure software supply-chain and library-version verification.
- Failure injection, rollback, disaster recovery, and business continuity.
- Evidence capture and independent assurance.
- Human approval of production cutover and residual-risk acceptance.

Hybrid approaches may be appropriate in some migration contexts, but only where supported by authoritative standards and validated implementation guidance. The protocol must not prescribe ad hoc hybrid cryptography.

## 12. Enterprise application domains

The governance workstream is relevant to:

- **Banking and BFSI:** payments, interbank messaging, digital banking, identity, customer records, AML/KYC evidence, treasury, trade finance, and long-retention records.
- **Insurance:** policyholder information, claims evidence, identity, signatures, and third-party exchanges.
- **BPM/BPS and shared services:** client connectivity, managed infrastructure, workflow platforms, document repositories, contact-centre systems, and cross-border data exchange.
- **GCC and enterprise IT:** identity federation, cloud services, software supply chain, internal APIs, enterprise archives, and vendor ecosystems.
- **AI-enabled operations:** model access, service identities, API authentication, signed artefacts, evidence provenance, and protected data pipelines.

Quantum readiness does not automatically create new operational roles or justify workforce conversion. Skills transition must be based on actual demand, role design, training, supervised practice, and validated capability.

## 13. Workforce and capability implications

The programme may require coordinated capability across:

- Cryptographic asset discovery and configuration management.
- Cybersecurity and technology risk.
- Enterprise architecture and legacy modernisation.
- Identity and access management.
- Vendor and third-party risk.
- Data governance and records management.
- Operational resilience and business continuity.
- Testing, quality assurance, audit, and programme management.

The Talent & Training Academy may map existing skills to these requirements and develop role-based learning pathways. Completion of training is not equivalent to technical authorisation or independent competence.

## 14. Implementation roadmap

A practical roadmap should be evidence-led and organisation-specific.

| Stage | Focus | Exit evidence |
|---|---|---|
| 0 — Mobilise | Executive sponsor, scope, owners, governance, funding | Approved charter and accountability map |
| 1 — Discover | Cryptographic inventory and vendor visibility | Reconciled inventory with coverage statement |
| 2 — Assess | Exposure, data lifetime, criticality, migration dependencies | Risk-ranked asset register |
| 3 — Architect | Standards-aligned target state and cryptographic agility | Approved architecture and policy references |
| 4 — Pilot | Representative systems and counterparties | Test results, defects, performance and rollback evidence |
| 5 — Migrate | Prioritised implementation waves | Change approvals and deployment evidence |
| 6 — Assure | Independent verification and exception closure | DELTA reconciliation and accountable risk acceptance |
| 7 — Sustain | Monitoring, re-attestation, vendor and standards updates | Recurring governance reports and refreshed inventory |

Dates must be set by each organisation after assessing its systems, suppliers, regulatory obligations, and migration capacity. No universal completion date is asserted by this protocol document.

## 15. External standards and regulatory alignment

The Neelkanth Protocol is a governance architecture, not a cryptographic standard, regulator approval, certification, or compliance guarantee.

Implementation teams should consult current authoritative material, including:

- **NIST Post-Quantum Cryptography project:** standardisation and implementation resources — https://csrc.nist.gov/Projects/Post-Quantum-Cryptography
- **NIST FIPS 203:** Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM).
- **NIST FIPS 204:** Module-Lattice-Based Digital Signature Standard (ML-DSA).
- **NIST FIPS 205:** Stateless Hash-Based Digital Signature Standard (SLH-DSA).
- **RBI Q-SAFE Committee Report (9 December 2026):** Indian BFSI quantum-readiness recommendations and SETU framework — https://rbi.org.in/Scripts/PublicationReportDetails.aspx?ID=1330&UrlPage=
- **G7 Central Bank Quantum Technologies Working Group (May 2026):** quantum technology and financial-system considerations — https://www.bundesbank.de/resource/blob/996914/c939e0b86ee18aea025eb53ae11fc23a/472B63F073F071307366337C94F8C870/2026-05-13-g7-quantum-technologies-working-group-data.pdf

Regulatory recommendations, supervisory expectations, technical standards, and binding legal requirements must be distinguished. Legal and regulatory applicability must be assessed for each jurisdiction and institution.

## 16. Validation scenarios to add

The following scenarios are proposed additions to the existing validation suite. They should be implemented and tested before being described as validated.

1. **Cryptographic inventory blind spot:** a critical service is discovered outside the approved inventory.
2. **Harvest-now exposure:** sensitive information has a confidentiality lifetime longer than the expected migration window.
3. **Vendor opacity:** a critical supplier cannot provide adequate evidence of cryptographic dependencies.
4. **Unauthorised algorithm change:** a production cryptographic configuration changes without the required approval.
5. **PQC interoperability failure:** a migrated service cannot establish a trusted connection with a counterparty.
6. **Certificate and signing disruption:** a migration causes validation or signature-verification failures.
7. **Performance degradation:** new cryptographic profiles exceed latency, throughput, memory, or capacity tolerances.
8. **Monitoring outage:** primary monitoring fails and fallback governance must preserve safe detection and evidence.
9. **Rollback and recovery:** a migration is reversed without compromising trust, data integrity, or service continuity.
10. **Evidence-verification challenge:** an auditor must reconstruct the approval, policy, configuration, test, deployment, and closure chain.

## 17. Design boundaries and claims discipline

The following boundaries are mandatory:

- The current Neelkanth Enterprise Pilot V4.4 is not represented as quantum-safe.
- This document is a proposed governance extension, not a deployed PQC implementation.
- No quantum computer is assumed to be available to the pilot.
- No quantum speed-up or productivity benefit is claimed for BPM/BPS operations.
- SHA-256 Trace-ID linkage is not described as quantum-proof.
- HAT-ID is not a cryptographic key, digital signature, or substitute for IAM.
- AI-generated findings do not authorise cryptographic changes.
- A dashboard, inventory percentage, or migration milestone does not by itself prove security.
- PQC algorithms and implementation profiles must be selected using current standards and expert validation.
- Regulatory roadmaps and recommendations must not be described as binding requirements unless formally adopted as such.

## 18. Definition of a governed quantum-ready state

For the purposes of this proposed extension, an organisation may claim a defined scope is **quantum-readiness assessed** only when it can demonstrate:

1. A documented and reconciled cryptographic inventory for that scope.
2. Named business and technical owners.
3. Data confidentiality and integrity lifetime assessments.
4. A risk-ranked migration and cryptographic-agility plan.
5. Approved policies, standards, and accountable decision rights.
6. Tested migration, interoperability, rollback, and continuity procedures.
7. Independently verified deployment evidence.
8. Explicit ownership and expiry of residual-risk exceptions.
9. Traceable approval and evidence records.
10. A recurring process to reassess standards, suppliers, assets, and cryptographic drift.

“Quantum-ready” must always state the scope, date, evidence, exclusions, and residual risks. It must never be used as an unqualified enterprise-wide marketing claim.

---

## Document control

| Item | Value |
|---|---|
| Document | Neelkanth Protocol — Quantum Readiness and Post-Quantum Governance |
| Proposed location | `docs/quantum-readiness-governance.md` |
| Baseline | Neelkanth Enterprise Pilot V4.4 |
| Status | Proposed extension; pending technical and governance review |
| Review owners | TIGER, CHARLIE, DELTA, IT/AI/Compliance, and designated security authority |
| Change control | Version-controlled Git change with review and approval |
