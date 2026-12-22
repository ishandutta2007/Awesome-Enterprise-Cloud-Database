# Awesome Enterprise Cloud Database

Top Enterprise Cloud Databases (Open-Source & SaaS/Hosted Platforms) 🌟 Star if you like it! 🌟

---

## SaaS / Hosted Platforms

| Database | Type / Model | Key Features | Starting Tier Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[MongoDB Atlas](https://www.mongodb.com/atlas)** | Document (NoSQL) | Multi-cloud, auto-scaling, Atlas Search, Vector Search | Flex tier from **$0.01/hr** (~$8–$30/mo max); Dedicated M10 from **$0.08/hr** (~$56–$60/mo) | **M0 Free Forever:** 512 MB storage, shared RAM & vCPU, no automated backups |
| **[Couchbase Capella](https://www.couchbase.com/products/capella/)** | Document / Key-Value | SQL++ queries, Full-Text & Vector Search, Mobile Sync | Basic tier from **$0.15/hr per node**; Developer Pro from **$0.35/hr per node** | **Free Forever:** 1 node, ~8 GB RAM, 10 GB storage, Community support |
| **[Azure Cosmos DB](https://azure.microsoft.com/en-us/products/cosmos-db)** | Multi-Model (NoSQL) | Global distribution, 99.999% SLA, Serverless & Provisioned | Manual throughput from **$0.008 per 100 RU/s/hr** (~$5.84/mo); Serverless **$0.25 per 1M RUs** + **$0.25/GB-mo** | **Free Forever (1 account/subscription):** 1,000 RU/s provisioned throughput + 25 GB transactional storage |
| **[Amazon DocumentDB](https://aws.amazon.com/documentdb/)** | Document (MongoDB-compatible) | AWS-native, decoupled storage & compute, Serverless option | `db.t4g.medium` from **$0.0756/hr**; Serverless from **$0.0822/DCU-hr** (min 0.5 DCU) + **$0.10/GB-mo** | **30-Day Free Trial (AWS Free Tier):** 750 hrs/mo of `db.t3.medium`, 30M I/O requests, 5 GB storage, 5 GB backup |
| **[CockroachDB Cloud](https://www.cockroachlabs.com/pricing/)** | Distributed SQL (NewSQL) | PostgreSQL-compatible, survivable, multi-region | Standard from **$0.18/hr** (2 vCPUs); Advanced (Dedicated) from **$0.60+/hr** (4 vCPUs) | **Basic Free Forever:** 50M Request Units (RUs)/mo, 10 GiB storage; **$400 free trial credit** for paid tiers |
| **[Redis Cloud](https://redis.io/cloud/)** | In-Memory Key-Value / Cache | Sub-millisecond latency, active-active geo-distribution, Vector Search | Essentials from **$5/mo** (~$0.007/hr) for 250 MB; Pro from **$200/mo** minimum | **Free Forever:** 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB/mo bandwidth |
| **[DataStax Astra DB](https://www.datastax.com/products/datastax-astra)** | Wide-Column / Vector (Cassandra) | Serverless Apache Cassandra, built-in vector search, zero-ops | Pay-As-You-Go from **$0/mo base** (usage-based RUs); managed baseline from **$83.30/mo** | **Free Forever:** $25–$30/mo credit allocation, up to 40–80 GB storage, max 5 serverless databases |
| **[YugabyteDB Aeon](https://www.yugabyte.com/cloud/)** | Distributed SQL (PostgreSQL-compatible) | High availability, multi-region, horizontal scaling | Standard from **$125/vCPU/mo**; Professional from **$167/vCPU/mo** | **Free Forever Sandbox:** 1 node (RF-1), 2 vCPU, 4 GB RAM, 10 GB storage, 15 connections; **14-day free trial** for Dedicated |
| **[SingleStore Helios](https://www.singlestore.com/cloud/)** | Distributed SQL / HTAP | Real-time analytics + transactions, vector & full-text search | Standard (`S-00`: 2 vCPU, 16 GB) from **$0.99/hr** + **$0.023/GB-mo** storage | **Free Shared Tier:** 1 GB compressed data (~4 GB total); **$500 free trial credits** for Standard tier |
| **[TiDB Cloud](https://www.pingcap.com/tidb-cloud/)** | Distributed SQL (MySQL-compatible HTAP) | Scales to zero, TiKV + TiFlash columnar analytics | Serverless pay-as-you-go from **$0.10/1M RUs** + **$0.20/GiB-mo** row storage; Dedicated from **~$0.44/hr** | **Serverless Free Forever (up to 5 instances):** 25 GiB row storage, 25 GiB columnar storage, 250M RUs/mo |

---

## Open-Source

| Database | Type / Model | Equivalent SaaS | Key Features | License |
| :--- | :--- | :--- | :--- | :--- |
| **[MongoDB Community Edition](https://github.com/mongodb/mongo)** | Document (NoSQL) | MongoDB Atlas | Flexible JSON-like documents, rich query language, replica sets, sharding | SSPL |
| **[Couchbase Server](https://github.com/couchbase/couchbase-server)** | Document / Key-Value | Couchbase Capella | Memory-first architecture, SQL++ (N1QL), built-in caching, mobile sync | BSL / Apache 2.0 |
| **[Apache Cassandra](https://github.com/apache/cassandra)** | Wide-Column (NoSQL) | DataStax Astra DB | Masterless ring architecture, linear scalability, tunable consistency | Apache 2.0 |
| **[ScyllaDB](https://github.com/scylladb/scylladb)** | Wide-Column (NoSQL) | DataStax Astra DB / DynamoDB | C++ rewrite of Cassandra, shard-per-core architecture, ultra-low latency | AGPLv3 |
| **[CockroachDB](https://github.com/cockroachdb/cockroach)** | Distributed SQL | CockroachDB Cloud | Raft consensus, serializable isolation, PostgreSQL wire protocol | BSL |
| **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** | Distributed SQL | YugabyteDB Aeon | PostgreSQL-compatible (YSQL) & Cassandra-compatible (YCQL), Raft-based | Apache 2.0 |
| **[TiDB](https://github.com/pingcap/tidb)** | Distributed SQL (HTAP) | TiDB Cloud | MySQL-compatible, decoupled compute/storage (TiKV), real-time analytics (TiFlash) | Apache 2.0 |
| **[Valkey](https://github.com/valkey-io/valkey)** / **[Redis](https://github.com/redis/redis)** | In-Memory Key-Value | Redis Cloud | Sub-millisecond caching, pub/sub, streams, Lua scripting | BSD-3-Clause (Valkey) |
| **[FerretDB](https://github.com/FerretDB/FerretDB)** | Document (MongoDB-compatible) | Amazon DocumentDB / MongoDB Atlas | Open-source MongoDB alternative built on top of PostgreSQL | Apache 2.0 |
| **[Vitess](https://github.com/vitessio/vitess)** | Distributed SQL (MySQL) | PlanetScale | Horizontal sharding for MySQL, connection pooling, Kubernetes-native | Apache 2.0 |
| **[Citus](https://github.com/citusdata/citus)** | Distributed SQL (PostgreSQL) | Azure Cosmos DB for PostgreSQL | PostgreSQL extension for horizontal sharding and distributed queries | AGPLv3 |
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** | Columnar OLAP | SingleStore (Analytics) | Real-time analytical queries, high compression, vectorized execution | Apache 2.0 |
