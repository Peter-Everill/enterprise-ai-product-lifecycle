# 01 — Enterprise AI Product Lifecycle Framework

**Decisions to Value | Public edition** · [Repository home](README.md)

## The commercial problem

An AI opportunity is not the same as realised business value. Investment can lose value through poor prioritisation, unnecessary solution complexity, inefficient delivery and weak benefits realisation. I refer to this as AI Investment Leakage.

The lifecycle provides a discipline for making four leadership decisions. It is not a requirement to progress every initiative to production.

![Four leadership decisions across the AI product lifecycle](assets/lifecycle-framework.png)

| Stage | Leadership decision | Leakage addressed | Commercial objective |
| --- | --- | --- | --- |
| Discovery | Is this opportunity worth pursuing? | Misallocated investment | Allocate investment and engineering capacity to opportunities with the strongest potential returns. |
| Design | Have we identified and validated the right solution? | Poor solution design | Validate the simplest effective solution and its operating model before committing significant development investment. |
| Develop | Do we have sufficient evidence to deploy? | Delivery inefficiency | Reduce avoidable rework, focus development effort where it adds value and accelerate responsible deployment. |
| Deploy | Should we scale, improve or stop? | Unrealised business value | Use production evidence to improve realised value and determine whether to scale, improve, maintain or retire. |

## Discovery — Is this opportunity worth pursuing?

Start with the economic opportunity and the decision or workflow driving it. Separate total opportunity from realistically addressable value. Compare AI with non-AI interventions and establish whether the data, investment and organisational change are feasible.

**Decision output:** A prioritised opportunity with an accountable business sponsor, initial value hypothesis, alternatives, risks and explicit assumptions to test; or a decision to defer or stop.

## Design — Have we identified and validated the right solution?

Select the simplest effective solution. Use proportionate experiments or proof of concept to test the assumptions that could invalidate the investment. Assess the economics of errors, human intervention and running costs alongside technical performance.

Design two interconnected capabilities:

- **AI product:** Data, models, tools, orchestration and controls delivering the technical capability.
- **Decision Operating Model:** Objectives, decision rights, workflows, constraints and human responsibilities through which the business realises value.

Autonomy is an operating model decision as much as a technical design decision. Establish who can act, what can be delegated, when a human intervenes and how outcomes are measured.

**Decision output:** Validated solution and business case, defined operating model, evaluation approach, assurance needs and a proportionate commitment to development; or a redesign, simpler intervention or stop decision.

## Develop — Do we have sufficient evidence to deploy?

Translate the intended capability into testable requirements. Evaluate what the product should do and what it should not do. Test representative cases and failure modes, and diagnose whether errors originate in data, business definitions, models, context, tools, orchestration or operational processes.

For generative AI assistants, my Five Levels of Decision Intelligence provide a useful way of discussing scope: performance visibility, root cause intelligence, strategic trade-off decisions, automated decisioning and enterprise optimisation. These are capability types, not a requirement to increase autonomy. Each permitted activity needs appropriate evidence and controls.

**Decision output:** Documented deployment recommendation supported by product evaluation, operational readiness, security, control effectiveness and updated economics; or further development, restricted release, deferral or stop. Release must satisfy applicable requirements.

## Deploy — Should we scale, improve or stop?

Measure incremental value against a credible baseline, alongside adoption, decision quality, operating cost and risk. Where performance is weak, diagnose whether the source is the original investment case, Decision Operating Model, AI product or operating economics. Human overrides and feedback can help identify improvement opportunities, provided they are evaluated rather than assumed to be correct.

**Decision output:** Scale, improve, maintain, restrict, suspend or retire based on evidence. Feed learning back to the relevant earlier decision. Retirement includes safe transition and management of retained data and dependencies.

## Applying the lifecycle to different technologies

| Product type | Illustrative Design evidence | Illustrative Develop / Deploy evidence |
| --- | --- | --- |
| Predictive ML | Error trade-offs; baseline comparison; data feasibility | Representative validation; drift; outcome and override monitoring |
| Mathematical optimisation | Objective function; constraints; feasible alternatives | Constraint compliance; solution quality; business outcomes |
| Generative AI assistant | Task scope; grounding strategy; data permissions | Groundedness, task accuracy, refusal behaviour, reliability and cost |
| Agentic workflow or autonomous agent | Permitted tools/actions; decision authority; oversight | Tool and action correctness; end-to-end evaluations; recovery; ongoing control monitoring |

These categories can overlap. The evidence should follow the actual capability and risk, not the technology label.

## Enterprise principles

Business owns outcomes, the Decision Operating Model and adoption. AI Product owns the investment hypothesis, strategy, priorities and value performance. Engineering owns technical design, quality and operational reliability. Risk and governance provide oversight, assurance and independent challenge. Actual approval authority, residual risk acceptance and escalation must follow organisational policy and applicable obligations.

Use the [decision and evidence matrix](02-decision-and-evidence-matrix.md) to operationalise the decisions and the [diagnostic](03-investment-leakage-diagnostic.md) to examine recurring weaknesses.

### Reference points

- [UK Government — Introduction to AI assurance](https://www.gov.uk/government/publications/introduction-to-ai-assurance)
- [EU AI Act — Article 9, risk management systems for high-risk AI within scope](https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-9)

These references inform the assurance discussion; this framework is not a compliance checklist. Assess applicability separately.
