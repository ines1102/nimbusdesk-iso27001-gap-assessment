# ISO/IEC 27001:2022 gap assessment of a fictional SaaS company

A personal project: a gap assessment of a fictional company (NimbusDesk) against ISO/IEC 27001:2022, run in [CISO Assistant](https://github.com/intuitem/ciso-assistant-community) (open source), with a prioritised action plan.

The company is fictional. The method is real.

Author: Ines Assouane, GRC and cybersecurity engineer based in Paris, looking to start my career in the Gulf region.

## At a glance

- Framework: ISO/IEC 27001:2022 (123 requirements: clauses 4 to 10 and Annex A)
- Tool: CISO Assistant
- Assessed: 11 of 123 requirements, only where the scenario gives a fact
- Result: 0 Compliant, 4 Partially compliant, 7 Non compliant
- Output: 8 corrective controls (5 at P1, 3 at P2) with target dates

## Context

NimbusDesk is an invented company of 80 people that sells a helpdesk tool (SaaS) to other businesses. Its large customers ask for an ISO 27001 certification. The question: where does the company stand today, and what should it fix first?

Facts given in the scenario:

| Topic | Situation |
|---|---|
| Hosting | Public cloud provider |
| Work organisation | Remote work for everyone |
| ISMS | No formal ISMS |
| Security policy | Exists, never reviewed |
| MFA | Administrators only |
| Backups | Exist, never tested |
| Suppliers | No formal assessment |
| Incidents | No procedure |
| Awareness | None |

No data from a real company was used.

## Method

1. Created a domain and a scope in CISO Assistant (platform: SaaS and cloud hosting).
2. Created an audit based on the ISO/IEC 27001:2022 framework.
3. Rated only the requirements the scenario gives facts about. Rule: nothing exists = Non compliant; exists but incomplete = Partially compliant; complete = Compliant; scenario silent = Not assessed. No rating without a fact, and an observation for every rated line.
4. Created 8 applied controls (corrective actions), each with a category, a description, a priority (P1 or P2) and a target date.
5. Linked each control to the requirements it fixes. One control can cover several requirements.
6. Exported the audit report and built an executive summary with the action plan.

## Findings

11 of 123 requirements assessed. The 112 others are not covered by the scenario and stay Not assessed. The "0% compliant" figure in the export is calculated on the full framework (123 requirements), not on my 11 assessed lines.

Result: 0 Compliant, 4 Partially compliant, 7 Non compliant.

| Requirement | Result | Observation |
|---|---|---|
| 4.3 Scope of the ISMS | Non compliant | No formal ISMS scope has been defined. |
| 4.4 ISMS | Non compliant | No formal ISMS has been established. |
| 5.2 Policy | Partially compliant | A security policy exists but has never been reviewed or approved. |
| 6.1.2 Risk assessment | Non compliant | No documented risk assessment process exists. |
| 9.2.1 Internal audit | Non compliant | No internal audit of an ISMS has been carried out. |
| A.5.1 Policies for information security | Partially compliant | A security policy exists but has never been reviewed or approved. |
| A.5.19 Supplier relationships | Non compliant | No formal supplier security assessment is performed. |
| A.5.24 Incident management planning | Non compliant | No incident management procedure exists. |
| A.6.3 Awareness and training | Non compliant | No security awareness programme is in place. |
| A.8.5 Secure authentication | Partially compliant | MFA is enforced for administrators only. |
| A.8.13 Information backup | Partially compliant | Backups exist but restoration has never been tested. |

One more line, A.5.23 (cloud services), is left Not assessed on purpose: the cloud provider is known, but the scenario says nothing about contractual or security review. It is flagged "to be verified" instead of guessed.

The four main gaps: no incident procedure, backups never tested, MFA for administrators only, no supplier review.

## Action plan

8 controls. Priorities and dates are my proposal for this scenario, not a rule of the standard.

| Control | Category | Priority | ETA | Requirements covered |
|---|---|---|---|---|
| Extend MFA to all user accounts | Technical | P1 | 2026-12-23 | 1 |
| Test backup restoration every quarter | Process | P1 | 2027-01-22 | 1 |
| Write and test an incident management procedure | Procedure | P1 | 2027-01-22 | 1 |
| Assess the cloud provider and critical suppliers with a security questionnaire | Process | P1 | 2027-02-21 | 2 |
| Define the ISMS scope and perform a risk assessment | Process | P1 | 2027-02-21 | 3 |
| Review and approve the information security policy | Policy | P2 | 2027-01-22 | 2 |
| Launch an annual security awareness programme | Process | P2 | 2027-02-21 | 1 |
| Plan the internal audit | Process | P2 | 2027-05-23 | 1 |

Why this order: the P1 controls close the most visible and fastest risks (unprotected accounts, backups that may not restore, no response to an attack). The P2 controls build the management system over time.

## What I learned

- A gap assessment is only as good as its facts. Rating a line without a fact is guessing, so I left 112 lines unrated rather than invent an answer.
- One corrective action often fixes several gaps. Linking one control to several requirements avoids duplicates in the plan.
- A tool export needs reading before it is shown. Some figures, like the per-domain table (which counts requirements per section, not findings), do not mean what their title suggests.
- Prioritising is a judgement call, and it has to be explained.

## Limits

- Fictional case, small scope: 11 requirements out of 123. This is a method demonstration, not client experience.
- Ratings come from the scenario facts only. A real assessment needs evidence (documents, interviews, tests).
- Priorities and dates are my own proposal.
- Requirement numbering and the rating rule come from my reading of the standard. The standard itself is not reproduced here.
- The full report keeps the tool's default layout.

## Files

- `audit-executive-summary.pdf`: 6-page executive summary of the audit, with the findings and the action plan of 8 controls.
- `audit-full.pdf`: full audit report exported from CISO Assistant (18 pages, most lines are Not assessed).