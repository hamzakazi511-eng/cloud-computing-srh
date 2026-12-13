# Session 8: one table, two ways

Table: **carrier reliability per day**: of the ocean shipments that arrived, how many reported a delay. Both paths ran the same `reliability.sql` over the same events (14,488 Kafka messages, all archived before the comparison).

| | Lambda: batch job (Spark on Dataproc) | Kappa: replay (Kafka → Dataflow → BigQuery) |
| --- | --- | --- |
| How long to rebuild the table? | ~8 min: ~4 min to create the cluster + 3 min 38 s for the job | ~6 min to replay the log (launch ~3 min, worker start, reading <2 min) + ~13 min to drain + 9 s query |
| What does it cost to run? | A few cents: one `e2-standard-4` cluster for ~10 min (738 vCPU-seconds), deleted after the run | A Dataflow worker for ~20 min, plus Kafka (a GKE node) kept running so the log can be replayed: the replay itself is cheap, keeping the log available is not |
| How much code to maintain? | Two code paths: the Spark job and launch scripts, plus the streaming pipeline we already run for the live tables | One code path: the streaming pipeline, reused with `--replay`, plus the shared SQL |
| Do the tables match? | No: 1,803 arrivals, 137 of them with carrier and date NULL | 1,666 arrivals; every carrier and day matches the batch table exactly |

## Why the tables differ
1,803 − 137 = 1,666: the only difference is 137 arrivals from the new `partner-feed` producer (generator v3). It sends `carrier_code` instead of `carrier` and `occurred_at` instead of `event_time`.
- Spark reads the archive schema-on-read, finds neither field and fills them with NULL, so the partner's arrivals land in one meaningless NULL row.
- The streaming pipeline's `parse_event` requires `carrier` and `event_time`, so it drops those events, and they silently disappear.

The query was identical, so the difference comes from the path the data took. Neither table is correct: the fix is to normalise the schema at ingestion (map `carrier_code` → `carrier`, `occurred_at` → `event_time`) and rebuild. The raw archive still holds the original messages, so a rebuild is possible either way. Reading the archive file by file with `gcloud storage cat` was very slow because of its many small files, which is why a parallel Spark job is the right tool for it.

## My choice for Coastline Fashion: Lambda for this table
Coastline Fashion's focus is cost, with a $25-a-month budget, and this is a daily executive table, not a live one. A Spark job over the archive once a day costs a few cents and needs nothing running in between, while Kappa needs Kafka and its log kept available all the time to be able to replay at all. The archive in Cloud Storage is the cheapest place to keep history. Kappa's advantage, one code path, is real, so the batch job must reuse the same `reliability.sql` and the same schema normalisation as the stream, to keep the two paths from drifting apart, as they did today.
