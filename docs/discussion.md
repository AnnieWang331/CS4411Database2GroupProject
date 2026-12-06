# Discussion: strengths, weaknesses and when not to use DynamoDB

Notes for the report's discussion section. Each point starts with what's true of DynamoDB in
general, then what we saw in this project, with the number or file that backs it up. That way the
section can talk about DynamoDB itself and use our board as the evidence. Claims under "In
general" should cite the Developer Guide or Elhemali et al. (USENIX ATC '22) in the report.

## Strengths

### 1. Predictable reads for known access patterns

- **In general:** a `Query` reads one partition key's items in sort key order, and its latency and
  cost depend on how much it reads, not on how big the table is. Grouping related items under one
  partition key (an item collection) turns what would be a join into one request. Predictable
  performance at any scale is the main goal of DynamoDB's design.
- **In our project:** everything for a room lives in partition `ROOM#<room_id>`, and the sort key
  order puts comments, ideas and the room's `META` item together, so the whole board comes back
  from one `Query` (`docs/data-model.md` "Why the sort key order matters").
- On a table with 15,273 items, loading a 30-idea board took 37 ms median and 1.5 read units. A
  `Scan` filtered to the same room took 282 ms and 567 read units (`docs/benchmark.md` section 7).

### 2. Rules enforced by the database (conditional writes and transactions)

- **In general:** any write can carry a condition expression that DynamoDB checks atomically with
  the write, and `TransactWriteItems` applies up to 100 actions all-or-nothing, with serializable
  isolation. That's enough to build uniqueness, existence and state rules without
  check-then-write races in the application.
- **In our project:** one vote per user, unique join codes, no posts in a closed room and
  owner-only close are all condition expressions inside transactions (`docs/data-model.md`
  section 4).
- Under load nothing was lost: after every benchmark scenario each idea's `vote_count` matched its
  vote items and the votes that succeeded (`docs/benchmark.md` "Short version"). The slowest
  server-side `TransactWriteItems` in the run took 70 ms (CloudWatch, same section).

### 3. Free expiry of old data (TTL)

- **In general:** TTL deletes items after an epoch timestamp attribute passes, at no cost and
  without using write capacity. It suits sessions, logs, caches and anything with a natural
  lifetime, and the deletes show up on the stream like any other change.
- **In our project:** every room item carries `expires_at`. On AWS the deletes came 11-17 minutes
  after expiry (`benchmarks/results/ttl-*`). PostgreSQL needs something to run
  `delete_expired_rooms()` on a schedule (`docs/relational.md` "What's easy").

### 4. Built-in change data capture (Streams)

- **In general:** DynamoDB Streams records every item-level change (optionally with the old and
  new images) for 24 hours, in order for each item, and can trigger a Lambda function. Reacting to
  changes (notifications, replication, search indexes, audit logs) needs no extra code in the
  writes.
- **In our project:** the stream Lambda turns each change into a WebSocket message, and none of
  the write functions know live updates exist (`docs/data-model.md` section 6).
- A vote reached another browser 250 ms after it was sent (median), an idea about 500 ms
  (`docs/benchmark.md` section 6). All 100 test updates arrived. The PostgreSQL version would need
  triggers with `LISTEN`/`NOTIFY` or a separate service reading changes (`docs/relational.md`).

### 5. Horizontal scaling across partition keys

- **In general:** items are spread over partitions by a hash of the partition key, and DynamoDB
  adds and splits partitions as data and traffic grow. A workload whose traffic is spread over
  many partition key values scales out with no sharding work.
- **In our project:** one room did 65-80 votes/s; the same class spread over 10 rooms did 200-350,
  with no change to the code or the table (`docs/benchmark.md` section 2). Each room is its own
  partition key, so DynamoDB can spread rooms over partitions without us doing anything (we can't
  see how many partitions it used).
- PostgreSQL runs on one primary; scaling to many busy classes means a bigger machine, replicas or
  sharding by room ourselves (`docs/relational.md` "Concurrency").

### 6. Fully managed and serverless

- **In general:** no servers, versions or patches to manage. Data is replicated across three
  Availability Zones, and backups, point-in-time recovery and global tables are settings, not
  projects. On-demand capacity bills per request; provisioned capacity is cheaper for steady
  traffic and banks unused capacity as burst capacity.
- **In our project:** the deployed stack is one `template.yaml`, and the table is on-demand, so we
  never sized it. Provisioned capacity with 20 units (inside the always-free tier) handled a
  30-student burst as well as on-demand (`docs/benchmark.md` section 5).

## Weaknesses

### 1. Questions you didn't plan for are expensive

- **In general:** a DynamoDB table is designed from its access patterns. There are no joins and no
  query optimizer; a read is efficient only if it uses a key of the table or of an index. A new
  question means a new GSI (or changing keys), or a `Scan` that reads and bills for the whole
  table.
- **In our project:** "all ideas by one student across every room" is one `SELECT` with an index in
  SQL. Here it needs a new GSI or a `Scan`, and a `Scan` cost 567 read units against a `Query`'s
  1.5 (`docs/relational.md` "What's easy", `docs/benchmark.md` section 7). Our design started from
  a fixed list of patterns (P1-P21 in `docs/data-model.md` section 1).

### 2. No constraints, foreign keys or normalisation

- **In general:** DynamoDB only enforces the primary key. Uniqueness on other attributes,
  references between items and "this must exist" rules are the application's job, built from keys
  and condition expressions. Data is usually denormalised so reads stay single-request, which
  moves the cost of keeping copies in sync onto writes.
- **In our project:** each join code is its own `CODE#` item so it can be unique, and every write
  has a `ConditionCheck` on the room (`docs/challenges.md` challenge 1). The author's name is
  copied onto each idea and comment, so a rename only shows on new posts (`docs/data-model.md`
  section 7).

### 3. Hot keys and hot items

- **In general:** each partition handles up to 3,000 read and 1,000 write units a second. Traffic
  concentrated on one partition key, or one item, is limited by that no matter how big the table
  is. Adaptive capacity can move a hot item onto its own partition, but it can't split a single
  item. The usual fix is spreading writes over more keys (write sharding), at the cost of more
  complex reads.
- **In our project:** a room topped out at 65-80 votes/s while the successful votes used under
  half of the partition's 1,000 write units. Cancelled attempts aren't counted, so capacity can't
  be ruled out, but most of the wait came from the room's `META` item, which every post, vote
  and comment checks in its transaction (`docs/benchmark.md` sections 2-4, `docs/challenges.md`
  challenge 2).

### 4. Optimistic transactions: double cost, conflicts instead of waiting

- **In general:** transactions use optimistic concurrency control, with no locks. Every item in a
  transaction is read or written twice (prepare and commit), so it costs double, and a transaction
  that touches an item another one is using is cancelled rather than queued; the client has to
  retry. A transaction is also a single request (no interactive `BEGIN ... COMMIT`), with up to 100
  items.
- **In our project:** a vote (3 items) costs about 6 write units, and cancelled transactions still
  use capacity (`docs/data-model.md` section 5). At 300 students in one room almost two thirds of
  votes were retried and 4% failed after five attempts. Dropping the room check cut vote conflicts
  from 1,688 to 16 (`docs/benchmark.md` section 3).
- PostgreSQL enforces the same rule with a shared row lock that costs almost nothing, because
  readers of the room don't block each other (`docs/relational.md` "Concurrency").

### 5. Capacity still has limits

- **In general:** on-demand isn't unlimited. It scales straight away to double the table's
  previous peak, and a new table starts from a default; a sudden bigger burst is throttled while
  it adapts. Provisioned capacity throttles once burst capacity (up to 5 minutes of unused units)
  runs out. Clients have to handle throttling with retries and backoff.
- **In our project:** from 100 students up, one room was throttled on a brand-new on-demand table:
  4,538 throttled requests in the 300-student vote phase, 46,083 write throttle events over the
  run (`docs/benchmark.md` section 4). The provisioned table ran out of burst at 100 students and
  dropped to 3.5 votes/s (section 5).

### 6. Weaker guarantees to design around

- **In general:** reads are eventually consistent unless you ask for strong consistency, and GSIs
  only offer eventual consistency. TTL deletes are best effort (documented as within a few days).
  Streams only keep order per item, and Lambda can deliver a record more than once, so consumers
  must be idempotent.
- **In our project:** every read checks `expires_at` itself instead of trusting TTL
  (`docs/data-model.md` section 5); the instructor's "my rooms" list on GSI1 can briefly miss a new
  room (section 1); the browser applies totals, not +1s, so repeated or late messages don't break
  the board (`docs/challenges.md` challenge 7).

### 7. Lock-in and a partial local stand-in

- **In general:** DynamoDB only runs on AWS, and its API, data modelling style and Streams don't
  carry over to other databases, so moving away means redesigning, not porting. DynamoDB Local is
  meant for development, not for testing performance.
- **In our project:** DynamoDB Local ran the same code but had no partitions, no throttling, no
  transaction conflicts and never deleted anything by TTL. Every performance number had to come
  from AWS (`docs/benchmark.md` section 8).

## When not to use DynamoDB

- **Ad-hoc analytics and reporting.** Each new question needs an index or a full `Scan` (weakness
  1). "Most active rooms this week" is the example from our board. A relational or analytics
  database fits better, or exporting the table to one.
- **Highly relational data with changing questions.** Many-to-many relationships queried in new
  ways need joins and an optimizer, which DynamoDB doesn't have.
- **Strong rules on one heavily shared item.** If every write has to check or update the same
  item, optimistic transactions turn the contention into conflicts and failures, where a
  relational database's locks would just make writers wait (weaknesses 3 and 4).
- **Small, steady, single-server workloads.** One classroom fits comfortably in PostgreSQL.
  DynamoDB pays off when traffic is spiky, it spreads over many partition keys, and you don't want
  to run servers.

## Where this fits our project

The brainstorm board is close to the case DynamoDB is built for: a known, small set of access
patterns, each scoped to one room, spiky traffic, and data that expires. The one place it fought
us was the rule every write checks against the room, and that's the trade-off we'd lead with.
