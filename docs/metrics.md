# Metrics: Coastline Fashion (SHP06)

Launch customer: **SHP06 Coastline Fashion** (focus: cost, ocean and air).
Targets: freshness 30 minutes · reliability 60% on time per ocean lane, 90% per air lane · budget $25 per month.

Source: `sessions/03-batch-streams-and-architecture-patterns/starter/delay_per_lane.sql`,
October 2026 data in BigQuery (`freight.bookings` joined to `freight.schedules`).
On time = arrived no more than 24 hours after planned arrival.

## Delay and on-time rate per lane

| Mode | Lane | Shipments | Avg delay (h) | On time | Target | Meets target? |
|---|---|---|---|---|---|---|
| Ocean | SGSIN → BEANR (Asia-North Europe) | 10 | 50.4 | 50.0% | 60% | ❌ No |
| Ocean | GBFXT → CNSHA (North Europe-Asia) | 15 | 46.4 | 73.3% | 60% | ✅ Yes |
| Ocean | DEHAM → USNYC (Transatlantic) | 12 | 42.5 | 75.0% | 60% | ✅ Yes |
| Ocean | CNSHA → ITGOA (Asia-Mediterranean) | 26 | 22.2 | 76.9% | 60% | ✅ Yes |
| Air | SIN → LHR (Asia-Europe) | 25 | 2.5 | 96.0% | 90% | ✅ Yes |
| Air | ICN → FRA (Asia-Europe) | 27 | 0.7 | 100.0% | 90% | ✅ Yes |
| Air | PVG → FRA (Asia-Europe) | 18 | 1.1 | 100.0% | 90% | ✅ Yes |

## Findings

- **One lane misses its target: SGSIN → BEANR** (50% against 60%).
- Carriers on that lane: **ATL** Atlas Ocean (3 shipments, 0% on time), **ORS** Orion Sea Freight
  (3 shipments, 33%), **KST** Kestrel Maritime (3 shipments, 100%) and **BLC** Blue Crest Shipping (1 shipment, 100%).
  The late shipments come from ATL and ORS.
- All three air lanes meet the 90% target comfortably.
- Ocean delays are measured in days, air delays in hours. A 30-minute freshness target is
  tight enough to catch an ocean delay as it develops.
- Caveat: one month of data and only 10 shipments on the failing lane, so this is an early signal, not proof.

## Latest results (December 2026, live data)

Source: `freight.live_events`, written by the Dataflow speed layer (sessions 7–8), SHP06 shipments that arrived. **On time = the shipment never reported a `DELAYED` event** (the same definition as `reliability.sql`). This is stricter than October's "no more than 24 hours late"; the late shipments here averaged 36–48 hours of delay, so most of them would fail October's definition too.

### Coastline Fashion's lanes

| Mode | Lane | Arrived | Reported a delay | On time | Avg delay of late ones (h) | Target | Meets target? |
|---|---|---|---|---|---|---|---|
| Ocean | CNSHA → ITGOA (Asia-Mediterranean) | 33 | 12 | 63.6% | 37.3 | 60% | ✅ Yes |
| Ocean | GBFXT → CNSHA (North Europe-Asia) | 34 | 15 | 55.9% | 47.7 | 60% | ❌ No (−4.1) |
| Ocean | SGSIN → BEANR (Asia-North Europe) | 39 | 18 | 53.8% | 43.8 | 60% | ❌ No (−6.2) |
| Ocean | DEHAM → USNYC (Transatlantic) | 36 | 24 | 33.3% | 43.6 | 60% | ❌ No (−26.7) |
| Air | SIN → LHR (Asia-Europe) | 2 | 0 | 100% | – | 90% | ✅ Yes |
| Air | ICN → FRA (Asia-Europe) | 1 | 0 | 100% | – | 90% | ✅ Yes |
| Air | PVG → FRA (Asia-Europe) | 1 | 0 | 100% | – | 90% | ✅ Yes |

SHP06 shipments on lanes outside the brief, from the generator: CNSHA → USNYC 26.1% (23 arrived), CNYTN → USLAX 44.7% (38), NLRTM → USHOU 46.4% (28), CNSHA → NLRTM 50.0% (34), KRPUS → USLGB 50.0% (22), CNNGB → DEHAM 50.0% (32); air DXB → FRA, HKG → LAX, PVG → ORD, FRA → JFK, HKG → AMS all 100% on 1–3 shipments.

### Freshness and budget

| Target | Measured | How |
|---|---|---|
| Freshness ≤ 30 min | **2 s** for the live table; **~15 min** for departures per port | `seconds_behind` on `freight.live_events` (session 7); Dataflow system latency ~1 s, data freshness ~14 min (watermark waits for the 10-minute duplicate check) |
| Air events in Pub/Sub | **38–142 ms** from the webhook | `publish_time` minus `event_time` in `freight.air_events_raw` (session 6) |
| Budget $25 a month | **€38.05 spent** (16 Nov – 17 Dec, credits excluded); **~$310 a month** if run 24/7 | Billing report; [cost-estimate.md](cost-estimate.md) |

### Findings (December)

- **Three of four ocean lanes now miss 60%**, against one in October. DEHAM → USNYC is the worst at 33.3%.
- The carrier explains more than the lane: across all shippers, **ATL** was on time on only 11–14% of arrivals per day and **ORS** on 34–42%, while **HRZ** reached 88–100% (carrier reliability table, session 8). A model using lane and carrier predicted delays with 0.738 accuracy against 0.547 for lane only (session 9).
- Air lanes meet 90%, but on 1–2 shipments each the sample is too small to prove it.
- Caveat: December's data comes from the course's event generator, a little over two weeks of synthetic traffic, and the definition is stricter than October's.
- Freshness is met with a wide margin; the budget is missed by about 12 times (see the cost estimate and ADR 002).
