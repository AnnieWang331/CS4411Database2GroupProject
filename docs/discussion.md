# Discussion: strengths, weaknesses and when not to use DynamoDB

Notes for the report's discussion section. Each point is something we saw in this project, with
the number or file that backs it up, so the section can be written from here without digging
through the other docs. Where a point is already covered in depth somewhere else, the link says
where.

## Strengths we saw

### 1. A board load is one Query, whatever the table's size

- Everything for a room lives in partition `ROOM#<room_id>`, and the sort key order puts
  comments, ideas and the room's `META` item together, so the whole board comes back from one
  `Query` (`docs/data-model.md` "Why the sort key order matters").
- On a table with 15,273 items, loading a 30-idea board took 37 ms median and 1.5 read units. A
  `Scan` filtered to the same room took 282 ms and 567 read units (`docs/benchmark.md` section 7).
- The `Query`'s cost grows with the room, not the table. That's the "predictable performance"
  DynamoDB is built around.

### 2. Business rules live in the database, not the app

- One vote per user, unique join codes, no posts in a closed room and owner-only close are all
  condition expressions inside transactions (`docs/data-model.md` section 4).
- Under load nothing was lost: after every benchmark scenario each idea's `vote_count` matched its
  vote items and the votes that succeeded (`docs/benchmark.md` "Short version").
- DynamoDB itself stayed fast while doing this: the slowest server-side `TransactWriteItems` in the
  run took 70 ms (CloudWatch, same section).

### 3. Cleanup is free (TTL)

- Every room item carries `expires_at`, and TTL deletes expired items with no job to run and no
  write capacity used (`docs/data-model.md` section 5).
- On AWS the deletes came 11-17 minutes after expiry (`benchmarks/results/ttl-*`). PostgreSQL
  needs something to run `delete_expired_rooms()` on a schedule (`docs/relational.md` "What's
  easy").

### 4. Live updates without touching the write code

- Streams hand every change to a Lambda, which turns it into a WebSocket message. None of the
  write functions know live updates exist (`docs/data-model.md` section 6).
- A vote reached another browser 250 ms after it was sent (median), an idea about 500 ms
  (`docs/benchmark.md` section 6). All 100 test updates arrived.
- The PostgreSQL version would need triggers with `LISTEN`/`NOTIFY` or a separate service reading
  changes (`docs/relational.md`).

### 5. More rooms scale with no work

- One room did 65-80 votes/s; the same class spread over 10 rooms did 200-350, with no change to
  the code or the table (`docs/benchmark.md` section 2). Each room is its own partition key, so
  DynamoDB can spread rooms over partitions without us doing anything (we can't see how many
  partitions it used).
- PostgreSQL runs on one primary; scaling to many busy classes means a bigger machine, replicas or
  sharding by room ourselves (`docs/relational.md` "Concurrency").

### 6. Managed operations

- No servers, no sharding, no patching. The deployed stack is one `template.yaml`; the table is
  on-demand, so we never sized it.
- Provisioned capacity is there when cost matters: 20 units fit in the always-free tier and handled
  a 30-student burst as well as on-demand, thanks to burst capacity (`docs/benchmark.md`
  section 5).

## Weaknesses we saw

### 1. Questions you didn't plan for are expensive

- "All ideas by one student across every room" is one `SELECT` with an index in SQL. Here it needs
  a new GSI or a `Scan`, and a `Scan` cost 567 read units against a `Query`'s 1.5
  (`docs/relational.md` "What's easy", `docs/benchmark.md` section 7).
- The data model is designed from the access patterns (P1-P21 in `docs/data-model.md` section 1).
  Add a new question and you may have to change keys or add an index.

### 2. No constraints or foreign keys

- Uniqueness and "room must be open" are built out of keys and conditions: a separate `CODE#`
  item for each join code, a `ConditionCheck` on the room in every write (`docs/challenges.md`
  challenge 1).
- Denormalising for one-`Query` loads has a cost too: the author's name is copied onto each idea
  and comment, so a rename only shows on new posts (`docs/data-model.md` section 7).

### 3. One hot item caps throughput, well before the partition does

- A room topped out at 65-80 votes/s while using about half of the partition's 1,000 write units.
  The limit was the room's `META` item, which every post, vote and comment checks in its
  transaction (`docs/benchmark.md` sections 2-3, `docs/challenges.md` challenge 2).
- Adaptive capacity and split for heat can't help: one item can't be split
  (`docs/benchmark.md` section 4).

### 4. Transactions cost double and conflict instead of waiting

- Each item in a transaction is processed twice (prepare and commit), so a vote (3 items) costs
  about 6 write units, and cancelled transactions still use capacity (`docs/data-model.md`
  section 5).
- There are no locks: two transactions on the same item conflict and one is cancelled. At 300
  students in one room almost two thirds of votes were retried and 4% failed after five attempts.
  Dropping the room check cut vote conflicts from 1,688 to 16 (`docs/benchmark.md` section 3).
- PostgreSQL enforces the same rule with a shared row lock that costs almost nothing, because
  readers of the room don't block each other (`docs/relational.md` "Concurrency").

### 5. On-demand still has limits

- From 100 students up, one room was throttled on an on-demand table: 4,538 throttled requests in
  the 300-student vote phase, 46,083 write throttle events over the run (`docs/benchmark.md`
  section 4). On-demand only scales right away up to double the previous peak.
- Provisioned capacity ran out of burst at 100 students and dropped to 3.5 votes/s
  (`docs/benchmark.md` section 5).

### 6. Weaker guarantees to design around

- TTL is best effort and AWS documents it as up to days late, so every read checks `expires_at`
  itself (`docs/data-model.md` section 5).
- GSI reads are eventually consistent, so "my rooms" can briefly miss a new room
  (`docs/data-model.md` section 1).
- Stream consumers must be idempotent and can't assume order across items; this carried through to
  the browser (`docs/challenges.md` challenge 7).

### 7. Lock-in and a partial local stand-in

- The data model, the API calls and Streams are DynamoDB-specific, so moving to another database
  means redesigning, not porting.
- DynamoDB Local runs the same code but has no partitions, no throttling, no transaction conflicts
  and never deleted anything by TTL. Every performance number had to come from AWS
  (`docs/benchmark.md` section 8).

## When not to use DynamoDB

- **Ad-hoc analytics and reporting.** "Most active rooms this week" or anything across rooms means
  a `Scan` or a new index per question. A relational database (or exporting to an analytics
  tool) fits better.
- **Highly relational data with changing questions.** Many-to-many relationships queried in new
  ways need joins and an optimizer, which DynamoDB doesn't have.
- **Strong multi-item rules under heavy contention on one item.** If every write has to check the
  same item, DynamoDB's optimistic transactions turn the contention into conflicts and failures,
  where a relational database's locks would just make writers wait (weakness 4).
- **Small, single-server workloads where operations aren't a burden.** One classroom fits
  comfortably in PostgreSQL. DynamoDB pays off when traffic is spiky, partitions spread out
  naturally (many rooms), and you don't want to run servers.

## Where this fits our project

The brainstorm board is close to the case DynamoDB is built for: a known, small set of access
patterns, each scoped to one room, spiky traffic, and data that expires. The one place it fought
us was the rule every write checks against the room, and that's the trade-off we'd lead with.
