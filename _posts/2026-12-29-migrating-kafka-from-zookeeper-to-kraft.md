---
layout: single
title: "Moving live Kafka workloads from ZooKeeper to KRaft with Strimzi"
date: 2026-12-29 09:00:00 -0700
classes: wide
excerpt: "Move live workloads from ZooKeeper-backed Kafka 2.8 to a Strimzi-managed Kafka 4.4 cluster on Kubernetes, one application at a time."
---

The company I work for has been self-hosting an older version of Apache Kafka in Kubernetes since I started in 2022.  Alas, it's time to upgrade!  Our goal is to move dozens of applications to a new Kafka cluster with zero downtime for our customers and without losing any messages throughout the process.  For some of those applications, processing a message twice would be just as bad as losing it.

So why not just upgrade Kafka in place?  Well, all of those applications share the same cluster.  By spinning up a second one with Strimzi, we can test it with a copy of our production traffic and then move (or roll back) one application at a time.

Consider this.  Let's say we switch our *consumers* over to the new Kafka cluster first.  Our producer is still writing to the old cluster and we're copying those messages over to the new one.  If we need to switch our consumers back, we know the messages are still on the old cluster.  But where do our consumers pick up so they don't skip a message or process one twice?  The same message can have a different offset on each cluster, so we'll use *consumer offset translation* to figure out where to resume reading on each partition.

Now let's say we switch our *producer* over as well and five minutes later we need to roll back.  Pointing the producer back at the old cluster takes care of the *next* message.  What about the ones it published in those five minutes?  We'll use *reverse replication* to copy those messages back to the old cluster so our consumers can read them there if we end up needing to roll back.  That also gives us a chance to verify that each message made it to both clusters exactly once and see how many times our consumers actually processed it.

I put together [an example you can run locally](https://github.com/gerkElznik/kafka-cluster-migration/tree/7b850489e61f3658a0888273a5a6c0cc98c33966) to walk you through the approach we're taking.  The older Kafka cluster is representative of the one we're migrating off of.  I've included two small Go applications so we can move one and roll it back while the other keeps running.

## What happened to ZooKeeper?

The example starts with Kafka 2.8.2, which [no longer receives bug fixes](https://kafka.apache.org/community/downloads/).  One of the first things you'll run into upgrading from a version that old is that [Kafka dropped support for ZooKeeper in 4.0](https://kafka.apache.org/40/getting-started/upgrade/).

On our Kafka 2.8.2 cluster, one of the brokers acts as the controller.  It uses ZooKeeper to keep track of metadata, including which brokers have replicas of each partition and which replica is the leader.

Kafka 4.x requires [KRaft (Kafka Raft)](https://kafka.apache.org/44/operations/kraft/).  In our new Kafka cluster, three dedicated KRaft controllers elect an active controller and replicate the metadata log.  The brokers still store the messages our applications produce, and we can retire the three ZooKeeper servers.

We could certainly just upgrade in place by first moving to Kafka 3.9, [migrating from ZooKeeper to KRaft](https://kafka.apache.org/39/operations/kraft/#zookeeper-to-kraft-migration) and then upgrading to 4.x.  But being able to move one application at a time is only part of why we think a new cluster is a better fit for us.  We also want to change the way we manage Kafka in Kubernetes.

## Why Strimzi?

For Kafka 2.8.2, we maintain a Kubernetes StatefulSet for the [Kafka brokers](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/legacy/kafka.yaml#L11-L21) and another for the [ZooKeeper servers](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/legacy/zookeeper.yaml#L32-L46).

If a configuration change requires us to restart all three brokers, how do we know when it's safe to restart the next one?

During a [StatefulSet rolling update](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/#rolling-updates), Kubernetes waits for the replacement pod to stay `Ready` for [`minReadySeconds`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/legacy/kafka.yaml#L20-L23).  Our [readiness probe](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/legacy/kafka.yaml#L174-L178) checks whether it can open a TCP connection on port 9092.  A broker can accept connections while its replicas are still catching up.  The StatefulSet controller has no built-in check for Kafka's in-sync replica set (ISR).

[Strimzi](https://strimzi.io/docs/operators/1.4.0/overview#overview-components-cluster-operator-str) lets us manage the new Kafka cluster with Kubernetes custom resources.  We specify the Kafka version and listener in a [`Kafka` resource we'll name `modern-kafka`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/modern/cluster.yaml#L67-L90) and configure the brokers and controllers in separate [`KafkaNodePool` resources](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/modern/cluster.yaml#L1-L65).  Strimzi's Cluster Operator deploys the Kafka cluster and coordinates rolling updates.  Before restarting a broker, it [checks each affected partition's ISR](https://github.com/strimzi/strimzi-kafka-operator/blob/9c7d2e6703837265b3c155097cacc31c9989a22f/cluster-operator/src/main/java/io/strimzi/operator/cluster/operator/resource/KafkaAvailability.java#L99-L153) against the topic's `min.insync.replicas` setting.

Both application topics on `modern-kafka` have [three replicas per partition and `min.insync.replicas=2`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/modern/topics.yaml#L7-L27).  Suppose the first broker has restarted, but its replica for `points-earned` partition 0 is still catching up.  Restarting either of the other two brokers would leave just one replica in sync.  Our [producers use `acks=all`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/cmd/lab/producer.go#L36-L40), so Kafka would reject their writes to that partition.  Strimzi holds off on that restart until the replica catches up.

With [Strimzi Drain Cleaner](https://strimzi.io/docs/operators/1.4.0/deploying#assembly-drain-cleaner-str), the operator can perform those same checks when we drain a Kubernetes node for maintenance.  We can also [enable auto-rebalancing with Cruise Control](https://strimzi.io/docs/operators/1.4.0/deploying#proc-automating-rebalances-str) to redistribute partition replicas when we scale an existing broker node pool up or down.

On the older Kafka cluster we [create the topics with `kafka-topics.sh`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/setup/legacy-kafka.sh#L37-L46).  With Strimzi we can define our topics in [`KafkaTopic` resources](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/modern/topics.yaml#L1-L27) and check them into Git.  When we apply those manifests to Kubernetes, Strimzi's Topic Operator creates or updates the topics in Kafka.

With Kafka's default `delete.topic.enable=true`, the Topic Operator also deletes **the topic and its records** when we [delete the managed `KafkaTopic` resource](https://strimzi.io/docs/operators/1.4.0/deploying#con-deleting-managed-topics-str).  If you use Argo CD, you can enable [automatic sync with pruning](https://argo-cd.readthedocs.io/en/stable/user-guide/auto_sync/#automatic-pruning) on the Application that manages those manifests.  Removing a topic manifest from Git can then trigger that deletion in Kubernetes.

## Why include PostgreSQL in the example?

Even if a Kafka consumer group has zero lag, its consumers may have counted the same page view twice.  That's why I've included PostgreSQL in this example.  We can compare the messages in Kafka with the credits and page views our two Go applications actually recorded.

Each application publishes 5,000 events per second to a topic of the same name.  Its six consumers belong to the same consumer group and each reads from one partition.

* Consumers in `points-earned-readers` insert a row in `credits` for each event they read from `points-earned`.
* Consumers in `page-views-readers` increment a session's counter in `views` for each event they read from `page-views`.

We also [record each delivery in PostgreSQL](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/sql/schema.sql#L61-L73) so we can check the order of events for each key and measure the gap between new results on each partition.  A repeat delivery doesn't count as progress.

In both applications, the consumers [commit the database transaction before committing their offsets to Kafka](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/cmd/lab/consumer.go#L44-L54).  If a consumer crashes between those two commits, the next consumer assigned to that partition automatically resumes at the consumer group's last committed offset.  That means it can [read a message that's already been processed](https://kafka.apache.org/44/design/design/#message-delivery-semantics).

Here's how the [PostgreSQL function that processes a batch](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/sql/schema.sql#L53-L60) handles each case.

```sql
IF t = 'points-earned' THEN
    INSERT INTO credits VALUES (n, k, 1+n%10) ON CONFLICT DO NOTHING;
    applied := FOUND;
ELSE
    INSERT INTO views VALUES (k, 1)
    ON CONFLICT (session_id) DO UPDATE SET hits = views.hits+1;
END IF;
```

For `points-earned`, the primary key is the **event ID**.  If we try to insert a second credit with the same `credits.event_id`, [`ON CONFLICT DO NOTHING`](https://www.postgresql.org/docs/18/sql-insert.html#SQL-ON-CONFLICT) skips the insert without raising an error.  PostgreSQL sets `FOUND` to false and the account gets just one credit.

For `page-views`, the primary key is the **session ID**.  The consumer increments `views.hits` for every delivery.  If you visit a page once and the consumer processes that event twice, it records two views for your session.

When you look at your own consumers, consider who uses the result.  A few extra views might be acceptable on a traffic dashboard.  If you bill advertisers by the view, those extra views end up on somebody's invoice.

## Run both Kafka clusters locally

You'll need Docker and [mise](https://mise.jdx.dev/).  Docker on my laptop had 16 CPUs and about 60 GiB of memory available.  To give you an idea of what you'll need, [the highest usage I measured](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/walkthrough.md#resource-usage) was about 12.4 CPU cores and 18.3 GiB of memory.

If you'd like to see the results without setting everything up, I've included a [walkthrough with screenshots](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/walkthrough.md).  To run it locally, start in the root of the repository.

```shell
mise trust
mise install
mise run walkthrough
mise run setup
mise run verify
```

`mise run walkthrough` prints the individual steps.  `mise run setup` uses [kind](https://kind.sigs.k8s.io/) to create a single Kubernetes cluster.  To simulate a production environment, we've [labeled each of the three worker nodes as a separate zone](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/kind.yaml#L1-L13) so Kubernetes can spread the Kafka broker and controller pods across them.  All three workers share one Docker host.

| Kubernetes namespace | What's running there |
| --- | --- |
| `legacy` | `legacy-kafka` with three Kafka 2.8.2 brokers and three ZooKeeper 3.9.4 servers |
| `modern` | `modern-kafka` with three Kafka 4.4.0 brokers, three KRaft controllers and Strimzi 1.4.0 |
| `lab` | The Go applications, PostgreSQL 18, the migration verifier and Kafbat UI |

In a second terminal, run `mise run kafbat-ui:port-forward` and open [Kafbat UI](http://127.0.0.1:8080).  Back in the first terminal, start the consumers and producers on `legacy-kafka`.

```shell
mise run consumers:start
mise run producers:start
mise run apps:status
```

## Replicate both topics with MirrorMaker 2

[MirrorMaker 2](https://kafka.apache.org/44/operations/geo-replication-cross-cluster-data-mirroring/) uses Kafka Connect to copy records between Kafka clusters.  We'll run a separate Kafka Connect worker in the `modern` namespace for each topic and direction so we can reverse replication for one application independently of the other.

```shell
mise run mirrormaker2:start
mise run verify:replication points-earned
mise run verify:replication page-views
```

Restart the port forward if it stops when Kafbat picks up the [Kafka Connect endpoints](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/setup/kafbat-ui.sh#L27-L60).  Open **modern-kafka → Kafka Connect**.

[![Kafbat shows four running tasks for each of the two forward mirrors.](https://raw.githubusercontent.com/gerkElznik/kafka-cluster-migration/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/media/kafbat/forward-replication.png)](https://raw.githubusercontent.com/gerkElznik/kafka-cluster-migration/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/media/kafbat/forward-replication.png)

*Each MirrorMaker 2 worker runs three tasks that copy records and one that translates consumer group offsets.*

We've [configured the source connector](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/kafka-mirrormaker2-replication.yaml#L20-L42) to read committed records and require exactly-once replication to the destination Kafka cluster.  That guarantee ends at Kafka.  The consumer still has to commit its changes to PostgreSQL separately.

## What happens if a consumer crashes?

```shell
mise run test:consumer-replay points-earned
mise run test:consumer-replay page-views
```

These tasks [force a consumer to exit between the two commits](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/cmd/lab/consumer.go#L38-L54).  Here are the results for the affected record in each topic.

```text
event_id      deliveries  effect_by_delivery  times_credited
1012765       2           true -> false       1

event_id      deliveries  effect_by_delivery  times_counted
1059881       2           true -> true        2
```

In each test, both deliveries had the same Kafka topic, partition and offset.  The second delivery only changed the result for `page-views`.

You can also test for [replication loops](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/test/replication-loop.sh#L30-L38), [stalled replication](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/test/stalled-replication.sh#L23-L45) and [out-of-order events](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/test/out-of-order-event.sh#L12-L39) before moving either application.

## Move the consumer group first

```shell
mise run verify:replication points-earned
mise run migrate:consumer-group points-earned
mise run apps:status
```

The `points-earned` producer is still writing to `legacy-kafka`.  Where should the consumers start reading on `modern-kafka`?

On partition 0, for example, the `points-earned-readers` consumer group had committed offset `221525` on `legacy-kafka`.  The corresponding offset on `modern-kafka` was `214187`.  Why the difference?  [Transaction markers take up offsets](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/FAQ.md#why-can-kafbat-show-more-messages-on-legacy-kafka-after-the-producer-moves-to-modern-kafka), and MirrorMaker 2 writes the records in its own transactions.

MirrorMaker 2 periodically writes a *checkpoint* pairing the two offsets for each partition.  We've [configured the checkpoint connector](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/k8s/kafka-mirrormaker2-replication.yaml#L43-L51) to commit the translated offsets on `modern-kafka` while the consumer group has no active consumers there.

For `points-earned` you'll see the task [pause checkpoint updates briefly](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/FAQ.md#how-are-checkpoints-used-to-move-a-consumer-group-between-clusters) while replication continues.  This gives the translated offset a chance to advance on every partition.  It can increase the number of repeat deliveries, so we skip the pause for `page-views`.

The [migration task](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/lib/application-migration.sh#L120-L167) stops all six consumers in `points-earned-readers` and waits for each partition's checkpoint to match the consumer group's committed offsets on both Kafka clusters.  It then stops the checkpoint connector and repeats the check.

Even when the offsets match, the translated position can take us back over records we've already processed.  The migration verifier [reads ahead without joining the consumer group](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/cmd/lab/inspect.go#L202-L236) and compares the sequence numbers with what's in PostgreSQL.  If a check fails, the task restarts the consumers on `legacy-kafka` and stops the migration.  Check replication before you retry.

[![Kafbat shows six active consumers in points-earned-readers and none in page-views-readers on modern-kafka.](https://raw.githubusercontent.com/gerkElznik/kafka-cluster-migration/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/media/kafbat/first-consumer-group.png)](https://raw.githubusercontent.com/gerkElznik/kafka-cluster-migration/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/media/kafbat/first-consumer-group.png)

*The `points-earned-readers` consumer group has moved to `modern-kafka`.  All six consumers in `page-views-readers` are still on `legacy-kafka`.*

## Move the producer

What happens if the producer writes event 42 directly to `modern-kafka` while MirrorMaker 2 is still copying event 41 for the same key?  Both writes can succeed and the events can still arrive out of order.

```shell
mise run migrate:producer points-earned
```

The [producer migration task](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/lib/application-migration.sh#L193-L223) scales the producer Deployment down to zero and waits for pending writes to finish.  Once the last committed event IDs match on all six partitions, it stops forward replication, checks again and saves the log end offsets on `modern-kafka`.  Now it can restart the producer against the new Kafka cluster.

The demo producer stops generating events while it's down and [picks up with the next event ID](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/cmd/lab/producer.go#L18-L24) when it restarts.

### What happens to requests during the switch?

In our production environment, our customers' devices send requests through a Google Cloud load balancer directly to the pods running our event ingestion service in Kubernetes.  The ingestion service processes each payload and publishes it to Kafka, which is the first place we durably store the data on the server side.

The devices will keep sending requests while we switch Kafka clusters, and we expect some of those requests to fail.  Our clients already retry failed requests as part of normal operation.  Our plan is to keep the pause in publishing short enough for those retries to get the data through.

Our devices don't send an idempotency key or reuse the same event ID on retries.  If [Kafka acknowledges a write](https://kafka.apache.org/44/configuration/producer-configs/#producerconfigs_acks) but the device never gets our response, its retry can put a second copy of the same event in Kafka.  The ingestion service sees a new request and publishes a new message, so [Kafka's producer idempotence](https://kafka.apache.org/44/javadoc/org/apache/kafka/clients/producer/KafkaProducer.html) won't catch that duplicate.

For your own migration, how long can you pause publishing before your clients start dropping data?  What happens downstream if a retry gets the same event into Kafka twice?

## Reverse replication and roll back `points-earned`

```shell
mise run mirrormaker2:reverse points-earned
mise run verify:application-migration points-earned
mise run verify:replication page-views
```

The `mirrormaker2:reverse` task uses those saved offsets to [start copying records back to `legacy-kafka`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/lib/reverse-replication.sh#L63-L96).  On each partition we pick up at the first record the producer wrote directly to `modern-kafka`.  That keeps us from copying the entire topic back to where it came from.

Both Kafka clusters use the same topic names.  Since [`IdentityReplicationPolicy` can't prevent replication loops](https://kafka.apache.org/44/javadoc/org/apache/kafka/connect/mirror/IdentityReplicationPolicy.html), we only allow one direction at a time per topic.  You can [see the reverse mirror in Kafbat](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/walkthrough.md#reverse-one-topic) under **legacy-kafka → Kafka Connect**.

Now [move the consumer group and producer back to `legacy-kafka`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/rollback/application.sh#L13-L22) and verify that MirrorMaker 2 is copying new records to `modern-kafka` again.

```shell
mise run rollback:application points-earned
mise run verify:replication points-earned
```

## Migrate both applications to `modern-kafka`

With `points-earned` back on `legacy-kafka` alongside `page-views`, we'll use [`migrate:application`](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/migrate/application.sh#L13-L22) to move the consumer group, switch the producer and reverse replication in one command per application.  Verify `points-earned` before moving `page-views`.

```shell
mise run migrate:application points-earned
mise run verify:application-migration points-earned
mise run migrate:application page-views
mise run verify:application-migration page-views
mise run verify:handoff-timing
```

<video controls muted playsinline preload="none" style="width: 100%; height: auto;" aria-label="Six consumers joining the points-earned-readers consumer group on modern-kafka" poster="https://raw.githubusercontent.com/gerkElznik/kafka-cluster-migration/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/media/kafbat/points-earned-rebalance.png" src="{{ '/assets/videos/points-earned-handoff.mp4' | relative_url }}"></video>

*[Watch the six consumers rejoin `points-earned-readers` on `modern-kafka` after rollback](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/media/kafbat/points-earned-handoff.mp4).  Kafbat shows the consumer group transition from `EMPTY` to `PREPARING_REBALANCE` to `STABLE`.*

The [timing query](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/sql/report.sql#L3-L20) measures the gaps between new PostgreSQL results for each partition.  The longest gap was **11.129 seconds** when we moved the `points-earned` consumers the second time.  On the application that wasn't moving, the longest gap across [all eight handoffs](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/docs/walkthrough.md#processing-gaps) was **87 milliseconds**.  I set the test to fail if any partition went 30 seconds without a new result.

## Retire the old Kafka cluster and check the results

Skip the first two commands if you want to keep the option to roll back.  Otherwise, [check both Kafka logs and PostgreSQL before stopping replication](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/mirrormaker2/stop.sh#L20-L49), then [shut down the MirrorMaker 2 workers, Kafka 2.8.2 brokers and ZooKeeper servers](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/.config/mise/tasks/decommission/legacy-kafka.sh#L36-L58) while both applications continue to run.

```shell
mise run mirrormaker2:stop
mise run decommission:legacy-kafka
mise run producers:stop
mise run verify:final-results
mise run consumers:stop
```

The [final check](https://github.com/gerkElznik/kafka-cluster-migration/blob/7b850489e61f3658a0888273a5a6c0cc98c33966/cmd/lab/audit.go#L86-L124) found all 6,956,792 scheduled events exactly once in the committed records on `modern-kafka`.  Here's what made it into PostgreSQL, including the consumer crash tests.

| Topic | Distinct events | Repeat deliveries | Result |
| --- | ---: | ---: | ---: |
| `points-earned` | 3,460,979 | 15,789 | 3,460,979 credits |
| `page-views` | 3,495,813 | 685 | 3,496,498 views |

We had 15,789 repeat deliveries on `points-earned` without issuing a single extra credit.  We overcounted page views by 685.  I'd have missed that if I'd stopped at checking the consumer lag in Kafbat.

MirrorMaker 2 replicates asynchronously.  If the original Kafka cluster fails after acknowledging a write and before MirrorMaker 2 copies it, you can still lose data.  The checks above assume both Kafka clusters are available during the move.

When you're finished, `mise run teardown` deletes the local Kubernetes cluster, registry and demo data.

## Wrapping up the migration

So how'd we do?  We deliberately crashed consumers and rolled one application back while the other kept running.  By the time we retired ZooKeeper, both applications were on the new Kafka cluster and we hadn't lost a single message!

Both applications received some messages more than once.  That's why it's important to understand how each consumer processes a message, how downstream systems use the result and whether users can tolerate missing or duplicate data.

We've had a chance to rehearse the migration and work through a few of the things that can go wrong along the way.  That gives us a lot more confidence heading into our production migrations.

Thanks for following along.  If you're planning a Kafka migration of your own, I hope moving that first application feels a little more manageable now.
