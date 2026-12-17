# Impact of the evolution brief

Launch customer: **SHP06 Coastline Fashion**

Starting point: the platform as built ([README](../../README.md)): Kafka on GKE for ocean events, App Engine → Pub/Sub for air events, a Dataflow streaming pipeline, a raw archive in Cloud Storage, BigQuery tables, Dataproc for batch rebuilds. My session 3 target design ([platform.md](../architecture/platform.md)) already removed GKE, Dataflow and Dataproc for cost; v2 builds on that.

## Requirement by requirement

| Requirement | What it touches in today's platform | Keep, change, add or remove | Priority |
|---|---|---|---|
| 1. From one shipper to 25 | BigQuery tables (have `shipper_id`, but no access control); raw archive `gs://cc-hamza-raw/events/` (one folder, all shippers mixed in each file); webhook (trusts the `shipper_id` in the payload); Kafka topic | **Change:** shared tables partitioned by day, clustered by `shipper_id`, with a row access policy per shipper. **Change:** raw archive laid out per shipper (`raw/shipper_id=SHP06/dt=…/`), written by one Pub/Sub Cloud Storage subscription per shipper with a `shipper_id` filter. **Change:** the webhook authenticates each sender and sets `shipper_id` itself. **Add:** onboarding = one entry in a Terraform list (`for_each` creates the subscription, policy and API key), through a pull request; about an hour. **Add:** a deletion runbook (see below) | **Now** |
| 2. Cost per shipper | Billing (only per project today); no labels | **Add:** labels on every resource and query (`shipper_id`, `shared`), billing export to BigQuery, a monthly cost-per-shipper query. **Remove:** the always-on parts that dominate the bill (GKE cluster fee €32.30 of €38.05 so far; ~$310 a month as built) | **Now** |
| 3. Staying up | GKE cluster in one zone (`europe-west3-a`), Kafka with it; Dataflow in one region | **Remove:** GKE and Kafka (zonal). **Keep:** Pub/Sub, App Engine, BigQuery, which are regional and survive a zone. **Change:** raw archive to a dual-region bucket (Frankfurt + Netherlands) with turbo replication (writes copied within 15 minutes), so losing a region loses well under 1 hour of data. **Add:** a runbook to rebuild BigQuery in the second region from the archive (about 4 hours) | **Now** for zones and the archive; **later** for a faster region recovery (a warm standby doubles the cost) |
| 4. A bigger team | Terraform state files in my Cloud Shell; CI that only checks format and validates; one alert to my email | **Add:** two projects, `freight-staging` and `freight-prod`. **Change:** Terraform state to a versioned Cloud Storage bucket (`backend "gcs"`). **Add:** `terraform plan` on every pull request and `apply` on merge, signing in with Workload Identity Federation (no keys in GitHub); branch protection on `main`. **Change:** alerts to an on-call group, each with a runbook link (the alert's `documentation` block already does this) | **Now** |
| 5. An API for shippers | Nothing today (the webhook only receives) | **Add:** a Cloud Run API behind API Gateway: one API key per shipper, a quota per key so one heavy user can't slow the others, reading small pre-computed serving tables (shipment status, carrier reliability) refreshed by scheduled queries, each query capped with `maximum_bytes_billed` | **Later** (phase 3): it depends on the isolation from requirement 1, and screens come first for most shippers |
| 6. A market benchmark | `carrier_reliability_*` tables (per carrier and day, all shippers mixed) | **Add:** a daily scheduled query: on-time share per lane and carrier across all shippers, **shown only when at least 3 different shippers and 20 shipments are on that lane and carrier**; served through a view without any shipper IDs | **Now**, in its simple form: it's what the investors pay for |
| SHP06: self-service dashboards, hourly, same budget | `live_status`, reliability tables; no spend data in BigQuery | **Add:** billing export to BigQuery for spend. **Add:** an hourly scheduled query that builds one small summary table (spend and on-time share per day, lane and carrier); Looker Studio dashboards read it through Coastline's row access policy, with 1-hour caching. **One refresh may cost at most 1 GB scanned (about $0.006)**: at 720 refreshes a month that caps it at about $4.50; on a summary table of a few MB it is a fraction of a cent | **Now** |
| SHP06: three years of history, same budget | Raw archive (no lifecycle rules); BigQuery tables (no partitioning or expiry) | **Change:** BigQuery event tables partitioned by day with a 3-year expiry (untouched partitions drop to long-term storage price after 90 days by themselves). **Add:** archive lifecycle: Standard for 30 days, then Nearline, then Archive storage after a year; deleted after 3 years. At about 8,000 events a day that's roughly 3 GB a year: cents a month | **Now** |

Priority: **now** (in the redesign), **later** (planned, with a reason it can wait), or **push back** (you'd tell the company no, and why).

**Push back, in part:** three years of **spend** can only start from the day the billing export is switched on; I can't produce Coastline's spend from before that. I'd tell the company so rather than promise it.

## Where the requirements pull against each other

- **Deletion within 30 days against the raw archive and three years of history.** The archive is my safety net and was never meant to change; Coastline wants three years of it; a departing shipper wants all of it gone. **Decision:** the archive is laid out by shipper, so deleting one shipper is one prefix (`gsutil rm -r …/shipper_id=SHPxx/`) plus `DELETE … WHERE shipper_id = 'SHPxx'` in BigQuery, both in a tested runbook, within 30 days. Three years of history applies only to shippers who stay. Benchmarks are recomputed without the departed shipper.
- **Hourly self-service dashboards against the budget.** 40 merchandisers clicking freely on raw events could cost more than the whole budget. **Decision:** dashboards read a pre-built hourly summary table, never raw events, and every refresh is capped at 1 GB scanned.
- **The benchmark against "no shipper may learn anything about another".** A lane with one shipper would show that shipper's carriers. **Decision:** a benchmark row is shown only with at least 3 shippers and 20 shipments behind it; otherwise it says "not enough data".
- **Staying up against cost.** A hot standby in a second region would double the platform. **Decision:** regional managed services for zone failures, a dual-region archive for data (under 1 hour lost), and a written 4-hour rebuild for losing a whole region, rather than a standby.

## Assumptions I made

- Events grow from about 2,000 a day today (measured in session 8) to about 8,000 a day across 25 shippers.
- Carriers and airlines can authenticate to the webhook (an API key per sender), so the platform, not the payload, decides `shipper_id`.
- "Delete within 30 days" also covers backups: BigQuery time travel (7 days) and Cloud Storage soft delete (7 days) both expire inside the 30 days.
- Coastline's freshness (30 minutes) and reliability targets stay as they are.
