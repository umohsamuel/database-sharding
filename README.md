# Database Sharding in PostgreSQL with Citus

This repository contains the companion code and Docker setup for the article: 
**[Horizontally Scaling PostgreSQL: Database Sharding with Citus](https://www.umohsg.com/blog/horizontally-scaling-postgresql-database-sharding-with-citus-8e725d3e-a77b-4938-8ea6-e7790953dc7a)**.

## Overview

This project provides a ready-to-use local cluster environment to simulate a distributed, multi-tenant PostgreSQL architecture. It uses **Citus** to horizontally shard data across multiple worker nodes, orchestrated seamlessly by Docker Compose.

## Prerequisites
- Docker
- Docker Compose

## Quick Start

1. **Spin up the cluster in the background:**
   ```bash
   docker compose up -d
   ```

2. **(Optional) Scale the worker nodes dynamically:**
   By default, Docker Compose will spin up one coordinator (master) and one worker. You can easily scale the cluster on the fly without editing the compose file:
   ```bash
   docker compose up -d --scale worker=3
   ```

3. **Access the Coordinator (Master) Node:**
   Drop into the interactive Postgres terminal on the master node:
   ```bash
   docker compose exec master psql -U postgres
   ```

4. **Register your workers:**
   Once inside the `psql` terminal, you must register the worker instances with the Citus coordinator so it knows they are ready to receive data:
   ```sql
   SELECT citus_add_node('db-sharding-worker-1', 5432);
   SELECT citus_add_node('db-sharding-worker-2', 5432);
   SELECT citus_add_node('db-sharding-worker-3', 5432);
   ```
   *(Note: Adjust the number of registration commands based on how many workers you scaled to in Step 2).*

From here, you can follow along with the article to create distributed tables, insert multi-tenant seed data, and explore how query execution plans (`EXPLAIN`) route traffic across the cluster!

## Read the Full Guide

For a complete, step-by-step walkthrough of how the sharding mechanisms work under the hood, how to choose an optimized shard key, and how to migrate this local Docker setup into a production environment across physical virtual machines, check out the full article on the blog:

🔗 **[Read the Full Article Here](https://www.umohsg.com/blog/horizontally-scaling-postgresql-database-sharding-with-citus-8e725d3e-a77b-4938-8ea6-e7790953dc7a)**
