# Case study: an operations platform for a creative production agency

**Client:** a creative production agency in the UAE (commercials, social content, photo shoots)
**Built with:** Next.js, TypeScript, Supabase (Postgres with row-level security), Claude API, Microsoft Graph
**Status:** sold to the agency, in daily use, and I still support and extend it

![The hub home screen: which apps you have, what needs review, and budgets to watch](images/hub-home.png)

<sub>All screenshots come from the app's built-in demo mode, which runs on made-up projects and purchases. The agency's name and real data do not appear.</sub>

## The problem

The agency pays for almost everything on one company card: crew meals, taxis, couriers, wardrobe, equipment rentals, software. Each shoot has its own budget. Before this app, nobody could say how much a project had actually spent until someone sat down at month end with the card statement, a pile of emailed receipts in different formats, and a spreadsheet.

That meant three things:

- **Budgets were checked too late.** A shoot could be well over its limit before anyone noticed.
- **The month-end reconciliation was slow and error-prone.** Every statement line had to be matched to a receipt by hand, and every vendor's receipt looks different.
- **Purchases without a receipt went missing.** An Apple Pay tap at a café left no paper trail at all.

The producers had the same problem on their side: crew, tasks, schedules and client recaps lived across chats, emails and sheets.

## What I built

One hub with an app for each team, sharing one sign-in and one set of permissions (view, edit or manage, per person and per app, enforced in the database as well as the interface).

### Spend: company card spend, filed as it happens

- **Receipts read themselves.** Every vendor emails its receipt to one company mailbox. The app reads that mailbox on a schedule and Claude extracts the vendor, order number, line items, VAT and total, whatever the vendor's format. No per-vendor templates to maintain.
- **Totals are validated, not trusted.** Extracted amounts are checked before they count. Anything uncertain goes to a review queue instead of straight into the numbers.
- **Card taps are captured too.** A phone shortcut logs each Apple Pay tap the moment it happens, and the app later matches it to its emailed receipt or asks for a photo.
- **The monthly statement reconciles line by line.** Upload the card statement and every line is matched to a purchase. Lines with no match land in a "missing" list to sort.
- **Live budgets per project.** Each project has a spending limit split into transport and production. The project page shows spend against the limit, refreshes every minute, and forecasts where the project will end at the current pace.

| Dashboard | Project budget |
|---|---|
| ![Spend dashboard with net spend, filters, spend over time and a "needs attention" panel](images/hub-dashboard.png) | ![A project over its limit, with a cost breakdown and a forecast line](images/hub-project.png) |

| A purchase with its invoice | Review on a phone |
|---|---|
| ![A purchase showing charged, refunded and net spend, its tax invoice and project](images/hub-purchase.png) | <img src="images/hub-review-phone.png" alt="Reviewing an Apple Pay tap on a phone: confirm, skip or ignore" width="300"> |

### Production: the producers' app

Projects organised by department, crew bookings with status and backups, tasks and questions, a calendar, call sheets and client recaps.

### AI built in, with a person approving every change

- **Recaps that draft themselves.** A rewrite is kept only if every number, name and link from the original survives; otherwise the original stays. (The same check is published as an open-source library: [ai-output-guard](https://github.com/MostafaShamsDeen/ai-output-guard).)
- **Paste a thread, get tasks.** An email or chat thread pasted in becomes a list of proposed tasks that a producer accepts or edits.
- **An Arabic version of each recap,** held to the same fact checks.
- **"Ask the Hub."** An assistant that answers questions like "how much have we spent on catering this month?" using read-only tools, limited to what the person asking is allowed to see, with links to where it found each answer.

## The result

- Spend is filed as it happens instead of at month end, and every project shows its live position against its limit.
- The month-end reconciliation went from matching a statement by hand to sorting a short list of exceptions.
- People only look at what the system could not confirm: unmatched lines, uncertain receipts and taps without a receipt.
- The agency bought the platform and uses it every day. I support it and keep adding tools to the same hub.

## What I'd point out as a product decision

The agency asked for "a spend tracker". The real need was **knowing a project's position while the shoot is still running**, so the app was designed around the project page and the review queue, not around data entry. Automation does the routine work, and a person decides on the exceptions.
