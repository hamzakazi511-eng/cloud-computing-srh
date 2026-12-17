# Freight platform for Coastline Fashion (SHP06)

My fork of the course repo: a freight-event data platform on Google Cloud for **SHP06 Coastline Fashion**, a cost-focused fashion brand that ships mostly by sea and flies only fast-selling pieces.

**Targets:** freshness within **30 minutes** · on time on **60%** of every ocean lane and **90%** of every air lane · budget **$25 a month**.

## What the platform does
- Takes in **ocean events** from carriers (Kafka on GKE) and **air events** from airlines (an App Engine webhook into Pub/Sub).
- Keeps a **live ops view** in BigQuery (`freight.live_events`, `freight.live_status`), about 2 seconds behind real time in my test, and counts **departures per port** in 5-minute windows (Dataflow).
- Archives every raw message in Cloud Storage, and builds the executive table **carrier reliability per day**, both as a Spark batch job (Lambda) and by replaying the Kafka log (Kappa).
- Alerts the team when air events wait longer than 20 minutes, and tracks spend against a $25 budget.

## Architecture: what I built
```mermaid
flowchart LR
  subgraph gke["GKE cluster freight"]
    prod["Generators<br/>ocean-producer, partner-feed"] --> kafka["Kafka, 3 brokers<br/>topic ocean-events"]
  end
  hook["App Engine webhook<br/>POST /events, AIR only"] --> ps["Pub/Sub<br/>air-events"]
  ps --> raw["BigQuery<br/>air_events_raw"]
  kafka --> df["Dataflow freight-live"]
  ps --> df
  df --> live["BigQuery<br/>live_events, live_status"]
  df --> dep["BigQuery<br/>departures_by_port"]
  df --> gcs["Cloud Storage<br/>raw archive"]
  gcs --> spark["Dataproc Spark<br/>reliability.sql"] --> batch["BigQuery<br/>carrier_reliability_batch"]
  kafka -. replay .-> rep["Dataflow --replay"] --> stream["BigQuery<br/>carrier_reliability_stream"]
  ps -. backlog age .-> alert["Cloud Monitoring<br/>alert at 20 min"]
```

## Where I'd take it
The target design for Coastline Fashion is in [docs/architecture/platform.md](docs/architecture/platform.md): Pub/Sub for all events, BigQuery subscriptions and scheduled SQL, no GKE, no always-on Dataflow and no Dataproc. It meets the 30-minute target at a fraction of the cost. Why: [cost estimate](docs/cost-estimate.md) (about $310 a month as built, against a $25 budget) and the ADRs below.

## Decisions
- [ADR 001: a lean Lambda architecture](docs/adr/001-processing-pattern.md)
- [ADR 002: Pub/Sub over Kafka](docs/adr/002-messaging-kafka-or-pubsub.md)
- [ADR 003: BigQuery over a Databricks lakehouse](docs/adr/003-warehouse-bigquery-or-databricks.md)

Results and notes: [metrics](docs/metrics.md) · [cost estimate](docs/cost-estimate.md) · [Kafka](docs/kafka.md) · [Pub/Sub](docs/pubsub.md) · [Dataflow](docs/dataflow.md) · [Lambda vs Kappa](docs/lambda-vs-kappa.md) · [lakehouse](docs/week-3.md)

## Deploy from scratch
Region `europe-west3`. In each Terraform folder: `cp terraform.tfvars.example terraform.tfvars`, set `project_id`, then `terraform init && terraform apply`.

1. **Project and raw bucket:** `sessions/01-cloud-architecture-and-gcp-fundamentals/starter`: Terraform (the `<project-id>-raw` bucket).
1. **Dataset:** `sessions/02-storing-data-in-the-cloud/starter`: Terraform (the `freight` dataset), then `./load.sh` for the bookings and schedules.
2. **Cluster:** `sessions/04-docker-and-kubernetes-on-gke/starter`: Terraform (GKE cluster, Artifact Registry), then build and push the generator image from `event-generator/`.
3. **Kafka:** `sessions/05-kafka-on-gke/starter`: `./install-strimzi.sh`, then `kubectl apply` the Kafka cluster, topic and client manifests in `kafka/`.
4. **Air events:** `sessions/06-pub-sub-and-app-engine/starter`: once per project `gcloud app create --region=europe-west3`, then Terraform, then `gcloud app deploy` in `app/`.
5. **Speed layer:** `sessions/07-dataflow/starter`: Terraform, `kafka/open-kafka-to-vpc.sh`, then in a Python 3.12 venv with `pipeline/requirements.txt`: `pipeline/run-on-dataflow.sh`.
6. **Producers and batch:** `sessions/08-spark-on-dataproc/starter`: Terraform, `kubectl apply -f kafka/producers.yaml`; for a rebuild, create the Dataproc cluster with `gcloud dataproc clusters create` and run `./run-batch.sh`, or `./run-replay.sh` then `./build-stream-table.sh`.
7. **Monitoring:** `sessions/10-production-readiness-and-project-lab/starter`: Terraform (alert, dashboard, budget; needs `alert_email` and `billing_account`).

## Not in Terraform, and why
- **App Engine app** (`gcloud app create`): its region is permanent and the app can't be deleted, so it is a one-off step, not something Terraform should create and destroy.
- **Kafka on GKE** (Strimzi install script and `kubectl` manifests): versioned in this repo, but applied with `kubectl`, because Strimzi manages the brokers itself.
- **Dataproc cluster** (`gcloud dataproc clusters create`): created only for a batch run and deleted straight after, with `--max-idle 30m` as a safety net.
- **Dataflow jobs** (`run-on-dataflow.sh`, `run-replay.sh`): jobs are launched, not provisioned; their bucket, service account and tables are in Terraform.
- **Container images:** built with `docker build` and pushed to Artifact Registry.
- **Databricks** (session 9): a Free Edition workspace with a manually created volume and an uploaded notebook ([docs/freight-lakehouse.ipynb](docs/freight-lakehouse.ipynb)); an experiment, not part of the production platform.

## Switch it off
1. Drain any Dataflow job: `gcloud dataflow jobs drain $(gcloud dataflow jobs list --region europe-west3 --status=active --format="value(id)") --region europe-west3`.
2. Delete any Dataproc cluster: `gcloud dataproc clusters delete freight-spark --region europe-west3 --quiet`.
3. Scale GKE to zero: `terraform apply -var node_count=0` in `sessions/04-docker-and-kubernetes-on-gke/starter`. Kafka's disks keep the log (about €3 a month).
4. App Engine, Pub/Sub, BigQuery and Cloud Storage scale to zero by themselves and cost cents at this volume.

**Still billing after that:** the GKE cluster fee, about €2.30 a day even at zero nodes. To stop it completely, `terraform destroy` in `sessions/04-docker-and-kubernetes-on-gke/starter`, which also deletes Kafka and its log.

---

# Cloud Computing and Data Architectures — SRH Hamburg, Winter 2026

Over five weeks you build a freight-analytics data platform on Google Cloud, layer by layer, then redesign it and defend it at an architecture board.

Sessions run 16:30–19:00 in seminar room 1.4.

## Start here
1. Read the [course overview](COURSE_OVERVIEW.md)
2. [Set up Google Cloud](setup/gcp.md)
3. [Set up Databricks Free Edition](setup/databricks.md)
4. Fork this repo in session 3: your fork holds your own project, and it's what you hand in.

## Schedule
| # | Date | Session |
|---|---|---|
| 01 | 2026-11-16 | [Cloud architecture and GCP fundamentals](sessions/01-cloud-architecture-and-gcp-fundamentals) |
| 02 | 2026-11-18 | [Storing data in the cloud](sessions/02-storing-data-in-the-cloud) |
| 03 | 2026-11-20 | [Batch, streams and architecture patterns](sessions/03-batch-streams-and-architecture-patterns) |
| 04 | 2026-11-23 | [Docker and Kubernetes on GKE](sessions/04-docker-and-kubernetes-on-gke) |
| 05 | 2026-11-25 | [Kafka on GKE](sessions/05-kafka-on-gke) |
| 06 | 2026-11-30 | [Pub/Sub and App Engine](sessions/06-pub-sub-and-app-engine) |
| 07 | 2026-12-02 | [Dataflow](sessions/07-dataflow) |
| 08 | 2026-12-03 | [Spark on Dataproc](sessions/08-spark-on-dataproc) |
| 09 | 2026-12-04 | [Databricks](sessions/09-databricks) |
| 10 | 2026-12-09 | [Production readiness and project lab](sessions/10-production-readiness-and-project-lab) |
| 11 | 2026-12-10 | [Evolution brief](sessions/11-evolution-brief) |
| 12 | 2026-12-11 | [Redesign lab](sessions/12-redesign-lab) |
| 13 | 2026-12-14 | [AI foundations and project lab](sessions/13-ai-foundations-and-project-lab) |
| 14 | 2026-12-16 | [Architecture board: shippers 1-3](sessions/14-architecture-board-shippers-1-3) |
| 15 | 2026-12-18 | [Architecture board: shippers 4-7](sessions/15-architecture-board-shippers-4-7) |

## Repo layout
- `setup/` — account setup guides
- `sessions/` — one folder per session: slides, workshop, starter code, notes
- `project/` — brief, report template, marking criteria
- `architecture/` — reference architecture
- `event-generator/` — the shipment event generator used from session 2

## How we hear that the platform has stopped being fresh

A Cloud Monitoring alert (`sessions/10-production-readiness-and-project-lab/starter`, Terraform) watches `oldest_unacked_message_age` on the `air-events-dataflow` subscription. If the oldest unread air event is older than **20 minutes**, below Coastline Fashion's 30-minute freshness target, it opens an incident and emails the team, with a note on what to check first. The "Freight platform" dashboard shows the backlog, its age against the threshold, and the Dataflow job's system lag. A Billing budget of $25 a month emails at 50%, 90% and when the forecast goes over.
