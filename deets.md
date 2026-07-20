db sharding

Database sharding is a strategy used to solve scalability issues in applications that have a massive amount of data. It involves splitting data into smaller chunks called shards. Each shard is stored on a separate database server instance, effectively spreading the data, and the workload, across multiple machines.

why is it important to shard data and when do we do this?
As an application grows, the number of application users and the amount of data it stores increase over time. At a certain limit when the data volume becomes too large and too many users attempt to use the application, the database becomes a bottleneck, the application slows down and affects the users experience. db sharding is one of the methods we can use to solve this problem.

db sharding vs db partitioning?
sharding and partitioning are both techniques to divide and scale large databases. Sharding distributes data across multiple servers, while partitioning splits database tables into smaller and manageable segments within one server.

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

1. Cardinality: This refers to the number of unique values a key can have. You want a key with high cardinality (like a User ID), not low cardinality (like "Gender" or "State"), so the data can be split into many small chunks.

2. Frequency: You must avoid keys where one specific value appears too often. For example, if you shard by "City" and 80% of your users live in New York, the "New York" shard will be overloaded.

3. Monotonic change: is the rate of change of the shard key. A monotonically increasing or decreasing shard key results in unbalanced shards. For example, a feedback database is split into three different physical shards as follows:

Shard A stores feedback from customers who have made 0–10 purchases.
Shard B stores feedback from customers who have made 11–20 purchases.
Shard C stores feedback from customers who have made 21 or more purchases.
As the business grows, customers will make more than 21 or more purchases. The application stores their feedback in Shard C. This results in an unbalanced shard because Shard C contains more feedback records than other shards.

Challenges of sharding
While sharding solves massive scale requirements, it introduces significant technical and operational trade-offs.

1. Data hotspots: Even with a hash function, uneven traffic can create "hotspots" where one server becomes overloaded by a small group of highly active users while other shards remain underutilized.

2. Performance regression: Queries that don't use the shard key require the system to "scatter-gather" across every server. Similarly, cross-shard joins are computationally expensive because the application must pull and merge data from multiple physical locations.

3. Operational complexity: Managing a sharded environment increases the difficulty of routine tasks. Schema updates, backups, and point-in-time recovery must be coordinated across multiple independent instances.

4. Transactional consistency: Many sharded architectures struggle to support ACID transactions across different shards. This often forces developers to manage complex "partial failure" scenarios or rely on eventual consistency models.

so how can we shard our pg database: introducing citus
Citus is an open-source extension that transforms standard PostgreSQL into a distributed database. Instead of being limited to a single server, Citus allows your database to scale horizontally across multiple machines.

Migrating a traditional, monolithic PostgreSQL database to a distributed, sharded database later in its life is incredibly difficult. You have to change your schema, rewrite queries, and alter how your application connects to the database.

You can start using Citus on a single node, using a distributed data model from the beginning so you build and model your application that is easy to scale out horizontally. When your Postgres workload needs to scale, it’s easy to add worker nodes to the Citus database cluster, and/or to scale up the coordinator and worker nodes in your cluster.

how citus works:
Sharding: It breaks down large tables into smaller, manageable chunks (shards) and spreads them across multiple servers.

The Coordinator Node: When you ask your database a question, Citus directs your request to the right servers, gathers the answers, and combines them for your application.

By using Citus on a single node from day one:
You design your tables with Distribution Keys immediately.
Your application code is written to query a distributed database.
The Transition: When your data outgrows that single machine, you don't rewrite a single line of application code. You simply spin up new worker machines, and Citus moves the existing shards over to the new hardware while the application keeps running.

how would we run this?

so to run a single node citus instance

we can use run:

```
docker run --name citus_standalone -p 5432:5432 -e POSTGRES_PASSWORD=<postgres_password> citusdata/citus
```

so we will use a docker compose

paste docker comepose later here

Citus has a built-in initialization script in its official Docker image. When launched via Docker Compose with these specific labels `com.citusdata.role`, the coordinator automatically detects and registers worker1 and worker2 for you.

run with

```
docker-compose -p citus up
```

Scale up dynamically If you want to spin up a third or fourth worker machine on the fly, you don't even need to edit the file. Just run:

```
docker-compose -p citus up --scale worker=5
```

and checkn with

```
SELECT master_get_active_worker_nodes();
```

docker compose setup https://github.com/citusdata/docker/blob/master/docker-compose.yml

this is in docker for testing. how to do it in a real world scenario with diferent vm instances and we want to distribute across it?

1. Provision the new machine: Spin up a new vm instance and install PostgreSQL along with the Citus open-source extension
2. Connect to the Coordinator Node
3. Register the new worker: Run the citus_add_node() function inside the coordinator. This tells the coordinator that a new machine is available to hold data:

```
SELECT * FROM citus_add_node('worker-node-internal-ip', 5432);
```

4. Rebalance your existing shards: When you add a new machine, your data doesn't move automatically right away (to prevent accidental network spikes). To distribute your existing data onto the brand-new worker machine, run the citus_rebalance_start() function:

```
SELECT * FROM citus_rebalance_start();
```

Citus will move the shards from the coordinator (or older workers) to the new worker machine in the background with zero application downtime.

we will use a hash kini,

```
USER@bigSam MINGW64 ~/Documents/Github/db-sharding (master)
$ docker compose exec master psql -U postgres -c "SELECT citus_add_node('db-sharding-worker-1', 5432);"
docker compose exec master psql -U postgres -c "SELECT citus_add_node('db-sharding-worker-2', 5432);"
docker compose exec master psql -U postgres -c "SELECT citus_add_node('db-sharding-worker-3', 5432);"
 citus_add_node
----------------
              4
(1 row)

 citus_add_node
----------------
              5
(1 row)

 citus_add_node
----------------
              6
(1 row)


USER@bigSam MINGW64 ~/Documents/Github/db-sharding (master)
$ docker compose exec master psql -U postgres -c "SELECT * FROM citus_get_active_worker_nodes();"
      node_name       | node_port
----------------------+-----------
 db-sharding-worker-3 |      5432
 db-sharding-worker-1 |      5432
 db-sharding-worker-2 |      5432
(3 rows)


USER@bigSam MINGW64 ~/Documents/Github/db-sharding (master)
$ docker compose exec master psql -U postgres
psql (18.4 (Debian 18.4-1.pgdg13+1))
Type "help" for help.

postgres=# -- 1. Create a regular table
CREATE TABLE users (
    user_id INT PRIMARY KEY,
    username TEXT NOT NULL,
    signup_date DATE NOT NULL
);

-- 2. Tell Citus to distribute rows across workers based on hash of user_id
SELECT create_distributed_table('users', 'user_id');
CREATE TABLE
 create_distributed_table
--------------------------

(1 row)

postgres=# INSERT INTO users VALUES (1, 'Alice', '2026-01-01');
INSERT INTO users VALUES (2, 'Bob', '2026-02-01');
INSERT INTO users VALUES (3, 'Charlie', '2026-03-01');
INSERT INTO users VALUES (4, 'David', '2026-04-01');
INSERT INTO users VALUES (5, 'Eve', '2026-05-01');
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
INSERT 0 1
postgres=# SELECT nodename, count(*)
FROM citus_shards cs
JOIN citus_placement_info() cpi ON cs.shardid = cpi.shardid
GROUP BY nodename;
ERROR:  function citus_placement_info() does not exist
LINE 3: JOIN citus_placement_info() cpi ON cs.shardid = cpi.shardid
             ^
HINT:  No function matches the given name and argument types. You might need to add explicit type casts.
postgres=# SELECT shardid, shard_size, nodename
FROM citus_shards
WHERE table_name = 'users'::regclass;
postgres=# SELECT shardid, shard_size, nodename
FROM citus_shards
WHERE table_name = 'users'::regclass;
postgres=# SELECT nodename, count(*)
FROM citus_shards
WHERE table_name = 'users'::regclass
GROUP BY nodename;
       nodename       | count
----------------------+-------
 db-sharding-worker-1 |    11
 db-sharding-worker-2 |    11
 db-sharding-worker-3 |    10
(3 rows)

postgres=# SELECT
    u.user_id,
    u.username,
    s.shardid,
    s.nodename
FROM users u
JOIN citus_shards s
  ON s.shardid = get_shard_id_for_distribution_column('users', u.user_id);
postgres=# SELECT
    u.user_id,
    u.username,
    s.shardid,
    s.nodename
FROM users u
JOIN citus_shards s
  ON s.shardid = get_shard_id_for_distribution_column('users', u.user_id);
 user_id | username | shardid |       nodename
---------+----------+---------+----------------------
       1 | Alice    |  102009 | db-sharding-worker-2
       5 | Eve      |  102014 | db-sharding-worker-1
       4 | David    |  102016 | db-sharding-worker-3
       3 | Charlie  |  102023 | db-sharding-worker-1
       2 | Bob      |  102032 | db-sharding-worker-1
(5 rows)

postgres=#
```

```
postgres=# SELECT
    u.user_id,
    u.username,
    s.shardid,
    s.nodename
FROM users u
JOIN citus_shards s
  ON s.shardid = get_shard_id_for_distribution_column('users', u.user_id);
 user_id | username | shardid |       nodename
---------+----------+---------+----------------------
       1 | Alice    |  102009 | db-sharding-worker-2
       5 | Eve      |  102014 | db-sharding-worker-1
       4 | David    |  102016 | db-sharding-worker-3
       3 | Charlie  |  102023 | db-sharding-worker-1
       2 | Bob      |  102032 | db-sharding-worker-1
(5 rows)

```

How Citus Optimizes JOINs via Reference Tables

A Reference Table bypasses this completely. It is designed for relatively small, slowly-changing dimension data (like user roles, subscription tiers, country codes, or store categories). When you mark a table as a reference table, Citus physically replicates a full copy of that entire table to every single worker node.

heres a detailed documentation of citus multinode installation and setup for reference" https://docs.citusdata.com/en/v13.0/installation/multi_node_debian.html

references
https://cloud.google.com/discover/what-is-database-sharding
https://aws.amazon.com/what-is/database-sharding/
