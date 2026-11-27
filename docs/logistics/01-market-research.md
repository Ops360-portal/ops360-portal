# Ops360 Logistics: Market Research & Best Practices

**Stage:** 1 of N (Discovery). Covers the market and best practices only; no build decisions are locked yet.
**Date:** 27 Nov 2026
**Next stage:** Scope & requirements (see [Section 8](#8-decisions-needed-before-stage-2)).

---

## 1. Where Ops360 stands today

| Area | Current state |
|---|---|
| Product | IT Asset & Ticketing MVP: a tickets dashboard and an Assets module ("devices, tools, vehicles and who is holding them") |
| Stack | Next.js 16 (App Router), React 19, Tailwind, Postgres |
| Data access | **Two separate paths:** tickets use Prisma (`Organization`, `User`, `Ticket`, `Asset`...), while the Assets pages call Supabase tables (`assets`, `employees`) straight from the browser with the anon key |
| Multi-tenancy | `orgId` exists in the Prisma schema but is hard-coded to `demo_org`; Supabase asset queries have no org filter |
| Auth | None yet |

**Why this matters for logistics:** vehicles, drivers, maintenance tickets and assignments are the base of most logistics products. Ops360 already has early versions of three of them (assets, people, tickets). That gives it a natural place to start, but only once the foundation issues in [Section 7](#7-foundation-work-to-do-first-in-this-repo) are fixed.

---

## 2. What "logistics management" covers

The market is split into distinct product categories. Most vendors cover one or two well. Very few small or mid-size companies buy a whole suite.

| Module | What it does | Typical buyer |
|---|---|---|
| **OMS**: order management | Takes in orders and turns them into shipments | Shippers, e-commerce |
| **TMS**: transportation management | Load planning, carrier selection and tendering, rating, freight audit and pay | Shippers, brokers, forwarders |
| **Dispatch / last-mile** | Assigns jobs to drivers, optimizes routes, driver app, ePOD, customer ETA messages | Own-fleet delivery, couriers, field service |
| **Fleet telematics** | GPS, ELD/hours-of-service, driver safety, dash cams | Fleets with 10+ vehicles |
| **Fleet maintenance** | Preventive maintenance schedules, inspections (DVIR), work orders, cost per km/mile | Any fleet |
| **WMS / inventory** | Receiving, putaway, picking, packing, stock counts | Warehouses, 3PLs |
| **Visibility / control tower** | One timeline across carriers and modes, exceptions, ETAs, KPIs | Mid-market and larger |

**Where Ops360 fits:** Fleet maintenance is closest to what Ops360 already has, because it is assets plus tickets with a schedule. Dispatch / last-mile is the natural next step. Enterprise TMS and WMS are crowded, expensive to build, and a poor fit for an ops portal.

---

## 3. Market landscape

> **Caveat:** Most comparison content in this market is written by vendors or affiliates. Treat rankings and prices below as directional, and confirm them with demos and current pricing pages before any decision.

### 3.1 Enterprise suites (benchmark only, not direct competitors)
- **Gartner MQ for TMS 2026** (published 30 Mar 2026): Oracle, SAP and Blue Yonder have announced Leader placements. C.H. Robinson was placed as a Challenger. The 16 vendors evaluated include Alpega, E2open, Infios, Manhattan Associates, Pando, Shipwell, Shipsy and Uber Freight.
- **Gartner MQ for WMS 2026** (published Apr 2026): Blue Yonder, Infor and Oracle have announced Leader placements. Other vendors evaluated include Manhattan, SAP, Körber/Infios, Microsoft, Tecsys, Mecalux and Made4net.
- **What to take from them:** what complete looks like (planning, execution, settlement, analytics), and that AI features are now standard in vendor marketing.

### 3.2 Mid-market and SMB TMS
| Vendor | Positioning |
|---|---|
| Descartes Aljex | Named G2's best for small and mid-market TMS buyers (Jun 2026) |
| McLeod Software | Industry standard for large trucking carriers |
| Axon | Mid-size carriers (about 25–100 trucks); trucking operations combined with accounting |
| Rose Rocket, Truckbase | Flexible, modern TMS for small carriers |
| GoFreight, Magaya, Freightos | Freight forwarders |

### 3.3 Fleet telematics
| Vendor | Known for |
|---|---|
| **Samsara** | Ease of use and breadth; #1 on G2 for fleet management in Spring 2026 (this claim comes from Samsara's own announcement); about US$27 per vehicle per month and up |
| **Motive** | Compliance (ELD / DOT) and value for mid-market fleets |
| **Geotab** | Enterprise and government fleets; open platform and integrations |
| Verizon Connect, Lytx | Established players; Lytx specializes in video safety |

**Takeaway:** don't build telematics hardware or ELD. Integrate with these vendors' APIs.

### 3.4 Fleet maintenance (closest to Ops360's current product)
- **Fleetio** is the reference product. It tracks vehicles, equipment and tools, with inspections, preventive-maintenance reminders, work orders, and cost per mile. Plans run about **US$4–10 per asset per month** (5-asset minimum). It rates about 4.6–4.7 on G2 and Capterra.
- Fleetio has **no native GPS** and relies on telematics integrations. That suggests a model for Ops360: own the records and workflow, and integrate for the location data.
- Reviewers' common complaint is per-asset pricing that becomes expensive for large fleets. That leaves room for a competitor on pricing.

### 3.5 Dispatch, last-mile and route optimization
| Vendor | Positioning |
|---|---|
| **Onfleet** | High-volume, on-demand delivery |
| **Routific** | SMB planned routes, about 3–50 vehicles |
| **Locus, FarEye, Bringg, Shipsy** | Enterprise; Bringg and FarEye suit mixed fleets of owned drivers plus third-party carriers |
| Track-POD, DispatchTrack, Shipday, Spoke | ePOD-focused or SMB dispatch tools |

Last-mile is often cited as about **half of total delivery cost**. This is the main reason buyers pay for route optimization.

### 3.6 Open source
- **Fleetbase** (AGPL-3.0) is a modular logistics platform covering orders, dispatch, TMS, fleet and a driver app. It is useful as a feature reference. **Note:** AGPL-licensed code cannot be mixed into a closed-source SaaS without also releasing your source code.
- **Odoo Fleet** covers vehicle tracking and maintenance as part of a full ERP, tied to accounting and inventory.

### 3.7 Building blocks to integrate rather than build
| Need | Options | Notes |
|---|---|---|
| Route optimization | Google Route Optimization API, HERE, Mapbox Optimization, **VROOM + OSRM** (self-hosted, open source) | Google bills per shipment. Mapbox offers about 100k free requests per month, then about US$2 per 1,000. HERE v2 allows 50 stops per request. VROOM/OSRM cost only infrastructure. |
| Carrier labels and tracking | EasyPost, Shippo, ShipEngine, AfterShip | Each one normalizes tracking statuses differently. Webhook retry rules differ (EasyPost: up to 6 retries, 7-second timeout; Shippo: 2 retries, 3-second timeout, not idempotent). |
| Telematics | Samsara, Motive and Geotab APIs | Pull vehicle position, odometer and fault codes into asset records |
| Maps and geocoding | Google, Mapbox, HERE, MapLibre + OSM | Check map coverage and quality in your target region |

---

## 4. Best practices: product and data

**1. Model the work as orders, shipments/jobs, stops and events.**
- A shipment has stops, and each stop collects events (arrived, departed, delivered, failed or exception) plus proof of delivery.
- Store status as an **append-only event history**, not just a single `status` column. KPIs, ETAs and audits are all calculated from these events.
- GS1 EPCIS 2.0 (ISO/IEC 19987) is the open standard for this pattern. Its "what / when / where / why" event shape is a good model to borrow even if you never send EPCIS messages.

**2. Use a controlled status vocabulary.** Have a small fixed set of statuses with sub-statuses, and map each carrier's codes onto it. AfterShip uses 9 statuses with 52 sub-statuses; EasyPost uses 10 with 28. Never show raw carrier codes to users.

**3. Capture ePOD as structured data.** Record signature, photo, GPS location, timestamp and exception notes for each stop, plus a geofence or OTP check for high-value drops. Track the **ePOD capture rate** as a KPI.

**4. Report KPIs that point to a cause, not just a number.**
- Core set: On-Time Delivery (OTD), **OTIF**, perfect order rate, first-attempt delivery rate, cost per delivery or per km, vehicle utilization, dwell time at stops, ePOD compliance, and maintenance compliance (preventive maintenance on time).
- Set thresholds, trigger alerts when they are crossed, and link each alert to a corrective action. In Ops360, that action can be an existing **ticket**.

**5. Manage by exception.** Dispatchers should see a short list of exceptions (late, off-route, failed attempt, vehicle fault), not a wall of green statuses. This is the control-tower idea at SMB scale.

**6. Keep one source of truth for each master-data entity.** Customers, locations, vehicles, drivers and rates should each have one owning record. Bad master data is the most-cited cause of failed TMS projects.

**7. Use AI with a human in the loop.**
- The 2026 trend is moving from dashboards to AI agents that act. Practitioners recommend letting AI automate routine work and recommend on complex decisions, while people approve the high-impact tradeoffs.
- AI is only useful once the event data is clean, so practices 1 to 6 come first.

---

## 5. Best practices: technical

**1. Multi-tenancy from the first table.** Every logistics table needs `org_id`, enforced by Postgres row-level security (RLS) in Supabase, not only in application code.

**2. Use PostGIS for geography.** Store points and polygons in geography columns with GIST indexes. Calculate geofence entry and exit in SQL.

**3. Keep raw GPS pings off the main database.**
- Use a "latest position" table plus a batched or time-series history table.
- Send live pings to the map through Supabase Realtime **Broadcast**. Write only meaningful events (geofence entry or exit, status changes) as database rows.
- One published case study crashed its database connections by writing every 5-second ping through Postgres change subscriptions.

**4. Make the driver app offline-first.**
- Download the route to the device at the start of the shift.
- Write each ePOD to local storage immediately and sync it from a queue.
- Make every write **idempotent**, using a client-generated ID.
- Use adaptive GPS sampling to save battery.
- Budget extra effort for this: one estimate puts offline-first at 25–40% more development cost.

**5. Treat webhooks as unreliable.** Verify signatures, deduplicate by event ID, respond quickly and process the work in a background queue. Shippo explicitly warns that its webhooks can arrive as duplicates.

**6. Wrap each integration in an adapter.** Put a thin internal interface in front of each routing, carrier and telematics provider, so you can switch vendors (for example, Google to VROOM) without rewriting your business logic.

---

## 6. Best practices: rollout

The causes of failure are consistent across the consultancy write-ups:
- Treating the project as **IT work instead of an operational change**: no operations owner, and no ownership of the process after go-live.
- **Dirty master data and integrations tested only lightly or at low volume.**
- **Big-bang launches** covering every lane, mode and feature at once.
- **Too much customization.**

What works:
1. **Pilot first.** Start with one depot, region or customer and a few vehicles, then expand gradually.
2. Clean and freeze master data before cutover, and put rules in place to keep it clean.
3. Load-test integrations with realistic volume before go-live.
4. Treat go-live as the **start of stabilization**, with KPIs agreed in advance.

---

## 7. Foundation work to do first in this repo

These are prerequisites whichever logistics scope is chosen:

1. **Pick one data-access path.** Prisma and Supabase currently disagree on the shape of `Asset` (`tag`/`type`/`makeModel` vs `asset_tag`/`name`/`category`/`status`/`location`), and `employees` exists only on the Supabase side.
2. **Add authentication and real organizations.** Replace the hard-coded `demo_org` and seeded admin user.
3. **Turn on RLS** for every Supabase table read from the browser. The anon key in a browser bundle is only safe when RLS is in place.
4. **Enable PostGIS** and add a `locations` table (sites, depots, customer addresses with coordinates), which will be needed by any logistics scope.
5. **Add an app shell** with navigation and roles. The `Role` enum is currently `ADMIN/AGENT/EMPLOYEE`; logistics will need roles such as dispatcher, driver and fleet manager.

---

## 8. Decisions needed before Stage 2

These answers determine the scope of the logistics product:

1. **Who is the customer?**
   - (a) Companies running their **own delivery or service fleet** (best fit: fleet maintenance + dispatch);
   - (b) **freight forwarders or brokers** (TMS: crowded, and heavy on carrier integrations);
   - (c) **warehouses / 3PLs** (WMS: a different product).
2. **Target region.** This decides compliance needs (for example, ELD/HOS in the US, e-way bills or e-invoicing in some markets) and which maps and routing provider gives good coverage.
3. **Fleet size and price point.** For example, SMB fleets of 5–100 vehicles at a per-vehicle price below Fleetio's.
4. **Driver app.** Mobile web / PWA first (cheaper and quicker), or native (better background GPS and offline behaviour)?
5. **Build vs. integrate for routing and telematics.** The recommendation is to integrate.

**Recommended direction, to confirm in Stage 2:** Target option (a). Ship in three phases:
- **Phase 1:** Fleet records and maintenance: vehicles as assets, preventive-maintenance schedules, inspections, and work orders as tickets. This reuses what Ops360 already has.
- **Phase 2:** Jobs and dispatch with a driver PWA and ePOD.
- **Phase 3:** Route optimization and a telematics integration, then KPIs and an exceptions dashboard.

---

## Sources

**Analyst placements (vendor announcements of Gartner results)**
- [Gartner MQ for TMS 2026: abstract](https://www.gartner.com/en/documents/7645129)
- [Oracle: Leader, 2026 Gartner TMS MQ](https://blogs.oracle.com/scm/oracle-leader-2026-gartner-tms-magic-quadrant)
- [SAP: Leader, 2026 Gartner TMS MQ](https://news.sap.com/2026/04/sap-a-leader-2026-gartner-magic-quadrant-tms/)
- [Blue Yonder: Leader, 2026 TMS MQ](https://blueyonder.com/blog/2026/blue-yonder-named-a-leader-in-the-2026-gartner-magic-quadrant)
- [C.H. Robinson: 2026 TMS MQ](https://www.chrobinson.com/en-ca/technology/shipper-technology/navisphere/gartner-mq-tms/)
- [Shipsy in 2026 TMS MQ (UPU)](https://www.upu.int/en/news/consultative-committee/activities/shipsy-recognized-in-gartners-2026-magic-quadrant-for-transportation-management-systems)
- [Gartner MQ for WMS 2026: abstract](https://www.gartner.com/en/documents/7780053)
- [Blue Yonder: Leader, WMS MQ](https://blueyonder.com/blog/2026/blue-yonder-named-a-leader-in-the-gartner-magic-quadrant-for-warehouse-management-systems)
- [Infor: Leader, 2026 WMS MQ](https://www.infor.com/mea/news/infor-named-leader-2026-gartner-magic-quadrant-warehouse-management-systems)

**Market roundups**
- [G2: TMS for small business](https://www.g2.com/es/categories/transportation-management/products)
- [GoFreight: best TMS software 2026](https://gofreight.com/blog/best-tms-software)
- [GoFreight: best TMS for trucking companies](https://gofreight.com/blog/best-tms-trucking-companies)
- [FreightWaves Ratings: TMS for small fleets](https://ratings.freightwaves.com/best-tms-software-for-small-fleets)
- [Samsara G2 Spring 2026 (vendor claim)](https://samsara.com/blog/samsara-g2-spring-2026)
- [Geotab: fleet software comparison](https://www.geotab.com/blog/fleet-software-comparison/)
- [TechRadar: best fleet management software 2026](https://www.techradar.com/best/best-fleet-management-software)
- [Tech.co: fleet management comparison](https://tech.co/fleet-management/best-fleet-management-software-comparison)
- [Fleetio on Capterra](https://capterra.com/p/120855/Fleetio/)
- [Tech.co: Fleetio review](https://tech.co/fleet-management/fleetio-review)
- [TechRadar: Fleetio review](https://techradar.com/reviews/fleetio)
- [Onfleet: best route optimization software](https://onfleet.com/blog/best-route-optimization-software/)
- [ClickPost: last-mile delivery software](https://www.clickpost.ai/en-us/blog/last-mile-delivery-software)
- [Guideflow: last-mile delivery software](https://www.guideflow.com/blog/last-mile-delivery-software)
- [Locus: last-mile routing software](https://locus.sh/blogs/last-mile-routing-software/)

**Open source and building blocks**
- [Fleetbase on GitHub](https://github.com/fleetbase/fleetbase)
- [OpenAlternative: self-hosted logistics platforms](https://openalternative.co/collections/self-hosted/categories/logistics-platforms)
- [Capterra: free and open-source fleet software](https://www.capterra.com/resources/best-free-and-open-source-fleet-management-software-programs/)
- [Google Route Optimization API: usage and billing](https://developers.google.cn/maps/documentation/route-optimization/usage-and-billing)
- [Stadia Maps: best routing API](https://stadiamaps.com/learn/best-routing-api/)
- [NextBillion: Google route optimization alternatives](https://nextbillion.ai/feeds/blog/google-maps-route-optimization-api-alternative)
- [AfterShip: Shippo vs EasyPost API](https://www.aftership.com/blog/shippo-vs-easypost-api-developer-verdict)
- [AfterShip: logistics tracking API 2026](https://www.aftership.com/blog/logistics-tracking-api-developer-verdict-2026)
- [EasyPost vs Shippo vs ShipStation](https://www.easypost.com/compare/easypost-vs-shippo-vs-shipstation/)

**Standards, KPIs and architecture**
- [GS1 EPCIS](https://www.gs1.org/epcis)
- [GS1 EPCIS reference](https://ref.gs1.org/standards/epcis)
- [GS1: EPCIS enabling visibility (PDF)](https://www.gs1.org/sites/default/files/docs/epc/gs1_epcis_enabling_visibility.pdf)
- [LogiNext: delivery KPIs](https://www.loginextsolutions.com/blog/?p=16427)
- [NetSuite: logistics KPIs](https://netsuite.com/portal/resource/articles/inventory-management/logistics-kpis-metrics.shtml)
- [Cargoson: TMS KPIs](https://www.cargoson.com/en/blog/transport-management-kpis-every-logistics-manager-should-track)
- [Locus: visibility dashboard metrics](https://locus.sh/blogs/logistics-visibility-dashboard-real-time-metrics/)
- [Supabase: realtime location sharing with MapLibre](https://supabase.com/blog/postgres-realtime-location-sharing-with-maplibre)
- [Crunchy Data: moving objects and geofencing with PostGIS](https://www.crunchydata.com/blog/moving-objects-and-geofencing-with-postgres-postgis)
- [Real-time dispatch with Supabase: scaling lesson](https://dev.to/bostan/how-we-built-a-sober-driver-booking-system-in-moldova-real-time-dispatch-with-nodejs-supabase--418a)
- [Encore: fleet telematics backend](https://encore.dev/articles/fleet-telematics-backend)
- [Shipsy: driver app execution design](https://www.shipsy.ai/insights/driver-app-execution-design)
- [Why last-mile apps need to work offline](https://dev.to/alichherawalla/why-last-mile-delivery-mobile-apps-need-to-work-without-internet-66j)

**Trends and implementation**
- [Logistics Viewpoints: top supply chain tech trends 2026](https://logisticsviewpoints.com/?p=33814)
- [Logistics Management: 2026 technology roundtable](https://www.logisticsmgmt.com/article/2026_technology_roundtable_the_next_phase_of_supply_chain_technology/TMS)
- [DHL: AI is rewiring logistics](https://www.dhl.com/global-en/delivered/global-trade/ai-is-rewiring-logistics-is-your-workforce-ready.html)
- [Panorama Consulting: top reasons for TMS failure](https://www.panorama-consulting.com/top-reasons-for-tms-failure/)
- [Logistics Viewpoints: why TMS implementations break down](https://logisticsviewpoints.com/?p=36522)
- [Logistics Management: TMS implementation pitfalls](https://www.logisticsmgmt.com/article/tms_implementation_avoiding_pitfalls_after_the_pick/technology)
- [Aptean: TMS implementation step by step](https://www.aptean.com/en/insights/blog/tms-implementation-step-by-step)
