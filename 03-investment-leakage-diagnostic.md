# 03 — AI Investment Leakage Diagnostic

**Decisions to Value | Public edition** · [Repository home](README.md)

## Purpose

Where is your organisation losing value from AI investment? Which leadership decisions are contributing to it? What capabilities need strengthening?

This public diagnostic is designed to support an executive conversation, not produce a maturity ranking or an estimate of financial leakage. It contains 24 illustrative questions drawn from the four lifecycle decisions. It does not disclose a proprietary scoring or implementation methodology.

## How to use it

Select a representative set of initiatives, including those stopped, in development and in production. Invite business, product, engineering, finance and risk stakeholders to discuss the evidence. Use the same review period and distinguish between practices that are absent, inconsistent, demonstrated or not applicable. Record disagreements and missing evidence rather than averaging them away.

For each question, record **Demonstrated / Inconsistent / Not demonstrated / Unknown / Not applicable**, supporting evidence, and the potential business or risk consequence. A demonstrated practice means there is evidence of it being used, not merely documented. Do not treat these categories as numerical scores. Prioritise investigation by materiality, risk and strength of evidence; escalate safety or compliance concerns through the appropriate channels immediately.

## 1 — Misallocated investment (Discovery)

| ID | Diagnostic question | Example evidence to examine |
| --- | --- | --- |
| D01 | Do we start with an economic or operational problem rather than an AI use case? | Opportunity diagnosis; business KPI baseline |
| D02 | Do we distinguish total opportunity from realistically addressable value? | Driver analysis; assumptions and ranges |
| D03 | Do we compare AI with simpler non-AI interventions? | Options analysis; baseline comparison |
| D04 | Do we prioritise investments using incremental benefits, costs, risks and available capacity? | Portfolio decisions; investment assumptions |
| D05 | Do we establish data feasibility and identify material constraints before significant commitment? | Data assessment; dependencies; initial risks |
| D06 | Is a business sponsor accountable for the outcome and able to change the decision or workflow? | Named sponsor; operating authority; outcome measures |

**Look for:** Initiatives selected because of technology enthusiasm, overlapping investments, unsupported benefits forecasts, or products without an empowered business owner.

## 2 — Poor solution design (Design)

| ID | Diagnostic question | Example evidence to examine |
| --- | --- | --- |
| S01 | Do we challenge whether additional technical complexity delivers incremental value? | Architecture options; comparison with simpler solutions |
| S02 | Do experiments test the assumptions that could invalidate the business case? | Experiment plans; results; decision records |
| S03 | Do we consider the business consequences of errors as well as technical accuracy? | Error economics; operational impact assessment |
| S04 | Is the Decision Operating Model designed alongside the product? | Workflow, decision rights, objectives and constraints |
| S05 | Are delegated actions, human intervention and fallback arrangements explicitly defined? | Action boundaries; oversight design; escalation routes |
| S06 | Can we simplify, redesign or stop an initiative when the evidence no longer supports it? | Decisions on unsuccessful PoCs; updated business cases |

**Look for:** Unnecessary autonomy, technically impressive prototypes with poor economics, unclear business ownership, or commitments made before validation.

## 3 — Delivery inefficiency (Develop)

| ID | Diagnostic question | Example evidence to examine |
| --- | --- | --- |
| B01 | Do we define intended capability and measurable acceptance criteria before substantial development? | Scope; evaluation plan; acceptance criteria |
| B02 | Do we evaluate representative tasks, edge cases and behaviours outside permitted scope? | Evaluation datasets; test results; control tests |
| B03 | Can teams diagnose the source of failures rather than repeatedly adjust the whole solution? | Traces; component tests; defect investigations |
| B04 | Are integration, operational readiness and user workflow tested alongside technical performance? | End-to-end tests; readiness and user acceptance evidence |
| B05 | Are security, assurance and release controls built into delivery and tested before deployment? | Assurance plan; control evidence; approval record |
| B06 | Do deployment decisions consider updated economics, limitations and production evidence requirements? | Release recommendation; costs; monitoring and recovery plan |

**Look for:** Repeated rework, late assurance findings, unclear acceptance criteria, or deployment decisions based primarily on delivery dates.

## 4 — Unrealised business value (Deploy)

| ID | Diagnostic question | Example evidence to examine |
| --- | --- | --- |
| P01 | Can we measure incremental business value against a credible baseline? | Benefits tracker; comparison method; attribution assumptions |
| P02 | Do we understand adoption and whether users act on the product's outputs? | Eligible and active users; workflow metrics; qualitative feedback |
| P03 | Can we distinguish technical underperformance from business process or operating model problems? | Root cause investigations; process and product metrics |
| P04 | Can we trace decisions and evaluate human overrides where relevant and permitted? | Decision records; override analysis; privacy-aware traceability |
| P05 | Do we monitor ongoing quality, control effectiveness and cost per successful outcome? | Production monitoring; incident reviews; actual operating costs |
| P06 | Do we use evidence to decide whether to scale, improve, maintain, restrict or retire a product? | Portfolio reviews; decision records; actions and owners |

**Look for:** Products counted as successes because they were launched, low adoption, benefits without attribution, deteriorating economics or unmanaged changes in risk.

## Capture findings

| Question ID | Initiative or portfolio | Assessment | Evidence / gap | Potential impact | Next action / owner |
| --- | --- | --- | --- | --- | --- |
| | | | | | |

### From diagnosis to intervention

Group recurring findings by the underlying cause rather than the number of negative responses. A single material weakness can matter more than several minor ones. Identify which lifecycle decision is affected, who can change the practice, what improvement would look like and what evidence will demonstrate progress.

| Finding (synthetic example) | Potential cause to validate | Illustrative intervention | Evidence of improvement |
| --- | --- | --- | --- |
| Teams repeatedly rebuild AI assistants after user testing | Intended analytical scope and acceptance criteria are ambiguous | Define intended tasks and representative evaluation cases earlier | Less avoidable rework; improved first-pass task quality without weaker controls |
| A recommendation product has good model accuracy but low uptake | Workflow timing, usability or trust may be poor | Observe user workflow and test a targeted change | Adoption and incremental outcomes improve relative to baseline |
| Many prototypes progress despite weak economics | Portfolio incentives may reward deployment counts | Review alternatives and update business cases at investment decisions | Better-supported decisions, including justified stops; benefits relative to forecast |

These are illustrative hypotheses, not established causal relationships. Validate the causes and choose interventions using local evidence.

## Review outcomes

Use the five performance dimensions from the lifecycle article to assess whether interventions are working: investment effectiveness, delivery productivity, speed to value, operational quality and risk, and benefits realisation. Interpret measures together. More deployments or faster delivery are not improvements if weak investments progress or operational risk increases.

## Boundaries

The diagnostic is a conversation starter, not an audit, regulatory assessment, benchmark or quantified financial loss model. It intentionally excludes scoring weights, proprietary thresholds and detailed mobilisation methods. It should be adapted to the organisation's context and does not replace formal risk or compliance processes.

*Decisions to Value — Start with the business decision. Size the opportunity. Build the AI product that improves the decision.*
