# ADR 004: One shared set of tables with a row access policy per shipper

## Status
Accepted

Date: 2026-12-17

## Context
The evolution brief takes the platform from one shipper to 25. Each shipper may see only its own data, a shipper that leaves must have all of its data deleted within 30 days (raw archive included), onboarding must be routine, and the average cost per shipper may be at most half of Coastline Fashion's budget: **$12.50 a month**, about $312 for all 25.

Today every table mixes all shippers: `live_events` has a `shipper_id` column (session 7), but nothing stops a query from reading another shipper's rows, and the raw archive (`gs://cc-hamza-raw/events/`) writes every shipper into the same small files, so one shipper's data can't be deleted without rewriting everything.

The data is small: about 2,000 events a day today, about 8,000 a day expected across 25 shippers.

## Options considered
1. **Shared tables, row access policies:** one set of tables partitioned by day and clustered by `shipper_id`; a BigQuery row access policy per shipper; the raw archive laid out by prefix per shipper. One pipeline and one set of scheduled queries for everyone.
2. **One BigQuery dataset per shipper:** strong, simple isolation through dataset permissions, but 25 copies of every table, view and scheduled query to create, migrate and pay for, and the benchmark has to read across 25 datasets.
3. **One Google Cloud project per shipper:** the strongest isolation and per-shipper billing for free, but 25 copies of the whole platform, each with its own fixed costs; that alone breaks $12.50 per shipper.

## Decision
We chose **option 1**, because it keeps one platform for 25 shippers at almost the cost of one, while still enforcing isolation in the database rather than in application code:
- Every query, dashboard and API call runs as a shipper's identity, and BigQuery's row access policy filters rows before anything is returned: a missing `WHERE shipper_id` can't leak data.
- Clustering by `shipper_id` makes each shipper's queries scan only its own blocks, so cost is attributable per shipper (with query labels).
- Deleting a shipper is one archive prefix plus one `DELETE … WHERE shipper_id = …` per table, in a tested runbook.
- Onboarding is one entry in a Terraform list: `for_each` creates the shipper's Cloud Storage subscription, row access policy, API key and dashboard group.

## Consequences
- **Cost:** one set of tables, scheduled queries and subscriptions for all shippers; policies and subscriptions cost nothing in themselves. Storage and queries grow with each shipper, but stay at cents per shipper at our volume (see the [cost at 25 shippers](../cost-estimate.md)).
- **Freshness:** unchanged; the BigQuery subscription lands events in seconds, and silver refreshes every 15 minutes, inside Coastline's 30 minutes.
- **Complexity:** row access policies must be right for every table and every new table; I would add a CI test that queries each table as a test shipper and fails if it sees any other shipper's row.
- **What gets harder:** a shipper that demands physical separation or its own encryption key needs option 2 or 3 just for itself, and a mistake in one policy could expose data to the wrong shipper, which is why the CI test matters. Deleting one shipper means DML on shared tables instead of dropping a dataset.
