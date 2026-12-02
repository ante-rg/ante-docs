# Ante Meeting on 2026-10-29

- **Status:** Draft
- **Time:** 20:00-21:30 (EET)
- **Facilitator:** Daniils
- **Note taker:** Daniils
- **Reviewers:** None yet
- **Present:** Jurijs, Daniils, Andrejs, Arturs, Volodymyr
- **Linked:** [ante-research#16](https://github.com/ante-rg/ante-research/issues/16), [ante-research#27](https://github.com/ante-rg/ante-research/issues/27)

## Purpose

Short progress check within the first iteration, as agreed at the [2026-10-26 meeting](2026-10-26-kickoff-iteration-1.md). The main goal was to go through Arturs's assessment of the dataset's fields and agree which additional data Jurijs can extract.

## Observations

- Arturs summarized the comments he had left on [ante-research#16](https://github.com/ante-rg/ante-research/issues/16) about different ways of preparing the data for further processing: aggregated statistics, time series feature extraction, sequential pattern mining, and Hidden Markov Models. All four can be built from the same raw data, as long as the chronological sequence of each player's actions is preserved.
- Arturs proposed simplifying the dataset to two tables: `players`, with basic account information, and `player_events`, with every gameplay and financial event in chronological order. He asked that the export contain only raw events, leaving behavioral features to be calculated during feature engineering.
- Arturs and Jurijs went through the proposed fields one by one, with Arturs asking whether each one, and some additional data, could be obtained from the platform's database. Jurijs said they can be extracted.
- Jurijs said the extended export could cover roughly 10,000 accounts, including the self-excluded players requested in [ante-research#17](https://github.com/ante-rg/ante-research/issues/17).
- Andrejs shared a summary of his literature review of the initially formulated hypotheses ([ante-research#27](https://github.com/ante-rg/ante-research/issues/27)). The literature broadly supports the behavioral markers behind them, such as deposit frequency, stake variability, and activity pace, but not the specific thresholds in the hypotheses. Some findings also caution against simple interpretations, such as treating any deposit after a loss as loss chasing.
- Daniils shared his findings on the Nine Core Markers of Harm described in EN 18144, and the team discussed how relevant they are to the problem. Arturs noted that the markers closely match the initially formulated hypotheses.

## Decisions

- The extended dataset will follow the two-table structure proposed by Arturs (`players` and `player_events`), with raw chronological events and no precomputed behavioral features. Proposed by Arturs, confirmed as feasible by Jurijs, and agreed by the team.
  - **Why:** One raw event sequence supports all four feature extraction approaches and lets the team compare them on the same data. Keeping derived features out of the export leaves definitions and thresholds open to experimentation.
  - **Follow-up:** Jurijs will prepare the extended export, and Arturs will review it (see Actions). Tracked on [ante-research#16](https://github.com/ante-rg/ante-research/issues/16).

## Actions

- [x] Prepare the extended export in the agreed two-table format, including self-excluded players - Jurijs - released as [`tsi-100-v1`](https://github.com/ante-rg/ante-research/releases/tag/tsi-100-v1)
- [x] Review the extended export once it is available and report any inconsistencies - Arturs - [ante-research#16](https://github.com/ante-rg/ante-research/issues/16), [ante-research#32](https://github.com/ante-rg/ante-research/issues/32)

## Risks and Feedback

- **Timestamp and balance semantics.** It is not yet clear whether timestamps reflect when the player acted and how the balance is calculated, which affects features such as deposit chasing. Related to [R05 - Misleading interpretation](../risk_register.md#r05---misleading-interpretation----9).
- **Unvalidated thresholds.** The literature supports the general behavioral markers but not the specific thresholds in the hypotheses. Raised by Andrejs. Addressed for now by simplifying the hypotheses.
