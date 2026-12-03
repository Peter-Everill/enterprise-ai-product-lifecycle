# 02 — Lifecycle Decision and Evidence Matrix

**Decisions to Value | Public edition** · [Repository home](README.md)

## Purpose

What would need to be true for us to commit more investment, deploy the product or scale it? This matrix provides illustrative evidence to help business, product, engineering and risk leaders answer that question. It is not a mandatory checklist or a replacement for delivery, security or regulatory controls.

## Evidence at a glance

| Evidence dimension | Discovery | Design | Develop | Deploy |
| --- | --- | --- | --- | --- |
| Value | Addressable opportunity; baseline | Incremental business case; alternatives; sensitivity | Updated costs and expected benefits | Attributable value; forecast variance |
| Decision and workflow | Current decision/process; owner | Decision rights; constraints; human oversight | Workflow and readiness tests | Adoption; overrides; operational outcomes |
| Technical | Data and capability feasibility | Architecture options; PoC where useful | Integration, reliability and failure tests | Availability; drift or behaviour change; incidents |
| Evaluation | Intended outcomes; initial success criteria | Representative tasks and error economics | Validated evaluation results and failure analysis | Continuous evaluation and feedback |
| Economics | Indicative investment and operating cost | Total cost; incremental value versus alternatives | Cost per successful outcome under expected demand | Actual run cost and unit economics |
| Responsible AI | Initial use, impact and risk assessment | Controls, permissions and assurance plan | Control effectiveness; required approvals | Control monitoring; incident and change management |

## Decision 1 — Discovery

**Is this opportunity worth pursuing?**

| Evidence | What to establish | Suggested evidence owner |
| --- | --- | --- |
| Opportunity diagnosis | Baseline; sources of economic loss or upside; drivers; addressable proportion | Business / Product |
| Alternatives | Non-AI and AI interventions; incremental value hypothesis | Product / Engineering |
| Feasibility | Data availability, quality, access, capability and dependencies | Engineering / Data |
| Investment | Indicative costs, timing, change requirements and uncertainty | Product / Finance |
| Risk | Intended use, affected people, initial risk and applicable obligations | Business / Risk / Product |
| Sponsorship | Business outcome owner and ability to change the workflow | Business |

**Challenge:** Is the opportunity material enough to justify further discovery or design, compared with competing investments? Are there assumptions that could invalidate it?

**Possible decisions:** Prioritise for design; investigate a material uncertainty; defer; redirect to non-AI intervention; stop.

## Decision 2 — Design

**Have we identified and validated the right solution?**

| Evidence | What to establish | Suggested evidence owner |
| --- | --- | --- |
| Solution options | Simplest effective approach; comparison with baseline and alternatives | Product / Engineering |
| Validation | PoC, experiment or other proportionate evidence of feasibility and commercial utility; known limitations | Engineering / Product |
| Business case | Incremental benefits, build/run/change costs, sensitivity to adoption and errors | Product / Finance / Business |
| Decision Operating Model | Objectives, rights, constraints, workflows, human intervention, fallback | Business / Product |
| Evaluation design | Intended scope; representative cases; ground truth; proposed acceptance criteria and error costs | Product / Domain experts / Engineering |
| Assurance design | Risk assessment, data permissions, controls, oversight, escalation and required approvals | Risk / Engineering / Business |

**Challenge:** Does additional complexity justify its additional value, cost and risk? Have we validated the assumptions most likely to make the solution commercially unsuitable?

**Possible decisions:** Commit proportionate development investment; simplify or redesign; validate further; defer; stop.

## Decision 3 — Develop

**Do we have sufficient evidence to deploy?**

| Evidence | What to establish | Suggested evidence owner |
| --- | --- | --- |
| Product evaluation | Representative and edge-case results, repeatability where relevant, scope adherence, known limitations | Product / Engineering / Domain experts |
| Failure diagnosis | Material failures understood, mitigated or resolved; retest evidence | Engineering / Product |
| Technical readiness | Integration, capacity, reliability, security, monitoring, rollback or safe recovery | Engineering |
| Operational readiness | User acceptance, training, support, ownership, human intervention and escalation tested | Business / Product / Engineering |
| Control evidence | Permissions, safeguards, required assessments and approvals; unresolved issues | Control owners / Risk |
| Economics | Updated total cost, expected usage, unit economics and benefits assumptions | Product / Finance |
| Release plan | Rollout scope, monitoring, stop criteria, contingency and decision record | Product / Engineering / Business |

**Challenge:** Do the results support the intended use under realistic conditions? Are limitations understood, required controls effective and mandatory obligations met? Is any restricted rollout explicitly bounded and authorised?

**Possible decisions:** Deploy; approve a bounded rollout if requirements permit; remediate and retest; defer; stop. A commercial case cannot override legal or safety requirements.

## Decision 4 — Deploy

**Should we scale, improve or stop?**

| Evidence | What to establish | Suggested evidence owner |
| --- | --- | --- |
| Realised value | Incremental outcome relative to a credible baseline; attribution assumptions; benefits variance | Business / Finance / Product |
| Adoption | Eligible use, actual use, workflow friction and action on recommendations | Business / Product |
| Decision quality | Outcome and error measures; feedback; evaluated overrides; performance by relevant segment | Product / Engineering / Business |
| Reliability and cost | Availability, latency, drift, incidents, actual run cost and cost per successful outcome | Engineering / Product |
| Control effectiveness | Ongoing monitoring, exceptions, escalations, changes in use or exposure | Control owners / Risk |
| Next investment | Root cause of gaps; improvement options; marginal value and cost; retirement implications | Product / Business / Engineering |

**Challenge:** Are we delivering value safely and sustainably? Which intervention would improve the outcome most? Does scaling change the risk, cost or operating model?

**Possible decisions:** Scale; improve; maintain; restrict or suspend; retire. Revisit Discovery or Design if the business case or solution is invalidated.

## Decision record — reusable template

Copy the following for an initiative or portfolio review. Evidence may be linked rather than duplicated. A named decision authority should be established before the review.

```text
Product / opportunity:
Decision being made:
Date / accountable decision authority:
Business sponsor:
Intended outcome and baseline:
Evidence reviewed (links, dates, owners):
Key assumptions and uncertainties:
Alternatives considered:
Value and cost assessment:
Risk, controls and applicable requirements:
Unresolved issues / dependencies:
Decision and rationale:
Conditions or scope restrictions (if permitted):
Actions, owners and review date:
Evidence that would trigger reconsideration:
```

The suggested evidence owners are contributors, not a universal RACI. Business outcomes remain with the business; Product coordinates the investment and product decision; Engineering is responsible for technical readiness; Risk provides independent challenge where required. Formal approval and risk acceptance follow local governance.

## Example — synthetic commercial insights assistant

| Decision | Illustrative evidence and outcome |
| --- | --- |
| Discovery | Analysts spend time answering recurring performance questions. Validate the workload and compare self-service reporting with an AI assistant before committing. |
| Design | A limited prototype can retrieve governed metrics but struggles with ambiguous questions. Define performance visibility and root cause diagnosis as the permitted scope; require clarification rather than allowing autonomous actions. |
| Develop | Representative questions include known answers, ambiguous metrics and unauthorised data requests. If material calculation errors remain, remediate and retest rather than release. |
| Deploy | A bounded release, once approved, monitors valid answer rate, adoption, time saved, incidents and cost per successful answer. Expand only if observed benefits and control evidence support it. |

This example is hypothetical, not an employer case study or a claim of measured results. Acceptance thresholds and detailed implementation methods are intentionally not supplied.

Next: [Investment Leakage diagnostic](03-investment-leakage-diagnostic.md).
