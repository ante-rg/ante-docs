# Ante Project Charter

This document sets out why the project exists, what it delivers, who is responsible for what, and how the team makes decisions.

- **Charter Owner:** Jurijs
- **Status:** v1
- **Last Updated:** 2026-12-05

## 1. Purpose

The project tests whether gambling-related harm can be predicted early from player account data. It starts with transparent rules built from published harm markers, compares them with machine-learning models, and demonstrates in an MVP how the resulting risk scores can help a casino's analysts decide which players to review first. The project does not claim that any regulator requires this particular system.

## 2. Objectives

- **O1 (8 Nov 2026, MS2).** Build a one-command pipeline turning at least 100 accounts' raw events into sessions and behavioral markers, freeze the outcome label and evaluation protocol, and score the rule baseline against the label.
- **O2 (22 Nov 2026, MS3).** Compare at least two machine-learning models with the rule baseline at the same review capacity on the share of harm-related events flagged 7 to 30 days ahead and on median lead time, evaluated on held-out players.
- **O3 (6 Dec 2026, MS4).** Deploy an API and a dashboard that score a replayed event stream, return each score with its top three reasons, and pass tests confirming that API scores match the offline model.
- **O4 (15 Dec 2026, MS6).** Publish the documented pipeline with a model card covering data protection, ethical risks, and limitations, verified by an independent rerun.

## 3. Scope

### In Scope

The project uses pseudonymized player data from one casino operator. The work is organized into six thematic work packages:

- **WP1 - Project management and documentation.** Proposal and charter, risk register, and meeting and iteration logs.
- **WP2 - Data governance and domain knowledge.** Data management plan, indicator catalog, and rule baseline.
- **WP3 - Data engineering.** Data contract, data quality report, and data and feature pipeline.
- **WP4 - Predictive modeling and evaluation.** Evaluation protocol, models vs baseline report, and selected model with explanations.
- **WP5 - Demonstration (MVP).** Scoring API, analyst dashboard, and CI/CD pipeline.
- **WP6 - Synthesis and dissemination.** Documented pipeline and model card, presentation and live demonstration, and public project profile.

### Out of Scope

- **Live-platform integration.** Nothing is deployed against live players or connected to operator systems.
- **Automated interventions.** A score never triggers an intervention or account action on its own.
- **Measuring intervention effects.** The project does not measure whether any intervention reduces harm.
- **Clinical diagnosis.** Scores support human review; they do not diagnose problem gambling.
- **Compliance certification.** The baseline and the models are not certified against any regulation.
- **External validation.** Results are not validated on other operators' data; transferability is a limitation and future work.

## 4. Success Criteria

1. **Answered research question.** Under the frozen evaluation protocol, the project shows whether machine-learning models flag at-risk players earlier than the rule baseline on the same held-out players and at the same review capacity.
2. **Usable review queue.** An analyst can open the dashboard, see players ranked by risk, and understand why each one was flagged from its top three reasons.
3. **Reproducible pipeline.** Someone who did not write the pipeline can rerun it from its README and get the same results.

No accuracy target is set: a negative result still answers the research question, and an inconclusive one must state the smallest difference the data could have detected. Passing tests show software behavior, not clinical or operational validity.

## 5. Team and Responsibilities

| Member                 | Roles                                | Leads    | Primary responsibilities                                                                                 |
| ---------------------- | ------------------------------------ | -------- | -------------------------------------------------------------------------------------------------------- |
| Jurijs Kaminskis       | Product Owner, Business Intelligence | WP1, WP2 | Prioritizes the backlog and scope, confirms when work is done, owns the data, supplies domain knowledge  |
| Daniils Buts           | Process Expert, Data Scientist       | WP6      | Facilitates events and safeguards the process, supports in data exploration and experiments              |
| Andrejs Fjodorovs      | Lead Data Scientist                  | WP4      | Drives exploration, research, and modeling activities, designs experiments and evaluation                |
| Arturs Greķe           | Data Engineer                        | WP3      | Extracts and prepares player data, maintains data contract and quality checks, provides domain expertise |
| Volodymyr Stishkovskyi | Software Developer, ML Engineer      | WP5      | Builds the scoring API and dashboard, handles deployment and DevOps                                      |

Each work package has a _lead_ who is accountable for the package deliverables (but not necessarily its sole contributor).

## 6. Milestones

Work is delivered in four Product Increments (20 Oct - 15 Dec 2026). Each increment closes on a milestone; MS1 is the data gate and MS5 freezes the results before the final synthesis.

| Planned date | Milestone or deliverable                                                 |
| ------------ | ------------------------------------------------------------------------ |
| 20 Oct 2026  | D1.1 Proposal and charter                                                |
| 30 Oct 2026  | MS1 Data and label source confirmed; D2.1 Data management plan           |
| 08 Nov 2026  | MS2 Baseline ready, closing Increment 1 (Baseline benchmark); O1         |
| 22 Nov 2026  | MS3 Models compared, closing Increment 2 (Models vs rule baseline); O2   |
| 06 Dec 2026  | MS4 MVP complete, closing Increment 3 (Explained review queue); O3       |
| 10 Dec 2026  | MS5 Results frozen                                                       |
| 15 Dec 2026  | MS6 Final delivery, closing Increment 4 (Reproducible and presented); O4 |
| 15 Dec 2026  | Presentation materials (D6.2); presentation date per course schedule     |
| 27 Dec 2026  | Individual reflections                                                   |

## 7. Data and Ethics

- **Data use.** The [data management plan](data_management_plan.md) records which data the project uses, on what basis, and how it is stored, shared, published, and deleted.
- **Outcome label.** Self-exclusion records are the source of outcome labels. It only serves as a proxy for harm, so results are reported as such.
- **Human review.** Scores rank players for staff review, each with its top three reasons, and never act on a player on their own.
- **Limitations.** The model card documents false-positive and false-negative costs, selection bias, temporal leakage, subgroup limitations, re-identification risk, and automation bias, and warns against uses other than harm prevention.
- **Reporting.** Every result states its dataset, population, outcome proxy, observation window, and limitations, and is reported even if it is negative.
- **Regulation.** GDPR applies to all player data. The EU AI Act does not apply to research before a system is placed on the market or put into service (Art. 2(8)); an operator deploying such a system would need its own assessment.

## 8. Ways of Working

- **Process.** The team uses a process adapted from Data Driven Scrum, as described in the [methodology](methodology.md).
- **Meetings.** Notes and decisions are kept in [meeting notes](meetings/README.md) in this repository.
- **Risks.** The [risk register](risk_register.md) is reviewed at team reviews, and updated whenever a risk changes.
