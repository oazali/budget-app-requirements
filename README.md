# Personal Budgeting App — Requirements Elicitation

## The problem

Many people struggle to understand where their money goes each month. This project is a personal budgeting program that helps people understand and keep track of their finances. Users enter their monthly income and expenses, broken down into categories, set monthly budgets, and track how much they save each month. The program shows summaries of where the most money is being spent and sends alerts when spending gets close to a monthly budget limit.

## What's in this repository

| File | Contents |
|---|---|
| [BACKLOG.md](BACKLOG.md) | The full backlog: a summary table, a dependency graph, and details (user story + acceptance criteria) for each requirement |
| [backlog.csv](backlog.csv) | The same backlog as a spreadsheet-friendly file |
| README.md | This file: the prompt used, how to read the metadata, assumptions and open questions |

The backlog holds **33 requirements (132 story points)** across 10 epics. The 16 *Must* requirements (58 points) make up the first release (MVP).

## How the backlog was created

The backlog was generated with a large language model, **Claude (Anthropic)**, using this prompt:

> You are a business analyst running the first round of requirements elicitation for a new software product. Product idea: a personal budgeting program that helps people understand and keep track of their finances. Users enter monthly income and expenses broken down into categories, set monthly budgets, and track how much they save each month. The program shows summaries of where the most money is being spent and sends alerts when spending approaches a monthly budget limit. Produce a prioritized product backlog. For each requirement give: a unique ID, a short title, a user story ("As a …, I want …, so that …"), its epic, its type (functional or non-functional), a MoSCoW priority, a target release, a story-point estimate (Fibonacci), a Kanban status, descriptive tags, testable acceptance criteria, and the IDs of any requirements it depends on. Include non-functional requirements such as security, privacy, performance and accessibility. Then list the assumptions you made and the open questions to raise with stakeholders in the next elicitation round.

## Metadata used

| Field | Meaning |
|---|---|
| **Priority (MoSCoW)** | *Must* = required for launch · *Should* = important, but launch can happen without it · *Could* = nice to have · *Won't* = out of scope for this release |
| **Release** | *MVP* = first usable version (all Must items) · *R2* = second release (Should items) · *R3* = later polish (Could items) · *Future* = deferred |
| **Type** | *Functional* = something the app does · *Non-functional* = a quality the app must have (security, speed, accessibility) |
| **Story points** | Relative effort on a Fibonacci scale (1, 2, 3, 5, 8, 13); bigger means more work or more uncertainty |
| **Status** | Kanban columns: Backlog → To Do → In Progress → Done. Suggested WIP limit: at most 3 items In Progress at once |
| **Tags** | Keywords for filtering (e.g. `core`, `security`, `alerts`) |
| **Depends On** | Requirements that must be finished first |
| **Blocks** | Requirements that are waiting on this one. Items that block many others — REQ-01 (login), REQ-04 (income), REQ-07 (categories) and REQ-09 (expenses) — should be built first |

## Assumptions

1. Users enter transactions by hand in the first release; bank import (REQ-28) is deferred.
2. The budget period is a calendar month unless the user changes the start day (REQ-03).
3. Each account belongs to one person; shared household budgets are out of scope for now.

## Open questions for the next elicitation round

1. Should the first release be a web app, a mobile app, or both?
2. Do users want shared budgets with a partner or family?
3. Should the app allow a budget that is higher than recorded income, or block it?
4. Do any users need more than one currency at a time?
5. Which alert channels (in-app, email, push, text) do users actually want?
6. Is bank import worth the extra cost and security/compliance work, and if so, which provider?
