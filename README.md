<p align="center">
  <img src="./assets/banner.svg" alt="Awesome Enterprise Cloud Databases Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <img src="https://img.shields.io/badge/Category-Cloud%20Databases-0ea5e9?style=for-the-badge" alt="Cloud Databases" />
  <img src="https://img.shields.io/badge/Focus-Open%20Source%20%26%20DBaaS-10b981?style=for-the-badge" alt="Open Source & DBaaS" />
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ☁️ Awesome Enterprise Cloud Databases

A curated, SEO-friendly directory of **enterprise cloud databases**, **Database-as-a-Service (DBaaS)** platforms, **distributed SQL (NewSQL)** engines, **NoSQL** systems, **HTAP** databases, and **open-source cloud database** alternatives. Compare starting tier pricing, forever-free tier limits, free trials, company scale, and GitHub community adoption at a glance. 🌟

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🔓 Open-Source Cloud Databases](#-open-source-cloud-databases)

---

## 📊 Sector Overview & Market Dynamics

The global **Cloud Database and DBaaS market** is valued at approximately **$24B–$25B in 2025** and is projected to reach **$28B–$29.5B in 2026** (growing at ~17%–25% CAGR), driven by enterprise cloud-native migration, real-time analytics, and AI/vector workloads. The sector is **moderately concentrated at the top**—with hyperscalers (AWS, Microsoft Azure, GCP) and legacy giants dominating core infrastructure spend—while remaining **highly fragmented at the application layer** across specialized distributed SQL, NoSQL, and open-source engines.

---

## ☁️ SaaS / Hosted Platforms

*Sorted by **Company Size (Revenue / Valuation)** descending.*

| Database | Company Size (Revenue / Valuation) | Type / Model | Key Features | Starting Tier Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Azure Cosmos DB](https://azure.microsoft.com/en-us/products/cosmos-db)** | **Microsoft** (~$3T+ Market Cap / ~$245B+ Revenue) | Multi-Model (NoSQL) | Global distribution, 99.999% SLA, Serverless & Provisioned | Manual throughput from **$0.008 per 100 RU/s/hr** (~$5.84/mo); Serverless **$0.25 per 1M RUs** + **$0.25/GB-mo** | **Free Forever (1 account/subscription):** 1,000 RU/s provisioned throughput + 25 GB transactional storage |
| **[Amazon DocumentDB](https://aws.amazon.com/documentdb/)** | **Amazon** (~$2.3T+ Market Cap / ~$638B+ Revenue) | Document (MongoDB-compatible) | AWS-native, decoupled storage & compute, Serverless option | `db.t4g.medium` from **$0.0756/hr**; Serverless from **$0.0822/DCU-hr** (min 0.5 DCU) + **$0.10/GB-mo** | **30-Day Free Trial (AWS Free Tier):** 750 hrs/mo of `db.t3.medium`, 30M I/O requests, 5 GB storage, 5 GB backup |
| **[DataStax Astra DB](https://www.datastax.com/products/datastax-astra)** | **IBM / DataStax** (~$200B+ Market Cap; acquired by IBM in 2025; prior $1.6B val / ~$210M–$250M ARR) | Wide-Column / Vector (Cassandra) | Serverless Apache Cassandra, built-in vector search, zero-ops | Pay-As-You-Go from **$0/mo base** (usage-based RUs); managed baseline from **$83.30/mo** | **Free Forever:** $25–$30/mo credit allocation, up to 40–80 GB storage, max 5 serverless databases |
| **[MongoDB Atlas](https://www.mongodb.com/atlas)** | **MongoDB** (~$21B–$27B Market Cap / ~$2.46B FY26 Revenue) | Document (NoSQL) | Multi-cloud, auto-scaling, Atlas Search, Vector Search | Flex tier from **$0.01/hr** (~$8–$30/mo max); Dedicated M10 from **$0.08/hr** (~$56–$60/mo) | **M0 Free Forever:** 512 MB storage, shared RAM & vCPU, no automated backups |
| **[CockroachDB Cloud](https://www.cockroachlabs.com/pricing/)** | **Cockroach Labs** ($5B Valuation / ~$100M–$160M Est. Revenue) | Distributed SQL (NewSQL) | PostgreSQL-compatible, survivable, multi-region | Standard from **$0.18/hr** (2 vCPUs); Advanced (Dedicated) from **$0.60+/hr** (4 vCPUs) | **Basic Free Forever:** 50M Request Units (RUs)/mo, 10 GiB storage; **$400 free trial credit** for paid tiers |
| **[TiDB Cloud](https://www.pingcap.com/tidb-cloud/)** | **PingCAP** ($3B Valuation / ~$70M+ Est. Revenue) | Distributed SQL (MySQL-compatible HTAP) | Scales to zero, TiKV + TiFlash columnar analytics | Serverless pay-as-you-go from **$0.10/1M RUs** + **$0.20/GiB-mo** row storage; Dedicated from **~$0.44/hr** | **Serverless Free Forever (up to 5 instances):** 25 GiB row storage, 25 GiB columnar storage, 250M RUs/mo |
| **[Redis Cloud](https://redis.io/cloud/)** | **Redis** (~$1.2B–$2B Valuation / $300M+ ARR) | In-Memory Key-Value / Cache | Sub-millisecond latency, active-active geo-distribution, Vector Search | Essentials from **$5/mo** (~$0.007/hr) for 250 MB; Pro from **$200/mo** minimum | **Free Forever:** 30 MB memory, 100 ops/sec, 30 concurrent connections, 5 GB/mo bandwidth |
| **[Couchbase Capella](https://www.couchbase.com/products/capella/)** | **Couchbase** ($1.5B Acquisition Valuation / ~$250M–$260M ARR) | Document / Key-Value | SQL++ queries, Full-Text & Vector Search, Mobile Sync | Basic tier from **$0.15/hr per node**; Developer Pro from **$0.35/hr per node** | **Free Forever:** 1 node, ~8 GB RAM, 10 GB storage, Community support |
| **[SingleStore Helios](https://www.singlestore.com/cloud/)** | **SingleStore** ($1.3B Valuation / $123M+ ARR) | Distributed SQL / HTAP | Real-time analytics + transactions, vector & full-text search | Standard (`S-00`: 2 vCPU, 16 GB) from **$0.99/hr** + **$0.023/GB-mo** storage | **Free Shared Tier:** 1 GB compressed data (~4 GB total); **$500 free trial credits** for Standard tier |
| **[YugabyteDB Aeon](https://www.yugabyte.com/cloud/)** | **Yugabyte** ($1.3B Valuation / ~$45M–$112M Est. Revenue) | Distributed SQL (PostgreSQL-compatible) | High availability, multi-region, horizontal scaling | Standard from **$125/vCPU/mo**; Professional from **$167/vCPU/mo** | **Free Forever Sandbox:** 1 node (RF-1), 2 vCPU, 4 GB RAM, 10 GB storage, 15 connections; **14-day free trial** for Dedicated |

---

## 🔓 Open-Source Cloud Databases

*Sorted by **GitHub_Stars** descending.*

| Database | GitHub_Stars | Type / Model | Equivalent SaaS | Key Features | License |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **[Redis](https://github.com/redis/redis)** | [![GitHub_Stars](https://img.shields.io/github/stars/redis/redis?style=social&color=white)](https://github.com/redis/redis/stargazers) | In-Memory Key-Value | Redis Cloud | Sub-millisecond caching, pub/sub, streams, Lua scripting | RSALv2 / SSPLv1 |
| **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** | [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers) | Columnar OLAP | ClickHouse Cloud / SingleStore | Real-time analytical queries, high compression, vectorized execution | Apache 2.0 |
| **[TiDB](https://github.com/pingcap/tidb)** | [![GitHub_Stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers) | Distributed SQL (HTAP) | TiDB Cloud | MySQL-compatible, decoupled compute/storage (TiKV), real-time analytics (TiFlash) | Apache 2.0 |
| **[SurrealDB](https://github.com/surrealdb/surrealdb)** | [![GitHub_Stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers) | Multi-Model (Document, Graph, SQL) | SurrealDB Cloud | Real-time queries, embedded & distributed modes, SurrealQL | BSL 1.1 |
| **[CockroachDB](https://github.com/cockroachdb/cockroach)** | [![GitHub_Stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers) | Distributed SQL | CockroachDB Cloud | Raft consensus, serializable isolation, PostgreSQL wire protocol | BSL |
| **[MongoDB Community](https://github.com/mongodb/mongo)** | [![GitHub_Stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers) | Document (NoSQL) | MongoDB Atlas | Flexible JSON-like documents, rich query language, replica sets, sharding | SSPL |
| **[Valkey](https://github.com/valkey-io/valkey)** | [![GitHub_Stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers) | In-Memory Key-Value | AWS ElastiCache / Redis Cloud | Linux Foundation-backed open-source Redis fork, high-performance caching | BSD-3-Clause |
| **[PostgreSQL](https://github.com/postgres/postgres)** | [![GitHub_Stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers) | Relational (RDBMS) | Amazon RDS / Neon / Supabase | ACID compliance, extensibility (pgvector, PostGIS), JSONB | PostgreSQL License |
| **[Vitess](https://github.com/vitessio/vitess)** | [![GitHub_Stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers) | Distributed SQL (MySQL) | PlanetScale | Horizontal sharding for MySQL, connection pooling, Kubernetes-native | Apache 2.0 |
| **[QuestDB](https://github.com/questdb/questdb)** | [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers) | Time-Series SQL | QuestDB Cloud | High-throughput ingestion, SQL with time-series extensions, SIMD | Apache 2.0 |
| **[Apache Doris](https://github.com/apache/doris)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers) | MPP Analytical (OLAP) | SelectDB / SingleStore | High-concurrency point queries + real-time analytics, MySQL protocol | Apache 2.0 |
| **[ScyllaDB](https://github.com/scylladb/scylladb)** | [![GitHub_Stars](https://img.shields.io/github/stars/scylladb/scylladb?style=social&color=white)](https://github.com/scylladb/scylladb/stargazers) | Wide-Column (NoSQL) | ScyllaDB Cloud / Astra DB | C++ rewrite of Cassandra, shard-per-core architecture, ultra-low latency | AGPLv3 |
| **[Citus](https://github.com/citusdata/citus)** | [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers) | Distributed SQL (PostgreSQL) | Azure Cosmos DB for PostgreSQL | PostgreSQL extension for horizontal sharding and distributed queries | AGPLv3 |
| **[StarRocks](https://github.com/StarRocks/starrocks)** | [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers) | MPP Analytical (OLAP) | CelerData | Sub-second lakehouse analytics, vectorized engine, MySQL-compatible | Apache 2.0 |
| **[FerretDB](https://github.com/FerretDB/FerretDB)** | [![GitHub_Stars](https://img.shields.io/github/stars/FerretDB/FerretDB?style=social&color=white)](https://github.com/FerretDB/FerretDB/stargazers) | Document (MongoDB-compatible) | Amazon DocumentDB / MongoDB Atlas | Open-source MongoDB alternative built on top of PostgreSQL | Apache 2.0 |
| **[YugabyteDB](https://github.com/yugabyte/yugabyte-db)** | [![GitHub_Stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers) | Distributed SQL | YugabyteDB Aeon | PostgreSQL-compatible (YSQL) & Cassandra-compatible (YCQL), Raft-based | Apache 2.0 |
| **[Apache Cassandra](https://github.com/apache/cassandra)** | [![GitHub_Stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers) | Wide-Column (NoSQL) | DataStax Astra DB | Masterless ring architecture, linear scalability, tunable consistency | Apache 2.0 |
| **[MariaDB](https://github.com/MariaDB/server)** | [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers) | Relational (RDBMS) | MariaDB SkySQL | Drop-in MySQL replacement, Galera Cluster, ColumnStore | GPLv2 |
| **[CrateDB](https://github.com/crate/crate)** | [![GitHub_Stars](https://img.shields.io/github/stars/crate/crate?style=social&color=white)](https://github.com/crate/crate/stargazers) | Distributed SQL (Time-Series/JSON) | CrateDB Cloud | Hybrid SQL + NoSQL, real-time full-text search & time-series analytics | Apache 2.0 |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Cloud-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Cloud-Database&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Enterprise Cloud Databases**! 🙏 If you found this repository helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing your favorite cloud databases
- 📢 **Sharing** it with your network

You can also support my work by buying me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** ☕.
