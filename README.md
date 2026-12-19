# DotFoundry samples

[![CI](https://github.com/Noruka/DotFoundry-samples/actions/workflows/ci.yml/badge.svg?branch=master)](https://github.com/Noruka/DotFoundry-samples/actions/workflows/ci.yml)

Sample extensions for [DotFoundry](https://github.com/Noruka/DotFoundry), built only with the `DotFoundry.Sdk` package
from NuGet, like any other extension.

| Folder | What it shows |
| --- | --- |
| `Acme.Customers` | The teaching sample: customers and sales invoices with relations, calculated and computed fields, queries, actions, widgets and a Role Center, a diagram and inline comments. |
| `Fabrikam.Vehicles` | Cross-extension extensibility: it extends Acme's customer table and pages, subscribes to its events and adds values to its enum. |
| `Northwind.*` | Five complete SaaS apps (CRM, helpdesk, projects, bookings, subscriptions) that build on each other. |

To start your own extension, use the template
([DotFoundry-extension-template](https://github.com/Noruka/DotFoundry-extension-template) or `dotnet dotfoundry new`),
not these projects. The SDK guide is in the [DotFoundry documentation](https://github.com/Noruka/DotFoundry/tree/master/docs),
which is written in Spanish.

## Build and install

```bash
dotnet build -c Release        # leaves each sample's .nupkg in <sample>/bin/Release
```

Upload the `.nupkg` on the **Extensions** page of your environment (`Ctrl+K` → Extensions), wait until it is *Valid*
and install it. Order matters: `northwind.crm` before `northwind.helpdesk` and `northwind.subscriptions`, and
`acme.customers` before `fabrikam.vehicles`. Each company gets its starting data on installation.

The DotFoundry version the samples are built against is `DotFoundryVersion` in `Directory.Build.props`; your instance
must run that version or a compatible one. To test against locally built DotFoundry packages, uncomment the `local`
source in `NuGet.Config` (or use `dotnet build -p:RestoreAdditionalProjectSources=<folder>`).

When two pages from different extensions have the same caption, the address is prefixed with the extension: the CRM's
contact list is at `/northwind-crm/contacts` because `Acme.Customers` also has "Contacts".

## The five apps

| Extension | App | Depends on | Profile (Role Center) |
| --- | --- | --- | --- |
| `northwind.crm` | CRM: accounts with hierarchy, contacts, opportunities by stage (with a kanban pipeline), activities, sales forecast | — | `NW SALES` |
| `northwind.helpdesk` | Helpdesk: tickets with SLA by tier and priority, agents, messages, SLA monitor | `northwind.crm` | `NW SUPPORT` |
| `northwind.projects` | Projects: tasks with dependencies, dependency diagram, task board, Gantt plan, timesheets, workload per person | — | `NW PROJECTS` |
| `northwind.bookings` | Bookings: resources with schedules and working days, services with duration and buffer, availability, check-in, calendar per resource | — | `NW FRONT DESK` |
| `northwind.subscriptions` | Subscriptions: shared plan catalog, seats, discounts, metered usage, recurring billing, MRR, free trials | `northwind.crm` | `NW BILLING` |

Cross-extension flows:

- **Opportunity won → customer → free trial**: the CRM's *Mark won* action turns the account into a customer and
  publishes the `OpportunityWon` integration event; Subscriptions listens to it and opens a trial on the cheapest plan.
- **Ticket resolved → CRM activity**: Helpdesk publishes `TicketResolved` and its own subscriber writes an `Activity`
  into the CRM table.
- **The account card is extended by two extensions**: Helpdesk adds the `AccountSupport` table extension (support tier),
  the *Support* group right after *General* (`AddAfter`), the tickets part before the contacts part (`AddBefore`) and
  the *New ticket* action; Subscriptions adds the subscriptions part and the *Start trial* action. Both prevent deleting
  an account with open tickets or live subscriptions (`OnBeforeDelete` on another extension's table).
- **Composite pages**: below the table, the CRM's opportunity list shows a row with the selected opportunity's
  activities and a summary (`Content`, `Row`, `Span`), and its account's statistics in the left pane (`Start`); the
  account card shows the contact selected in its contacts subpage in the right pane (`FromPart`).

## Which SDK features each sample exercises

| Feature | Where |
| --- | --- |
| Composite, enum and auto-increment keys | `SlaPolicy` (tier + priority), `ResourceService`, `TaskDependency`; `Ticket`, `Booking`, `Subscription`… with `[AutoIncrement]` |
| Relations (with `OnDelete` SetNull and Cascade, self-relation, cross-extension, to a shared table) | `Account.ParentNo`, `UsageRecord.SubscriptionNo`, `Ticket.AccountNo`, `Subscription.PlanCode` |
| Filtered and conditional relations, renaming records | `Opportunity.ContactNo` (only the account's contacts, `Where((x, c) => c.AccountNo == x.AccountNo)` in `ITableRelations<Opportunity>`), `Activity.RelatedNo` (account or open opportunity depending on *Related To*); an account's or opportunity's key can be changed on its card |
| Calculated fields Sum, Count, Exist, Average, Min, Max, Lookup with field and constant conditions (`IComputedFields<T>`) | `Account` (pipeline, won, average, last activity), `Project` (progress, hours), `Subscription` (billed, outstanding, unbilled usage) |
| Table shared across companies | `Plan` (`DataPerCompany = false`), seeded by the per-environment installation |
| `[Flags]`, badges via `[Style]`, time, rating stars, color, image, rich text, slider, counter, button group | `Resource.WorkingDays`, status fields of every table, `Booking.StartTime`, `Account.Rating`, `Service` |
| List, card (Cards, FastTabs, Tabs), ListPart, FactBox, layered and hierarchical diagram | all of them; `AccountHierarchy` (`Parent`), `TaskDependencyDiagram` (editable links) |
| Calendar, kanban and Gantt | `BookingCalendar`, `OpportunityPipeline`, `TaskBoard` (with ordering and WIP limit), `ProjectGantt` (with dependencies) |
| List totals, charts by period, compared cues and embedded pages | opportunity list (`Total()` of amount and weighted amount, average probability), an account's opportunities (`ShowCount()`), *Won by month* (`GroupBy(ClosedOn, DatePeriod.Month)`), *Won this month* with `Compare()`; `AccountCard` and `AccountHierarchy` embeddable through the `embedLink` and `hierarchyLink` API actions |
| Search, drill-down and lookup | In `Acme.Customers`: `Customer` with `LookupPage = typeof(CustomerList)` (the full list behind the invoice's lookup) and `SalesInvoice` with `DrillDownPage = typeof(SalesInvoiceList)` (what *Balance* and *Invoice Count* open) |
| Declarative queries | In `Acme.Customers`: `CustomerSales` (non-blocked customers joined to their invoices, by year, with amount and invoice count and a date filter field), its *Customer Sales* list with drill-down to the invoices, the *Sales by year* Role Center chart and the `acme/sales/v1.0/customerSales` API |
| Outgoing email | `CrmSetup.EmailAccount` (`[EmailAccountCode]`, *Email* group of *CRM Setup*) and the "Send welcome email" action of `AccountCard`: it queues an HTML email with the account as source in the chosen (or default) mailbox and logs an activity |
| Page dialogs and triggers | *My Opportunities* (`IOnOpenPage`: hidden filter by salesperson and *Closed = No* by default); `OpportunityCard`: `IOnNewRecord` (salesperson and close date one month out), `IOnQueryClosePage` (asks before leaving without an amount), the title's "…" (`AssistEdit` with `StrMenuAsync`), *Move to stage* (`StrMenuAsync<OpportunityStage>`), *Mark as won* asking when there is no amount, and *Compact view*/*Full view* with `[PageState]` and `Visible(nameof(IsFull))` |
| Wizards and worksheets | CRM: the *Set up CRM* wizard (`CrmSetupWizard`, virtual state `crm_setup_wizard`, steps with `Validate`, an optional one with `When`) from the "Setup wizard" action of *CRM Setup*; Projects 1.2: the *Time Journal* worksheet (`TimeJournal`, `time_journal_batch` batches with "DEFAULT" created on open, total hours) whose *Post* action moves the lines to timesheets and empties the batch |
| Change log | `AccountCard` with `card.ChangeLog()`: the *Change Log* FactBox with the account's latest changes |
| Inline insertion (`DelayedInsert`) | activities, ticket messages, a resource's services, usage, timesheets, SLA matrix; on a card, the CRM's account card (numbered and inserted when the first contact is added or on leaving) |
| Page actions in every area, with confirmation, destructive, with injected services, asynchronous | e.g. *Advance stage*, *Escalate*, *Free slots today* (`IAvailability`), *Run billing now* (`IJobScheduler`), *Mark paid* |
| Table and page extensions | `AccountSupport`, `AccountCardSupport`, `AccountListSupport`, `AccountCardSubscriptions` |
| Table subscribers (before/after insert, modify, delete, validate) and integration events | `TicketEvents`, `TaskEvents`, `BookingEvents`, `SubscriptionEvents` |
| Per-environment and per-company installation, upgrades with tags | the five `*Lifecycle` classes |
| Custom services (`IExtensionStartup`) and the host clock (`TimeProvider`) | `IPipelineForecast`, `IWorkloadService`, `IAvailability`, `IBillingEngine` |
| Recurring and on-demand jobs | `sla-monitor`, `mark-no-shows`, `billing-run`; in Fabrikam, `add-daily-mileage` with retries (`MaxAttempts = 3`, 5 minutes) and the declared parameter `km` |
| Filters: views, FlowField conditions (`Matches`, `MatchesFilter`), `[FlowFilterField]`, relative dates in widgets | *Open*/*Overdue* views of tasks, opportunities and tickets; `Agent.OpenTickets`; `Project.DateFilter`; "overdue" cues with `<t` |
| Permission sets in code | ten, two per app (full and read-only or front desk) |
| Role Centers with cues, lists, charts and links | one per profile |

## License

[MIT-0](LICENSE): copy whatever you want, no conditions.

Contributions: see [CONTRIBUTING.md](CONTRIBUTING.md). Security issues: [SECURITY.md](SECURITY.md).
