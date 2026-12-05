# Ante Iteration Log

This log records Data Driven Scrum iterations and any received feedback.

- **Log Owner:** Daniils
- **Last Updated:** 2026-11-29
- **Update Frequency:** When an iteration ends; after each review or retrospective

## Iterations

| ID  | Purpose                | Start | End | Items | Outcome |
| --- | ---------------------- | ----- | --- | ----- | ------- |
| -   | No iterations recorded | -     | -   | -     | -       |

<!--
Copy this block for each iteration, newest at the bottom. Add one item section per backlog item.

### I01 - <Short title> - YYYY-MM-DD to YYYY-MM-DD

**Question:** The question this iteration answers, in full.

**Participants:** ... · **Status:** In progress | Done (PO confirmed YYYY-MM-DD) · **Outcome:** Continue | Pivot | Stop

#### #12 - <Item title>

**Owner:** ...

**Create:**

- What was built or prepared.

**Observe:**

- What was observed, with links to commits, tests, or analysis

**Analyze:**

- What the observations mean and how confident we are.

**Iteration decision / next cards:** What was decided, and the cards it leads to (#15, #16).
-->

## Work in progress

### 2026-11-29 - Data Engineering handoff to Data Science (WP3 / WP4)

**Question.** Which parts of the v4 session release are ready for the first comparison of early-warning models?

- **Create.** Arturs delivered the five feature families, Common-only v2 and the locked account split. [Engineering report](https://github.com/ante-rg/data-preparation/blob/2d76a8cb10388107bf989c0fd7a42a2cbb180636/docs/data_engineering_report.md)
- **Observe.** Andrejs reviewed both distributed archives. The session and transition keys agree across all 626 shards and all 47 selected regression tests passed in the pinned environment. None of the 92,561 session rows carried a verified availability timestamp. The administrative outcome component requires a separate grant. [Verification and hypothesis mapping](https://github.com/ante-rg/ante-research/issues/36#issuecomment-7254781041)
- **Analyze.** The first WP4 deliverable is the prospective cohort protocol. Andrejs and Daniils can use the existing session tables once they establish which fields were available at decision time and which accounts have observable follow-up. The proposed comparison is transparent rules, logistic regression and gradient boosting at the same weekly review capacity. The decision on the target and the review budget remains open for team and Product Owner agreement. [Cohort and protocol backlog item](https://github.com/ante-rg/ante-research/issues/37)
- **Next evidence.** Publish the Training cohort flow and feature allowlist, then compare rules and models. Measure first activations flagged 7-30 days ahead and warning time. The synthetic questionnaire pilot remains a separate exploratory study. [Rule baseline](https://github.com/ante-rg/ante-research/issues/25#issuecomment-7254781700) · [Model comparison](https://github.com/ante-rg/ante-research/issues/11#issuecomment-7254782357) · [Questionnaire pilot](https://github.com/ante-rg/ante-research/issues/35)

**Training follow-up.** A weekly queue simulation compared 7 and 30 days of recent activity. Extending the lookback added four unique accounts and 77,401 candidate account-weeks. At 5% of the weekly pool, rounded down, aggregate review slots rose from 1,891 to 5,741. The DS discussion will address repeated alerts, a fixed review budget and verified 30-day follow-up before predictive evaluation. [Methods, denominators and discussion points](https://github.com/ante-rg/ante-research/issues/37#issuecomment-7254821000)

## Reviews and Retrospectives

Iteration reviews are held weekly and retrospectives at the end of each Product Increment, separately from iterations. Each one has its own note in [meetings](meetings/README.md).

| Date                 | Type | Iterations covered | Note |
| -------------------- | ---- | ------------------ | ---- |
| No meetings recorded | -    | -                  | -    |

## Feedback and Decisions

| ID  | Finding              | Source | Date | Affects | Status |
| --- | -------------------- | ------ | ---- | ------- | ------ |
| -   | No feedback recorded | -      | -    | -       | -      |

<!--
Copy this block for each piece of feedback.

### F01 - <Short finding> - YYYY-MM-DD

**Source:** Iteration review | Retrospective | Supervisor | Reviewer ([meeting note](meetings/YYYY-MM-DD-topic.md)) · **Owner:** ... · **Status:** Open | Addressed | Declined
**Affects:** I02, #22

**Finding:** What was said and by whom (by role if needed).

**Team response:** What we changed, or why we chose not to.

**Evidence:** Links showing the response was carried out.
-->
