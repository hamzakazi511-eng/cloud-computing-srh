# Session 5: Kafka on GKE

## Where my shipment landed
All events for shipment `LIVE-SHP04-000021` (BOOKED, GATE_IN, LOADED, DEPARTED, ARRIVED, DISCHARGED) landed on partition 2. The producer uses the shipment ID as the message key, and Kafka picks the partition from a hash of the key, so the same key always goes to the same partition. Kafka only guarantees order within a partition, so this keeps each shipment's events in the order they happened.

## Topic while freight-dual-1 was down
```
Topic: ocean-events	TopicId: E2_84QLHTZqshXq-bP0khg	PartitionCount: 3	ReplicationFactor: 3	Configs: min.insync.replicas=2,retention.ms=2592000000
	Topic: ocean-events	Partition: 0	Leader: 2	Replicas: 2,0,1	Isr: 2,0	Elr: 	LastKnownElr: 
	Topic: ocean-events	Partition: 1	Leader: 0	Replicas: 0,1,2	Isr: 0,2	Elr: 	LastKnownElr: 
	Topic: ocean-events	Partition: 2	Leader: 2	Replicas: 1,2,0	Isr: 2,0	Elr: 	LastKnownElr: 
```

## What happened when the broker died
When I deleted `freight-dual-1`, broker 1 dropped out of the ISR of all three partitions, and partition 2, which it led, got broker 2 as its new leader. The producer didn't fail: every partition still had two in-sync replicas, which meets `min.insync.replicas=2`, so writes kept being accepted, and the producer client found the new leader by itself (its count kept rising from 1180 to 1260 with 0 restarts). Strimzi recreated the pod on its old disk, and once broker 1 had caught up it rejoined the ISR, without anyone restarting anything by hand.


## ops-dashboard before reset
```

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
ops-dashboard   ocean-events    0          50              557             507             -               -               -
ops-dashboard   ocean-events    1          0               440             440             -               -               -
ops-dashboard   ocean-events    2          0               604             604             -               -               -
```

## ops-dashboard after reset to earliest
```

GROUP           TOPIC           PARTITION  CURRENT-OFFSET  LOG-END-OFFSET  LAG             CONSUMER-ID     HOST            CLIENT-ID
ops-dashboard   ocean-events    0          0               559             559             -               -               -
ops-dashboard   ocean-events    1          0               446             446             -               -               -
ops-dashboard   ocean-events    2          0               611             611             -               -               -
```
