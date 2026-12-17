# Cost estimate

Launch customer: **SHP06 Coastline Fashion** (budget **$60 per month**)

## What you've spent so far

From **Billing → Reports**: project `cc-hamza`, 16 November – 17 December 2026, grouped by **Service**, **Credits** unticked. The report shows charges from 2 December; the free-trial credits covered all of it (€266.93 of €269.43 left).

| Service | Spent so far | What it was |
|---|---|---|
| Compute Engine | €2.16 | The GKE node (`e2-standard-4`) and the Dataproc VM, only while a workshop ran |
| Kubernetes Engine | €32.30 | The cluster fee for `freight` (about €2.30 a day), charged even at zero nodes |
| Dataflow | €0.26 | The streaming job (session 7) and the replay (session 8), drained after each run |
| Dataproc | included above | The single-node Spark cluster, about 10 minutes (session 8) |
| BigQuery | €0.00 | Tables and queries, inside the free tier |
| Cloud Storage | €0.00 | The raw archive and staging buckets, a few MB |
| Pub/Sub | €0.00 | Air events and subscriptions, inside the free tier |
| App Engine | €0.00 | The webhook, scales to zero, inside the free tier |
| Networking | €3.27 | Traffic to and from the cluster and Dataflow workers |
| Cloud Monitoring | €0.06 | The alert and dashboard |
| **Total** | **€38.05** | 85% of it is the GKE cluster fee |

## What it would cost for a month in production

Everything running every hour of a 30-day month (730 hours), at Frankfurt list prices (rough estimates):

| Part of your platform | What runs | Per month |
|---|---|---|
| Kafka on GKE: cluster fee | the `freight` cluster, 730 h | ~€70 |
| Kafka on GKE: node | 1 × `e2-standard-4`, 730 h, plus 3 × 10 GB Kafka disks | ~€120 |
| Speed layer | Dataflow streaming job, 1 × `e2-standard-2` worker, 730 h | ~€90 |
| Networking | traffic between Kafka, Dataflow and the APIs | ~€10 |
| Pub/Sub, App Engine, BigQuery, Cloud Storage, Monitoring | small volumes, mostly free tier | ~€2 |
| Daily batch (Lambda) | Dataproc cluster, about 10 minutes a day | ~€2 |
| **Total** | | **~€295 (about $310)** |

## Against the budget

- **Over, by roughly 5 times:** about $310 a month against the $60 budget (12 times the old $25). The Billing budget already forecasts "100% of budget expected to be reached".
- **The most expensive part is Kafka on GKE** (cluster fee plus node, about €190), then the always-on Dataflow worker (about €90). Both run around the clock whether or not events arrive, and Coastline Fashion sends only a few thousand events a day.
- **What I'd change first:** move ocean events from Kafka to Pub/Sub, like air events already are, and delete the GKE cluster. Replace the always-on Dataflow job with a BigQuery subscription (events land in BigQuery within seconds) plus scheduled SQL every 15 minutes for deduplication and the departures counts. That removes about €280 a month and should bring the platform to roughly €5–15 a month, inside the $60.
- **What Coastline Fashion would lose:** Kafka's 30-day replayable log (Pub/Sub keeps 7 days, so longer replays come from the raw archive in Cloud Storage), and second-by-second windows (the views refresh every 15 minutes, still well inside the 30-minute freshness target).

## Cost at 25 shippers (v2)

The design in [architecture/v2.md](architecture/v2.md): no GKE, no always-on Dataflow, no Dataproc. Assumptions: about 8,000 events a day across 25 shippers (4× today's ~2,000), about 1 KB per event, so roughly 3 GB a year; rough list prices, and Google's monthly free tiers (1 TB of BigQuery queries, 10 GB of Pub/Sub, 2 million Cloud Run requests) count for the whole billing account.

| Part | Shared or per shipper | Per month, all 25 | Per shipper |
|---|---|---|---|
| Webhook (App Engine, one instance kept warm for 99.5%) | Shared | ~$10 | $0.40 |
| Pub/Sub topic + BigQuery subscription | Shared | ~$1 | $0.04 |
| Scheduled queries (silver every 15 min, summaries hourly, benchmark daily) | Shared | ~$1 (mostly inside the free tier) | $0.04 |
| Dual-region raw archive with turbo replication, lifecycle to Archive | Shared bucket | ~$1 | $0.04 |
| Monitoring, logging, alerts | Shared | ~$3 | $0.12 |
| Staging project (same serverless design, synthetic data) | Shared | ~$5 | $0.20 |
| Terraform state bucket, CI (GitHub Actions) | Shared | ~$0 | $0 |
| Shipper API: API Gateway + Cloud Run (later) | Shared | ~$5 | $0.20 |
| BigQuery storage, 3 years, partitioned (long-term price after 90 days) | Per shipper | ~$1.25 | $0.05 |
| Cloud Storage subscription + archive files | Per shipper | ~$1.25 | $0.05 |
| Dashboard refreshes (hourly summary, capped at 1 GB per refresh) | Per shipper | ~$12.50 | ~$0.50 (cap $4.50) |
| API queries on serving tables (capped) | Per shipper | ~$12.50 | ~$0.50 |
| **Total** | | **~$53** | **~$2.10** |

- **Against the new budgets:** Coastline's budget is now $60 a month and the average per shipper $30, so $750 for all 25. v2 costs about $2.10 per shipper and about $53 for all 25. Coastline itself costs at most about $6, even with its dashboards at the 1 GB cap on every refresh. It already fitted the old $25 budget. With the extra room I would add a warm standby in a second region (rough estimate ~$50 a month), because recovering a lost region within an hour is the target the design only just meets.
- **The 26th shipper** adds only its per-shipper parts: about **$1.10 a month** (up to about $5 at the dashboard cap), plus about an hour of engineering to add it to the Terraform list and review the pull request.
- **Compared with today:** the platform as built costs about $310 a month for one shipper; v2 costs about $53 for 25. The saving is almost entirely GKE (cluster fee and node) and the always-on Dataflow worker.
- **Risk:** the numbers lean on the free tiers. Without them, queries would add roughly $6 per TB scanned; at our volume that is still a few dollars a month.
