# GDPR PrivacyLens Audit Pack

**Author:** Ellen Sea, Data & AI Compliance Consulting  
**Date:** May 2026  
**Subject:** AI-Assisted Recruitment Platform — European Logistics Group (Warsaw HR Hub)

---

## Overview

This pack is a complete GDPR compliance audit for a mid-to-large European logistics company operating across eleven EU countries. The company uses an AI-driven workforce analytics platform to screen and rank over 5,000 monthly job applicants. The audit identifies material regulatory risks, recommends prioritised remediation actions, and covers obligations under both EU GDPR and the EU AI Act.

---

## What's Inside

### Audit Worksheet
- **Fact pattern summary** — client profile, data flows, vendor stack, and AI decision logic
- **Section A — Data Map** — categories of personal data, sources, processing purposes, lawful bases, retention periods, recipients, and international transfer mechanisms
- **Section B — Risk and Rights** — Article 9 special-category analysis, Article 22 automated decision-making assessment, DPIA trigger analysis, data subject rights gaps, controller/processor split, and DPA requirements

### Client Recommendation Memo
- **Bottom line:** Go with conditions — pause scaling until three critical gaps are closed
- **Top 3 actions:** DPA + SCCs with US vendor, DPIA commission, postcode bias investigation
- **Residual risks:** Article 22 structural exposure, historical data retroactivity, reputational liability

### Peer Review
- Independent rubric-based review by Lucas Barrios (14/15)
- Client response and challenge on DPIA timeline and AI Act obligations

### Post-Discussion Note
- Divergence analysis: proxy discrimination threshold under Article 9
- Commitment to add EU AI Act annex covering Annex III conformity assessment, FRIA, and human oversight obligations

### Reinforce Section
- **DPIA outline** — description of processing, necessity and proportionality, risk matrix (5 risks), and proposed mitigations
- **Key DPA clause** — prohibition on secondary use of personal data by the vendor
- **UK GDPR delta analysis** — ICO vs UODO, UK IDTA vs EU SCCs, parallel obligations table

### Stretch Section
- **Data Protection by Design checklist** — 6 criteria assessed against current platform state
- Result: 2 confirmed failures (data minimisation, purpose binding, retention), 3 unknowns, 0 passes

---

## Key Findings

| Finding | Risk Level |
|---|---|
| Article 22 automated rejection — de facto AI decision-maker | Critical |
| No DPA or SCCs with US-based vendor | Critical |
| DPIA legally required but not completed before go-live | Critical |
| Postcode bias — potential Article 9 proxy discrimination | High |
| No documented lawful basis for 7-year historical training data | High |
| Applicants not informed of AI screening — transparency failure | High |

---

## Scenario Details

| Parameter | Value |
|---|---|
| Client | European logistics company, 11 EU countries |
| HR hub | Warsaw, Poland |
| Monthly applications | ~5,000 |
| Roles | Warehouse operative, shift supervisor |
| Data processed | CVs, situational judgment test scores, 7 years workforce data |
| Vendor | US-based workforce analytics platform (sub-processor) |
| AI output | Ranked shortlist; automatic rejection below configurable threshold |
| Override rate | <20 overrides across thousands of decisions in 4 months |
| Known issue | Consistent lower rankings for certain postcodes |
