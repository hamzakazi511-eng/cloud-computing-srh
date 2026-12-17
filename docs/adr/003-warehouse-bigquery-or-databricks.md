# ADR 003: BigQuery as the warehouse, not a Databricks lakehouse

## Status
Accepted

Date: 2026-12-17

## Context
Launch customer **SHP06 Coastline Fashion**: cost-focused, **$25 a month**, freshness **30 minutes**, reliability targets of 60% on time per ocean lane and 90% per air lane.

In session 9 I rebuilt the carrier reliability table in Databricks Free Edition as bronze → silver → gold Delta tables. It was the only one of my three versions that was complete: silver mapped the partner feed's `carrier_code` and `occurred_at` onto `carrier` and `event_time`, so its 137 arrivals were counted under their real carriers instead of a NULL row (Spark batch) or being dropped (streaming replay). Delta time travel restored silver after a deliberate overwrite (`RESTORE … VERSION AS OF 0`, 14,725 rows back), and a first MLflow model predicted delays at 0.738 accuracy using lane and carrier.

## Options considered
1. **BigQuery only:** serverless, pay per query, already used by every path (BigQuery subscription, Dataflow, Spark, replay).
2. **Databricks lakehouse:** Delta tables, time travel, MLflow, notebooks; a second platform and a second copy of the data.
3. **Both:** BigQuery for serving, Delta tables on our own Cloud Storage for ML and history.

## Decision
BigQuery is the warehouse. The data is small (thousands of events a day), the queries are simple SQL, and BigQuery costs cents at this volume with nothing running in between. A lakehouse would add a platform, a copy of the data and operational work that the $25 budget cannot carry.

The lessons from Databricks are adopted in BigQuery itself: a silver layer (a view or a scheduled query) that normalises schemas (`COALESCE(carrier, carrier_code)`, `COALESCE(event_time, occurred_at)`) and deduplicates on `event_id`, and a gold reliability table built from it.

## Consequences
- No Delta time travel; BigQuery's own time travel (7 days) and the raw archive in Cloud Storage cover recovery.
- ML is out of scope for now. If Coastline Fashion later wants delay predictions for carrier choice (the lane + carrier model was 21 points above the always-on-time baseline), option 3 becomes worth revisiting.
