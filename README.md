<p align="center">
  <img src="assets/banner.svg" alt="Awesome Self-Managed Enterprise Database Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🗄️ Awesome-Self-Managed-Enterprise-Database

## 🚀 Top Self-Managed Enterprise Database Ecosystem



**Curated List of Commercial/Enterprise Platforms & Open-Source GitHub Projects**  

*Focused on Enterprise Relational (RDBMS), Distributed NewSQL, Document/NoSQL, Wide-Column, Multi-Model & High-Availability Kubernetes Database Operators*  

**Last updated: December 2026**



This repository tracks notable **commercial/enterprise platforms** and **open-source projects** for **Self-Managed Enterprise Databases**. These battle-tested data engines power mission-critical OLTP and HTAP workloads on-premise, in private data centers, and on self-managed Kubernetes clusters—offering ACID transactions, horizontal sharding, multi-region replication, enterprise security, and high availability.



**Examples** include MongoDB Enterprise Advanced, Couchbase Enterprise, Oracle Database / Autonomous Database, IBM Db2, Microsoft SQL Server, SAP HANA, CockroachDB, YugabyteDB, SingleStore, and DataStax Enterprise (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for enterprise-grade open-source relational databases, distributed SQL (NewSQL) engines, document & wide-column NoSQL databases, high-availability PostgreSQL/MySQL clustering suites, and production Kubernetes database operators — ideal for database architects, DBAs, SREs, and platform engineers.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The global enterprise database management system (DBMS) market is estimated at **~$100B+ annually** and continues to grow steadily with cloud-native, AI/vector, and distributed SQL adoption. The sector is **moderately fragmented**: legacy RDBMS incumbents (Microsoft, Oracle, IBM, SAP) still command the largest enterprise revenue share, while specialized distributed SQL, NoSQL, and open-source/Kubernetes-native challengers actively capture modern workloads rather than a single winner-take-all outcome.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Starting Tier Price | Free Tier / Trial Limits | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft SQL Server (Enterprise & Standard)](https://microsoft.com)** | Enterprise relational database platform featuring Always On availability groups, In-Memory OLTP, columnstore indexing, and hybrid Azure Arc governance. | Standard Per Core ~$3,945 per 2-core pack (or Server + CAL ~$989 + $230/CAL); Enterprise ~$15,123 per 2-core pack | Azure SQL Database Free Tier: 100,000 vCore-seconds/mo, 32 GB data + 32 GB backup storage, up to 10 DBs (auto-pauses after 15 min inactivity); Express Edition: 50 GB max DB size, 1.4 GB RAM | ~$331.84B annual revenue (FY2026) |
| **[IBM Db2](https://ibm.com)** | Enterprise relational database engineered for high-volume OLTP and AI/analytics workloads across Linux, UNIX, Windows, and mainframe environments. | Standard/Enterprise plans on IBM Cloud (dedicated compute/storage, billed hourly) | Lite Plan (free forever): 200 MB storage, 15 concurrent connections, single user, must reactivate every 30 days | ~$67.54B annual revenue (FY2025) |
| **[Oracle Database Enterprise Edition & Autonomous Database](https://oracle.com)** | Flagship enterprise multi-model RDBMS featuring Real Application Clusters (RAC), Data Guard, Exadata optimization, and autonomous self-driving management. | OCI Autonomous Database Serverless (billed per ECPU/storage hour) | Always Free Tier: 2 instances, 1 OCPU & 20 GB storage per instance, 30 simultaneous sessions (pauses after 7 days inactivity) | ~$67.36B annual revenue (FY2026) |
| **[SAP HANA & SAP HANA Cloud](https://sap.com)** | In-memory, column-oriented relational database and application platform built for real-time ERP transactions and multi-model analytics. | SAP BTP Pay-As-You-Go / CPEA (billed by Capacity Units for vCPU, RAM, storage) | 30-day basic trial (shared-tenant); SAP BTP Free Tier: 1 instance, 1 vCPU, 16 GB RAM, 80 GB storage (auto-stops nightly, deleted after 30 days stopped) | ~€36.80B (~$41.6B–$43.2B) annual revenue (FY2025) |
| **[MongoDB Enterprise Advanced & Atlas](https://mongodb.com)** | Leading document database offering self-managed Enterprise Advanced binaries alongside MongoDB Ops Manager, Kubernetes Enterprise Operator, Kerberos/LDAP, and encryption at rest. | Flex Tier ~$0.011/hr (capped ~$30/mo, 5 GB storage); Dedicated M10+ ~$0.08/hr (~$57/mo, 2 GB RAM, 10 GB storage) | M0 Free Tier (free forever): 512 MB storage, shared RAM & shared vCPU | ~$2.46B annual revenue (FY2026) |
| **[Couchbase Enterprise Edition](https://couchbase.com)** | Distributed NoSQL document and key-value database featuring memory-first architecture, SQL++ querying, cross-datacenter replication (XDCR), and mobile sync. | Capella Basic Tier ~$0.15/hr per node; Developer Pro ~$0.35/hr per node | Perpetual Free Tier: 1 node (~8 GB RAM), includes Vector Search & App Services (auto-pauses on prolonged inactivity) | ~$220M–$230M+ annual revenue (FY2026 est.) |
| **[DataStax Enterprise (DSE)](https://datastax.com)** | Enterprise scale-out NoSQL platform built on Apache Cassandra with integrated search, graph, analytics, and multi-datacenter replication. | Astra DB Standard (Pay-As-You-Go, billed per million RUs + GB/mo storage) | Astra DB Free Tier: $25/mo free credits, up to 5 serverless DBs, 10 MB max column value, 200 tables max (hibernates when inactive) | ~$150M–$250M est. annual revenue (~$2.1B IBM acquisition est. 2025) |
| **[SingleStore (Self-Managed & Helios)](https://singlestore.com)** | Distributed, real-time hybrid transactional/analytical (HTAP) SQL database supporting universal storage, JSON, and native vector search. | Helios Standard S-00 ~$0.99/hr (16 GB RAM / 2 vCPUs) + storage | Free Shared Tier: 1 GB compressed storage (~4 GB uncompressed), 1 DB, shared compute; plus $500 free trial credits for Standard | ~$123M ARR (~$1.3B peak valuation / Vector Capital buyout 2025) |
| **[YugabyteDB (YugabyteDB Anywhere)](https://yugabyte.com)** | Enterprise distributed SQL database combining PostgreSQL query compatibility with a resilient DocDB storage engine and self-managed private cloud orchestration. | YugabyteDB Aeon Standard $125/vCPU/month | Sandbox Cluster (free): 1 cluster, up to 2 vCPUs, 4 GB RAM, 10 GB storage, 15 connections, RF-1 (pauses after 10 days inactivity, deleted after 15 days) | ~$45M est. annual revenue ($1.3B valuation) |
| **[CockroachDB (Enterprise & Self-Hosted)](https://cockroachlabs.com)** | Cloud-native distributed SQL database delivering PostgreSQL wire compatibility, automated sharding, Raft consensus, and multi-region survivability. | Basic Tier $0/mo base, $0.20 per additional 1M RUs, $0.50 per additional GiB storage | Basic Free Allowance: 50M Request Units (RUs)/mo + 10 GiB storage/mo (scales to zero when idle) | ~$5B valuation (private) |



## 🛠️ Open-Source GitHub Projects

- **[ClickHouse (ClickHouse/ClickHouse)](https://github.com/ClickHouse/ClickHouse)** [![GitHub stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Ultra-fast open-source columnar OLAP database complementing operational enterprise databases for real-time analytics.

- **[TiDB (pingcap/tidb)](https://github.com/pingcap/tidb)** [![GitHub stars](https://img.shields.io/github/stars/pingcap/tidb?style=social&color=white)](https://github.com/pingcap/tidb/stargazers)  
  Open-source distributed NewSQL database supporting Hybrid Transactional and Analytical Processing (HTAP) with MySQL compatibility.

- **[SurrealDB (surrealdb/surrealdb)](https://github.com/surrealdb/surrealdb)** [![GitHub stars](https://img.shields.io/github/stars/surrealdb/surrealdb?style=social&color=white)](https://github.com/surrealdb/surrealdb/stargazers)  
  Modern open-source multi-model database written in Rust uniting relational, document, graph, time-series, and vector capabilities in a single engine.

- **[CockroachDB (cockroachdb/cockroach)](https://github.com/cockroachdb/cockroach)** [![GitHub stars](https://img.shields.io/github/stars/cockroachdb/cockroach?style=social&color=white)](https://github.com/cockroachdb/cockroach/stargazers)  
  Cloud-native distributed SQL database built for global consistency, automated sharding, and multi-region survivability.

- **[MongoDB (mongodb/mongo)](https://github.com/mongodb/mongo)** [![GitHub stars](https://img.shields.io/github/stars/mongodb/mongo?style=social&color=white)](https://github.com/mongodb/mongo/stargazers)  
  Source-available document database server supporting replica sets, sharded clusters, rich aggregation pipelines, and ACID multi-document transactions.

- **[Valkey (alkey-io/valkey)](https://github.com/valkey-io/valkey)** [![GitHub stars](https://img.shields.io/github/stars/valkey-io/valkey?style=social&color=white)](https://github.com/valkey-io/valkey/stargazers)  
  Linux Foundation open-source high-performance in-memory key-value datastore (Redis fork) supporting clustering, replication, and persistence for enterprise caching.

- **[TimescaleDB (	imescale/timescaledb)](https://github.com/timescale/timescaledb)** [![GitHub stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series and analytics PostgreSQL extension engineered for high-ingest operational workloads and hypertables.

- **[PostgreSQL (postgres/postgres)](https://github.com/postgres/postgres)** [![GitHub stars](https://img.shields.io/github/stars/postgres/postgres?style=social&color=white)](https://github.com/postgres/postgres/stargazers)  
  The world's most advanced open-source object-relational database system renowned for reliability, ACID compliance, MVCC, JSONB, and rich extensibility.

- **[Vitess (itessio/vitess)](https://github.com/vitessio/vitess)** [![GitHub stars](https://img.shields.io/github/stars/vitessio/vitess?style=social&color=white)](https://github.com/vitessio/vitess/stargazers)  
  CNCF graduated database clustering system for horizontal sharding of MySQL/MariaDB at massive web scale with connection pooling and online schema migrations.

- **[Neo4j Community Edition (
eo4j/neo4j)](https://github.com/neo4j/neo4j)** [![GitHub stars](https://img.shields.io/github/stars/neo4j/neo4j?style=social&color=white)](https://github.com/neo4j/neo4j/stargazers)  
  Enterprise graph database engine for deep relationship traversals, fraud detection, and Cypher querying.

- **[ArangoDB Community (rangodb/arangodb)](https://github.com/arangodb/arangodb)** [![GitHub stars](https://img.shields.io/github/stars/arangodb/arangodb?style=social&color=white)](https://github.com/arangodb/arangodb/stargazers)  
  Native multi-model open-source database combining graph, document, and key-value data models with a unified SQL-like query language (AQL).

- **[Citus (citusdata/citus)](https://github.com/citusdata/citus)** [![GitHub stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  Distributed PostgreSQL extension that shards tables and parallelizes SQL queries across clusters for multi-tenant SaaS and real-time analytics.

- **[YugabyteDB (yugabyte/yugabyte-db)](https://github.com/yugabyte/yugabyte-db)** [![GitHub stars](https://img.shields.io/github/stars/yugabyte/yugabyte-db?style=social&color=white)](https://github.com/yugabyte/yugabyte-db/stargazers)  
  Open-source distributed SQL database combining PostgreSQL wire compatibility with Raft consensus and multi-region resilience.

- **[Apache Cassandra (pache/cassandra)](https://github.com/apache/cassandra)** [![GitHub stars](https://img.shields.io/github/stars/apache/cassandra?style=social&color=white)](https://github.com/apache/cassandra/stargazers)  
  Distributed wide-column NoSQL database designed for linear horizontal scalability, masterless architecture, and zero single points of failure.

- **[CloudNativePG (cloudnative-pg/cloudnative-pg)](https://github.com/cloudnative-pg/cloudnative-pg)** [![GitHub stars](https://img.shields.io/github/stars/cloudnative-pg/cloudnative-pg?style=social&color=white)](https://github.com/cloudnative-pg/cloudnative-pg/stargazers)  
  CNCF sandbox Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with automated failover, rolling updates, and S3 PITR backups.

- **[Patroni (patroni/patroni)](https://github.com/patroni/patroni)** [![GitHub stars](https://img.shields.io/github/stars/patroni/patroni?style=social&color=white)](https://github.com/patroni/patroni/stargazers)  
  Industry-standard open-source template for high-availability PostgreSQL clusters using etcd/Consul/ZooKeeper for automated leader election and failover.

- **[MariaDB Server (MariaDB/server)](https://github.com/MariaDB/server)** [![GitHub stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  Community-developed, enterprise-ready open-source relational database (MySQL fork) featuring Galera synchronous multi-master clustering, ColumnStore, and Temporal Tables.

- **[Apache CouchDB (pache/couchdb)](https://github.com/apache/couchdb)** [![GitHub stars](https://img.shields.io/github/stars/apache/couchdb?style=social&color=white)](https://github.com/apache/couchdb/stargazers)  
  Open-source document-oriented NoSQL database built around HTTP/JSON APIs, MapReduce views, and fault-tolerant multi-master replication.

- **[Zalando Postgres Operator (zalando/postgres-operator)](https://github.com/zalando/postgres-operator)** [![GitHub stars](https://img.shields.io/github/stars/zalando/postgres-operator?style=social&color=white)](https://github.com/zalando/postgres-operator/stargazers)  
  Battle-tested open-source Kubernetes operator automating Patroni-backed PostgreSQL clusters, connection poolers, and WAL-G continuous backups.

- **[pgBackRest (pgbackrest/pgbackrest)](https://github.com/pgbackrest/pgbackrest)** [![GitHub stars](https://img.shields.io/github/stars/pgbackrest/pgbackrest?style=social&color=white)](https://github.com/pgbackrest/pgbackrest/stargazers)  
  Reliable, parallel, encrypted PostgreSQL backup and Point-In-Time Recovery (PITR) across multi-terabyte enterprise databases.

- **[KubeBlocks (pecloud/kubeblocks)](https://github.com/apecloud/kubeblocks)** [![GitHub stars](https://img.shields.io/github/stars/apecloud/kubeblocks?style=social&color=white)](https://github.com/apecloud/kubeblocks/stargazers)  
  Unified open-source Kubernetes database operator supporting self-managed MySQL, PostgreSQL, Redis, MongoDB, ClickHouse, and Kafka clusters through one declarative API.

- **[Percona Server for MySQL (percona/percona-server)](https://github.com/percona/percona-server)** [![GitHub stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Enhanced, drop-in open-source enterprise distribution of MySQL offering hot backups, audit logging, encryption, and thread pooling free of lock-in.

- **[Percona Monitoring and Management (percona/pmm)](https://github.com/percona/pmm)** [![GitHub stars](https://img.shields.io/github/stars/percona/pmm?style=social&color=white)](https://github.com/percona/pmm/stargazers)  
  Comprehensive open-source database observability platform monitoring query analytics, replication lag, and hardware health across MySQL, PostgreSQL, and MongoDB.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Self-Managed-Enterprise-Database&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Self-Managed-Enterprise-Database&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Self-Managed-Enterprise-Database**! 🙏  
If you found this curated list helpful, please consider **starring ⭐, forking 🍴, and sharing 📢** the repository with your team and community.

☕ **Buy me a coffee / Sponsor my work:** [GitHub Sponsors — @ishandutta2007](https://github.com/sponsors/ishandutta2007)
