# Awesome-Self-Managed-Enterprise-Database

# Top Self-Managed Enterprise Database Ecosystem

**Curated List of Commercial/Enterprise Platforms & Open-Source GitHub Projects**  
*Focused on Enterprise Relational (RDBMS), Distributed NewSQL, Document/NoSQL, Wide-Column, Multi-Model & High-Availability Kubernetes Database Operators*  
**Last updated: December 2026**

This repository tracks notable **commercial/enterprise platforms** and **open-source projects** for **Self-Managed Enterprise Databases**. These battle-tested data engines power mission-critical OLTP and HTAP workloads on-premise, in private data centers, and on self-managed Kubernetes clusters—offering ACID transactions, horizontal sharding, multi-region replication, enterprise security, and high availability.

**Examples** include MongoDB Enterprise Advanced, Couchbase Enterprise, Oracle Database / Autonomous Database, IBM Db2, Microsoft SQL Server, SAP HANA, CockroachDB, YugabyteDB, SingleStore, and DataStax Enterprise (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for enterprise-grade open-source relational databases, distributed SQL (NewSQL) engines, document & wide-column NoSQL databases, high-availability PostgreSQL/MySQL clustering suites, and production Kubernetes database operators — ideal for database architects, DBAs, SREs, and platform engineers.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[MongoDB Enterprise Advanced & Atlas](https://mongodb.com)**  
  Leading document database offering self-managed Enterprise Advanced binaries alongside MongoDB Ops Manager, Kubernetes Enterprise Operator, Kerberos/LDAP, and encryption at rest.

- **[Couchbase Enterprise Edition](https://couchbase.com)**  
  Distributed NoSQL document and key-value database featuring memory-first architecture, SQL++ querying, cross-datacenter replication (XDCR), and mobile sync.

- **[Oracle Database Enterprise Edition & Autonomous Database](https://oracle.com)**  
  Flagship enterprise multi-model RDBMS featuring Real Application Clusters (RAC), Data Guard, Exadata optimization, and autonomous self-driving management.

- **[IBM Db2](https://ibm.com)**  
  Enterprise relational database engineered for high-volume OLTP and AI/analytics workloads across Linux, UNIX, Windows, and mainframe environments.

- **[Microsoft SQL Server (Enterprise & Standard)](https://microsoft.com)**  
  Enterprise relational database platform featuring Always On availability groups, In-Memory OLTP, columnstore indexing, and hybrid Azure Arc governance.

- **[SAP HANA & SAP HANA Cloud](https://sap.com)**  
  In-memory, column-oriented relational database and application platform built for real-time ERP transactions and multi-model analytics.

- **[CockroachDB (Enterprise & Self-Hosted)](https://cockroachlabs.com)**  
  Cloud-native distributed SQL database delivering PostgreSQL wire compatibility, automated sharding, Raft consensus, and multi-region survivability.

- **[YugabyteDB (YugabyteDB Anywhere)](https://yugabyte.com)**  
  Enterprise distributed SQL database combining PostgreSQL query compatibility with a resilient DocDB storage engine and self-managed private cloud orchestration.

- **[SingleStore (Self-Managed & Helios)](https://singlestore.com)**  
  Distributed, real-time hybrid transactional/analytical (HTAP) SQL database supporting universal storage, JSON, and native vector search.

- **[DataStax Enterprise (DSE)](https://datastax.com)**  
  Enterprise scale-out NoSQL platform built on Apache Cassandra with integrated search, graph, analytics, and multi-datacenter replication.

## Open-Source GitHub Projects

- **[PostgreSQL (`postgres/postgres`)](https://github.com)**  
  The world's most advanced open-source object-relational database system renowned for reliability, ACID compliance, MVCC, JSONB, and rich extensibility.

- **[MariaDB Server (`MariaDB/server`)](https://github.com)**  
  Community-developed, enterprise-ready open-source relational database (MySQL fork) featuring Galera synchronous multi-master clustering, ColumnStore, and Temporal Tables.

- **[Percona Server for MySQL & MongoDB (`percona`)](https://github.com)**  
  Enhanced, drop-in open-source enterprise distributions of MySQL, PostgreSQL, and MongoDB offering hot backups, audit logging, encryption, and thread pooling free of lock-in.

- **[YugabyteDB (`yugabyte/yugabytedb`)](https://github.com)**  
  High-performance open-source distributed SQL database offering full PostgreSQL feature compatibility, horizontal scalability, and synchronous/asynchronous geo-replication.

- **[TiDB (`pingcap/tidb`)](https://github.com)**  
  Open-source distributed SQL and HTAP database (MySQL-compatible) separating stateless TiDB compute from distributed TiKV row storage and TiFlash columnar storage.

- **[CockroachDB (`cockroachdb/cockroach`)](https://github.com)**  
  Open-source distributed SQL database engineered for horizontal scale, strong serializable consistency, and automated shard rebalancing across nodes.

- **[Citus (`citusdata/citus`)](https://github.com)**  
  Open-source PostgreSQL extension transforming Postgres into a distributed database with horizontal sharding, distributed query execution, and multi-tenant isolation.

- **[Apache Cassandra (`apache/cassandra`)](https://github.com)**  
  Masterless, linear-scale open-source distributed wide-column NoSQL database engineered for zero single points of failure and multi-datacenter replication.

- **[ScyllaDB (`scylladb/scylladb`)](https://github.com)**  
  Ultra-low-latency, C++ shard-per-core open-source NoSQL database compatible with Apache Cassandra and Amazon DynamoDB APIs at massive throughput.

- **[FerretDB (`FerretDB/FerretDB`)](https://github.com)**  
  Truly open-source MongoDB-compatible document database proxy built atop PostgreSQL/SQLite, enabling enterprises to run MongoDB workloads on open-source SQL storage.

- **[MongoDB Community Server (`mongodb/mongo`)](https://github.com)**  
  Source-available document database server supporting replica sets, sharded clusters, rich aggregation pipelines, and ACID multi-document transactions.

- **[Couchbase Server Community / Apache CouchDB](https://github.com)**  
  Open-source document-oriented NoSQL database built around HTTP/JSON APIs, MapReduce views, and fault-tolerant multi-master replication.

- **[SurrealDB (`surrealdb/surrealdb`)](https://github.com)**  
  Modern open-source multi-model database written in Rust uniting relational, document, graph, time-series, and vector capabilities in a single engine.

- **[ArangoDB Community (`arangodb/arangodb`)](https://github.com)**  
  Native multi-model open-source database combining graph, document, and key-value data models with a unified SQL-like query language (AQL).

- **[Vitess (`vitessio/vitess`)](https://github.com)**  
  CNCF graduated database clustering system for horizontal sharding of MySQL/MariaDB at massive web scale with connection pooling and online schema migrations.

- **[Patroni (`patroni/patroni`)](https://github.com)**  
  Industry-standard open-source template for high-availability PostgreSQL clusters using etcd/Consul/ZooKeeper for automated leader election and failover.

- **[CloudNativePG (`cloudnative-pg/cloudnative-pg`)](https://github.com)**  
  CNCF sandbox Kubernetes operator managing the full lifecycle of highly available PostgreSQL clusters with automated failover, rolling updates, and S3 PITR backups.

- **[Zalando Postgres Operator (`zalando/postgres-operator`)](https://github.com)**  
  Battle-tested open-source Kubernetes operator automating Patroni-backed PostgreSQL clusters, connection poolers, and WAL-G continuous backups.

- **[Strimzi / KubeBlocks (`apecloud/kubeblocks`)](https://github.com)**  
  Unified open-source Kubernetes database operator supporting self-managed MySQL, PostgreSQL, Redis, MongoDB, ClickHouse, and Kafka clusters through one declarative API.

- **[Valkey (`valkey-io/valkey`)](https://github.com)**  
  Linux Foundation open-source high-performance in-memory key-value datastore (Redis fork) supporting clustering, replication, and persistence for enterprise caching.

### Additional Strong Open-Source Options

- **[ClickHouse (`ClickHouse/ClickHouse`)](https://github.com)** for an ultra-fast open-source columnar OLAP database complementing operational enterprise databases for real-time analytics.
- **[Neo4j Community Edition (`neo4j/neo4j`)](https://github.com)** for enterprise graph database workloads requiring deep relationship traversals and Cypher querying.
- **[pgBackRest (`pgbackrest/pgbackrest`)](https://github.com)** for reliable, parallel, encrypted PostgreSQL backup and Point-In-Time Recovery (PITR) across multi-terabyte enterprise databases.
- **[Percona Monitoring and Management (PMM)](https://github.com)** for a comprehensive open-source database observability platform monitoring query analytics, replication lag, and hardware health across MySQL, PostgreSQL, and MongoDB.
