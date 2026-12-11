# Ante Methodology

This document describes how the team carries out its work.

- **Owner:** Daniils (Process Expert)
- **Last Updated:** 2026-12-11
- **Update Frequency:** When the process changes

## Process

The process primarily follows **Kanban** with elements of [**Data Driven Scrum (DDS)**][dds], an agile framework designed for data science teams by Jeff Saltz and Alex Sutherland.

While DDS is well-suited for data science projects with emphasis on experimental research, the wider scope of this project includes a substantial amount of non-research work (e.g., software engineering, data engineering, project management). Furthermore, the assigned roles in the development team naturally support multiple independent work streams. Therefore, the process has been adapted to facilitate multiple parallel development tracks with different kinds of tasks.

The following subsections describe our adaptation of the development process.

[dds]: <https://www.datascience-pm.com/data-driven-scrum/>

### Principles

1. **Work iteratively.** Favor steady progress over perfection, adjusting the product based on observations and feedback.
2. **Work toward a goal.** Every iteration ends with something tangible: an artifact, a decision, or new backlog items.
3. **Work in parallel.** Tracks move at their own pace and wait for each other only when one needs another's output.

### Roles

We adopt the formal roles of Data Driven Scrum while keeping their responsibilities aligned with our simplified flow:

| Role           | Who      | Responsibilities                                                            |
| -------------- | -------- | --------------------------------------------------------------------------- |
| Product Owner  | Jurijs   | Represents an operator's interests and manages the project scope.           |
| Process Expert | Daniils  | Maintains the process, facilitates meetings, and removes impediments.       |
| Team Members   | Everyone | Plan and deliver their tracks' work, and take part in reviews and analysis. |

Note that under our process, the backlog is prioritized naturally by the team based on capabilities, not by the Product Owner.

### Tracks

The work is split into parallel tracks, each covering one or more work packages from the [project plan](project_plan.md):

| Track       | Covers                                                  | Work packages |
| ----------- | ------------------------------------------------------- | ------------- |
| Team        | Planning, documentation, data governance, and synthesis | WP1, WP2, WP6 |
| Data        | Data extraction, validation, and feature engineering    | WP3           |
| Research    | Hypotheses, experiments, evaluation, and modeling       | WP4           |
| Application | The API, the dashboard, and their deployment            | WP5           |

### Backlog

The **backlog** is the list of open items, which is used primarily for the _planning_ (or _strategic_) view of the project. An **item** describes _why_ work must be done: a hypothesis to test, a question to explore, a user story, or a general goal. Items are continuously refined and may be owned by multiple members of the team.

### Task Board

The **task board** is the project's Kanban board, which is used primarily for the _executing_ (or _tactical_) view of the project. A **task** describes _what_ work must be done: it is a concrete unit of work with an assignee, an optional deadline, and a clear definition of done. Work in progress is limited to five tasks, one per team member.

### Iterations

Tasks are logically grouped into **iterations**, each serving one goal: answering a question, testing a hypothesis, running an experiment, delivering a capability, or deciding what to do next. An iteration usually belongs to one track and can overlap with iterations on other tracks. As in DDS, iterations are based on capability, not on fixed-length sprints.

### Events and Activities

While DDS defines a set of formal events and activities (e.g., regular meetings, refinements, reviews, retrospectives), the team decided not to adopt all of them for three reasons:

1. The project involves no external stakeholders that require regular updates or must provide product feedback.
2. The events create overhead (e.g., daily meetings) which is undesirable given the team members' busy schedules.
3. The team size is small, with all members having direct contact with each other and regularly interacting.

Instead, only the following were adopted and adjusted to suit the development team's preferences:

- **Planning.** Before a new iteration, the people on a track agree on its goal and define the tasks that serve it.
- **Syncs.** Short in-person syncs after classes cover progress, plans, and blockers. Day-to-day communication runs through WhatsApp.
- **Reviews.** The team discusses the results of the completed iterations, informs the supervisor when available, and revisits priorities.

Planning and reviews occur during [meetings](meetings/README.md), which typically take place during classes or in scheduled online calls on Google Meet.

During syncs and reviews, team members can also freely ask questions about, or suggest improvements to, the process itself. Any process changes are recorded under Feedback and Decisions in the [iteration log](iteration_log.md).

### Flow

**Items** stay in Backlog while open. They are added by team members as new ideas, questions, or hypotheses arise. An item moves to Done when it is closed: answered, delivered, or dropped.

**Tasks** move through three statuses, taken on by team members continuously as capability allows and dependencies are resolved:

1. **Backlog.** The task is defined with a clear "done when".
2. **In Progress.** Someone is actively working on the task.
3. **Done.** The "done when" is met and evidence is linked.

The outcome, decisions, and follow-up items of every completed iteration are documented in the [iteration log](iteration_log.md).

### The Research Cycle

Per DDS, research items (hypotheses and questions) are broken down into three kinds of tasks:

1. **Create:** build or run the artifact, such as a dataset, a set of features, or a model.
2. **Observe:** measure it by computing metrics, running tests, and collecting outputs.
3. **Analyze:** interpret the observations together and decide what follows.

## GitHub Project

All work is tracked in the [Ante GitHub Project](https://github.com/orgs/ante-rg/projects/1).

### Repositories

The work is split into repositories by concern, each mostly owned by one track. Issues usually live in the repository of the track they belong to.

| Repository                             | Contents                                                            | Track       |
| -------------------------------------- | ------------------------------------------------------------------- | ----------- |
| [`ante-docs`][ante-docs]               | Project management, documentation, meeting notes, and iteration log | Team        |
| [`data-preparation`][data-preparation] | Data extraction, validation, exploratory analysis, and features     | Data        |
| [`ante-research`][ante-research]       | Notebooks, experiments, evaluation, and model training              | Research    |
| [`ante-app`][ante-app]                 | The scoring API, the dashboard, and their deployment                | Application |
| [`.github`][.github]                   | The organization profile and the issue templates                    | Team        |

[ante-docs]: <https://github.com/ante-rg/ante-docs>
[data-preparation]: <https://github.com/ante-rg/data-preparation>
[ante-research]: <https://github.com/ante-rg/ante-research>
[ante-app]: <https://github.com/ante-rg/ante-app>
[.github]: <https://github.com/ante-rg/.github>

### Fields

The project's board uses the following fields for GitHub issues:

| Field        | Applies to         | Description                                                        |
| ------------ | ------------------ | ------------------------------------------------------------------ |
| Status       | Items, Tasks       | `Backlog` / `In Progress` / `Done`                                 |
| Work Package | Tasks              | The work package the task belongs to (WP1-WP6)                     |
| Iteration    | Tasks              | The iteration the task belongs to (Iteration 0, Iteration 1, etc.) |
| Phase        | Tasks (Research)   | `Create` / `Observe` / `Analyze`                                   |
| Outcome      | Items (Hypotheses) | `Supported` / `Rejected` / `Inconclusive`                          |
| Target date  | Items, Tasks       | Deadline (optional)                                                |

While DDS also defines **value**, **effort**, and **probability of success** estimates for backlog prioritization, we deliberately omit them because items and tasks are prioritized continuously by the team based on capability, not by the Product Owner.

### Views

The project's board contains multiple pre-defined views supporting our process:

| View               | Shows                                                                            | Used for                           |
| ------------------ | -------------------------------------------------------------------------------- | ---------------------------------- |
| **Backlog**        | Open items, with their assignee and sub-issue progress                           | Strategic planning                 |
| **Item Breakdown** | All tasks grouped by parent item and sorted by phase, with status and repository | Planning iterations                |
| **Task Board**     | Board of all tasks by status, in one lane per parent item                        | Tracking the work being done       |
| **Work Packages**  | All tasks grouped by work package, with status and iteration                     | Tracking progress against the plan |
| **My Tasks**       | Your open tasks, with status, iteration, phase, work package, and target date    | Tracking your own work             |

### Item Types

Each item type has a template in the organization's [`.github`](https://github.com/ante-rg/.github) repository.

| Type           | Title                    | Use it for                                              | Key fields                                      |
| -------------- | ------------------------ | ------------------------------------------------------- | ----------------------------------------------- |
| **Question**   | Plain question           | Open exploration without a claim to accept or reject.   | Question, done when, blockers                   |
| **Hypothesis** | `H<n>: <one-line claim>` | A testable claim that we expect to accept or reject.    | Hypothesis, references, decision rule, blockers |
| **User Story** | `US<n>: <short name>`    | A capability for a user of the application.             | Story, acceptance criteria, blockers            |
| **General**    | Plain title              | Any other goal, such as a data engineering deliverable. | Goal, done when, blockers                       |

## Research Practices

These practices apply to all analytical and modeling work, so that results can be trusted, checked, and reproduced by someone outside the team.

### Pre-Registration

- **Lock decision rules before results.** A hypothesis's metric, baseline, data, split, statistic, and thresholds are fixed before testing.
- **Justify changes on record.** If a locked rule must change, the issue gets a comment on what changed and why before the analysis is rerun.
- **Keep exploration separate.** Patterns found while exploring are reported as exploratory and tested as new hypotheses on other data.
- **Account for multiple tests.** Reports state how many hypotheses were tested and apply a correction or mark the results as exploratory.

### Leakage Prevention

- **Use only what was known at prediction time.** Features never contain information recorded after the cutoff, including labels.
- **Fit on training data only.** Learned preprocessing, such as scaling, imputation, and feature selection, is fit on the training split.
- **Keep hypothesis tests descriptive.** Tests on individual markers describe the data and never choose model features or rule thresholds.
- **Check leakage in review.** Commits or pull requests that change features or the pipeline are checked for leakage.

### Reproducibility

- **Fix and record seeds.** Every source of randomness uses an explicit seed. Stochastic models are reported over several seeds.
- **Trace every result.** Each reported result records the commit, data version, configuration, and fixed seed.
- **Keep notebooks clean.** Notebooks used as evidence run cleanly from top to bottom from a fresh kernel.
- **Pin environments.** Dependencies are pinned to exact versions in a committed lock file.
