# Cost estimate

Launch customer: **SHP06 Coastline Fashion** (budget **$25 per month**, about €24)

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

- **Over, by roughly 12 times:** about $310 a month against a $25 budget. The Billing budget already forecasts "100% of budget expected to be reached".
- **The most expensive part is Kafka on GKE** (cluster fee plus node, about €190), then the always-on Dataflow worker (about €90). Both run around the clock whether or not events arrive, and Coastline Fashion sends only a few thousand events a day.
- **What I'd change first:** move ocean events from Kafka to Pub/Sub, like air events already are, and delete the GKE cluster. Replace the always-on Dataflow job with a BigQuery subscription (events land in BigQuery within seconds) plus scheduled SQL every 15 minutes for deduplication and the departures counts. That removes about €280 a month and should bring the platform to roughly €5–15 a month, inside the $25.
- **What Coastline Fashion would lose:** Kafka's 30-day replayable log (Pub/Sub keeps 7 days, so longer replays come from the raw archive in Cloud Storage), and second-by-second windows (the views refresh every 15 minutes, still well inside the 30-minute freshness target).
