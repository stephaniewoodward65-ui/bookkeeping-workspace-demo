# Client Workspace for a Bookkeeping & Tax Practice (Demo)

**Live demo:** https://stephaniewoodward65-ui.github.io/bookkeeping-workspace-demo/

A clickable demo of a private business workspace designed and built for a
solo bookkeeping and tax practice: daily briefing, calendar, client records,
tax return and monthly bookkeeping tracking, document requests, marketing
and leads, and reporting, all in one place.

The demo firm, "Northlight Ledger," and all clients and figures in it are
fictional, built to show the system without exposing any real client data.

## Design principles

- **One record, stored once.** Today, Calendar, a client page, and Reports
  are views of the same task or return. Calendar deadlines are calculated,
  never copied, so nothing drifts out of sync.
- **Statuses with fixed meanings.** Owner-friendly labels such as "Waiting
  on client" map to fixed meanings the app relies on, so the daily briefing
  always shows what needs attention and what is blocked on someone else.
- **Sensitive data stays put.** Tax software remains owner-opened links; any
  future integration would sync workflow status only, never tax records.
- **Safe importing.** Client lists are read in the browser, reviewed, and
  saved through the same validation as any other change. Imports only add
  clients; they never update existing ones.

## The real system

Built with Node.js and no runtime dependencies: one owner sign-in,
server-side authorization and audit log, validation rules shared between
browser and server, and automated tests including browser workflow tests.

## Views in this demo

Today briefing, Calendar, Clients with detail views, Tax & Books pipeline
and monthly close, Marketing & Leads, Reports, and an About section. All
views read from one consistent fictional dataset of 16 clients, so checking
off a task or advancing a lead updates counts everywhere.

By Stephanie Woodward.
