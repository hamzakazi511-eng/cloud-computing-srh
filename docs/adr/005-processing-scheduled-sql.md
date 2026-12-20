# ADR 005: Replace the Dataflow job with a BigQuery subscription and scheduled SQL

**Status:** Accepted (redesign v2)

## Context

The evolution brief asks for 25 shippers at about $30 each, and Coastline needs its ops view at most 30 minutes behind. Today one Dataflow streaming job runs all month (about EUR 90) to process about 2,000 events a day, roughly 0.02 a second. At 25 shippers we expect about 8,000 a day, still about 0.1 a second.

## Decision

Pub/Sub writes events straight into a BigQuery table (`raw_events`) through a BigQuery subscription. Scheduled SQL builds the clean, deduplicated table every 15 minutes, the summaries every hour and the carrier benchmark once a day. The Dataflow job is removed.

## Options considered

| Option | Why not |
|---|---|
| Keep Dataflow, autoscaling down to 1 worker | Still about EUR 90 a month always on, for 0.1 events a second |
| Keep Dataflow only for ocean events | Two processing paths to run and test for a team of five |
| BigQuery subscription + scheduled SQL (chosen) | About $1 a month, nothing to run, same SQL the team already writes |

## Consequences

- Freshness goes from about 2 seconds to at most 15 minutes, still inside Coastline's 30-minute target.
- Deduplication on `event_id` moves from Beam into SQL; the raw archive keeps every original event, so any table can be rebuilt.
- Second-by-second windows are gone; nobody in the brief asks for them.
- Cost falls by about EUR 90 a month.
