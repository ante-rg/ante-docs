# Ante Meeting on 2026-11-26

- **Status:** Draft
- **Time:** 20:00-20:30 (EET)
- **Facilitator:** Arturs
- **Note taker:** Daniils
- **Reviewers:** None yet
- **Present:** Daniils, Andrejs, Arturs; project supervisor
- **Linked:** [ante-research#32](https://github.com/ante-rg/ante-research/issues/32), [ante-research#33](https://github.com/ante-rg/ante-research/issues/33), [ante-research#34](https://github.com/ante-rg/ante-research/issues/34)

## Purpose

Review the progress of the data engineering work in the [data-preparation](https://github.com/ante-rg/data-preparation) repository with the supervisor, now that the full dataset (release [`tsi-100-v1`](https://github.com/ante-rg/ante-research/releases/tag/tsi-100-v1)) is available. Jurijs and Volodymyr could not attend.

## Observations

- Arturs shared the progress on his data engineering tasks, mostly going through what he had reported on them:
  - **Data validation** ([ante-research#32](https://github.com/ante-rg/ante-research/issues/32)). Validating the first part of the real data raised several questions about bonus events, technical records, and currencies, which Jurijs addressed in the latest version of the export. The dataset is now suitable for further work, though the balance is treated only as a diagnostic.
  - **Exploratory data analysis** ([ante-research#33](https://github.com/ante-rg/ante-research/issues/33)). Player activity turned out to be sparse, and results depend noticeably on how sessions and time windows are defined. The behavioral analysis looked at loss runs, deposits following losses, stake changes, and responses to significant wins.
  - **Feature engineering** ([ante-research#34](https://github.com/ante-rg/ante-research/issues/34)). Arturs described the initial feature extraction (aggregated statistics, loss-to-deposit patterns, stake escalation, and win-response patterns) and the other approaches he had piloted: time series features, sequential pattern mining, and Hidden Markov Models.
- Arturs explained that, based on the EDA, he had moved from fixed calendar windows to a session-based approach, producing features describing individual sessions and the changes between consecutive sessions. Self-exclusion outcomes will be kept separately, and the data will be split into training, validation, and test sets by player to prevent leakage.
- Arturs was running the extraction on the full dataset of 10,000 accounts at the time of the meeting.

## Decisions

No new decisions were made. The meeting was a progress update, and the changes Arturs described, such as the move to a session-based approach, are recorded on [ante-research#34](https://github.com/ante-rg/ante-research/issues/34).

## Actions

- [x] Run the feature extraction on the full dataset and publish the data engineering report - Arturs - [data engineering report](https://github.com/ante-rg/data-preparation/blob/main/docs/data_engineering_report.md)
- [x] Prepare the handoff for model training - Arturs - [ante-research#36](https://github.com/ante-rg/ante-research/issues/36)

## Risks and Feedback

- **Sparse activity.** Most players are active on only a few days, which limits how much behavior can be observed before an outcome. Raised by Arturs. Tracked as [R11 - Too few cases to compare methods](../risk_register.md#r11---too-few-cases-to-compare-methods).
