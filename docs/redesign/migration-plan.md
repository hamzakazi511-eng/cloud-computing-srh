# Migration plan

From today's platform ([README](../../README.md)) to v2 ([architecture/v2.md](../architecture/v2.md)), without losing data. The rule for every phase: the old path keeps running until the new one has been checked against it, and the raw archive means almost anything can be rebuilt.

## Phases

| Phase | What changes | What keeps running meanwhile | How you know it worked | How you'd undo it |
|---|---|---|---|---|
| 1. Foundations | Terraform state moves to a versioned GCS bucket; `freight-staging` and `freight-prod` projects; CI runs `plan` on pull requests and `apply` on merge (Workload Identity Federation); branch protection | Everything: no data path changes | `terraform plan` shows no changes in prod after the state move; a test pull request plans and applies to staging | Restore the old state file (the bucket keeps every version); revert the pull request |
| 2. New ingestion, side by side | Producers and the webhook publish to the new Pub/Sub topic `events` as well as to Kafka (dual write); BigQuery subscription into `raw_events`; one Cloud Storage subscription per shipper into the new archive layout | Kafka, Dataflow and the current BigQuery tables, unchanged | For each day, shipper and event type: distinct `event_id` counts in `raw_events` equal those in `live_events` | Stop the dual write and delete the new subscriptions; the old path never stopped |
| 3. Backfill history | A one-off job rewrites the old raw archive (`gs://cc-hamza-raw/events/`, all shippers mixed) into `raw/shipper_id=X/dt=Y/`, and loads it into `raw_events` | Both paths; the old archive becomes read-only, not deleted | Per shipper and day, distinct `event_id` counts in the old archive equal those in the new layout and in `raw_events` | Delete the new prefixes and partitions and run the job again; the old archive is untouched |
| 4. New processing and serving | Scheduled queries build silver (normalise and deduplicate, the session 9 lesson), serving tables and the benchmark; row access policies; Coastline's hourly dashboards first | Dataflow still feeds the old tables | The v2 reliability table matches the session 9 gold table for every carrier and day; `seconds_behind` on silver stays under 30 minutes; a test shipper sees none of Coastline's rows | Point the dashboards back at the old tables; the old tables are still fed |
| 5. Cut over | Producers stop writing to Kafka; drain the Dataflow job; GKE scaled to zero, Kafka's disks kept | The v2 path carries everything | One week of v2 counts and freshness inside target; the alert fires on a drill; no shipper complaints | Within 14 days: scale GKE up, restart Dataflow (its consumer group resumes from its offset) and replay the gap from Pub/Sub (7 days of retention) |
| 6. Clean up and grow | After 14 quiet days: `terraform destroy` GKE and Kafka, delete the Dataflow and Dataproc resources, delete the old mixed archive; onboard shippers 2 to 25 through the Terraform list; the API comes later | v2 | The bill drops by the GKE fee (about €2.30 a day) and the Dataflow worker; onboarding a test shipper takes under an hour | Not undoable for GKE: that's why phase 5 waits 14 days first |

## The data

- **What moves, and how:** new events flow into v2 from phase 2 on (dual write). History moves in phase 3, rebuilt from the raw archive into the per-shipper layout and `raw_events`. BigQuery tables are rebuilt from `raw_events` rather than copied, so they come out clean and deduplicated.
- **How you check nothing was lost:** distinct `event_id` counts per shipper, day and event type, compared old against new at every phase; and the reliability table compared carrier by carrier, as I did in sessions 8 and 9 (where exactly this comparison found the 137 missing partner-feed arrivals).
- **What you delete, and when:** Kafka, GKE and the old mixed archive only in phase 6, after 14 days on v2. A shipper that leaves during the migration is deleted from both layouts; that's why the archive is rewritten per shipper early (phase 3), so its data is findable by prefix.

## Cost while you migrate

Running old and new side by side costs both at once. The old platform running around the clock is about €10 a day (GKE about €6.50 with node and fee, Dataflow about €3, see the [cost estimate](../cost-estimate.md)); v2 adds about $2 a day. Phases 2 to 5 take about 3 weeks of dual running, so about **€230 extra**, once. To keep that down, I'd run the old path fully only during the comparisons and keep GKE scaled to zero otherwise (then about €2.30 a day for the cluster fee).
