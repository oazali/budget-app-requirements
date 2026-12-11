# Requirements Backlog — Personal Budgeting App

Outcome of the first pass of requirements elicitation. All items start in the **Backlog** column of the Kanban board.
See [README.md](README.md) for the field definitions, the prompt used, assumptions and open questions. The same data is in [backlog.csv](backlog.csv).

## Summary

**33 requirements · 132 story points**

| Priority | Release | Requirements | Story Points |
|---|---|---|---|
| Must | MVP | 16 | 58 |
| Should | R2 | 11 | 45 |
| Could | R3 | 5 | 16 |
| Won't (this release) | Future | 1 | 13 |

## Backlog

| ID | Requirement | Epic | Priority | Release | Depends On | Blocks | Type | Pts | Tags |
|---|---|---|---|---|---|---|---|---|---|
| [REQ-01](#req-01) | User account registration & login | Accounts & Security | Must | MVP | — | REQ-03, REQ-04, REQ-07, REQ-09, REQ-32 | Functional | 5 | auth, security, onboarding |
| [REQ-02](#req-02) | Encrypt stored financial data | Accounts & Security | Must | MVP | — | REQ-28, REQ-32 | Non-functional | 5 | security, privacy, data |
| [REQ-03](#req-03) | Profile & preferences (currency, budget-month start day) | Accounts & Security | Should | R2 | REQ-01 | REQ-26 | Functional | 3 | settings, personalization |
| [REQ-04](#req-04) | Record monthly income | Income | Must | MVP | REQ-01 | REQ-05, REQ-06, REQ-12, REQ-13, REQ-17, REQ-20, REQ-33 | Functional | 3 | income, data-entry, core |
| [REQ-05](#req-05) | Edit and delete income entries | Income | Must | MVP | REQ-04 | — | Functional | 2 | income, data-entry, CRUD |
| [REQ-06](#req-06) | Recurring income | Income | Could | R3 | REQ-04 | — | Functional | 3 | income, automation |
| [REQ-07](#req-07) | Default expense categories | Categories | Must | MVP | REQ-01 | REQ-08, REQ-09, REQ-14, REQ-21, REQ-33 | Functional | 2 | categories, core |
| [REQ-08](#req-08) | Custom categories | Categories | Should | R2 | REQ-07 | — | Functional | 3 | categories, personalization |
| [REQ-09](#req-09) | Record an expense | Expenses | Must | MVP | REQ-01, REQ-07 | REQ-10, REQ-11, REQ-12, REQ-15, REQ-17, REQ-20, REQ-21, REQ-28 | Functional | 3 | expenses, data-entry, core |
| [REQ-10](#req-10) | Edit and delete expenses | Expenses | Must | MVP | REQ-09 | — | Functional | 2 | expenses, CRUD |
| [REQ-11](#req-11) | Recurring expenses (bills, subscriptions) | Expenses | Should | R2 | REQ-09 | — | Functional | 3 | expenses, automation |
| [REQ-12](#req-12) | Transaction history with search & filters | Expenses | Should | R2 | REQ-04, REQ-09 | REQ-23 | Functional | 5 | history, search, usability |
| [REQ-13](#req-13) | Set an overall monthly budget | Budgets | Must | MVP | REQ-04 | REQ-14, REQ-16, REQ-33 | Functional | 2 | budget, core |
| [REQ-14](#req-14) | Set per-category budgets | Budgets | Must | MVP | REQ-07, REQ-13 | REQ-15, REQ-16 | Functional | 3 | budget, categories |
| [REQ-15](#req-15) | Budget vs. actual tracking | Budgets | Must | MVP | REQ-09, REQ-14 | REQ-20, REQ-24, REQ-25 | Functional | 5 | budget, tracking, core |
| [REQ-16](#req-16) | Copy / roll over budgets to next month | Budgets | Could | R3 | REQ-13, REQ-14 | — | Functional | 3 | budget, automation |
| [REQ-17](#req-17) | Monthly savings calculation | Savings | Must | MVP | REQ-04, REQ-09 | REQ-18, REQ-19, REQ-20 | Functional | 2 | savings, core, calculation |
| [REQ-18](#req-18) | Savings goals | Savings | Should | R2 | REQ-17 | — | Functional | 5 | savings, goals, motivation |
| [REQ-19](#req-19) | Savings history over time | Savings | Should | R2 | REQ-17 | — | Functional | 3 | savings, reports, trends |
| [REQ-20](#req-20) | Monthly summary dashboard | Reports & Insights | Must | MVP | REQ-04, REQ-09, REQ-15, REQ-17 | REQ-23, REQ-30 | Functional | 8 | dashboard, reports, core |
| [REQ-21](#req-21) | Spending breakdown by category | Reports & Insights | Must | MVP | REQ-07, REQ-09 | REQ-22 | Functional | 5 | reports, insights, charts |
| [REQ-22](#req-22) | Month-over-month comparison | Reports & Insights | Should | R2 | REQ-21 | — | Functional | 5 | reports, trends |
| [REQ-23](#req-23) | Export data and reports | Reports & Insights | Could | R3 | REQ-12, REQ-20 | — | Functional | 3 | export, reports, portability |
| [REQ-24](#req-24) | Alert when approaching a budget limit | Alerts | Must | MVP | REQ-15 | REQ-26, REQ-27 | Functional | 5 | alerts, notifications, budget |
| [REQ-25](#req-25) | Alert when a budget is exceeded | Alerts | Must | MVP | REQ-15 | REQ-26, REQ-27 | Functional | 3 | alerts, notifications, budget |
| [REQ-26](#req-26) | Configurable alert thresholds & channels | Alerts | Should | R2 | REQ-03, REQ-24, REQ-25 | — | Functional | 5 | alerts, settings, personalization |
| [REQ-27](#req-27) | Notification history | Alerts | Could | R3 | REQ-24, REQ-25 | — | Functional | 2 | alerts, history |
| [REQ-28](#req-28) | Bank account sync / statement import | Expenses | Won't (this release) | Future | REQ-02, REQ-09 | — | Functional | 13 | integration, automation, security |
| [REQ-29](#req-29) | Responsive on mobile and desktop | Platform | Should | R2 | — | — | Non-functional | 5 | usability, UI |
| [REQ-30](#req-30) | Dashboard performance | Platform | Should | R2 | REQ-20 | — | Non-functional | 3 | performance |
| [REQ-31](#req-31) | Accessibility (WCAG 2.1 AA) | Platform | Should | R2 | — | — | Non-functional | 5 | accessibility, UI |
| [REQ-32](#req-32) | Data backup and account deletion | Accounts & Security | Must | MVP | REQ-01, REQ-02 | — | Non-functional | 3 | privacy, data, compliance |
| [REQ-33](#req-33) | First-time setup wizard | Onboarding | Could | R3 | REQ-04, REQ-07, REQ-13 | — | Functional | 5 | onboarding, usability |

## Dependency graph

An arrow from A to B means B depends on A, so A must be built first.

```mermaid
graph LR
    REQ01["REQ-01: User account registration & login"]
    REQ02["REQ-02: Encrypt stored financial data"]
    REQ03["REQ-03: Profile & preferences (currency, budget-month start day)"]
    REQ04["REQ-04: Record monthly income"]
    REQ05["REQ-05: Edit and delete income entries"]
    REQ06["REQ-06: Recurring income"]
    REQ07["REQ-07: Default expense categories"]
    REQ08["REQ-08: Custom categories"]
    REQ09["REQ-09: Record an expense"]
    REQ10["REQ-10: Edit and delete expenses"]
    REQ11["REQ-11: Recurring expenses (bills, subscriptions)"]
    REQ12["REQ-12: Transaction history with search & filters"]
    REQ13["REQ-13: Set an overall monthly budget"]
    REQ14["REQ-14: Set per-category budgets"]
    REQ15["REQ-15: Budget vs. actual tracking"]
    REQ16["REQ-16: Copy / roll over budgets to next month"]
    REQ17["REQ-17: Monthly savings calculation"]
    REQ18["REQ-18: Savings goals"]
    REQ19["REQ-19: Savings history over time"]
    REQ20["REQ-20: Monthly summary dashboard"]
    REQ21["REQ-21: Spending breakdown by category"]
    REQ22["REQ-22: Month-over-month comparison"]
    REQ23["REQ-23: Export data and reports"]
    REQ24["REQ-24: Alert when approaching a budget limit"]
    REQ25["REQ-25: Alert when a budget is exceeded"]
    REQ26["REQ-26: Configurable alert thresholds & channels"]
    REQ27["REQ-27: Notification history"]
    REQ28["REQ-28: Bank account sync / statement import"]
    REQ29["REQ-29: Responsive on mobile and desktop"]
    REQ30["REQ-30: Dashboard performance"]
    REQ31["REQ-31: Accessibility (WCAG 2.1 AA)"]
    REQ32["REQ-32: Data backup and account deletion"]
    REQ33["REQ-33: First-time setup wizard"]
    REQ01 --> REQ03
    REQ01 --> REQ04
    REQ04 --> REQ05
    REQ04 --> REQ06
    REQ01 --> REQ07
    REQ07 --> REQ08
    REQ01 --> REQ09
    REQ07 --> REQ09
    REQ09 --> REQ10
    REQ09 --> REQ11
    REQ04 --> REQ12
    REQ09 --> REQ12
    REQ04 --> REQ13
    REQ07 --> REQ14
    REQ13 --> REQ14
    REQ09 --> REQ15
    REQ14 --> REQ15
    REQ13 --> REQ16
    REQ14 --> REQ16
    REQ04 --> REQ17
    REQ09 --> REQ17
    REQ17 --> REQ18
    REQ17 --> REQ19
    REQ04 --> REQ20
    REQ09 --> REQ20
    REQ15 --> REQ20
    REQ17 --> REQ20
    REQ07 --> REQ21
    REQ09 --> REQ21
    REQ21 --> REQ22
    REQ12 --> REQ23
    REQ20 --> REQ23
    REQ15 --> REQ24
    REQ15 --> REQ25
    REQ03 --> REQ26
    REQ24 --> REQ26
    REQ25 --> REQ26
    REQ24 --> REQ27
    REQ25 --> REQ27
    REQ02 --> REQ28
    REQ09 --> REQ28
    REQ20 --> REQ30
    REQ01 --> REQ32
    REQ02 --> REQ32
    REQ04 --> REQ33
    REQ07 --> REQ33
    REQ13 --> REQ33
```

## Requirement details

### REQ-01

**User account registration & login**

- **Epic:** Accounts & Security
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 5
- **Depends on:** — · **Blocks:** REQ-03, REQ-04, REQ-07, REQ-09, REQ-32
- **Tags:** auth, security, onboarding
- **User story:** As a user, I want to create an account and log in so that my financial data is private and available every time I return.
- **Acceptance criteria:** Users can register with email + password, log in and out, and reset a forgotten password by email.

### REQ-02

**Encrypt stored financial data**

- **Epic:** Accounts & Security
- **Priority:** Must · **Release:** MVP · **Type:** Non-functional · **Story points:** 5
- **Depends on:** — · **Blocks:** REQ-28, REQ-32
- **Tags:** security, privacy, data
- **User story:** As a user, I want my financial information stored securely so that I can trust the app with sensitive data.
- **Acceptance criteria:** Data is encrypted at rest (AES-256) and in transit (TLS 1.2+); passwords are hashed and never stored in plain text.

### REQ-03

**Profile & preferences (currency, budget-month start day)**

- **Epic:** Accounts & Security
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-01 · **Blocks:** REQ-26
- **Tags:** settings, personalization
- **User story:** As a user, I want to set my currency and the day my budget month starts so that totals line up with when I get paid.
- **Acceptance criteria:** User can pick a currency and a month start day (1–28); all budgets and summaries use these settings.

### REQ-04

**Record monthly income**

- **Epic:** Income
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-01 · **Blocks:** REQ-05, REQ-06, REQ-12, REQ-13, REQ-17, REQ-20, REQ-33
- **Tags:** income, data-entry, core
- **User story:** As a user, I want to enter my income with an amount, source and date so that the app knows how much money I have to work with.
- **Acceptance criteria:** Amount (> 0) and date are required, source is optional; the entry shows up in that month's totals immediately.

### REQ-05

**Edit and delete income entries**

- **Epic:** Income
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 2
- **Depends on:** REQ-04 · **Blocks:** —
- **Tags:** income, data-entry, CRUD
- **User story:** As a user, I want to correct or remove income entries so that my records stay accurate.
- **Acceptance criteria:** Edits and deletions update every total that uses them; deleting asks for confirmation.

### REQ-06

**Recurring income**

- **Epic:** Income
- **Priority:** Could · **Release:** R3 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-04 · **Blocks:** —
- **Tags:** income, automation
- **User story:** As a user, I want to mark a paycheck as recurring so that I don't have to re-enter it every month.
- **Acceptance criteria:** User sets a frequency (weekly, every two weeks, monthly); future entries are created automatically; the series can be stopped.

### REQ-07

**Default expense categories**

- **Epic:** Categories
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 2
- **Depends on:** REQ-01 · **Blocks:** REQ-08, REQ-09, REQ-14, REQ-21, REQ-33
- **Tags:** categories, core
- **User story:** As a user, I want a starter set of spending categories so that I can begin tracking right away.
- **Acceptance criteria:** New accounts get default categories (Housing, Food, Transportation, Utilities, Entertainment, Health, Other).

### REQ-08

**Custom categories**

- **Epic:** Categories
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-07 · **Blocks:** —
- **Tags:** categories, personalization
- **User story:** As a user, I want to add, rename and delete categories so that they fit my lifestyle.
- **Acceptance criteria:** Deleting a category that has expenses requires moving those expenses to another category first.

### REQ-09

**Record an expense**

- **Epic:** Expenses
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-01, REQ-07 · **Blocks:** REQ-10, REQ-11, REQ-12, REQ-15, REQ-17, REQ-20, REQ-21, REQ-28
- **Tags:** expenses, data-entry, core
- **User story:** As a user, I want to log an expense with an amount, date, category and optional note so that I know where my money goes.
- **Acceptance criteria:** Amount and category are required; date defaults to today; an expense can be saved in 3 taps/clicks or fewer from the home screen.

### REQ-10

**Edit and delete expenses**

- **Epic:** Expenses
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 2
- **Depends on:** REQ-09 · **Blocks:** —
- **Tags:** expenses, CRUD
- **User story:** As a user, I want to fix or remove an expense so that mistakes don't throw off my budget.
- **Acceptance criteria:** Changes are reflected immediately in budgets, summaries and alerts; deleting asks for confirmation.

### REQ-11

**Recurring expenses (bills, subscriptions)**

- **Epic:** Expenses
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-09 · **Blocks:** —
- **Tags:** expenses, automation
- **User story:** As a user, I want to set up rent and subscriptions as recurring expenses so that fixed costs are tracked automatically.
- **Acceptance criteria:** User sets amount, category and frequency; entries are created on schedule; the series can be paused or stopped.

### REQ-12

**Transaction history with search & filters**

- **Epic:** Expenses
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-04, REQ-09 · **Blocks:** REQ-23
- **Tags:** history, search, usability
- **User story:** As a user, I want to browse, search and filter my transactions so that I can find a specific purchase.
- **Acceptance criteria:** Filter by month, category, type (income/expense) and amount range; keyword search on notes.

### REQ-13

**Set an overall monthly budget**

- **Epic:** Budgets
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 2
- **Depends on:** REQ-04 · **Blocks:** REQ-14, REQ-16, REQ-33
- **Tags:** budget, core
- **User story:** As a user, I want to set a total spending limit for the month so that I spend less than I earn.
- **Acceptance criteria:** One overall limit per month; the app warns if the budget is higher than recorded income.

### REQ-14

**Set per-category budgets**

- **Epic:** Budgets
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-07, REQ-13 · **Blocks:** REQ-15, REQ-16
- **Tags:** budget, categories
- **User story:** As a user, I want a spending limit for each category so that I can control specific areas like dining out.
- **Acceptance criteria:** Each category can have a limit; the app warns when category limits add up to more than the overall budget.

### REQ-15

**Budget vs. actual tracking**

- **Epic:** Budgets
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-09, REQ-14 · **Blocks:** REQ-20, REQ-24, REQ-25
- **Tags:** budget, tracking, core
- **User story:** As a user, I want to see how much I've spent and how much is left in each budget so that I can adjust before the month ends.
- **Acceptance criteria:** Shows spent, remaining and % used per category and overall with progress bars; updates within 1 second of a new entry.

### REQ-16

**Copy / roll over budgets to next month**

- **Epic:** Budgets
- **Priority:** Could · **Release:** R3 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-13, REQ-14 · **Blocks:** —
- **Tags:** budget, automation
- **User story:** As a user, I want this month's budgets carried into next month so that I don't rebuild them each time.
- **Acceptance criteria:** User can copy all budgets to the next month, with an option to carry over unspent amounts.

### REQ-17

**Monthly savings calculation**

- **Epic:** Savings
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 2
- **Depends on:** REQ-04, REQ-09 · **Blocks:** REQ-18, REQ-19, REQ-20
- **Tags:** savings, core, calculation
- **User story:** As a user, I want the app to work out how much I saved this month so that I can see my progress.
- **Acceptance criteria:** Savings = total income − total expenses for the budget month; a negative result is flagged as overspending.

### REQ-18

**Savings goals**

- **Epic:** Savings
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-17 · **Blocks:** —
- **Tags:** savings, goals, motivation
- **User story:** As a user, I want to set a savings goal (e.g. $3,000 emergency fund by June) so that I stay motivated.
- **Acceptance criteria:** Goal has a target amount and date; shows % complete and how much to save per month to reach it.

### REQ-19

**Savings history over time**

- **Epic:** Savings
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-17 · **Blocks:** —
- **Tags:** savings, reports, trends
- **User story:** As a user, I want to see how much I saved each month so that I can spot trends.
- **Acceptance criteria:** Chart and table of monthly savings for the last 12 months.

### REQ-20

**Monthly summary dashboard**

- **Epic:** Reports & Insights
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 8
- **Depends on:** REQ-04, REQ-09, REQ-15, REQ-17 · **Blocks:** REQ-23, REQ-30
- **Tags:** dashboard, reports, core
- **User story:** As a user, I want a one-screen overview of my month so that I understand my finances at a glance.
- **Acceptance criteria:** Shows total income, total expenses, savings, % of budget used and the top 3 spending categories.

### REQ-21

**Spending breakdown by category**

- **Epic:** Reports & Insights
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-07, REQ-09 · **Blocks:** REQ-22
- **Tags:** reports, insights, charts
- **User story:** As a user, I want to see which categories I spend the most on so that I know where to cut back.
- **Acceptance criteria:** Pie or bar chart with amount and % of total per category, ranked from highest to lowest.

### REQ-22

**Month-over-month comparison**

- **Epic:** Reports & Insights
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-21 · **Blocks:** —
- **Tags:** reports, trends
- **User story:** As a user, I want to compare this month's spending with earlier months so that I can tell whether I'm improving.
- **Acceptance criteria:** Shows the change ($ and %) per category against last month and the 3-month average.

### REQ-23

**Export data and reports**

- **Epic:** Reports & Insights
- **Priority:** Could · **Release:** R3 · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-12, REQ-20 · **Blocks:** —
- **Tags:** export, reports, portability
- **User story:** As a user, I want to export my transactions and summaries so that I can use them in a spreadsheet or at tax time.
- **Acceptance criteria:** Transactions export as CSV; the monthly summary exports as PDF.

### REQ-24

**Alert when approaching a budget limit**

- **Epic:** Alerts
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-15 · **Blocks:** REQ-26, REQ-27
- **Tags:** alerts, notifications, budget
- **User story:** As a user, I want a warning when I'm close to a budget limit so that I can slow down my spending in time.
- **Acceptance criteria:** Alert fires once per budget per month when spending reaches 80% (default) of an overall or category budget.

### REQ-25

**Alert when a budget is exceeded**

- **Epic:** Alerts
- **Priority:** Must · **Release:** MVP · **Type:** Functional · **Story points:** 3
- **Depends on:** REQ-15 · **Blocks:** REQ-26, REQ-27
- **Tags:** alerts, notifications, budget
- **User story:** As a user, I want to know right away when I go over a budget so that I can make up for it elsewhere.
- **Acceptance criteria:** Alert fires when spending passes 100% of a budget and shows how much it is over by.

### REQ-26

**Configurable alert thresholds & channels**

- **Epic:** Alerts
- **Priority:** Should · **Release:** R2 · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-03, REQ-24, REQ-25 · **Blocks:** —
- **Tags:** alerts, settings, personalization
- **User story:** As a user, I want to choose when and how I'm alerted so that notifications are helpful rather than annoying.
- **Acceptance criteria:** Warning threshold can be set from 50% to 95%; channels are in-app, email and push, each of which can be turned off.

### REQ-27

**Notification history**

- **Epic:** Alerts
- **Priority:** Could · **Release:** R3 · **Type:** Functional · **Story points:** 2
- **Depends on:** REQ-24, REQ-25 · **Blocks:** —
- **Tags:** alerts, history
- **User story:** As a user, I want to look back at past alerts so that I can see which budgets I struggle with.
- **Acceptance criteria:** Lists past alerts with date and budget; alerts can be marked as read.

### REQ-28

**Bank account sync / statement import**

- **Epic:** Expenses
- **Priority:** Won't (this release) · **Release:** Future · **Type:** Functional · **Story points:** 13
- **Depends on:** REQ-02, REQ-09 · **Blocks:** —
- **Tags:** integration, automation, security
- **User story:** As a user, I want transactions pulled in from my bank so that I don't have to type them in.
- **Acceptance criteria:** Deferred: needs a third-party bank-data provider and an extra security and compliance review.

### REQ-29

**Responsive on mobile and desktop**

- **Epic:** Platform
- **Priority:** Should · **Release:** R2 · **Type:** Non-functional · **Story points:** 5
- **Depends on:** — · **Blocks:** —
- **Tags:** usability, UI
- **User story:** As a user, I want the app to work well on my phone and my computer so that I can log spending wherever I am.
- **Acceptance criteria:** Fully usable from a 360px-wide phone screen up to desktop, with no sideways scrolling.

### REQ-30

**Dashboard performance**

- **Epic:** Platform
- **Priority:** Should · **Release:** R2 · **Type:** Non-functional · **Story points:** 3
- **Depends on:** REQ-20 · **Blocks:** —
- **Tags:** performance
- **User story:** As a user, I want the dashboard to load quickly so that checking my budget never feels like a chore.
- **Acceptance criteria:** Dashboard loads in under 2 seconds with 5 years of data (about 10,000 transactions).

### REQ-31

**Accessibility (WCAG 2.1 AA)**

- **Epic:** Platform
- **Priority:** Should · **Release:** R2 · **Type:** Non-functional · **Story points:** 5
- **Depends on:** — · **Blocks:** —
- **Tags:** accessibility, UI
- **User story:** As a user with a disability, I want the app to work with assistive technology so that I can manage my money independently.
- **Acceptance criteria:** Screen-reader labels on all controls; charts have text alternatives; color is never the only sign of being over budget.

### REQ-32

**Data backup and account deletion**

- **Epic:** Accounts & Security
- **Priority:** Must · **Release:** MVP · **Type:** Non-functional · **Story points:** 3
- **Depends on:** REQ-01, REQ-02 · **Blocks:** —
- **Tags:** privacy, data, compliance
- **User story:** As a user, I want my data backed up and the option to delete my account permanently so that I stay in control of my information.
- **Acceptance criteria:** Daily automatic backups; deleting an account removes all personal data within 30 days.

### REQ-33

**First-time setup wizard**

- **Epic:** Onboarding
- **Priority:** Could · **Release:** R3 · **Type:** Functional · **Story points:** 5
- **Depends on:** REQ-04, REQ-07, REQ-13 · **Blocks:** —
- **Tags:** onboarding, usability
- **User story:** As a new user, I want a guided setup for my income, categories and budget so that I'm ready to go in a few minutes.
- **Acceptance criteria:** Wizard has 4 steps or fewer, can be skipped, and ends on a populated dashboard.
