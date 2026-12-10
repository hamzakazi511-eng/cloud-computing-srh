# Session 7: the speed layer on Dataflow

## What the pipeline does, box by box
1. **Read Kafka**: ocean events from the `ocean-events` topic, through Kafka's VPC listener.
2. **Read Pub/Sub**: air events from the `air-events-dataflow` subscription (its own copy of the webhook's topic).
3. **Merge**: both sources become one stream of raw messages.
4. **Archive**: every raw message is written unchanged to `gs://cc-hamza-raw/events/`, in files per 5 minutes of arrival, duplicates and broken lines included. This is the lake: whatever the later steps drop or get wrong, the originals are kept.
5. **Parse**: `parse_event` turns each message into an event and drops anything unusable (broken JSON, missing fields, unknown event type) instead of crashing.
6. **Event time**: `event_timestamp` stamps each event with when it happened (`event_time`), not when it arrived.
7. **Deduplicate**: `dedupe_key` keys on `event_id`; the pipeline remembers each ID for 10 minutes and keeps only the first copy.
8. **Live table**: every good event is written once to `freight.live_events`; the view `freight.live_status` shows the latest event per shipment.
9. **Departures**: `DEPARTED` events are counted per port in fixed 5-minute windows of event time and written to `freight.departures_by_port` once the watermark passes the end of each window.

## Freshness: target and measurement
Coastline Fashion's target: the ops view may be at most **30 minutes** behind reality.

- `seconds_behind` on `live_events`: **2 seconds**, well inside the target. This matches the job's **system latency**, about 1 second per stage.
- `departures_by_port` runs about **15 minutes** behind, which matches the job's **data freshness** of about 14 minutes: the watermark waits for the 10-minute duplicate check and the 5-minute window. That is still inside 30 minutes.
- The first run started at the beginning of the Kafka log, so data freshness began at about 6 days (events from 4 December) and caught up within about 20 minutes. That was a replay.

## One thing I would change for Coastline Fashion
Coastline Fashion's focus is cost, with a $25-a-month budget, and an always-on streaming worker (`e2-standard-2`) bills every hour, so on its own it would take a large part of that budget. The target is 30 minutes, not seconds, so I would stop running the job around the clock: for example, run it in batch every 15–20 minutes over the new Kafka offsets and Pub/Sub messages, or keep only the archive and the live table and drop the departures windows to shorten the duplicate check. That keeps freshness inside 30 minutes at a fraction of the cost.
