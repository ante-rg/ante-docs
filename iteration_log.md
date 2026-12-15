# Ante Iteration Log

This log records the project iterations and any received feedback.

- **Log Owner:** Daniils
- **Last Updated:** 2026-12-15
- **Update Frequency:** When an iteration ends; after each review

## Iterations

| ID  | Purpose                                                       | Track          | Start      | End        | Outcome  |
| --- | ------------------------------------------------------------- | -------------- | ---------- | ---------- | -------- |
| I0  | Choose the topic, scope, and process, and submit the proposal | Team           | 2026-09-29 | 2026-10-26 | Continue |
| I1  | Set up the application and build a walking skeleton           | Application    | 2026-10-20 | 2026-11-16 | Continue |
| I2  | Assess the sample fields and agree on the full export         | Data, Research | 2026-10-26 | 2026-10-29 | Continue |
| I3  | Extract and deliver the full export                           | Data           | 2026-10-30 | 2026-11-19 | Continue |
| I4  | Validate and explore the full export, and pilot features      | Data           | 2026-11-11 | 2026-11-25 | Pivot    |
| I5  | Serve interim scores and add the review workflow              | Application    | 2026-11-13 | 2026-11-25 | Continue |
| I6  | Explore candidate labels and an evaluation cohort             | Research       | 2026-11-22 | 2026-11-29 | Continue |
| I7  | Build session-based features and hand them over               | Data           | 2026-11-25 | 2026-11-29 | Continue |
| I8  | Write the prediction protocol and build the weekly snapshots  | Research       | 2026-11-30 | 2026-12-14 | Continue |
| I9  | Pre-register, run, and decide the exploratory tests           | Research       | 2026-12-13 | 2026-12-14 | Continue |
| I10 | Build the evaluation harness and freeze the baselines         | Research       | 2026-12-14 | 2026-12-15 | Continue |
| I11 | Fit and tune logistic regression and LightGBM                 | Research       | 2026-12-15 | 2026-12-15 | Continue |

### I0 - Inception - 2026-09-29 to 2026-10-26

**Goal:** Agree on a topic, scope, and way of working, and submit the project proposal.

**Participants:** Team · **Track:** Team · **Status:** Done · **Outcome:** Continue

**Work:**

- Chose the online casino domain and the topic of detecting behavior that leads to gambling harm ([2026-09-29 meeting](meetings/2026-09-29-project-topic.md)).
- Reviewed Jurijs's first transaction sample, agreed to deliver a documented process with an MVP rather than a general-purpose model, and adopted DDS ([2026-10-06 meeting](meetings/2026-10-06-scope-and-roles.md)).
- Wrote and submitted the [proposal](proposal.md), with the comparison of existing tools and the literature search ([ante-docs#1][ante-docs#1], [#3][ante-docs#3], [#4][ante-docs#4]).
- Drafted the [project charter](project_charter.md), [project plan](project_plan.md), [methodology](methodology.md), [risk register](risk_register.md), and [data management plan](data_management_plan.md) ([ante-docs#2][ante-docs#2], [#5][ante-docs#5]).
- Set up the GitHub organization, board, and issue templates.
- Jurijs released the 100-account [TSI-100 sample][tsi-100-v1] ([ante-research#14][ante-research#14]).
- Seeded the backlog with hypotheses H1 to H6 ([ante-research#2][ante-research#2] to [#6][ante-research#6], [#11][ante-research#11]), the questions [#15][ante-research#15], [#22][ante-research#22], and [#25][ante-research#25], and user stories US1 to US4 ([ante-app#1][ante-app#1], [#2][ante-app#2], [#6][ante-app#6], [#7][ante-app#7]).
- Held the kickoff meeting ([ante-docs#6][ante-docs#6], [2026-10-26 meeting](meetings/2026-10-26-kickoff-iteration-1.md)).

**Observations:**

- The first sample held transactions only, with no indicator that could serve as a harm label.
- Self-exclusion can be extracted, but the team considers it an unreliable proxy for harm.

**Analysis and decisions:**

- The literature hypotheses stay as the basis for exploration and for the rule baseline.
- The label will be derived later from behavioral markers combined with self-exclusion.
- The dashboard's users are the casino's own staff.

**Next:** I2 (field sufficiency), planned at the kickoff meeting.

**Cards:**

- [ante-docs#2][ante-docs#2] Finalize project charter
- [ante-docs#3][ante-docs#3] Compare existing tools and products
- [ante-docs#4][ante-docs#4] Search for related literature on problematic gambling behavior and its prediction
- [ante-docs#5][ante-docs#5] Finalize the data management plan
- [ante-docs#6][ante-docs#6] Hold a project kickoff meeting
- [ante-research#14][ante-research#14] Provide de-identified test sample

[ante-docs#1]: <https://github.com/ante-rg/ante-docs/issues/1>
[ante-docs#3]: <https://github.com/ante-rg/ante-docs/issues/3>
[ante-docs#4]: <https://github.com/ante-rg/ante-docs/issues/4>
[ante-docs#2]: <https://github.com/ante-rg/ante-docs/issues/2>
[ante-docs#5]: <https://github.com/ante-rg/ante-docs/issues/5>
[ante-docs#6]: <https://github.com/ante-rg/ante-docs/issues/6>
[tsi-100-v1]: <https://github.com/ante-rg/ante-research/releases/tag/tsi-100-v1>
[ante-research#14]: <https://github.com/ante-rg/ante-research/issues/14>
[ante-research#2]: <https://github.com/ante-rg/ante-research/issues/2>
[ante-research#6]: <https://github.com/ante-rg/ante-research/issues/6>
[ante-research#11]: <https://github.com/ante-rg/ante-research/issues/11>
[ante-research#15]: <https://github.com/ante-rg/ante-research/issues/15>
[ante-research#22]: <https://github.com/ante-rg/ante-research/issues/22>
[ante-research#25]: <https://github.com/ante-rg/ante-research/issues/25>
[ante-app#1]: <https://github.com/ante-rg/ante-app/issues/1>
[ante-app#2]: <https://github.com/ante-rg/ante-app/issues/2>
[ante-app#6]: <https://github.com/ante-rg/ante-app/issues/6>
[ante-app#7]: <https://github.com/ante-rg/ante-app/issues/7>

### I1 - Application foundation - 2026-10-20 to 2026-11-16

**Goal:** Have an application that can be built, deployed, and demonstrated end to end before any model exists.

**Participants:** Volodymyr · **Track:** Application · **Status:** Done · **Outcome:** Continue

**Work:**

- Chose the stack and scaffolded the repository ([ante-app#8][ante-app#8]), and wrote the [architecture](app/architecture.md) and [frontend decisions](app/frontend-decisions.md).
- Set up the team server and continuous deployment ([ante-app#10][ante-app#10]).
- Built the replay schema, the synthetic artifacts generator, and the artifacts loader ([ante-app#11][ante-app#11], [#12][ante-app#12], [#13][ante-app#13]).
- Built the read API, the app shell with the review queue, and the player case ([ante-app#15][ante-app#15], [#16][ante-app#16], [#17][ante-app#17]).

**Observations:**

- The dashboard runs end to end on a synthetic `artifacts/dummy-v0/` set.
- The artifacts folder format is what the application needs from the data science work.

**Analysis and decisions:**

- The artifacts folder became the contract between the research and application tracks.
- The data has no calendar dates in TSI-100, so the API uses days since each player's first event.

**Next:** The remaining MVP tasks were created on 2026-11-10 ([ante-app#14][ante-app#14] to [#26][ante-app#26]), along with [ante-research#31][ante-research#31] to agree the artifacts contract.

**Cards:**

- [ante-app#8][ante-app#8] Choose the MVP stack and set up the app repository
- [ante-app#10][ante-app#10] Set up the team server and continuous deployment
- [ante-app#11][ante-app#11] Database schema for replay data
- [ante-app#12][ante-app#12] Synthetic artifacts generator
- [ante-app#13][ante-app#13] Artifacts loader with strict validation
- [ante-app#15][ante-app#15] Read API: replay, queue, player and timeline
- [ante-app#16][ante-app#16] Web: app shell, replay day and review queue
- [ante-app#17][ante-app#17] Web: player case with the day timeline

[ante-app#8]: <https://github.com/ante-rg/ante-app/issues/8>
[ante-app#10]: <https://github.com/ante-rg/ante-app/issues/10>
[ante-app#11]: <https://github.com/ante-rg/ante-app/issues/11>
[ante-app#12]: <https://github.com/ante-rg/ante-app/issues/12>
[ante-app#13]: <https://github.com/ante-rg/ante-app/issues/13>
[ante-app#15]: <https://github.com/ante-rg/ante-app/issues/15>
[ante-app#16]: <https://github.com/ante-rg/ante-app/issues/16>
[ante-app#17]: <https://github.com/ante-rg/ante-app/issues/17>
[ante-app#14]: <https://github.com/ante-rg/ante-app/issues/14>
[ante-app#26]: <https://github.com/ante-rg/ante-app/issues/26>
[ante-research#31]: <https://github.com/ante-rg/ante-research/issues/31>

### I2 - Field sufficiency - 2026-10-26 to 2026-10-29

**Question:** What must the full dataset export contain for analysis and model training?

**Participants:** Arturs, Andrejs, Jurijs, Daniils · **Track:** Data, Research · **Status:** Done · **Outcome:** Continue

**Work:**

- Arturs assessed the TSI-100 fields and four ways of preparing the data: aggregated statistics, time series features, sequential pattern mining, and hidden Markov models ([ante-research#16][ante-research#16]).
- Andrejs reviewed the literature behind H1 to H5 ([ante-research#27][ante-research#27]) and wrote the TSI-100 [data description][data-description], [literature-to-data comparison][literature-to-data-comparison], and [feature readiness plan][feature-readiness-and-exploratory-analysis-plan].
- Daniils summarized the nine core markers of harm in EN 18144.

**Observations:**

- All four data preparation approaches can be built from the same raw events, as long as each player's chronological sequence is kept.
- The literature supports the behavioral markers behind the hypotheses (deposit frequency, stake variability, activity pace).
- In TSI-100, payment timestamps are technical rather than behavioral, and zero balances mostly come from non-player game-state rows.

**Analysis and decisions:**

- The full export uses two tables, `players` and `player_events`, with raw chronological events, self-exclusions, and no precomputed features ([2026-10-29 meeting](meetings/2026-10-29-dataset-fields.md)).
- The hypotheses were simplified to stay open-ended until the data is explored.

**Next:** I3, in which Jurijs prepares the full export ([ante-research#17][ante-research#17]). Andrejs's research added [ante-research#28][ante-research#28], [#29][ante-research#29], and [#30][ante-research#30] to the backlog.

**Cards:**

- [ante-research#16][ante-research#16] Compare the dataset fields against hypotheses and domain knowledge
- [ante-research#27][ante-research#27] Review the hypotheses' literature sources against our problem

[ante-research#16]: <https://github.com/ante-rg/ante-research/issues/16>
[ante-research#27]: <https://github.com/ante-rg/ante-research/issues/27>
[data-description]: <https://github.com/ante-rg/ante-research/blob/main/docs/data-description.md>
[literature-to-data-comparison]: <https://github.com/ante-rg/ante-research/blob/main/docs/literature-to-data-comparison.md>
[feature-readiness-and-exploratory-analysis-plan]: <https://github.com/ante-rg/ante-research/blob/main/docs/feature-readiness-and-exploratory-analysis-plan.md>
[ante-research#17]: <https://github.com/ante-rg/ante-research/issues/17>
[ante-research#28]: <https://github.com/ante-rg/ante-research/issues/28>
[ante-research#29]: <https://github.com/ante-rg/ante-research/issues/29>
[ante-research#30]: <https://github.com/ante-rg/ante-research/issues/30>

### I3 - Full export - 2026-10-30 to 2026-11-19

**Goal:** Deliver the full export of player histories, with self-exclusions marked.

**Participants:** Jurijs · **Track:** Data · **Status:** Done · **Outcome:** Continue

**Work:**

- Extracted the financial event history of 10,000 accounts from the operator database (Fundist), 1,000 of them self-excluded, as one chronological CSV per account ([ante-research#17][ante-research#17]).
- Published the export in two packages on the [release][tsi-100-v1]: 5,468 accounts (348 self-excluded) on 2026-11-15 and 4,532 accounts (652 self-excluded) on 2026-11-19, each with a README, account currencies, a manifest, and checksums.
- Documented the extraction approach and its later revisions in the [data extraction report][data-extraction-report].

**Observations:**

- Self-excluded accounts make up 10% of the export by design, far more than among all players.
- Self-exclusions appear twice: as `selfexclusevOn` events in each account's history, and as an `SE` suffix on the file names of self-excluded accounts.
- The source keeps real and bonus money separately with no single balance per event, and stores a bet and its win as separate actions linked only by the provider's round key.

**Analysis and decisions:**

- The export is complete enough to validate.

**Next:** I4, where validation questions led to revised exports up to v4.

**Cards:**

- [ante-research#17][ante-research#17] Export a sample of player data with self-exclusion marked

[ante-research#17]: <https://github.com/ante-rg/ante-research/issues/17>
[tsi-100-v1]: <https://github.com/ante-rg/ante-research/releases/tag/tsi-100-v1>
[data-extraction-report]: <https://github.com/ante-rg/data-preparation/blob/master/docs/data_extraction_report.md>

### I4 - Validation and EDA - 2026-11-11 to 2026-11-25

**Goal:** Make the full 10,000-account export usable and find out what it supports.

**Participants:** Arturs, Jurijs · **Track:** Data · **Status:** Done · **Outcome:** Pivot

**Work:**

- Implemented validation and reported the provider questions it raised ([ante-research#32][ante-research#32]). Jurijs answered them in revised exports (v2 to v4), ending with v4 of both packages on 2026-11-23.
- Ran exploratory analysis of activity, loss runs, deposits following losses, stake changes, and responses to significant wins ([ante-research#33][ante-research#33]).
- Implemented initial feature extraction and piloted catch22 time series features, sequential pattern mining, and hidden Markov models ([ante-research#34][ante-research#34]).

**Observations:**

- Bonus amounts, technical rows, currencies, and withdrawals needed provider fixes. After v4, the balance is reliable only as a diagnostic.
- Activity is sparse: in the first package, the median account was active on 4 days over a 92-day span.
- Results depend noticeably on the session gap and on the width of calendar windows.

**Analysis and decisions:**

- Fixed calendar windows leave too little activity for many accounts.
- Feature extraction moves to a session-based design: features of each session and of the change between consecutive sessions.
- Outcomes are kept separate from the features.
- The data is split into training, validation, and test sets by player.

**Next:** I7. The progress was reviewed with the supervisor at the [2026-11-26 meeting](meetings/2026-11-26-data-engineering-progress.md).

**Cards:**

- [ante-research#32][ante-research#32] Implement Data Validation
- [ante-research#33][ante-research#33] Exploratory Data Analysis

[ante-research#32]: <https://github.com/ante-rg/ante-research/issues/32>
[ante-research#33]: <https://github.com/ante-rg/ante-research/issues/33>
[ante-research#34]: <https://github.com/ante-rg/ante-research/issues/34>

### I5 - Review workflow - 2026-11-13 to 2026-11-25

**Goal:** Serve interim scores until model artifacts exist, and let analysts review and record cases.

**Participants:** Volodymyr · **Track:** Application · **Status:** Done · **Outcome:** Continue

**Work:**

- Built interim artifacts, scored with a single placeholder rule ("deposits over 2,000€ in 30 days"), to run the application on real behavior until model artifacts exist ([ante-app#30][ante-app#30]).
- Added a validator that requires a score for every day ([ante-app#34][ante-app#34]).
- Added authentication and audit logging ([ante-app#14][ante-app#14]).
- Added saving and listing reviews, and a blind review mode ([ante-app#18][ante-app#18], [#19][ante-app#19]).
- Added event ingest with per-brand API keys ([ante-app#20][ante-app#20]).
- Added the operators screen and the "about the score" screen with the model card ([ante-app#23][ante-app#23], [#24][ante-app#24]).

**Observations:**

- The application serves interim scores end to end on the team server.
- US1 (ranked review queue) was completed on 2026-11-25.

**Analysis and decisions:**

- The remaining application tasks need real model artifacts: the scorer, the contract test, the switch to real artifacts, and the demo runbook ([ante-app#21][ante-app#21], [#22][ante-app#22], [#25][ante-app#25], [#26][ante-app#26]).

**Next:** The application track waits for the artifacts contract ([ante-research#31][ante-research#31]) and the first model.

**Cards:**

- [ante-app#14][ante-app#14] Authentication and audit middleware
- [ante-app#18][ante-app#18] Reviews: save and list review outcomes
- [ante-app#19][ante-app#19] Blind review mode
- [ante-app#20][ante-app#20] Ingest endpoint with per-brand API keys
- [ante-app#23][ante-app#23] Operators screen: compare the group's brands
- [ante-app#24][ante-app#24] About the score screen and model card
- [ante-app#30][ante-app#30] Baseline artifacts from the TSI-100 export
- [ante-app#34][ante-app#34] Validator: require a score row for every day

[ante-app#30]: <https://github.com/ante-rg/ante-app/issues/30>
[ante-app#34]: <https://github.com/ante-rg/ante-app/issues/34>
[ante-app#14]: <https://github.com/ante-rg/ante-app/issues/14>
[ante-app#18]: <https://github.com/ante-rg/ante-app/issues/18>
[ante-app#19]: <https://github.com/ante-rg/ante-app/issues/19>
[ante-app#20]: <https://github.com/ante-rg/ante-app/issues/20>
[ante-app#23]: <https://github.com/ante-rg/ante-app/issues/23>
[ante-app#24]: <https://github.com/ante-rg/ante-app/issues/24>
[ante-app#21]: <https://github.com/ante-rg/ante-app/issues/21>
[ante-app#22]: <https://github.com/ante-rg/ante-app/issues/22>
[ante-app#25]: <https://github.com/ante-rg/ante-app/issues/25>
[ante-app#26]: <https://github.com/ante-rg/ante-app/issues/26>
[ante-research#31]: <https://github.com/ante-rg/ante-research/issues/31>

### I6 - Label exploration - 2026-11-22 to 2026-11-29

**Question:** What can serve as an outcome for early warning, and what would an honest prediction cohort look like on the full export?

**Participants:** Andrejs · **Track:** Research · **Status:** Done · **Outcome:** Continue

**Work:**

- Piloted synthetic PGSI labels from simulated interviews on five account histories ([ante-research#35][ante-research#35]).
- Checked the data engineering handoff against its published checksums and selected tests ([ante-research#36][ante-research#36]).
- Proposed a prediction cohort and evaluation protocol ([ante-research#37][ante-research#37]).
- Checked on Training alone how many weekly cutoffs that cohort would yield ([ante-research#37][ante-research#37]).

**Observations:**

- The simulated interviews can be run and scored.
- Adding play history did not change the total score in any of the five pairs.
- All checksums matched, and all 47 selected tests passed.
- The release suits retrospective feature comparison.
- With weekly cutoffs and 7-day recency, Training yields 39,845 candidate account-weeks across 6,996 accounts.

**Analysis and decisions:**

- Synthetic labels stay out of the primary comparison, as a separate exploratory study.
- The rule baseline ([#25][ante-research#25]) and the model comparison ([#11][ante-research#11]) wait for [#37][ante-research#37].
- [#37][ante-research#37] must first fix the target, the cutoffs, and the inputs.

**Next:** The evaluation protocol in [#37][ante-research#37], before any rule or model is scored.

**Cards:**

- [ante-research#35][ante-research#35] Test synthetic PGSI labels using repeated interviews across 150 player histories
- [ante-research#36][ante-research#36] Check the data-preparation repository
- [ante-research#37][ante-research#37] Define the v4 prediction cohort and verify self-exclusion follow-up

[ante-research#35]: <https://github.com/ante-rg/ante-research/issues/35>
[ante-research#36]: <https://github.com/ante-rg/ante-research/issues/36>
[ante-research#37]: <https://github.com/ante-rg/ante-research/issues/37>
[ante-research#25]: <https://github.com/ante-rg/ante-research/issues/25>
[ante-research#11]: <https://github.com/ante-rg/ante-research/issues/11>

### I7 - Session features - 2026-11-25 to 2026-11-29

**Goal:** Produce a verified, session-based feature release for all 10,000 accounts and hand it over for modeling.

**Participants:** Arturs, Jurijs · **Track:** Data · **Status:** Done · **Outcome:** Continue

**Work:**

- Built the session architecture: a new session starts after more than 60 minutes without rounds, deposits, or withdrawals.
- Added eligible transitions between consecutive sessions.
- Extracted five feature families: aggregated statistics, hand-crafted behavioral features, catch22, sequential patterns, and hidden Markov models.
- Added 234 behavioral marker columns.
- Fitted everything learned from the data (pattern vocabularies, models, and thresholds) on Training only.
- Locked the account split: 7,000 Training, 1,500 Validation, and 1,500 Internal Test accounts.
- Published the [data engineering report][data-engineering-report], the [data extraction report][data-extraction-report], and the [ML engineer handoff][ml-engineer-handoff] ([ante-research#34][ante-research#34], [#36][ante-research#36]).

**Observations:**

- The release covers 92,561 sessions and 81,197 eligible transitions.
- Outcome tables are delivered separately from the features, per partition.

**Analysis and decisions:**

- Data engineering is complete.
- Target definition, point-in-time inputs, and evaluation move to modeling (WP4).

**Next:** Modeling and evaluation (WP4).

**Cards:**

- [ante-research#34][ante-research#34] Implement Initial Feature Engineering

[data-engineering-report]: <https://github.com/ante-rg/data-preparation/blob/master/docs/data_engineering_report.md>
[data-extraction-report]: <https://github.com/ante-rg/data-preparation/blob/master/docs/data_extraction_report.md>
[ml-engineer-handoff]: <https://github.com/ante-rg/data-preparation/blob/master/docs/ml_engineer_handoff.md>
[ante-research#34]: <https://github.com/ante-rg/ante-research/issues/34>
[ante-research#36]: <https://github.com/ante-rg/ante-research/issues/36>

### I8 - Prediction protocol and snapshots - 2026-11-30 to 2026-12-14

**Goal:** Fix the prediction task before any rule or model is scored, build the weekly account-week tables that every method uses, and check that they are sound and free of leaks.

**Participants:** Daniils, building on Andrejs's design in [#37][ante-research#37] · **Track:** Research · **Status:** Done · **Outcome:** Continue

**Work:**

- Pinned the dependencies and added a reader for the verified data-preparation release that checks its checksums ([ante-research#37][ante-research#37]).
- Wrote the [prediction protocol][protocol] (D4.1): weekly cutoffs, eligibility, the 30-day self-exclusion label, the input contract, review capacity, endpoints, comparisons, diagnostics, and the method lifecycle ([#38][ante-research#38]).
- Built the weekly snapshot tables of all three partitions, and checked them against the protocol by recomputing their rows, labels, and features independently ([#39][ante-research#39]).
- Described the Training cohort and feature coverage in the [cohort report][training-cohort] ([#40][ante-research#40]).

**Observations:**

- Training has 35,276 eligible account-weeks from 6,636 accounts, with 439 positive rows at 30 days. Of 696 first activations, 257 are catchable (151 at least 7 days ahead), and 152 of those have only one counted cutoff.
- The independent recomputation of all 126.7 million Training feature cells found 0 mismatches, and the Internal Test table carries no labels.
- No input tracks the calendar: the largest |rho| with the cutoff date is 0.259.
- The `chg_few_ref` flags and the null pattern of `chg` encode history length, which makes them a tenure proxy.
- Only 2,258 of the 3,592 input columns are distinct: 1,334 duplicate another column, 167 are all-null, and 248 are constant.
- Histories are sparse: 52.2% of rows have fewer than 5 earlier sessions, and 73.0% have a single session in the last 7 days.

**Analysis and decisions:**

- The protocol is method-agnostic. Each rule and model is defined in its own document, registered before it is scored.
- The snapshots are fit for scoring and are used as built, with no rebuild.
- The history-length inputs stay, disclosed as protocol section 4 allows. The tenure bands and the negative control test their effect, and a descriptive model without them is added.
- Redundant columns are dropped in a preprocessing step fit on Training only.
- [#25][ante-research#25] and [#11][ante-research#11] can proceed.

**Next:** The exploratory hypothesis tests ([#2][ante-research#2] to [#6][ante-research#6]).

**Cards:**

- [ante-research#38][ante-research#38] Write and lock the prediction protocol (D4.1)
- [ante-research#39][ante-research#39] Build and verify the weekly snapshot tables
- [ante-research#40][ante-research#40] Describe the Training cohort and feature coverage

[protocol]: <https://github.com/ante-rg/ante-research/blob/main/docs/prediction-protocol.md>
[training-cohort]: <https://github.com/ante-rg/ante-research/blob/main/reports/training-cohort.md>
[ante-research#37]: <https://github.com/ante-rg/ante-research/issues/37>
[ante-research#38]: <https://github.com/ante-rg/ante-research/issues/38>
[ante-research#39]: <https://github.com/ante-rg/ante-research/issues/39>
[ante-research#40]: <https://github.com/ante-rg/ante-research/issues/40>
[ante-research#2]: <https://github.com/ante-rg/ante-research/issues/2>
[ante-research#6]: <https://github.com/ante-rg/ante-research/issues/6>
[ante-research#25]: <https://github.com/ante-rg/ante-research/issues/25>
[ante-research#11]: <https://github.com/ante-rg/ante-research/issues/11>

### I9 - Exploratory hypothesis tests - 2026-12-13 to 2026-12-14

**Question:** Are the behaviors of H1 to H5 more pronounced in the weeks before a player's first self-exclusion?

**Participants:** Daniils · **Track:** Research · **Status:** Done · **Outcome:** Continue

**Work:**

- Pre-registered the [test design][hypothesis-tests] ([#41][ante-research#41]): one primary column per hypothesis, the within-week AUC of the weeks before self-exclusion against weeks of never-SE accounts, account-bootstrap BCa intervals, Holm over the four primaries, and a cohort check against self-excluders' weeks more than 90 days before activation. H4 was excluded: the data carries only UTC timestamps, so a local night is not defined.
- Ran the tests on Training and wrote the [report][exploratory-tests] ([#42][ante-research#42]).
- Registered and ran descriptive [follow-up checks][exploratory-follow-up] of how the outcomes can be read: tenure, within-account change, overlap among the primaries, and restricted comparisons.
- Checked the code against the design, recomputed the primary statistics independently, and recorded the outcomes on [#2][ante-research#2], [#3][ante-research#3], [#4][ante-research#4], and [#6][ante-research#6] ([#43][ante-research#43]).

**Observations:**

- H1, H2, H3 (stake variability), and H5 are Supported (exploratory). Their AUCs are 0.683, 0.791, 0.594, and 0.654, each above its cohort check (`D` from 0.069 to 0.129), with Holm-adjusted p = 0.002.
- The code conforms to the design, and the independent recomputation matched every primary value exactly.
- Tenure does not explain the cohort check: `D` stays above 0 for every primary with tenure-band strata.
- No primary rises within a player before self-exclusion (within-account AUC 0.37 to 0.50), and stake variability falls.
- Much of the difference is participation: 78% of the weeks before self-exclusion have a deposit, against 29% of never-SE weeks. Among weeks with a deposit and a real-money losing run, `D` for H1 and H2 no longer excludes 0. H3 and H5 keep a difference there, but H5's disappears among weeks with the same number of sessions.
- Stake level is as high months before self-exclusion as just before it (`D` 0.003), so it marks the player rather than the time before self-exclusion.

**Analysis and decisions:**

- The outcomes show that players close to self-exclusion differ from other players, mainly in whether they deposit and play with real money. They do not show that behavior escalates before self-exclusion. The results are exploratory, on Training only, and cover the 257 catchable cases.
- As the design fixes, the column sets of H1, H2, H3, and H5 enter the descriptive H-feature models. These sets largely carry one participation signal rather than four separate behaviors.
- H4 is closed as not testable with the available data.

**Next:** Baselines and modeling.

**Cards:**

- [ante-research#41][ante-research#41] Pre-register the exploratory Training tests of H1 to H5
- [ante-research#42][ante-research#42] Run the exploratory Training tests of H1, H2, H3, and H5
- [ante-research#43][ante-research#43] Set the exploratory outcomes of H1, H2, H3, and H5

[hypothesis-tests]: <https://github.com/ante-rg/ante-research/blob/main/docs/exploratory-hypothesis-tests.md>
[exploratory-tests]: <https://github.com/ante-rg/ante-research/blob/main/reports/exploratory-tests.md>
[exploratory-follow-up]: <https://github.com/ante-rg/ante-research/blob/main/reports/exploratory-follow-up.md>
[ante-research#2]: <https://github.com/ante-rg/ante-research/issues/2>
[ante-research#3]: <https://github.com/ante-rg/ante-research/issues/3>
[ante-research#4]: <https://github.com/ante-rg/ante-research/issues/4>
[ante-research#6]: <https://github.com/ante-rg/ante-research/issues/6>
[ante-research#41]: <https://github.com/ante-rg/ante-research/issues/41>
[ante-research#42]: <https://github.com/ante-rg/ante-research/issues/42>
[ante-research#43]: <https://github.com/ante-rg/ante-research/issues/43>

### I10 - Evaluation harness and baselines - 2026-12-14 to 2026-12-15

**Goal:** Build one evaluator that computes every metric of the prediction protocol for any method, then register, score, and freeze the baselines that every later method is compared with.

**Participants:** Daniils · **Track:** Research · **Status:** Done · **Outcome:** Continue

**Work:**

- Built the evaluation harness ([#48][ante-research#48]): queues per project and week with fractional capacity and shared ties, endpoints A and B, the lead-time curve, recall, precision, PR-AUC, ROC-AUC, the negative control, and the sensitivities, with paired account-bootstrap BCa intervals. Checked it on Training in the [harness checks report][harness-checks].
- Registered the [three baselines][baselines] before scoring any of them ([#49][ante-research#49]): random ranking, activity volume, and a rule that counts three behavioral markers (deposit after a loss, stake increase, and long session) in the past week.
- Scored the baselines on Training and Validation at 5% and 20% capacity, and wrote the [baselines report][baselines-report]. Internal Test rows were scored without labels, only to check the firing rates. The report publishes the hashes of the rule definitions and configuration, which freezes the baselines.

**Observations:**

- All 29 harness checks pass: the counts match the Training cohort flow, the catchable cases match the protocol, random ranking matches its analytic values, and oracle-like scores reach their maxima. An independent recomputation of the endpoints on Training and Validation agreed to within 1e-15.
- A pure cohort recognizer reaches A = 0.726 at 5% on this case-control sample, which is why the negative control and the 2026-only window are reported for every method.
- On Training, the marker rule reaches A at 5% of 0.342, against 0.200 for activity volume and 0.083 for random ranking. It beats both on every endpoint (against activity volume, A at 5%: +0.142 [0.099, 0.188]).
- On Validation, the marker rule reaches A at 5% of 0.250, against 0.205 and 0.081. Its lead over activity volume is within the interval at 5% (+0.046 [-0.041, 0.115]) but clear at 20% (+0.144 [0.045, 0.256]).
- The marker rule's negative-control AUC is 0.629 on Training (0.601 on Validation), so part of what it ranks is the sampled cohort rather than the weeks just before self-exclusion. Activity volume stays close to 0.5.
- The marker rule has only 4 distinct scores, so much of each queue is filled by sharing ties at the capacity boundary. Its "2 or more markers" operating point alerts on 8.9% of Training rows, with A of 0.521.

**Analysis and decisions:**

- The harness is the single evaluator for every method, and its results are trusted as computed.
- The three baselines are frozen as registered. The marker rule is the reference a learned model should at least beat.
- Validation selects nothing for the baselines, since they have no settings to choose.

**Next:** Fit and tune learned models.

**Cards:**

- [ante-research#48][ante-research#48] Implement the evaluation harness
- [ante-research#49][ante-research#49] Register, implement, score, and freeze the baselines

[harness-checks]: <https://github.com/ante-rg/ante-research/blob/main/reports/harness-checks.md>
[baselines]: <https://github.com/ante-rg/ante-research/blob/main/docs/baselines.md>
[baselines-report]: <https://github.com/ante-rg/ante-research/blob/main/reports/baselines.md>
[ante-research#48]: <https://github.com/ante-rg/ante-research/issues/48>
[ante-research#49]: <https://github.com/ante-rg/ante-research/issues/49>

### I11 - Logistic regression and LightGBM - 2026-12-15 to 2026-12-15

**Goal:** Fit and tune the first two learned models, find out which inputs their results depend on, and test whether gradient boosting beats the marker rule (H6).

**Participants:** Daniils · **Track:** Research · **Status:** Done · **Outcome:** Continue

**Work:**

- Registered [logistic regression][model-logistic-regression] and [LightGBM][model-lightgbm] on the F0 and F1 features, fit them on Training, and selected each model's setting on Validation ([#50][ante-research#50]). Every setting's results are in the [Validation grid report][validation-grid].
- Fit four descriptive [variants][model-variants] of both models with fewer inputs: without the history-length columns, F0 only, F1 only, and only the columns of the Supported hypotheses ([#52][ante-research#52], [report][model-variants-report]).
- Defined a [cross-validation on Training][cross-validation] that later methods can reuse, and tested [H6][h6-comparison] with it ([#54][ante-research#54], [report][h6-report]).

**Observations:**

- On Validation, LightGBM reaches A at 5% of 0.252, against 0.250 for the marker rule and 0.214 for logistic regression. At 20%, it reaches 0.712, against 0.622 and 0.565.
- Fewer inputs do about as well. LightGBM on the 1,165 hypothesis columns, or on F0 alone, is close to or above the model on all 3,592 columns. Logistic regression ranks better with fewer inputs (ROC-AUC of 0.680 to 0.748, against 0.584).
- H6 is Inconclusive (exploratory). In cross-validation, LightGBM's A at 5% is 0.032 [-0.037, 0.104] above the marker rule's. In the 2026-only window, the two are practically equal (0.414 and 0.407).
- LightGBM recognizes the sampled self-exclusion cohort much more strongly than the marker rule: its negative-control AUC is 0.127 higher, above the limit of 0.05. Removing the history-length columns doesn't change this.

**Analysis and decisions:**

- At 5% capacity, neither model has a clear advantage over three simple markers. LightGBM ranks accounts better overall (ROC-AUC of 0.840, against 0.725), but part of that comes from recognizing how the sample was drawn.
- Logistic regression and LightGBM are the first models tried, not the final choice. LightGBM stays a candidate. A later method should improve recall at 5% without recognizing the cohort more strongly.
- H6 was moved from Internal Test to cross-validation on Training before it was run. Internal Test is kept for one final evaluation of the selected model. The conditions of H6 stayed the same, but the models' Validation results and an earlier cross-validation were already known, so its outcome is exploratory.
- The variants select nothing. An earlier version of them had been scored on Validation before they were registered, and Validation has only 60 catchable cases, so their differences are optimistic.

**Next:** Try other methods and features.

**Cards:**

- [ante-research#50][ante-research#50] Fit and tune logistic regression and LightGBM on F0+F1
- [ante-research#52][ante-research#52] Register and fit descriptive variants of logistic regression and LightGBM
- [ante-research#54][ante-research#54] Test H6 on Training by cross-validation

[model-logistic-regression]: <https://github.com/ante-rg/ante-research/blob/main/docs/model-logistic-regression.md>
[model-lightgbm]: <https://github.com/ante-rg/ante-research/blob/main/docs/model-lightgbm.md>
[validation-grid]: <https://github.com/ante-rg/ante-research/blob/main/reports/validation-grid.md>
[model-variants]: <https://github.com/ante-rg/ante-research/blob/main/docs/model-variants.md>
[model-variants-report]: <https://github.com/ante-rg/ante-research/blob/main/reports/model-variants.md>
[cross-validation]: <https://github.com/ante-rg/ante-research/blob/main/docs/cross-validation.md>
[h6-comparison]: <https://github.com/ante-rg/ante-research/blob/main/docs/h6-comparison.md>
[h6-report]: <https://github.com/ante-rg/ante-research/blob/main/reports/h6-comparison.md>
[ante-research#50]: <https://github.com/ante-rg/ante-research/issues/50>
[ante-research#52]: <https://github.com/ante-rg/ante-research/issues/52>
[ante-research#54]: <https://github.com/ante-rg/ante-research/issues/54>

## Feedback and Decisions

| ID  | Finding                           | Source         | Date       | Affects     | Status    |
| --- | --------------------------------- | -------------- | ---------- | ----------- | --------- |
| F01 | Clarify the project's novelty     | Supervisor     | 2026-09-29 | Scope       | Addressed |
| F02 | Display the current task owners   | Team           | 2026-10-26 | Board       | Addressed |
| F03 | Adapt DDS to parallel work tracks | Process Expert | 2026-11-10 | Methodology | Addressed |

### F01 - Clarify the project's novelty - 2026-09-29

**Source:** Supervisor ([meeting note](meetings/2026-09-29-project-topic.md)) · **Owner:** Team · **Status:** Addressed

**Affects:** Scope

**Finding:** When the team presented the topic, the supervisor asked about the general steps planned and the novelty the project aims for.

**Response:** The team placed the novelty in the decisions made when building such models (features, cleaning and transformation, model choice, and metrics), packaged as a reusable process.

**Evidence:** [2026-10-06 meeting](meetings/2026-10-06-scope-and-roles.md), [project charter](project_charter.md).

### F02 - Display the current task owners - 2026-10-26

**Source:** Team ([meeting note](meetings/2026-10-26-kickoff-iteration-1.md)) · **Owner:** Daniils · **Status:** Addressed

**Affects:** GitHub Project

**Finding:** Members asked that the board show who is currently responsible for each task, including reviewers, and that each task link to its documents.

**Response:** A task's assignees are changed to whoever is currently responsible for it, since GitHub offers no better way to show this, and tasks link their documents.

**Evidence:** [2026-10-26 meeting](meetings/2026-10-26-kickoff-iteration-1.md).

### F03 - Adapt DDS to parallel work tracks - 2026-11-10

**Source:** Process Expert · **Owner:** Daniils · **Status:** Addressed

**Affects:** [Methodology](methodology.md)

**Finding:** The team found the Create → Observe → Analyze cycle to be a poor fit for tasks with clear steps and objectives (e.g., application development, data extraction). Furthermore, separation between roles naturally led to seperate overlapping work tracks instead of capability-based iterations owned by the entire team.

**Response:**

- Iterations attach to tasks rather than items. The backlog contains only starting points for discussion (e.g., hypotheses, questions, user stories).
- The DDS-style Create → Observe → Analyze cycle applies only to research items and experimental work; other tasks state a "done when" and evidence.
- An iteration may belong to one track and overlap with others. It ends when its goal is reached, with an artifact, a decision, or new backlog items.

**Evidence:** [Methodology](methodology.md).

> [!NOTE]
> The process was discussed internally by the team members and adjusted during I1 with the Process Expert's approval, but only formally documented in the project methodology on 2026-12-11.

<!--
Copy this block for each iteration, newest at the bottom.

### I<n> - <Short title> - YYYY-MM-DD to YYYY-MM-DD

**Question:** or **Goal:** What this iteration answers or delivers, in full.

**Participants:** ... · **Track:** Team | Application | Data | Research · **Status:** In progress | Done · **Outcome:** Continue | Pivot | Stop

**Work:**

- What was built, run, or written, with links to the tasks and evidence.

**Observations:**

- What was observed, with links to commits, tests, or analysis.

**Analysis and decisions:**

- What the observations mean, how confident we are, and what was decided.

**Next:** The iterations or backlog items this leads to (#15, #16).

**Cards:**

- [repo#n][repo#n] Title of each card in this iteration

[repo#n]: <https://github.com/ante-rg/repo/issues/n>
-->

<!--
Copy this block for each piece of feedback.

### F<n> - <Short finding> - YYYY-MM-DD

**Source:** Iteration review | Supervisor | Team | Process Expert · **Owner:** ... · **Status:** Open | Addressed | Declined

**Affects:** Which iterations, tasks, files, etc.

**Finding:** What was said and by whom (by role if needed).

**Response:** What we changed, or why we chose not to.

**Evidence:** Links showing the response was carried out.
-->
