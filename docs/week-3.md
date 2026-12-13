# Week 3: one table, three platforms

## Lambda and Kappa: both work
- **Lambda (batch):** the session 7 Dataflow pipeline archives every raw message to Cloud Storage; a Spark job on Dataproc reads the archive, runs `reliability.sql` and writes `freight.carrier_reliability_batch` to BigQuery. A rebuild took about 8 minutes (4 to create the cluster, 3.6 for the job) and a few cents.
- **Kappa (replay):** Kafka on GKE keeps the log; the same streaming pipeline, launched with `--replay` and a new consumer group, re-reads all 14,488 messages into `freight.replay_events`, and BigQuery runs the same `reliability.sql`. The replay took about 6 minutes, plus a 13-minute drain, and needs Kafka kept running.

Both produced the carrier reliability table from the same events with the same SQL.

## What the comparison showed, and what gold adds
- Batch and stream agreed for every carrier and day except for 137 arrivals from the new `partner-feed` (generator v3), which sends `carrier_code` and `occurred_at` instead of `carrier` and `event_time`. Spark turned them into one NULL row; the stream's `parse_event` dropped them.
- In Databricks, silver rescues those fields with `COALESCE(carrier, carrier_code)` and `COALESCE(event_time, occurred_at)`, then deduplicates on `event_id` (14,788 bronze rows → 14,725 events). Gold matches the other two tables on 4 and 10 December, has no NULL row, and on 13 December counts the partner's arrivals under their real carriers (for example ATL 47 → 64, BLC 59 → 90). Gold is the only complete table, so it is the one to show an executive.
- Delta adds time travel: after overwriting silver with one carrier's events by mistake, `RESTORE TABLE silver_events TO VERSION AS OF 0` brought back all 14,725 rows.
- A first model: predicting a delay from the lane only scored 0.547 (baseline "always on time": 0.531); adding the carrier raised it to 0.738 (balanced 0.740). That helps a shipper choosing a carrier at booking time, less an ops team watching shipments already at sea.

## Does a lakehouse fit Coastline Fashion?
Not as the main platform for now. Coastline Fashion's focus is cost, with a $25-a-month budget, and BigQuery already covers its needs serverlessly: pay per query, no cluster, and the same SQL as the other paths. A lakehouse would add a second platform, a copy of the data and more to operate. It would fit later if machine learning becomes central (for example carrier delay predictions offered to shippers), or if we need open table formats, time travel and data versioning across many teams. In that case Delta tables on our own Cloud Storage, next to BigQuery, would be the path, rather than moving everything.
