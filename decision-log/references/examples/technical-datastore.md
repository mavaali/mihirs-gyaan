# Example: "Which datastore for the new event pipeline?"

A worked example on a technical decision. Shown first as the record most teams actually write (a bare conclusion), then as the full harness.

## Setup

A team is building a service that ingests user activity events and serves recent-activity queries. Someone needs to pick where the events live. After a week of debate, they land on a choice and write it down.

## Before (bare conclusion — the common failure)

> **Decision:** We're going with Postgres for the event store.
>
> Discussed in the arch sync. Everyone's comfortable with it, we already run it, and it'll scale fine for now.

What's missing makes this unlearnable:
- **No options.** What did Postgres beat? Kafka? A dedicated time-series DB? DynamoDB? We can't tell if this was a decision or a default.
- **No assumptions.** "Scale fine for now" — under what write volume? For how long? There's no belief here anyone can check later.
- **No reversibility.** Is this cheap to change? If the data model is wrong in six months, what does undoing it cost? Unstated.
- **No revisit trigger.** When would we know this was the wrong call? Never — so we'll keep pouring into it past the point it stops fitting, because nothing tells us to stop.

Six months later, writes are climbing and queries are slowing, and nobody remembers whether this was considered, what the fallback was, or what number should have set off alarms.

## After (full harness)

```
## Decision
Store activity events in Postgres (single primary + read replica), rather than
adopting a dedicated event/streaming system now. Binds the ingest service and
every downstream query path for the recent-activity feature.

## Date
2026-07-18

## Options considered
- Postgres (existing cluster) — chosen
- Kafka + a serving store — rejected: real event-log semantics and horizontal
  scale, but it's new infra to operate and the team has no Kafka experience; cost
  outweighs benefit at current volume
- Managed time-series DB — rejected: great for the query shape, but a second
  datastore to run and a vendor lock-in we don't need yet
- Do nothing / reuse the main app DB tables — rejected: couples event write load
  to the transactional path we can't afford to slow down

## Assumptions
- Sustained write volume stays under ~4k events/sec for the next 12 months
- Recent-activity queries stay within a 30-day window (indexable, cache-able)
- We can tolerate ~seconds of replication lag on the read path
- No hard requirement for event replay / reprocessing in year one

## Reversibility
Two-way, but lossy. We can migrate to Kafka/a time-series store later, but it
costs a data backfill and a dual-write window — call it 2-3 engineer-weeks. Cheap
enough now, expensive once downstream consumers depend on the Postgres schema.
That dependency is what welds this door shut — so it's window-bounded.

## What it displaces
The two weeks we'd have spent standing up and learning Kafka now go to shipping
the feature. Forecloses (cheaply, for now) event-replay use cases — if product
wants replay later, that assumption breaks and we revisit.

## Revisit trigger
Sustained writes above 3k/sec for two consecutive weeks (fire before the 4k wall),
OR any product requirement for event replay lands. Either means a load-bearing
assumption broke — reopen the datastore choice before more consumers couple to
the schema.

## Confidence
Medium-high — the option set was real and the trigger is tied to the volume
assumption, which is the thing most likely to break first.
```

## Why the after-version is worth it

The before-version can't be evaluated: no one can say later whether it was a good call, because there's no belief to check and no line to cross. The after-version turns the decision into something the team can *manage*: when writes hit 3k/sec, the trigger fires, the Postgres schema hasn't yet welded the door shut, and the migration they pre-costed is on the table with weeks to spare instead of as a fire drill.

Note the reversibility work: naming the door as *two-way but lossy, window-bounded* is what makes the trigger urgent — it has to fire **before** downstream consumers depend on the schema, not after.
