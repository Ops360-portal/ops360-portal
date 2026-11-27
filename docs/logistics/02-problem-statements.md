# Ops360 Logistics: Problem Statements

**Stage:** 2 of N (Problem definition). Follows [01-market-research.md](./01-market-research.md).
**Date:** 27 Nov 2026
**Whiteboard:** https://claude.ai/artifact/ReYbKdyrVS78KVr2QxS1T4 (private until shared)

**Status: proposed, not yet confirmed.** These statements assume the customer is a company that runs its own delivery or service vehicles (about 5–100 of them). The open questions at the end can change them. The "Fixed when" targets are starting proposals to agree with a pilot customer, not measured baselines.

---

## Summary

> Companies that run their own vehicles manage them with spreadsheets, phone calls, chat messages and paper slips. Vehicles break down because servicing is missed, dispatchers cannot see where deliveries stand, proof of delivery gets lost, and nobody can measure on-time performance or cost. Ops360 Logistics replaces these with one system that covers the vehicle, the job, the proof and the numbers.

The problems are grouped in the order they will be fixed. Each phase depends on the one before it.

---

## Fix first: foundation (problems in the current app)

| # | Problem today | Who it hurts | Fix | Fixed when |
|---|---|---|---|---|
| F1 | Assets and tickets store data in two ways that disagree (Prisma models vs Supabase tables). | Developers; every later feature | Choose one data-access path and one `Asset` shape | One schema; no page reads a table the other side doesn't know |
| F2 | There is no sign-in. Every record belongs to one hard-coded test company. | Any real customer | Authentication and real organizations | Two test companies can sign in and each sees only its own data |
| F3 | Asset data is read straight from the browser with no permission rules, so anyone with the page can read it. | Customers (data exposure) | Row-level security on every table | A signed-out request returns nothing |
| F4 | There are no roles for dispatcher, driver or fleet manager, and no app navigation. | All users | Roles and an app shell | Each role sees only its own screens |

## Phase 1: fleet upkeep

| # | Problem today | Who it hurts | Fix | Fixed when |
|---|---|---|---|---|
| P1 | Vehicle records and papers (registration, insurance, permits) live in spreadsheets, so expiry dates get missed. | Fleet manager; the business (fines, vehicles off the road) | Vehicle register with document expiry reminders | No vehicle is on the road with expired papers |
| P2 | Servicing happens after a breakdown, not before it. | Drivers, customers, finance | Service schedules by date and distance, with reminders | 90% of services done on or before the due date |
| P3 | Drivers report defects by phone or chat, and reports get lost. | Drivers (safety), fleet manager | Daily inspection checklist; a failed item opens a ticket | Every reported defect has a ticket with an owner and a close date |
| P4 | Nobody knows what each vehicle costs to run. | Owner, finance | Fuel and repair costs logged per vehicle | Cost per vehicle and per km available for any month |

## Phase 2: jobs and dispatch

| # | Problem today | Who it hurts | Fix | Fixed when |
|---|---|---|---|---|
| D1 | Jobs go out by phone and chat. There is no single list for the day. | Dispatcher, drivers | Job board: every job, its driver and its status in one place | All of a day's jobs are created and assigned in Ops360 |
| D2 | Dispatchers phone drivers to find out where a delivery stands. | Dispatcher, drivers | Driver app that updates job status at each stop | Status calls to drivers drop by at least half |
| D3 | Paper delivery slips get lost, so invoices wait and disputes drag on. | Finance, customers | Electronic proof of delivery: photo, signature, time and location | 95% of completed jobs have electronic proof on the same day |
| D4 | Customers don't know when the driver will arrive. | Customers, customer service | Arrival-time messages and a tracking link | "Where is my order" calls drop by at least half |

## Phase 3: routes and KPIs

| # | Problem today | Who it hurts | Fix | Fixed when |
|---|---|---|---|---|
| R1 | Routes are planned by hand, which wastes fuel and driver time. | Owner, drivers | Route planning through a routing service | Fewer km per delivery than the pilot's starting figure |
| R2 | There is no live view of vehicles, so delays are spotted too late. | Dispatcher | Link to a GPS-tracker provider; live map | Dispatcher sees every active vehicle's position |
| R3 | On-time rate and cost per delivery are never measured. | Owner, operations manager | KPI dashboard built from job events | On-time rate, first-attempt rate and cost per delivery reported weekly |
| R4 | Problems surface only when a customer complains. | Customers, dispatcher | Alerts on late, off-route or failed jobs; each alert can open a ticket | Dispatcher is alerted before the customer calls |

---

## Out of scope for now

- Freight-forwarding or broker TMS (carrier tendering, freight audit).
- Warehouse management (receiving, picking, stock counts).
- Building GPS hardware, driver-hours (ELD) compliance, or a routing engine. These are integrated, not built.

## Open questions

| Question | Working assumption |
|---|---|
| Who is the customer? | Companies that run their own delivery or service vehicles |
| What fleet size? | 5 to 100 vehicles |
| Which country or region first? | Not decided. It sets legal rules and the map provider. |
| Should delivery jobs come from Identiscent WMS outbound orders? | Not in the first version |
