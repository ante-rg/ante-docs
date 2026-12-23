# Ante Data Management Plan

This document records which data the project uses, on what basis, how it is stored, who can access it, and when it is deleted. It implements the mitigations of [R01](risk_register.md#r01---no-permitted-player-data----15), [R04](risk_register.md#r04---privacy-exposure----10), [R08](risk_register.md#r08---automated-decisions-about-players----4), and [R09](risk_register.md#r09---scores-used-for-other-purposes----8).

- **Plan Owner:** Jurijs
- **Status:** v2
- **Last Updated:** 2026-12-23
- **Review Frequency:** Before any new export, new storage location, or new member gains access

## 1. Principles

- **One purpose.** Player data is used only to research and demonstrate the early detection of gambling-related harm for human review. Any other use, such as marketing, retention, or credit decisions, is prohibited.
- **GDPR applies.** The team is based in Latvia, so the project must follow GDPR. Pseudonymized data is still personal data, and self-exclusion records and harm scores may reveal information about players' health.
- **Cleared for public sharing.** Jurijs, as the data owner, considers all data the project works with acceptable to share publicly. This covers the source data and everything derived from it, including scores and trained models.
- **Human review only.** Scores rank players for staff review and never trigger an action on their own.
- **Minimum necessary.** Only the fields needed for the agreed indicators are exported.

## 2. Data Inventory

| ID  | Dataset                 | Contents                                                       | Shared via                  |
| --- | ----------------------- | -------------------------------------------------------------- | --------------------------- |
| D1  | Transaction sample      | 100 accounts from five brands, no direct IDs or calendar dates | GitHub release              |
| D2  | Transaction export      | 10,000 accounts (1,000 self-excluded) with operator IDs        | GitHub release              |
| D3  | Session features        | Features and markers per session, keyed by research IDs        | Google Drive                |
| D4  | Session metadata        | Session times and split membership for D3                      | Google Drive                |
| D5  | Self-exclusion outcomes | Outcome labels for D3, kept apart from features                | Google Drive                |
| D6  | Demonstration scores    | Scores, reasons, and activity shown in the MVP                 | GitHub release              |
| D7  | Exchange rates          | Fixed EUR exchange rates for comparing currencies              | GitHub repository           |

## 3. Legal Basis and Permissions

Jurijs, as the operator's owner, permits educational use of the data and reports that clauses 3.2, 3.7, and 11.1 of the customer agreement allow use and transfer of gameplay information for data science purposes, including model training. He identifies Curaçao as the operator's jurisdiction.

## 4. De-identification

- **At the operator.** D1 has no direct identifiers or absolute dates. D2 keeps the operator's own account IDs and exact timestamps, which the operator can link back to a person.
- **In the pipeline.** Data engineering replaces operator IDs with domain-separated HMAC-SHA256 research keys. The key material and the mapping to operator IDs stay in the data engineering pipeline archive and are not distributed with D3. Raw game IDs do not enter feature matrices.
- **Outcomes kept apart.** Self-exclusion outcomes (D5) are stored separately from features, and the partitions (Training, Validation, Internal Test) are split by account.
- **Residual risk.** Exact amounts, event sequences, and timestamps can still single out a player when combined with operator records. Pseudonymization lowers this risk but does not remove it.

## 5. Storage and Access

### Locations

Data is shared through GitHub. Files that are too large or impractical for GitHub are shared through other cloud storage, e.g., Google Drive.

| Dataset              | Location                                 | Who can access                              |
| -------------------- | ---------------------------------------- | ------------------------------------------- |
| D1, D2               | GitHub release in `ante-research`        | Anyone                                      |
| D3, D4, D5           | Google Drive                             | Anyone with the link                        |
| D6                   | GitHub release in `ante-research`        | Anyone                                      |
| D7                   | `data-preparation` repository            | Anyone                                      |
| Trained models       | GitHub releases in `ante-research`       | Anyone                                      |
| Local working copies | `data/` folders in members' local clones | The member holding them                     |

### Handling Rules

- Raw files are immutable. Cleaning happens in code, and every derived file records its input checksums.
- Git ignores `data/` in every repository. Data, individual scores, and trained models are generated files, so they are not committed. They are shared as versioned release assets or through cloud storage, with checksums.
- Devices holding player data use full-disk encryption and a screen lock.
- Credentials that grant access to player data (storage, database, export, or server accounts) stay in a managed secret store or the server's untracked `.env`, never in code, logs, notebooks, screenshots, or repository history. `.env.example` files contain placeholders only.
- Internal Test outcomes are not read, analyzed, or shown to anyone, including in the application, until the final evaluation. This keeps the evaluation fair, and it applies even though the source data is public.
- Player data is not uploaded to AI assistants, coding agents, or other third-party services unless the team has approved that service for it.

## 6. Publication and Disclosure Control

All project data may be published unless otherwise forbidden by the data owner.

**Never published:**

- credentials and other secrets;
- the key material behind the research keys and the application's player pseudonyms, including any mapping from them to operator IDs;
- any attempt to identify a player, or information that names one.

**Before publishing**, the person who publishes:

- checks that nothing from the list above is included;
- checks that Internal Test outcomes can't be inferred from it before the final evaluation;
- states that scores support human review and are not a diagnosis.

If Jurijs withdraws the permission for a dataset, it is taken down, and this plan is updated.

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
| D1, D2  | Remove the release assets from `ante-research`, and every local copy                    |
| D3-D5   | Delete the Google Drive folder, data engineering pipeline archive, and every local copy |
| D6      | Remove the release assets, and drop the database and its volume on the server           |

## 9. Incidents

Sharing the project's data publicly is not an incident. If something from the never-published list in section 6 is exposed, or a player is identified, any member who notices it:

1. removes or restricts the exposed copy immediately, if they can;
2. tells Jurijs and the team the same day;
3. Jurijs informs the operator, which as data controller decides whether the breach must be notified;
4. the team records what happened, when, and what was done in an incident log and updates the [risk register](risk_register.md).

## Change Log

| Date       | Change                                                                                     |
| ---------- | ------------------------------------------------------------------------------------------ |
| 2026-10-26 | Initial draft                                                                              |
| 2026-12-05 | Revised into v1 to reflect the complete data export and the data engineering pipeline      |
|            | Added data inventory, de-identification, storage and access, publication, and incidents    |
|            | Recorded current dataset versions and set deletion of all datasets after module assessment |
| 2026-12-23 | Recorded that the data owner considers all project data acceptable to share publicly       |
