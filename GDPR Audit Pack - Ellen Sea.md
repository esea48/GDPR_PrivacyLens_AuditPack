# `Audit worksheet`

**Fact Pattern — European Logistics Company (Warsaw HR Hub)**
The client is a mid-to-large European fulfillment and logistics company operating across eleven EU countries, having scaled rapidly through three acquisitions. HR operations are centralized in Warsaw, Poland, where a lean team of fourteen recruiters processes over 5,000 monthly applications for warehouse operative and shift supervisor roles — both positions with direct legal and economic significance to applicants. The personal data processed includes CV text, online situational judgment test results, and seven years of internal workforce data covering tenure and performance metrics; this data spans a high volume of individuals and includes behaviorally inferred characteristics, making it moderately to highly sensitive. The data subjects are job applicants located across the EU and EEA, meaning GDPR applies in full. A US-based vendor supplies the workforce analytics platform, acting as a data processor outside the EU — triggering cross-border transfer obligations. The AI system ingests all of the above data to generate a ranked candidate shortlist, and recruiters are structurally expected to interview only the top third and reject everyone below a configurable threshold automatically. Although the vendor describes humans as the final decision-makers, the override function has been used fewer than twenty times in four months across thousands of applications, meaning the system is functioning as the de facto decision-maker — almost certainly constituting automated decision-making with legal or similarly significant effects under GDPR Article 22. The HR director has also flagged internally that the model consistently ranks candidates from certain postcodes lower, raising unresolved concerns about algorithmic discrimination.

---
All seven boxes are now checked:

| # |          Question          |                       Answered                        |
|---|----------------------------|-------------------------------------------------------|
| 1 | Who is the client?         | ✅ EU logistics company, 11 countries, Warsaw HR hub  |
| 2 | What personal data?        | ✅ CVs, test results, 7 years workforce data          |
| 3 | Who are data subjects?     | ✅ Job applicants across EU/EEA                       |
| 4 | Where are they located?    | ✅ EU/EEA — full GDPR coverage                        |
| 5 | Vendors in the stack?      | ✅ US-based analytics vendor                          |
| 6 | What does the AI do?       | ✅ Ranks and filters candidates                       |
| 7 | Automated decision-making? | ✅ Almost certainly yes — Article 22 likely triggered |

**Section A — Data Map**

|                  Field                  |                                                                                                                                       Your Answer                                                                                                                                        |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Categories of personal data**         | CV text (name, contact details, employment history, education); situational judgment test scores (behaviorally inferred data); historical workforce data (tenure, performance ratings of existing/past employees)                                                                        |
| **Sources**                             | Directly from applicants (CV upload, online test); internally from company HR systems (historical workforce data, 7 years)                                                                                                                                                               |
| **Purpose 1**                           | First-stage screening and ranking of job applicants                                                                                                                                                                                                                                      |
| **Purpose 2**                           | Training and improving the AI model using historical workforce data                                                                                                                                                                                                                      |
| **Purpose 3**                           | Generating rejections and shortlists for recruiter review                                                                                                                                                                                                                                |
| **Lawful basis — Purpose 1**            | Contract (processing necessary to take steps prior to entering employment contract) — but consent may be argued; legal review needed                                                                                                                                                     |
| **Lawful basis — Purpose 2**            | TBD — legal review needed. Legitimate interests possible, but LIA required: (1) purpose: model improvement; (2) necessity: is historical data strictly necessary?; (3) balancing: applicants have no relationship with company yet, so interests likely override                         |
| **Lawful basis — Purpose 3**            | Follows Purpose 1 basis — contract or legitimate interests; automated rejection may trigger Article 22 obligations independently                                                                                                                                                         |
| **Retention period — Purpose 1**        | Not stated in scenario — TBD, but best practice is 6–12 months post-recruitment cycle                                                                                                                                                                                                    |
| **Retention period — Purpose 2**        | 7 years of historical data already held — legal basis for this retention period unclear, needs review                                                                                                                                                                                    |
| **Retention period — Purpose 3**        | Same as Purpose 1                                                                                                                                                                                                                                                                        |
| **Recipients & sub-processors**         | US-based workforce analytics vendor (sub-processor); internal Warsaw HR team (controller-side); potentially hiring managers across 11 countries                                                                                                                                          |
| **International transfers & mechanism** | Personal data transferred to US-based vendor — transfer mechanism not stated in scenario. Options: Standard Contractual Clauses (SCCs), adequacy decision (US currently under Data Privacy Framework — but verify current status), or Binding Corporate Rules. TBD — legal review needed |

Good — now we're moving from the **blueprint** (Section A) to the **safety inspection** (Section B). If Section A was mapping what exists, Section B is asking: *what could go wrong, and who's responsible?*
Let's go through each question one by one:

---
**Section B — Risk and Rights**

---
**1. Are any special-category data present or inferable (Article 9)?**
No special-category data is explicitly collected. However, postcode data can function as a proxy for race or ethnic origin — a well-documented phenomenon in algorithmic systems — meaning special-category data may be *inferable from outputs* even if not directly collected. If the model's postcode bias correlates with protected characteristics, Article 9 protections are engaged and the company cannot sidestep them simply by claiming it never asked for ethnicity.

---
**2. Is there automated decision-making with legal or similarly significant effects (Article 22)?**
Yes, Article 22 is almost certainly triggered. Being ranked below the threshold results in automatic rejection from employment — a decision with clear legal and economic significance to the applicant. The vendor's claim that "humans make final decisions" is undermined by the fact that the override function has been used fewer than twenty times across thousands of decisions, meaning the AI is the de facto decision-maker. The required safeguards under Article 22 are: **(a)** explicit consent or contractual necessity as the legal basis, **(b)** the right for applicants to obtain human review, **(c)**the right to contest the decision, and **(d)** meaningful information about the logic involved — none of which are confirmed in the scenario.

---
**3. Is a DPIA required?**
Yes — strongly. The EDPB lists nine criteria; processing that meets **two or more** triggers a mandatory Data Protection Impact Assessment. This scenario meets at least five:

|                   EDPB Criterion                   | Applies? |                                  Why                                   |
|----------------------------------------------------|----------|------------------------------------------------------------------------|
| Automated decision-making with significant effects | ✅       | Article 22 triggered — rejections are automatic                        |
| Systematic evaluation or scoring of individuals    | ✅       | Core function of the platform                                          |
| Large-scale processing                             | ✅       | 5,000+ applications/month across 11 countries                          |
| Vulnerable data subjects                           | ✅       | Job applicants are in a power-imbalance relationship with the employer |
| Innovative technology                              | ✅       | AI-driven behavioural scoring is not yet standard in hiring            |

A DPIA is not optional here — it is legally required and should have been completed *before* go-live, not four months after.

---
**4. What data subject friction points are most likely?**
Three rights are most at risk:
- **Right of access (Article 15):** Applicants can request all personal data held about them, including their test scores and AI-generated ranking. The company must be able to produce this — it's unclear they can.
- **Right to object to profiling (Article 21):** Applicants have the right to object to their data being used for automated profiling. No opt-out mechanism is described in the scenario.
- **Right to human review (Article 22(3)):** Applicants subject to automated rejection are entitled to request a human decision. This right is not mentioned anywhere in the company's process.


---
**5. What is the controller / processor split?**
Think of this like a **restaurant and its food supplier** — the restaurant decides the menu and is responsible to the customer; the supplier just fulfills the order.

|           Entity           |                 Role                 |                                                            Why                                                            |
|----------------------------|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| European logistics company | **Data Controller**                  | Determines the purposes and means of processing — they chose the platform, set the threshold, and own the hiring decision |
| US-based analytics vendor  | **Data Processor**                   | Processes data on the controller's behalf according to instructions; does not determine purpose                           |
| Warsaw HR team             | Operates on behalf of the controller | Internal — not a separate legal entity                                                                                    |


---
**6. Is a Data Processing Agreement (DPA) needed?**
Yes — Article 28 GDPR **mandates** a DPA between a controller and any processor. Here that means a formal written agreement with the US-based vendor is legally required. The DPA must cover: what data is processed, for what purpose, what security measures apply, sub-processing rules, deletion obligations, and audit rights. Given the vendor is US-based, the DPA should also incorporate **Standard Contractual Clauses (SCCs)** to cover the international transfer — these are effectively one document in practice.

# `Client recommendation memo`

**PRIVILEGED AND CONFIDENTIAL — LEGAL ADVISORY NOTE** 
**To:** HR Director & Legal Counsel, European Logistics Group 
**From:** Ellen Sea, Data & AI Compliance Consulting 
**Date:** May 2026 
**Re:** GDPR Compliance Review — AI-Assisted Recruitment Platform

---
**Bottom Line**
**Go with conditions — but stop any further scaling until three critical gaps are closed.** The platform as currently operated exposes the company to material regulatory risk, including potential enforcement action under both GDPR and the EU AI Act, and the unresolved postcode bias issue carries additional liability under EU non-discrimination law.

---
**Top Three Actions**
**(1) Execute a Data Processing Agreement with your US vendor immediately.** No compliant legal basis exists for the current data flows to your vendor without a signed DPA incorporating Standard Contractual Clauses for international transfers. This is not discretionary — every day of processing without it is a continuing violation. This should be completed within two weeks.
**(2) Commission a Data Protection Impact Assessment before any further processing.** A DPIA was legally required before go-live. It was not completed. Until one is conducted, the company cannot confirm the processing is lawful, proportionate, or secure. Pause any planned expansion of the platform to additional roles or countries until the DPIA is signed off by your Data Protection Officer.
**(3) Open a formal investigation into the postcode ranking anomaly.** The HR Director has flagged internally that certain postcodes are consistently ranked lower. Ignoring a known bias signal is not a defensible position before a regulator. Commission an independent algorithmic audit, document your findings, and implement a remediation plan. If the bias correlates with protected characteristics, Article 9 of GDPR and EU equality law are both engaged.

---
**Residual Risks**
Even if all three actions above are completed promptly, the following risks cannot be fully eliminated:
- **Article 22 structural risk:** Even with a human override function in place, regulators may still find that the practical reality — fewer than twenty overrides in four months — constitutes unlawful automated decision-making. No contractual fix fully resolves this; the workflow itself may need redesigning.
- **Historical data exposure:** Seven years of workforce data was ingested to train the model without a clearly documented lawful basis. Remediation going forward does not retroactively legitimize past processing — a motivated regulator or data subject could still challenge this.
- **Reputational risk from bias findings:** If the algorithmic audit confirms postcode bias that correlates with ethnicity or national origin, the company faces not only regulatory exposure but potential litigation and press coverage. Compliance steps reduce legal liability but do not erase the underlying finding.


---
*This note is intended as preliminary legal guidance and does not constitute a full legal opinion. We recommend engaging specialist data protection counsel before responding to any regulatory inquiry.*
**Peer Review: Partner Recommendation Memo**
**Reviewer:** Lucas Barrios | **Memo Author:** Ellen Sea | **Date:** May 2026
**Scenario:** AI-Assisted Recruitment Platform - European Logistics Group

# **Peer Review Rubric**



|               **Criterion**                | **Score (1–3)** |                                                                                            **Comment**                                                                                            |
|--------------------------------------------|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Clear bottom-line recommendation           | **3**           | "Go with conditions — but stop scaling" is unambiguous and immediately actionable. One-sentence reason names both GDPR and AI Act risk.                                                           |
| **Lawful basis selection is justified**    | **3**           | Article 6(1)(b) for screening is correctly applied. LIA framework for model training is properly structured with all three steps. TBD flags are used honestly.                                    |
| Top actions are specific and sequenced     | **3**           | Each action has a named target, a legal reference, and a timeline. DPA first is correct sequencing — everything else flows from a lawful transfer mechanism.                                      |
| **Residual risks are named honestly**      | **3**           | Article 22 structural risk and historical data retroactivity are both hard truths that a consultant typically softens. Ellen does not. Reputational risk from bias finding is an honest addition. |
| Law stacking addressed (AI Act / ePrivacy) | **2**           | AI Act is mentioned in the bottom line but not unpacked — no reference to Annex III, FRIA obligation, or conformity assessment. ePrivacy correctly identified as N/A.                             |


**Overall Score:** **14 / 15** *—  Strong submission. One gap in law stacking depth.*

# **Client Response**


Acting as the client (HR Director, European Logistics Group), I accept the recommendation overall. The bottom line is clear, the DPA-first sequencing is correct, and the postcode bias section gave me pause — in a productive way. I will be raising it with legal and the vendor this week.

One challenge: Action 2 recommends pausing expansion pending a DPIA, but our Warsaw team has already committed to rolling the platform out to three additional countries by Q3. I need you to come back with a concrete timeline for what a DPIA would take — scope, resources, and who owns it — so I can decide whether to push the Q3 deadline or proceed with a risk-acknowledged sign-off from legal.

The law stacking note felt underdeveloped. You named the AI Act in the opening paragraph but never told me what it specifically requires beyond GDPR. Given this system is high-risk under Annex III, I need to understand what that means operationally — FRIA, conformity assessment, EU database registration — before I can give our CTO a complete picture.

# **Post-Discussion Note**

After comparing audit worksheets with my partner, our two analyses were largely aligned on the core findings. We both identified lawful basis uncertainty for model training as an open issue requiring a Legitimate Interests Assessment, agreed that Article 22 is triggered by the de facto automated rejection workflow, confirmed that a DPIA is mandatory and overdue, and flagged the absence of a confirmed transfer mechanism with the US vendor as the most urgent gap to close before any further data flows.
The one meaningful divergence was in how we each treated the postcode bias finding. My memo framed it as an open investigation item — a flag requiring follow-up before conclusions could be drawn. My partner's audit went further, classifying it as a potential Article 9 violation already engaged. After discussion, I accept that reading as stronger. The EDPB's guidance on proxy discrimination is clear: Article 9 protections attach once a bias inference is plausible, not only after a confirmed statistical correlation is established. I should have applied that standard from the outset rather than waiting for investigation results that the client has so far declined to commission.
One addition came out of the client discussion that followed. The client correctly noted that my recommendation memo did not address the EU AI Act obligations running in parallel to the GDPR findings. I have agreed to add a half-page AI Act annex mapping the relevant Annex III requirements — specifically conformity assessment, human oversight, and transparency obligations — so that the full recommendation package handed to the CTO covers both frameworks together rather than treating them as separate workstreams.


# `Reinforce`

**DPIA Outline — AI-Assisted Candidate Screening Platform** **Processing activity under review:** Automated ranking and rejection of job applicants using behavioural and historical workforce data

---
**Section 1 — Description of Processing** The platform ingests CV text, situational judgment test scores, and seven years of internal workforce performance and tenure data. It outputs a ranked candidate shortlist; applicants below a configurable threshold receive automatic rejections. Processing involves a US-based vendor acting as sub-processor. Data subjects are EU/EEA job applicants who have not yet entered a contractual relationship with the company. Volume: approximately 5,000 applicants per month across eleven countries.

---
**Section 2 — Necessity and Proportionality Assessment** The processing purpose — efficient first-stage screening — is legitimate given recruiter capacity constraints. However, necessity is questionable on two grounds: (a) the use of seven years of historical workforce data goes beyond what is strictly required to screen new applicants, and (b) the configurable rejection threshold removes human judgment at scale, which is disproportionate to the administrative efficiency gain. Less intrusive alternatives — such as structured keyword screening or scored human review — were not documented as having been considered.

---
**Section 3 — Risk Identification**

|                             Risk                             | Likelihood | Severity |
|--------------------------------------------------------------|------------|----------|
| Automated rejection without human review violates Article 22 | High       | High     |
| Postcode proxy bias engages Article 9 / equality law         | Medium     | High     |
| No lawful transfer mechanism for US vendor data flows        | High       | High     |
| Data subjects unaware of AI use — transparency failure       | High       | Medium   |
| Historical data used without documented lawful basis         | Medium     | High     |


---
**Section 4 — Proposed Mitigations**
- Redesign workflow so recruiter review is genuine, not cosmetic — set minimum override rate thresholds
- Commission algorithmic bias audit before next hiring cycle
- Execute DPA and SCCs with vendor immediately
- Update privacy notice to explicitly disclose AI screening and Article 22 rights
- Restrict historical training data to a defined, justified window with documented lawful basis
- Consult the supervising DPA (likely the Polish UODO) before resuming scaled operations


---
### Task 2: One Key DPA Clause

The single clause you most want in the DPA with the US vendor:

---
**Clause: Prohibition on Secondary Use of Personal Data**
> *"The Processor shall not use, retain, disclose, or otherwise process personal data received from the Controller for any purpose other than the specific services described in this Agreement, including but not limited to model training, product improvement, benchmarking, or any commercial purpose of the Processor."*
**Why this matters:** AI vendors routinely improve their models using client data — your applicants' CVs and test scores are genuinely valuable training material. Without this clause, the vendor can technically argue that model improvement is covered under their standard terms. Once your candidates' data is embedded in a commercial model, you cannot retrieve it, you cannot delete it, and you cannot explain to a regulator or a data subject where it went. This clause closes that door explicitly. It is the single highest-leverage protection a controller can extract from a processor in an AI context.

---
### Task 3: UK GDPR — Does the Bottom Line Change?

**Revised bottom line if client also serves UK data subjects:**

---
**Go with conditions — and now you have two parallel compliance obligations, not one.**
The substantive rules under UK GDPR are nearly identical to EU GDPR — the UK retained the regulation after Brexit with minor modifications — so your three core actions remain valid and unchanged. However, the following things *do*change:

|             Issue             |                       EU GDPR                        |                 UK GDPR                  |                Change?                |
|-------------------------------|------------------------------------------------------|------------------------------------------|---------------------------------------|
| Supervisory authority         | Lead DPA in EU (likely Polish UODO given Warsaw hub) | UK ICO — separately                      | ✅ Yes — two regulators now           |
| International transfers to US | SCCs (EU version)                                    | UK IDTA or Addendum to SCCs              | ✅ Yes — different transfer mechanism |
| Representative requirement    | EU representative if no EU establishment             | UK representative if no UK establishment | ✅ Depends on structure               |
| Fines                         | Up to €20M or 4% global turnover                     | Up to £17.5M or 4% global turnover       | Effectively parallel                  |

# `Stretch`

**Mini Data Protection by Design Checklist** **Processing activity:** AI-assisted candidate screening and automated rejection 
**Client:** European Logistics Group — Warsaw HR Hub

|            Item             |                                          Standard                                           |                                        Current Status                                         |  Verdict  |
|-----------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|-----------|
| **Data minimisation**       | Only collect what is strictly necessary for screening                                       | Seven years of historical workforce data ingested — scope unjustified for applicant screening | ❌ Fail   |
| **Purpose binding**         | Data technically restricted to stated purpose; cannot drift to model training or other uses | No prohibition on secondary use confirmed in vendor terms                                     | ❌ Fail   |
| **Access controls**         | Only authorised recruiters and system administrators can access applicant data and rankings | Not described in scenario — unknown whether access is role-limited across 11 countries        | ⚠️ Unknown |
| **Retention enforcement**   | Automated deletion or anonymisation policy in place for applicant data post-cycle           | No retention period documented; 7-year historical data held without stated basis              | ❌ Fail   |
| **Subject rights workflow** | Documented process to respond to access or erasure requests within 30 days                  | No workflow described; AI-generated rankings may not even be retrievable per applicant        | ⚠️ Unknown |
| **Incident response**       | Documented breach detection and 72-hour DPA notification process                            | Not described in scenario                                                                     | ⚠️ Unknown |

**Summary: 2 confirmed failures, 3 unknowns, 0 passes.**
*The platform was deployed without basic privacy-by-design controls in place — the company cannot currently demonstrate minimisation, purpose binding, or retention enforcement, and has no confirmed ability to respond to subject rights requests or breaches at pace.*

