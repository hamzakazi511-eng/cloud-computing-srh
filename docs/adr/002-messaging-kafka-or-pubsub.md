# ADR 002: Pub/Sub for air events, and moving ocean events off Kafka

## Status
Accepted for air events. Proposed for ocean events.

Date: 2026-12-17

## Context
Launch customer **SHP06 Coastline Fashion**: freshness within **30 minutes**, budget **$25 a month**, ocean-heavy with a few air shipments. Volumes are small: in session 8 the Kafka log held 14,488 ocean events after a week, and session 6 sent a few hundred air events.

I built both options:
- **Kafka on GKE** (sessions 4, 5, 7, 8) for ocean events: 3 brokers via Strimzi, 30-day retention, consumer groups. It survived losing a broker without the producer failing, and the session 8 replay re-read the whole log in under 2 minutes.
- **Pub/Sub** (session 6) for air events: an App Engine webhook publishes with the shipment ID as ordering key; a BigQuery subscription writes every message to `freight.air_events_raw`. Each event took 38–142 ms from the webhook to Pub/Sub.

## Options considered
1. **Kafka on GKE for everything:** full control, a long replayable log, but a cluster that runs around the clock.
2. **Pub/Sub for everything:** serverless, pay per message, scales to zero; replay only from subscription retention (7 days, set up in advance) or from the raw archive.
3. **Both** (what I run today): Kafka for ocean, Pub/Sub for air.

## Decision
Pub/Sub for air events, and Pub/Sub for ocean events as well once migrated. Kafka is not worth it for this customer:
- **Cost:** the GKE cluster fee alone was €32.30 of my €38.05 spend so far, charged even at zero nodes. Kafka running for a whole month would cost about €190 (cluster fee plus node), around 8 times the whole $25 budget. Pub/Sub at our volume is inside the free tier.
- **Freshness:** Pub/Sub delivers in milliseconds, far inside 30 minutes.
- **Ordering:** ordering keys on the shipment ID keep each shipment's events in order, the same guarantee Kafka gives per partition.
- **Replay:** 7 days of subscription retention plus the raw archive in Cloud Storage covers reprocessing; Kafka's 30-day log is a nice-to-have, not a requirement.

## Consequences
- I lose Kafka's long log and consumer-group offsets; replays beyond 7 days come from the Cloud Storage archive (as in the session 8 batch path).
- Pub/Sub is at-least-once and does not deduplicate: in session 6, 406 messages carried only 386 distinct events. Every consumer must deduplicate on `event_id`.
- The ocean producers must switch from Kafka to Pub/Sub, and the Dataflow pipeline's Kafka source must be replaced; until then Kafka stays, and its cost stays.
