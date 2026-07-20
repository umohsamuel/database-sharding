db sharding

Database sharding is a strategy used to solve scalability issues in applications that have a massive amount of data. It involves splitting data into smaller chunks called shards. Each shard is stored on a separate database server instance, effectively spreading the data, and the workload, across multiple machines.

why is it important to shard data and when do we do this?
As an application grows, the number of application users and the amount of data it stores increase over time. At a certain limit when the data volume becomes too large and too many users attempt to use the application, the database becomes a bottleneck, the application slows down and affects the users experience. db sharding is one of the methods we can use to solve this problem.

Sharding is a key method for horizontal scaling (scaling out). Instead of upgrading a single server with more CPU or RAM (vertical scaling), which will eventually hits a hardware ceiling, sharding lets you add more servers to your cluster. This allows applications to handle nearly infinite growth in data volume and user traffic.

before proceeding lets understand some terminologies

Shards
The partitioned data chunks are called logical shards. The machine that stores the logical shard is called a physical shard or database node. A physical shard can contain multiple logical shards.

Shard key
A shard key is used to determine how to partition the dataset. A column in the dataset determines which rows of data group together to form a shard. We can choose a shard key from an existing column or create a new one.

<!-- horizontal scaling strategies
1. Read replicas
2. sharding
3. distributed databases -->

Common sharding methods

1. Key-based sharding (hash sharding) : Hashed sharding assigns the shard key to each row of the database by using a mathematical formula called a hash function. The hash function takes the information from the row and produces a hash value. The application uses the hash value as a shard key and stores the information in the corresponding physical shard.
2. Range-based sharding: Range-based sharding, or dynamic sharding, splits database rows based on a range of values. Then the database designer assigns a shard key to the respective range.
3. Directory-based sharding: Directory sharding uses a lookup table to match database information to the corresponding physical shard. A lookup table is like a table on a spreadsheet that links a database column to a shard key.
4. Geo sharding: Geo sharding splits and stores database information according to geographical location.

How to optimize database sharding for even data distribution
Cardinality: This refers to the number of unique values a key can have. You want a key with high cardinality (like a User ID), not low cardinality (like "Gender" or "State"), so the data can be split into many small chunks.

Frequency: You must avoid keys where one specific value appears too often. For example, if you shard by "City" and 80% of your users live in New York, the "New York" shard will be overloaded.

Monotonic change: Avoid keys that strictly increase over time, like a Timestamp or an auto-incrementing ID. If you shard by date, all new data writes will go to the "Today" shard, creating a write hotspot while older shards sit idle.

Challenges of sharding
While sharding solves massive scale requirements, it introduces significant technical and operational trade-offs.

Data hotspots: Even with a hash function, uneven traffic can create "hotspots" where one server becomes overloaded by a small group of highly active users while other shards remain underutilized.

Performance regression: Queries that don't use the shard key require the system to "scatter-gather" across every server. Similarly, cross-shard joins are computationally expensive because the application must pull and merge data from multiple physical locations.

Operational complexity: Managing a sharded environment increases the difficulty of routine tasks. Schema updates, backups, and point-in-time recovery must be coordinated across multiple independent instances.

Transactional consistency: Many sharded architectures struggle to support ACID transactions across different shards. This often forces developers to manage complex "partial failure" scenarios or rely on eventual consistency models.

---

how does this compare to db partitioning?

horizontal db partitioning vs db sharding

consistent hashing function for db sharding using consistent-hash??? equivalent for golang?

hash ring

run postgres on docker, run the multiple db instances/shards

run pg admin on docker aswell?

---

so we are to use citus with pg, citus is a postgres extension that allows us to shard and distribute out db across multiple instasnces or servers

How Industry Handles Sharding Existing Data
Sharding an empty database is easy. Sharding a live, production database with terabytes of data without causing downtime is a massive engineering feat. The industry standard process follows these phase-shifted steps:

Phase 1: Dual Writing You set up your new sharded database cluster alongside your old monolithic database. You modify your application code to write to both the old database and the new sharded database simultaneously. If a write to the new sharded DB fails, you log it but don't break the user experience. The old DB remains the "source of truth."

Phase 2: Historical Data Migration While dual-writing is active, you run a background migration script. This script copies all historical data from the old database into the new shards. Because dual-writing is active, any new changes to old records are updated correctly.

Phase 3: Validation and Reconciliation You run continuous background checks to compare the old database with the new sharded database. You fix any data discrepancies caused by the migration lag.

Phase 4: Read Flipping Once data is 100% synchronized, you change your application code to start reading from the new sharded database. The old database is still receiving writes just in case you need to roll back due to a bug.

Phase 5: Cutoff After days or weeks of stable performance, you turn off writes to the old database. You decommission the old monolith. The sharding migration is complete.

references
https://cloud.google.com/discover/what-is-database-sharding
https://aws.amazon.com/what-is/database-sharding/
