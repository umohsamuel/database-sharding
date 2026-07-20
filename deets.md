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

for a multi node citus instance, which is what we will focus more on in this guide, we will use the following docker compose configuration

```
services:
  master:
    container_name: "${PROJECT_NAME:-citus}_master"
    image: "citusdata/citus:14.1.0"
    ports: ["${COORDINATOR_EXTERNAL_PORT:-5433}:5432"]
    labels: ["com.citusdata.role=Master"]
    environment: &AUTH
      POSTGRES_USER: "${POSTGRES_USER:-postgres}"
      POSTGRES_PASSWORD: "${POSTGRES_PASSWORD}"
      PGUSER: "${POSTGRES_USER:-postgres}"
      PGPASSWORD: "${POSTGRES_PASSWORD}"
      POSTGRES_HOST_AUTH_METHOD: "${POSTGRES_HOST_AUTH_METHOD:-trust}"
  worker:
    image: "citusdata/citus:14.1.0"
    labels: ["com.citusdata.role=Worker"]
    environment: *AUTH

```

Citus has a built-in initialization script in its official Docker image. When launched via Docker Compose with these specific labels `com.citusdata.role`, the coordinator automatically detects and registers worker1 and .. for you.

we can build and run it with

```
docker compose up
```

We can scale up dynamically, so if we want to spin up a third or fourth worker machine on the fly, you don't even need to edit the file. Just run:

```
docker compose up -d --scale worker=3
```

where 3 is the number of total number of workers you want to have

after adding new worker nodes, we always have to register them so citus registers them and knows that they are ready to hold data

in order to do this, we have to first connect to our master node (coordinator)
so lets run pg interactive termincal on our coordinator container

```
docker compose exec master psql -U postgres

```

great, now we can register our workers

```
SELECT citus_add_node('db-sharding-worker-1', 5432);
SELECT citus_add_node('db-sharding-worker-2', 5432);
SELECT citus_add_node('db-sharding-worker-3', 5432);

```

so say we added 5, we will register 5

note that the `db-sharding` prefix i added was neccessary cause docker will usubally prefix your containner with the folder-name.

so in order to showcase the functionally of this like db sharding setup, lets try to work with some sort of real world scenario

so say we have an ecommerce multitenant applicationn with multiple independent tenants but they share the same database infrastructure, that we want to distribute our database for

so to scale this we have to use some sort of hash based distribution, hopefully with the right shard key. so say there is some shared tenant_id or company_id in this our supposed multitenant application, we can use that as our shard key

By using company_id as the shard key across all operational tables, Citus guarantees that all data belonging to a specific company (its users, its products, and its orders) is physically co-located on the exact same worker node.

so now that we are in our master node, and we have registered our workers

we can create our core tables right in our master node, which will then handle shardinng for us

please note this is an extra simplified example to give a working demo but maintain understanding of this guide

```


-- 1. Create Tenant Table
CREATE TABLE companies (
    company_id INT PRIMARY KEY,
    company_name TEXT NOT NULL
);

-- Create the Orders Table (Scoped to the tenant via company_id)
CREATE TABLE orders (
    company_id INT NOT NULL,
    order_id INT NOT NULL,
    user_id INT NOT NULL,
    status_id INT NOT NULL, -- References our global status table
    order_amount NUMERIC(10,2) NOT NULL,
    PRIMARY KEY (company_id, order_id)
);

-- 2. Create Global Order Reference Table
CREATE TABLE order_statuses (
    status_id INT PRIMARY KEY,
    status_name TEXT NOT NULL
);

-- 3. Create Tenant-Scoped Users Table
CREATE TABLE users (
    company_id INT NOT NULL,
    user_id INT NOT NULL,
    username TEXT NOT NULL,
    PRIMARY KEY (company_id, user_id)
);

-- 4. Create Tenant-Scoped Products Table
CREATE TABLE products (
    company_id INT NOT NULL,
    product_id INT NOT NULL,
    product_name TEXT NOT NULL,
    price NUMERIC(10,2) NOT NULL,
    PRIMARY KEY (company_id, product_id)
);

```

Tell Citus How to Shard and Replicate

now that we have created our core tables, we have to tell citus how to shard and replicate across our worker nodes

we will distribute our tenant-data tables using company_id as the hash key, and also set order_statuses as a reference copy on every node.

why do we create a reference table?

How Citus Optimizes JOINs via Reference Tables

A Reference Table bypasses this completely. It is designed for relatively small, slowly-changing dimension data (like user roles, subscription tiers, country codes, or store categories). When you mark a table as a reference table, Citus physically replicates a full copy of that entire table to every single worker node.

- i should explain more and also expl;ain why we create_distributed_table

```
-- Replicate order_statuses to ALL nodes
SELECT create_reference_table('order_statuses');

-- Shard data based on the Hash of company_id
SELECT create_distributed_table('companies', 'company_id');
SELECT create_distributed_table('users', 'company_id');
SELECT create_distributed_table('products', 'company_id');
SELECT create_distributed_table('orders', 'company_id');
```

Multi-Tenant Seed Data

so now we will populate our cluster with some dummy companies along with some global order status entries and orders ad tenant users

```
-- Global Lookups
INSERT INTO order_statuses VALUES (1, 'Pending'), (2, 'Shipped'), (3, 'Delivered');

-- Company Tenants
INSERT INTO companies VALUES (1, 'EbaMart'), (2, 'FufuHub'), (3, 'GymGear');

-- Multi-Tenant Users scattered across companies
INSERT INTO users (company_id, user_id, username) VALUES
(1, 101, 'Alice'),   -- EbaMart Customer
(2, 201, 'Bob'),     -- FufuHub Customer
(1, 102, 'Charlie'), -- EbaMart Customer
(3, 301, 'David'),   -- GymGear Customer
(2, 202, 'Eve');     -- FufuHub Customer

INSERT INTO orders (company_id, order_id, user_id, status_id, order_amount) VALUES
(1, 5001, 101, 1, 150.00),  -- EbaMart order: Pending
(1, 5002, 102, 3, 45.00),   -- TechMart order: Delivered
(2, 6001, 201, 2, 99.00),   -- FufuHub order: Shipped
(2, 6002, 202, 1, 250.00);  -- FufuHub order: Pending


```

we can now verify the layout and node placement to see where they are added to and display it by running

```
SELECT
    u.company_id,
    u.user_id,
    u.username,
    s.shardid,
    s.nodename
FROM users u
JOIN citus_shards s
  ON s.shardid = get_shard_id_for_distribution_column('users', u.company_id)
ORDER BY u.company_id;
```

and also

```
EXPLAIN (VERBOSE, COSTS OFF)
SELECT o.order_id, o.order_amount, s.status_name
FROM orders o
JOIN order_statuses s ON o.status_id = s.status_id
WHERE o.company_id = 1;
```

and check the active worker nodes with

```
SELECT master_get_active_worker_nodes();
```

so from here, anytime we dynammically scale or add a new worker node to our master, we have to run

```
SELECT * FROM citus_rebalance_start();
```

cause when we add new nodes, they dont automatically get distributed the data from the other works by the master, we have to actually balannce the load and move a subset of our tenants data over to the brand new worker servers dynamically without taking the database offline, so we must run the Citus Shard Rebalancer provided above

this is in docker for testing and development. in production the case is a little differnt with diferent vm instances and we want to distribute across it

we must first channge how network addressiogn and orchestration work

In a local setup, Docker Compose handles networking automatically because everything shares a single machine loop. On production VMs, each container must be bound to the public or private IP address of its physical host machine, and you must enforce strict firewall security.

1. Spin up your vms

so whatever cloud providers your using spin up your vms so in a case say we did spin up 4 vms

we will have :

VM 1 (Coordinator Node): Private IP 10.0.0.10
VM 2 (Worker Node 1): Private IP 10.0.0.11
VM 3 (Worker Node 2): Private IP 10.0.0.12
VM 4 (Worker Node 3): Private IP 10.0.0.13

i used random ips, but you should have your real vms private ips

next you will install docker and docker compose any other thing you usually install

You will no longer use a single master compose file. Instead, you deploy an isolated, optimized compose layout on each corresponding VM instance.

On VM 1: The Coordinator InstanceCreate a docker-compose.yml file specifically tailored to map the Postgres engine port directly out to the host VM network interface:

```
services:
  master:
    container_name: "citus_coordinator"
    image: "citusdata/citus:14.1.0"
    ports:
      - "5432:5432"
    restart: always
    environment:
      POSTGRES_USER: "citus_admin"
      POSTGRES_PASSWORD: "YOUR_SUPER_SECURE_PRODUCTION_PASSWORD"
      PGUSER: "citus_admin"
      PGPASSWORD: "YOUR_SUPER_SECURE_PRODUCTION_PASSWORD"
      POSTGRES_HOST_AUTH_METHOD: "scram-sha-256"
    volumes:
      - coordinator_data:/var/lib/postgresql/data

volumes:
  coordinator_data:

```

On VMs 2, 3, and 4: The Worker InstancesEvery worker VM gets its own standalone compose file. Notice we expose port 5432 on the workers too, because the coordinator node needs a direct network pipe to talk to them:

```

services:
  worker:
    container_name: "citus_worker"
    image: "citusdata/citus:14.1.0"
    ports:
      - "5432:5432"
    restart: always
    environment:
      POSTGRES_USER: "citus_admin"
      POSTGRES_PASSWORD: "YOUR_SUPER_SECURE_PRODUCTION_PASSWORD"
      PGUSER: "citus_admin"
      PGPASSWORD: "YOUR_SUPER_SECURE_PRODUCTION_PASSWORD"
      POSTGRES_HOST_AUTH_METHOD: "scram-sha-256"
    volumes:
      - worker_data:/var/lib/postgresql/data

volumes:
  worker_data:

```

Configure Network Firewall Security (Crucial)Since you are running across independent cloud instances, your cloud platform's Security Groups / Firewalls (like AWS Security Groups or ufw on Ubuntu) must be strictly configured to prevent public database scanning.

On the Coordinator VM (VM 1): Allow inbound TCP traffic on port 5432 from Anywhere (0.0.0.0/0) only if your external application servers need public access. If your application servers are in the same VPC, restrict inbound port 5432 access exclusively to your app servers' IP subnet range.

On the Worker VMs (VMs 2, 3, 4): Allow inbound TCP traffic on port 5432 EXCLUSIVELY from the Coordinator's Private IP (10.0.0.10). Block all other inbound network requests to the workers. They should never be exposed to the internet.

next log in to each vm and run the containers

```
docker compose up -d
```

Once all containers are healthy, access the interactive SQL interface on VM 1 (the coordinator node):

```
docker compose exec master psql -U citus_admin
```

Register your external worker instances using their physical Private VPC IP addresses:

```
SELECT citus_add_node('10.0.0.11', 5432); -- Register Worker VM 2
SELECT citus_add_node('10.0.0.12', 5432); -- Register Worker VM 3
SELECT citus_add_node('10.0.0.13', 5432); -- Register Worker VM 4
```

verify everyhting works

```
SELECT * FROM master_get_active_worker_nodes();
```

lastly, Configure Production Password Authentication

Because we updated POSTGRES_HOST_AUTH_METHOD to scram-sha-256 for security, your instances will require passwords to authenticate cross-node.

so we must add a postgres password passfile on the coordinator conntainer

```
docker compose exec master bash -c "echo '*:*:*:citus_admin:YOUR_SUPER_SECURE_PRODUCTION_PASSWORD' >> /var/lib/postgresql/.pgpass && chmod 600 /var/lib/postgresql/.pgpass"
```

surely you will know to replace YOUR_SUPER_SECURE_PRODUCTION_PASSWORD with your password

heres a detailed documentation of citus multinode installation and setup for reference" https://docs.citusdata.com/en/v13.0/installation/multi_node_debian.html

references
https://cloud.google.com/discover/what-is-database-sharding
https://aws.amazon.com/what-is/database-sharding/
docker compose setup https://github.com/citusdata/docker/blob/master/docker-compose.yml
