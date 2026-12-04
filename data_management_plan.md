# Ante Data Management Plan

This document records which data the project uses, on what basis, how it is stored, who can access it, and when it is deleted. It implements the mitigations of [R01](risk_register.md#r01---no-permitted-player-data----15), [R04](risk_register.md#r04---privacy-exposure----10), [R08](risk_register.md#r08---automated-decisions-about-players----4), and [R09](risk_register.md#r09---scores-used-for-other-purposes----8).

- **Plan Owner:** Jurijs
- **Status:** v1
- **Last Updated:** 2026-12-05
- **Review Frequency:** Before any new export, new storage location, or new member gains access

## 1. Principles

- **One purpose.** Player data is used only to research and demonstrate the early detection of gambling-related harm for human review. Any other use, such as marketing, retention, or credit decisions, is prohibited.
- **GDPR applies.** The team is based in Latvia, so the project must follow GDPR. Pseudonymized data is still personal data, and self-exclusion records and harm scores may reveal information about players' health.
- **Public only if non-sensitive.** Only data that Jurijs, as the data owner, has allowed may be shared publicly in the repositories. Everything else is privately shared within the team.
- **Human review only.** Scores rank players for staff review and never trigger an action on their own.
- **Minimum necessary.** Only the fields needed for the agreed indicators are exported.

## 2. Data Inventory

| ID  | Dataset                 | Contents                                                       | Shared via             |
| --- | ----------------------- | -------------------------------------------------------------- | ---------------------- |
| D1  | Transaction sample      | 100 accounts from five brands, no direct IDs or calendar dates | Public GitHub release  |
| D2  | Transaction export      | 10,000 accounts (1,000 self-excluded) with operator IDs        | Protected Google Drive |
| D3  | Session features        | Features and markers per session, keyed by research IDs        | Protected Google Drive |
| D4  | Session metadata        | Session times and split membership for D3                      | Protected Google Drive |
| D5  | Self-exclusion outcomes | Outcome labels for D3, kept apart from features                | Protected Google Drive |
| D6  | Demonstration scores    | Scores, reasons, and activity shown in the MVP                 | Team server            |
| D7  | Exchange rates          | Fixed EUR exchange rates for comparing currencies              | Public repository      |

## 3. Legal Basis and Permissions

Jurijs, as the operator's owner, permits educational use of the data and reports that clauses 3.2, 3.7, and 11.1 of the customer agreement allow use and transfer of gameplay information for data science purposes, including model training. He identifies Curaçao as the operator's jurisdiction.

## 4. De-identification

- **At the operator.** D1 has no direct identifiers or absolute dates. D2 keeps the operator's own account IDs and exact timestamps, which the operator can link back to a person, so D2 is handled as the most sensitive dataset.
- **In the pipeline.** Data engineering replaces operator IDs with domain-separated HMAC-SHA256 research keys. The key material and the mapping to operator IDs stay in the data engineering pipeline archive and are not distributed with D3. Raw game IDs do not enter feature matrices.
- **Outcomes kept apart.** Self-exclusion outcomes (D5) are stored separately from features, and the partitions (Training, Validation, Internal Test) are split by account.
- **Residual risk.** Exact amounts, event sequences, and timestamps can still single out a player when combined with operator records. Pseudonymization lowers this risk but does not remove it, so all derived player-level data stays within the team.

## 5. Storage and Access

### Locations

| Dataset              | Location                                 | Who can access                                          |
| -------------------- | -----------------------------------------| ------------------------------------------------------- |
| D1                   | Public GitHub release in `ante-research` | Anyone; decided non-sensitive by the data owner         |
| D2, D3, D4, D5       | Protected Google Drive folder            | All team members, with the same access; no one else     |
| D6                   | Postgres on the team server              | All team members, through Cloudflare Access             |
| Local working copies | `data/` folders in members' local clones | The member holding them, to be deleted after completion |

### Handling Rules

- Raw files are immutable. Cleaning happens in code, and every derived file records its input checksums.
- Git ignores `data/` in every repository. Pull request reviewers check that no data, IDs, individual scores, or trained models are committed.
- Devices holding player data use full-disk encryption and a screen lock.
- Credentials that grant access to player data (storage, database, export, or server accounts) stay in a managed secret store or the server's untracked `.env`, never in code, logs, notebooks, screenshots, or repository history. `.env.example` files contain placeholders only.
- Data is shared publicly in the repositories only if the data owner has decided it is non-sensitive. Everything else is shared within the team only through protected storage, never email or chat. The folder owner checks its sharing settings before publication.
- Player data is not uploaded to AI assistants, coding agents, or other third-party services unless the team has approved that service for it.
- Any transfer outside the team (for example, to the supervisor) is recorded in this plan before it happens.

## 6. Publication and Disclosure Control

Datasets are published only if the data owner has decided they are non-sensitive. Everything else derived from player data follows the rules below.

**May be published** after a disclosure check:

- code, schemas, data contracts, and documentation;
- aggregate statistics, quality summaries, and charts;
- checksums and version identifiers;
- the model card and final report.

**Never published:**

- individual event rows, account files, or per-account examples from D2-D5;
- operator IDs, research keys, or ID mappings;
- individual scores, reasons, or predictions;
- models trained on player data;
- screenshots or recordings of the dashboard showing real players.

**Disclosure check.** Before anything derived from player data is published, including in live demonstrations or presentations, a reviewer other than its author confirms that no player can be identified from it, e.g., through small groups, extreme values, or unusual patterns.

## 7. Quality and Provenance

For each dataset, record its owner, source, version and date, checksum, data dictionary, period, population, known limitations, and transformations.

Current versions:

- **D1:** `TSI-100-v1`, delivered 2026-10-15; archive SHA-256 `9391cc72bfdd8740b97e35591cdf848fe7b94b677734c8c370f7fa37e2eb87cf`.
- **D2:** v4, delivered 2026-11-23, replacing v1-v3; checksums in each package's `SHA256SUMS`.
- **D3:** frozen 2026-11-27; final index SHA-256 `e0bfc003f7ffd98d8cbfc01b185106ceb2ff0fc3b3dee6bb0f1bb356b09f4827`; see the [ML handoff](https://github.com/ante-rg/data-preparation/blob/master/docs/ml_engineer_handoff.md).
- **D4:** `common-only-v2`, 2026-11-28; see [Common delivery](https://github.com/ante-rg/data-preparation/blob/master/docs/common_delivery.md).
- **D7:** `fx_eur_nbk_2026-11-26_v1`, from the National Bank of Kazakhstan's official rates for 2026-11-26.

Quality reports use counts and rates for missing IDs, times, and amounts, duplicates, invalid currencies, timezone ambiguity, and coverage gaps. Open questions about the source data are tracked in the [provider questions](https://github.com/ante-rg/data-preparation/blob/master/docs/provider_questions.md).

## 8. Retention and Deletion

All datasets (D1-D6) are deleted once the module has been assessed. Code, documentation, aggregate results, and D7, which is part of the code, are kept.

| Dataset | Deletion method                                                                         |
| ------- | --------------------------------------------------------------------------------------  |
| D1      | Remove the release assets from `ante-research`                                          |
| D2-D5   | Delete the Google Drive folder, data engineering pipeline archive, and every local copy |
| D6      | Drop the database and its volume on the server                                          |

Each member then confirms in writing, with the date, that they no longer hold any copies.

## 9. Incidents

If player data is exposed, shared with someone outside the team, or found in a public place, any member who notices it:

1. removes or restricts the exposed copy immediately, if they can;
2. tells Jurijs and the team the same day;
3. Jurijs informs the operator, which as data controller decides whether the breach must be notified;
4. the team records what happened, when, and what was done in an incident log on the team's Google Drive and updates the [risk register](risk_register.md).

## Change Log

| Date       | Change                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------ |
| 2026-10-26 | Initial draft                                                                              |
| 2026-12-05 | Revised into v1 to reflect the complete data export and the data engineering pipeline      |
|            | Added data inventory, de-identification, storage and access, publication, and incidents    |
|            | Recorded current dataset versions and set deletion of all datasets after module assessment |
