# Project report: a freight platform for Coastline Fashion (SHP06)

Hamza Kazi · Cloud Computing and Data Architectures, SRH Hamburg, Winter 2026 · repo: this fork ([README](../README.md))

## 1. Architecture and why

My launch customer is **SHP06 Coastline Fashion**, a cost-focused fashion brand that ships most stock by sea and flies only fast-selling pieces. Its targets: the ops view at most **30 minutes** behind reality, **60%** on time on every ocean lane and **90%** on every air lane, and a budget of **$25 a month**.

What I built, end to end ([diagram in the README](../README.md#architecture-what-i-built)):

- **Where events arrive.** Ocean events from carriers go into **Kafka** on GKE (3 brokers via Strimzi, topic `ocean-events`, 30-day retention). Air events from airlines arrive at an **App Engine webhook** (`POST /events`, rejects anything that isn't `mode = AIR`), which publishes them to **Pub/Sub** with the shipment ID as ordering key.
- **Where they are processed.** One **Dataflow** streaming pipeline reads both sources, archives every raw message to **Cloud Storage**, parses and deduplicates the events on `event_id`, writes them to BigQuery and counts departures per port in 5-minute event-time windows. A **BigQuery subscription** also writes every air event straight to `air_events_raw`.
- **Where they are stored.** BigQuery dataset `freight`: `live_events` and the view `live_status` (latest event per shipment), `departures_by_port`, and the executive table **carrier reliability per day**, built both by a **Spark job on Dataproc** over the archive (Lambda) and by **replaying the Kafka log** through the same pipeline (Kappa).
- **Where the customer sees them.** The ops team queries `live_status` (for example, shipments whose latest event is a delay); the executives get carrier reliability per day. A Cloud Monitoring **alert** fires when air events wait more than 20 minutes, and a **budget** watches spend.

Why this shape: Coastline Fashion has two very different consumers. The ops team needs to see a slipping shipment within 30 minutes, which is a speed-layer job; the executives look at carrier reliability once a day, which is a batch job over the archive. That is why I chose a Lambda shape ([ADR 001](adr/001-processing-pattern.md)). The parts themselves (Kafka, Dataflow, Dataproc) are the course's reference platform; my measurements show that for this customer they are far bigger than needed, and my target design ([docs/architecture/platform.md](architecture/platform.md)) replaces them with Pub/Sub, BigQuery subscriptions and scheduled SQL.

## 2. Service choices and trade-offs

**Messaging: Pub/Sub over Kafka** ([ADR 002](adr/002-messaging-kafka-or-pubsub.md)). I built both. Kafka gave me a long replayable log and survived a broker being deleted without the producer failing (session 5), and the session 8 replay re-read all 14,488 messages in under 2 minutes. But it needs a GKE cluster that bills around the clock: the cluster fee alone was €32.30 of my €38.05 spend, and a month of Kafka would cost about €190, around eight times the whole budget. Pub/Sub delivered air events in 38–142 ms, keeps per-shipment order with ordering keys, and costs nothing at our volume. I rejected Kafka for this customer; the price is a shorter replay window (7 days of subscription retention, plus the raw archive), and that every consumer must deduplicate, because Pub/Sub delivers at least once (406 messages carried 386 distinct events in session 6).

**Processing: lean Lambda over Kappa** ([ADR 001](adr/001-processing-pattern.md), [comparison](lambda-vs-kappa.md)). I built the reliability table both ways with the same `reliability.sql`. The batch path took about 8 minutes (4 to create the cluster, 3.6 for the job) and a few cents, with nothing running in between. The Kappa replay took about 6 minutes plus a 13-minute drain, but only works if Kafka and its log stay up all month. For a table the executives read once a day, I chose batch; the trade-off is two code paths, which I limit by sharing one SQL file and one schema normalisation.

**Warehouse: BigQuery over a Databricks lakehouse** ([ADR 003](adr/003-warehouse-bigquery-or-databricks.md)). Databricks gave me the best version of the table (bronze → silver → gold), Delta time travel (a `RESTORE` brought back all 14,725 silver rows after a deliberate overwrite) and an MLflow model. I still chose BigQuery: the data is a few thousand events a day, the queries are simple SQL, and a second platform with a second copy of the data does not fit $25 a month. I kept the lesson instead: a silver layer that normalises schemas and deduplicates, built in BigQuery.

## 3. What I tried, what failed, what I changed

**Broken carrier messages stopped the pipeline.** Running my session 7 pipeline on a sample file, it crashed on the first message with `JSONDecodeError: Expecting ',' delimiter`: a carrier line cut off in transit. In a streaming job that one message would have been retried forever and blocked everything behind it. I changed `parse_event` to return `None` for anything unusable (invalid JSON, not an object, missing required fields, unknown event type) and to keep going, and checked it with the 13 unit tests, which CI now runs on every push. Of 403 lines in the sample, 383 good events reached `live_events`, while the raw archive still kept all 403, so nothing was lost for later reprocessing.

**A new carrier feed changed the schema, and both tables got it wrong.** In session 8 a second producer, `partner-feed`, sent `carrier_code` and `occurred_at` instead of `carrier` and `event_time`. Comparing my two reliability tables, the batch table had 1,803 arrivals and the stream table 1,666; the difference, exactly 137, was one row with carrier and date `NULL` in the batch table. I traced it back with a query on the raw events: Spark read the archive schema-on-read and filled the missing fields with `NULL`, while my streaming `parse_event` dropped the events because a required field was missing. Neither table was correct. In session 9 I fixed it at the right layer: silver maps `COALESCE(carrier, carrier_code)` and `COALESCE(event_time, occurred_at)` before checking required fields, then deduplicates on `event_id`. The gold table matched the other two on every earlier day, had no NULL row, and counted the partner's arrivals under their real carriers (ATL 47 → 64, BLC 59 → 90 on 13 December).

**A cost I didn't expect.** I switched every cluster and job off after each workshop, so I expected a small bill. The Billing report (credits excluded) showed €38.05, and **€32.30 of it was Kubernetes Engine**, about €2.30 every day, including days when the cluster had zero nodes. Scaling to zero stops the node, but not GKE's cluster fee. A Billing budget I set to $25 confirmed it: "100% of budget expected to be reached". I wrote the full picture into a [cost estimate](cost-estimate.md) (about $310 a month as built) and changed my design ([ADR 002](adr/002-messaging-kafka-or-pubsub.md)): move ocean events to Pub/Sub and remove the GKE cluster, the single biggest saving.

## 4. Meeting the targets: freshness, reliability, budget

Details in [metrics.md](metrics.md) and [cost-estimate.md](cost-estimate.md).

| Target | Measured | How I measured it | Met? |
|---|---|---|---|
| Freshness ≤ 30 min (ops view) | **2 s** behind real time | `seconds_behind` on `freight.live_events` while the pipeline ran (session 7); Dataflow system latency ~1 s | ✅ wide margin |
| Freshness, departures per port | **~15 min** | Dataflow data freshness ~14 min: the watermark waits for the 10-minute duplicate check | ✅ |
| Hear before freshness breaks | alert at **20 min** | Cloud Monitoring on the oldest unacked air event; fired as expected in a 3-minute drill | ✅ |
| 60% on time, every ocean lane | CNSHA → ITGOA **63.6%**; GBFXT → CNSHA **55.9%**; SGSIN → BEANR **53.8%**; DEHAM → USNYC **33.3%** | SHP06 shipments in `live_events` that never reported a delay (December) | ❌ 3 of 4 lanes |
| 90% on time, every air lane | SIN → LHR, ICN → FRA, PVG → FRA **100%** | same query, 1–2 shipments per lane | ✅ but tiny sample |
| Budget $25 a month | **€38.05** spent so far; **~$310 a month** if run 24/7 | Billing report, credits excluded; [cost estimate](cost-estimate.md) | ❌ about 12× over |

**Reliability.** The ocean lanes miss their target, and the platform cannot fix that itself: it can show who causes it. Across all shippers, ATL was on time on only 11–14% of arrivals per day and HRZ on 88–100%, and a model that knows the carrier predicted delays with 0.738 accuracy against 0.547 for the lane alone. My recommendation to Coastline Fashion is to move volume on its failing lanes away from ATL and ORS, and I would add the per-lane alert from my target design so the ops team hears when a lane drops below 60%.

**Budget.** The platform as built misses the budget by about 12 times, almost all of it in components that run around the clock (Kafka on GKE about €190 a month, the Dataflow worker about €90) for a customer that sends a few thousand events a day. The redesign in my cost estimate (Pub/Sub for all events, BigQuery subscriptions and scheduled SQL every 15 minutes) should bring it to roughly €5–15 a month, still well inside the 30-minute freshness target.

## 5. The redesign

*To be written after the evolution brief.*
