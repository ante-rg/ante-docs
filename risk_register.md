# Ante Risk Register

This register supports the [project plan](project_plan.md). Update it whenever a risk, trigger, score, or response changes.

- **Register Owner:** Jurijs
- **Last Updated:** 2026-12-23
- **Review Frequency:** Whenever a risk changes

## Scoring Key

| Score | Rating    | Action                            |
| ----- | --------- | --------------------------------- |
| 1-6   | 🟢 Low    | Monitor                           |
| 8-12  | 🟡 Medium | Actively manage                   |
| 15-25 | 🔴 High   | Escalate at the next team meeting |

Score = Likelihood (1-5) × Impact (1-5)

## Summary

| ID  | Risk                              |  L  |  I  | Score | Status | Owner     |
| --- | --------------------------------- | :-: | :-: | :---: | ------ | --------- |
| R01 | No permitted player data          |  2  |  5  | 🟡 10 | Open   | Jurijs    |
| R02 | No trustworthy harm proxy         |  4  |  3  | 🟡 12 | Open   | Daniils   |
| R03 | Future leakage                    |  2  |  4  | 🟡 8  | Open   | Andrejs   |
| R04 | Privacy exposure                  |  2  |  5  | 🟡 10 | Open   | Arturs    |
| R05 | Misleading interpretation         |  3  |  3  | 🟡 9  | Open   | Andrejs   |
| R06 | Schedule or contribution gaps     |  3  |  3  | 🟡 9  | Open   | Jurijs    |
| R07 | Data owner's conflict of interest |  2  |  4  | 🟡 8  | Open   | Daniils   |
| R08 | Automated decisions about players |  1  |  4  | 🟢 4  | Open   | Volodymyr |
| R09 | Scores used for other purposes    |  3  |  4  | 🟡 12 | Open   | Daniils   |
| R10 | Cohort recognized, not early harm |  4  |  4  | 🔴 16 | Open   | Daniils   |
| R11 | Too few cases to compare methods  |  4  |  3  | 🟡 12 | Open   | Andrejs   |
| R12 | Overfitting to Validation         |  3  |  3  | 🟡 9  | Open   | Andrejs   |

## Risks

### R01 - No permitted player data

**Category:** Data access · **Owner:** Jurijs · **Status:** Open · **Likelihood:** 2 · **Impact:** 5 · **Score:** 🟡 10

The team may not obtain written, applicable permission to use operator player data, leaving no real dataset for analysis.

**Update (2026-12-15):** The full export of 10,000 accounts was delivered ([ante-research#17](https://github.com/ante-rg/ante-research/issues/17)). The [data management plan](data_management_plan.md) records the permission as reported by Jurijs.

**Update (2026-12-23):** Jurijs, as the data owner, considers all project data acceptable to share publicly. The wording of the agreement clauses is still not on record.

**Mitigation:**

- [ ] Obtain current wording of customer agreement clauses 3.2, 3.7, and 11.1
- [ ] Document applicability to the specific dataset, purpose, team, and transfer, based on that wording
- [x] Record fields, pseudonymization method, access list, storage, retention, and deletion rule ([data management plan](data_management_plan.md))
- [x] Keep the synthetic-data route ready as the fallback deliverable; do not claim external validation (the fallback was not needed)

**Trigger:** Permission withdrawn, or the clause wording found not to cover this use.

**Residual score (after mitigation):** L1 × I5 = 5 🟢

### R02 - No trustworthy harm proxy

**Category:** Evaluation · **Owner:** Daniils · **Status:** Open · **Likelihood:** 4 · **Impact:** 3 · **Score:** 🟡 12

Available labels may not reliably indicate gambling harm, so predictive performance cannot be measured meaningfully.

**Update (2026-12-15):** The label is the first recorded self-exclusion within 30 days, set by the player. It is dated and consistent, so methods can be compared, but it remains a partial and biased proxy for harm.

**Mitigation:**

- [x] Record whether any label is independently assessed, what it means, who assigned it, and when ([ante-research#22](https://github.com/ante-rg/ante-research/issues/22), [prediction protocol](https://github.com/ante-rg/ante-research/blob/main/docs/prediction-protocol.md) section 3.4)
- [x] Decide the source of harm-event labels ([project charter](project_charter.md) section 7)
- [x] Define the outcome in the evaluation protocol before any method is scored (D4.1, [ante-research#38](https://github.com/ante-rg/ante-research/issues/38))
- [x] Document selection and uncertainty (protocol sections 2, 7, and 11)
- [ ] State the limits of the proxy in the model card (D6.1).

**Trigger:** A result reported as prediction of harm rather than of recorded self-exclusion, or the label found to be incomplete.

**Residual score (after mitigation):** L4 × I2 = 8 🟡

### R03 - Future leakage

**Category:** Technical · **Owner:** Andrejs · **Status:** Open · **Likelihood:** 2 · **Impact:** 4 · **Score:** 🟡 8

Information unavailable at prediction time may leak into features or evaluation, inflating reported performance.

**Update (2026-12-15):** Independent recomputation of the Training snapshot features found no mismatches. What remains is that some provider records are completed after the fact (withdrawals, combined rounds, and funding source), so they may not match what was known at the cutoff.

**Mitigation:**

- [x] Enforce as-of cutoffs in the pipeline and split the data by player ([prediction protocol](https://github.com/ante-rg/ante-research/blob/main/docs/prediction-protocol.md) sections 2 and 3)
- [x] Review source lineage and the holdout protocol ([ante-research#36](https://github.com/ante-rg/ante-research/issues/36), [ante-research#39](https://github.com/ante-rg/ante-research/issues/39))
- [ ] Don't read or show Internal Test outcomes until the selected methods are frozen ([ante-research#51](https://github.com/ante-rg/ante-research/issues/51))
- [ ] Load only Validation accounts into the application until the final evaluation ([ante-research#31](https://github.com/ante-rg/ante-research/issues/31))
- [ ] State the provider-record limitation in the model card (D6.1)

**Trigger:** Feature after cutoff, Internal Test outcomes read or shown before the freeze, or shared train/test players.

**Residual score (after mitigation):** L1 × I4 = 4 🟢

### R04 - Privacy exposure

**Category:** Privacy · **Owner:** Arturs · **Status:** Open · **Likelihood:** 2 · **Impact:** 5 · **Score:** 🟡 10

A player could be identified from the published data. The data is pseudonymized, but the full export has the operator's account IDs, exact amounts, and exact timestamps, which can single out a player when combined with other records.

**Update (2026-12-23):** The data owner considers all project data acceptable to share publicly, so publishing it is no longer a trigger ([data management plan](data_management_plan.md) sections 3 and 6). Copies that others have downloaded can't be recalled.

**Mitigation:**

- [x] Record what may be published and what may never be ([data management plan](data_management_plan.md) section 6)
- [ ] Keep the keys behind the pseudonyms, and any mapping from them to operator IDs, out of everything published
- [ ] Take a dataset down if the data owner withdraws the permission for it
- [ ] Delete all datasets once the module has been assessed ([data management plan](data_management_plan.md) section 8)

**Trigger:** A player identified, a key or ID mapping published, or permission withdrawn for a dataset.

### R05 - Misleading interpretation

**Category:** Communication · **Owner:** Andrejs · **Status:** Open · **Likelihood:** 3 · **Impact:** 3 · **Score:** 🟡 9

Review scores may be presented or read as clinical diagnosis or proven harm reduction.

**Update (2026-12-15):** The dashboard says that the score is not a diagnosis.

**Mitigation:**

- [x] Use human-review framing in the dashboard
- [ ] Align the application's wording and model card with the research outcome (recorded self-exclusion)
- [ ] Present the reasons behind a score as what raised it, not as causes of harm
- [ ] Hold a critical review of claims before presentation

**Trigger:** Score described as diagnosis, loss, or measured harm reduction, or an exploratory result presented as confirmed.

### R06 - Schedule or contribution gaps

**Category:** Process · **Owner:** Jurijs · **Status:** Open · **Likelihood:** 3 · **Impact:** 3 · **Score:** 🟡 9

Work may slip or individual contributions may go unrecorded, weakening milestones and assessment evidence.

**Mitigation:**

- [x] Record decisions and link work to board cards in the iteration log
- [ ] Fill in the contributions record and have each member confirm their part
- [ ] Revise scope early when milestones are at risk

**Trigger:** Cards without owners, evidence, or review.

### R07 - Data owner's conflict of interest

**Category:** Ethics · **Owner:** Daniils · **Status:** Open · **Likelihood:** 2 · **Impact:** 4 · **Score:** 🟡 8

Jurijs owns the operator that supplies the data and also leads data governance and the rule baseline, so the extract, the label, or the reporting of results could be shaped by the operator's interests, even unintentionally.

**Update (2026-12-15):** The evaluation protocol was written before any method was scored ([ante-research#38](https://github.com/ante-rg/ante-research/issues/38)).

**Mitigation:**

- [x] Approve the outcome label and evaluation protocol as a team, not by the data owner alone, and record the decision ([prediction protocol](https://github.com/ante-rg/ante-research/blob/main/docs/prediction-protocol.md))
- [x] Write the evaluation protocol before any method is scored, and keep later revisions in its history ([prediction protocol](https://github.com/ante-rg/ante-research/blob/main/docs/prediction-protocol.md))
- [ ] Report every pre-registered result, whatever it shows

**Trigger:** Extract, label, or reported results changed at the data owner's request without a recorded team decision.

### R08 - Automated decisions about players

**Category:** Ethics · **Owner:** Volodymyr · **Status:** Open · **Likelihood:** 1 · **Impact:** 4 · **Score:** 🟢 4

A score could be used to act on a player without a staff decision, such as an automatic limit or account action, which the GDPR restricts (Art. 22).

**Update (2026-12-15):** The API and dashboard only show scores and record reviews. No endpoint acts on a player.

**Mitigation:**

- [x] Use scores only to rank players for staff review, each with its top three reasons
- [x] Keep interventions and account actions out of the API and dashboard

**Trigger:** A feature, endpoint, or claim that acts on a player without a staff decision.

### R09 - Scores used for other purposes

**Category:** Ethics · **Owner:** Daniils · **Status:** Open · **Likelihood:** 3 · **Impact:** 4 · **Score:** 🟡 12

Scores, features, or the pipeline could be reused for purposes other than harm prevention, such as marketing.

**Update (2026-12-23):** The data and two trained models are public, so the team can state the permitted purpose but can't control reuse.

**Mitigation:**

- [x] Record harm prevention as the only permitted purpose in the [data management plan](data_management_plan.md) (section 1)
- [x] Warn against other uses in the model card of each published model ([LightGBM v1](https://github.com/ante-rg/ante-research/releases/tag/lgbm-f0f1-v1), [logistic regression v1](https://github.com/ante-rg/ante-research/releases/tag/logreg-f0f1-v1))
- [ ] Repeat the warning in the final model card (D6.1)

**Trigger:** A request or proposal to use scores, features, or outputs outside harm prevention.

### R10 - Cohort recognized, not early harm

**Category:** Evaluation · **Owner:** Daniils · **Status:** Open · **Likelihood:** 4 · **Impact:** 4 · **Score:** 🔴 16

A score may recognize which players belong to the sampled self-excluded group, rather than when a player is approaching self-exclusion. Self-excluded accounts were oversampled (10% of the export), come from an earlier period, and are spread unevenly across projects. The markers may also describe a player's usual behavior rather than an early sign. A good result would then not mean early warning.

**Evidence (2026-12-15):**

- In cross-validation on Training, LightGBM separates future self-excluders from other players more than 90 days ahead with an AUC of 0.757, against 0.629 for the marker rule ([H6 report](https://github.com/ante-rg/ante-research/blob/main/reports/h6-comparison.md)). An AUC of 0.5 would mean no recognition.
- Removing the history-length inputs does not change this ([ante-research#52](https://github.com/ante-rg/ante-research/issues/52)).
- None of the tested behaviors rises within a player before self-exclusion ([iteration log](iteration_log.md), I9).

**Mitigation:**

- [x] Forbid inputs that encode the sampling, such as project, currency, calendar date, and tenure (protocol section 4)
- [x] Rank players within each project and week (protocol section 5)
- [x] Report the negative control and the 2026-only window for every method (protocol section 8)
- [ ] Include a limit on cohort recognition in the rule that selects the final model ([ante-research#57](https://github.com/ante-rg/ante-research/issues/57))
- [ ] Report the negative control next to the main result in the model card (D6.1) and the presentation (D6.2)

**Trigger:** The selected model's negative-control AUC is more than 0.05 above the marker rule's (the limit used for H6).

**Residual score (after mitigation):** L3 × I3 = 9 🟡

### R11 - Too few cases to compare methods

**Category:** Evaluation · **Owner:** Andrejs · **Status:** Open · **Likelihood:** 4 · **Impact:** 3 · **Score:** 🟡 12

Player activity is sparse, and many players self-exclude within an hour of their only or last session, so few cases can be flagged in advance. The final evaluation may be unable to show whether a model is better than the marker rule.

**Evidence (2026-12-15):**

- Only 257 of the 696 first self-exclusions in Training can be flagged by a weekly queue, and only 60 of 149 in Validation.
- Internal Test is expected to have about 55 such cases, enough to detect only differences in recall of roughly 16 to 24 points or more (protocol section 11).
- H6 is already Inconclusive on Training: LightGBM's early recall is 0.032 [-0.037, 0.104] above the marker rule's ([ante-research#11](https://github.com/ante-rg/ante-research/issues/11)).

**Mitigation:**

- [x] Report every comparison with intervals, and state that Inconclusive does not mean equivalent
- [x] Compare methods by cross-validation on Training, which has the most cases ([design](https://github.com/ante-rg/ante-research/blob/main/docs/cross-validation.md))
- [x] Report recall over all first self-exclusions next to recall over the cases that can be flagged
- [ ] Present the marker rule as a valid outcome if no model is clearly better
- [ ] If the final comparison is inconclusive, state the smallest difference the data could have detected ([project charter](project_charter.md) section 4)

**Trigger:** The interval of the final comparison contains 0.

**Residual score (after mitigation):** L4 × I2 = 8 🟡

### R12 - Overfitting to Validation

**Category:** Evaluation · **Owner:** Andrejs · **Status:** Open · **Likelihood:** 3 · **Impact:** 3 · **Score:** 🟡 9

Trying many methods, settings, and feature sets on the same Validation and Training accounts makes the best one look better than it is, so the final model may be chosen by chance.

**Evidence (2026-12-15):**

- Validation has only 60 cases that can be flagged, and has already been used for 12 LightGBM and 4 logistic regression settings, and for four variants of each model.
- An earlier version of the variants was scored on Validation before they were registered, and H6 was moved to Training after earlier results were known. Both are disclosed ([iteration log](iteration_log.md), I11). The first one met this risk's trigger.

**Mitigation:**

- [x] Register each method in its own document before it is scored (protocol section 9.1)
- [x] Keep Internal Test for one final evaluation that selects nothing (protocol section 9.2)
- [ ] Write down the rule for selecting the final model before trying further methods ([ante-research#57](https://github.com/ante-rg/ante-research/issues/57))
- [ ] Freeze the selected methods and publish their hashes before the final evaluation ([ante-research#51](https://github.com/ante-rg/ante-research/issues/51))
- [ ] Report how many methods and settings were tried

**Trigger:** A method scored before it is registered, or selected by a rule written after its results were seen.

**Residual score (after mitigation):** L2 × I3 = 6 🟢

## Closed Risks

| ID  | Risk     | Closed | Outcome |
| --- | -------- | ------ | ------- |
| -   | None yet | -      | -       |

## Change Log

| Date       | Change                                                                                      |
| ---------- | ------------------------------------------------------------------------------------------- |
| 2026-10-20 | Initial version with R01 to R09                                                             |
| 2026-12-15 | Reviewed all risks after I11 and recorded the state of their mitigations                    |
|            | Lowered R01 (15 to 5), R02 (16 to 12), and R03 (12 to 8)                                    |
|            | Added R10 to R12, covering two risks raised at the 2026-10-26 and 2026-11-26 meetings       |
| 2026-12-23 | Raised R01 (5 to 10) and R09 (8 to 12)                                                      |
|            | Refocused R04 on identifying a player, since the project data may be shared publicly        |
|            | Updated R03, R06, and R10 to R12 with the current state and mitigations                     |
|            | Moved the scores out of the headings, so that links to a risk no longer change with it      |
