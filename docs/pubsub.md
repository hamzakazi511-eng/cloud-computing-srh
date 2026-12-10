# Session 6: air events through Pub/Sub

## Webhook
URL: https://cc-hamza.ey.r.appspot.com

Response to the bad (OCEAN) request:
```
HTTP/2 400 
content-type: application/json
x-cloud-trace-context: ba2a9dac5e9d0f4b7d32e78b3fcf8706;o=1
date: Thu, 10 Dec 2026 16:30:10 GMT
server: Google Frontend
content-length: 89

{"error":"mode must be AIR, got OCEAN: ocean events go through Kafka, not this webhook"}

```

## Duplicates (step 6)
```
+----------+--------------------+-----------------+
| messages | pubsub_message_ids | distinct_events |
+----------+--------------------+-----------------+
|      406 |                406 |             386 |
+----------+--------------------+-----------------+
```

## Pub/Sub or Kafka for air events?
For our launch customer's air events I would keep Pub/Sub. Air volume is low and bursty, and Pub/Sub plus App Engine scale to zero, so we pay only for the events we handle, while a Kafka cluster costs money and operations effort around the clock. Ordering is covered by ordering keys on the shipment ID, and replay by subscription retention and `seek`, which is enough for air events; the trade-off is that replay only reaches back 7 days and has to be set up in advance, whereas Kafka keeps the log for 30 days by default. Whatever reads the stream must still deduplicate on `event_id`, because Pub/Sub delivers at least once and carriers send duplicates.
