# Awesome-Multitenant-Database-Architecture

# Top Multitenant Database Architecture Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Tenant Isolation Models, Pooled vs. Silo Trade-offs & Self-Hosted Multitenant Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Multitenant Database Architecture**. These tools let a single database deployment serve many customers—tenants—while keeping each tenant's data isolated, performant, and compliant. The architectural choice is rarely binary: teams blend **pooled** (shared tables with row-level security), **bridged** (schema-per-tenant), and **silo** (database-per-tenant) models, promoting specific customers to stronger isolation as contracts demand it .

**Examples** include Oracle Multitenant (CDB/PDB), Neon, PlanetScale, Supabase, CockroachDB Cloud, Citus on Azure, TiDB, YugabyteDB AMP, Amazon Aurora, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **strong open-source presence at the engine and extension layers**, though the multitenancy *management* features are often commercial. **Citus** is a PostgreSQL extension (not a fork) that shards tables by `tenant_id`, turning a single Postgres node into a distributed multi-tenant cluster . **TiDB** supports both schema-per-tenant and shared-schema models within one cluster, using **Placement Policies** to isolate storage per tenant database and **Resource Groups** to cap tenant CPU . **YugabyteDB AMP** adds serverless scale-to-zero multitenancy with per-workload CPU caps and agent-operated fleets . The gap versus SaaS is **managed provisioning and tiered isolation graduation**—Neon provisions a per-user Postgres project in one API call with scale-to-zero compute , while CockroachDB Cloud's multi-tenant Basic/Standard tiers use virtualized clusters for sub-second cold starts .

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Oracle Multitenant (CDB/PDB)](https://docs.oracle.com/en/database/oracle/oracle-database/)**  
  **The only supported architecture in Oracle Database 21c+**—a multitenant container database (CDB) hosts many pluggable databases (PDBs) . **Creation paths**: `CREATE PLUGGABLE DATABASE` from seed, clone an existing PDB, plug an unplugged PDB via XML, or create a proxy PDB referencing another . **Isolation**: each PDB has its own data files and service name; namespace collisions are possible on the listener if two PDBs share a service name . **Best for**: Oracle-centric enterprises wanting database-level isolation with consolidated administration.

- **[Neon](https://neon.com/)**  
  **Serverless Postgres with per-tenant project provisioning**—your backend calls the Neon API at sign-up to create a project for each user . **Isolation**: each project is an isolated Postgres database with its own connection string; Neon recommends **one project per tenant** over a branch per user for separate instant restore, compute settings, and deletion . **Scale-to-zero**: idle projects suspend compute—you pay CU-hours only for active users, storage still bills . **Plan limits**: 100 projects on Free/Launch, 1,000 on Scale (increasable) . **Connection pooling**: up to 10,000 pooled connections per compute via PgBouncer . **Best for**: SaaS platforms wanting isolated per-tenant databases without operating the control plane.

- **[PlanetScale](https://planetscale.com/)**  
  **Multi-tenant Vitess, Neki, and Postgres**—Base plan is self-serve with **22 cluster sizes**, **multi-tenant deployment**, and **fractional vCPU allocation** on some tiers . **Sharding**: horizontal sharding included on Vitess and Neki; Postgres horizontal sharding only in Neki; vertical sharding included on all . **Storage**: 10 GB included per branch; network-attached storage billed at $0.50/GB for non-HA, $1.50/GB for HA production branches . **Best for**: teams wanting MySQL-compatible sharding with branching workflows.

- **[Supabase](https://supabase.com/)**  
  **Tiered isolation by customer segment**: **Free** ($0, 50K MAU) and **Pro** ($25, 100K MAU) use **RLS in shared RDS**—thousands of tenants on the same database . **Team** ($599, unlimited MAU) graduates to **dedicated schema isolation**; **Enterprise** (custom) moves to **dedicated database or on-premise** . **User isolation**: `auth.uid()` and `tenant_id` in JWT . **Best for**: teams wanting a Firebase-alternative with a documented path from pooled to dedicated isolation.

- **[CockroachDB Cloud](https://www.cockroachlabs.com/)**  
  **Three tiers**: **Basic** and **Standard** are **multi-tenant offerings**; **Advanced** provides **dedicated resources** . **Architecture**: Basic/Standard run each tenant in an **isolated virtual cluster** on shared physical infrastructure—enabling **sub-second cold starts**, **automatic scale-to-zero**, **multi-region operation**, and **strong isolation** preventing noisy neighbors . **Best for**: globally distributed applications wanting elastic multi-tenant SQL with strong isolation guarantees.

- **[Citus on Azure (Azure Cosmos DB for PostgreSQL)](https://www.citusdata.com/)**  
  **Managed Citus**—Postgres extension for **sharding by `tenant_id`** . **Scale**: start with a single node, add nodes online with **zero application downtime**; **online shard rebalancer** redistributes shards non-blocking . **Performance**: parallelized queries **20×–300× faster** through parallelism and columnar compression . **Global read replicas** for low-latency reads and DR; **managed PgBouncer** . **Best for**: B2B SaaS wanting Postgres with tenant-based sharding and managed operations.

- **[TiDB](https://www.pingcap.com/)**  
  **Schema-per-tenant and shared-schema within one cluster**—in TiDB, schema and database are the same object, so schema-per-tenant means **database-per-tenant** . **Isolation tools**: **Placement Policies** isolate storage per tenant database (dedicated TiKV nodes); **Resource Groups** cap CPU per tenant user . **Shared schema**: no row-level security—isolation lives in application queries; lead primary keys and indexes with `tenant_id` so rows sit together in TiKV key space . **Best for**: teams wanting both isolation models in one engine with storage and compute controls.

- **[YugabyteDB AMP](https://www.yugabyte.com/)**  
  **Agentic Multitenant Postgres**—serverless, **scale-to-zero**, multitenant PostgreSQL operated by agents . **Fleet management**: spin up **hundreds of isolated databases in seconds**, group into shared pools with quotas . **Resource governance**: **per-workload CPU caps** available now—RAM, storage, and network caps on roadmap; a runaway query can't consume another workload's CPU . **Built-in agents**: Architect (setup), Voyager (migrations), Perf Advisor (tuning), Nexus (integrations) . **Connection Manager**: server-side pooler multiplexing thousands of clients onto a small backend pool—no external PgBouncer . **Best for**: agentic AI workloads with bursty, frequently idle databases needing scale-to-zero.

- **[Amazon Aurora PostgreSQL](https://aws.amazon.com/rds/aurora/)**  
  **Managed PostgreSQL** with **pool, bridged, and silo** partitioning models documented in AWS Prescriptive Guidance . **Silo model**: provision a PostgreSQL instance per tenant—**eliminates noisy neighbors**, provides strict security and regulatory isolation, but **4–10× cost** of pooled and complicates centralized monitoring . **Pool model**: single instance with **RLS**—most cost-effective and simplest onboarding, but noisy neighbors cannot be completely eliminated . **Best for**: AWS-native teams wanting a documented decision framework across isolation models.

## Open-Source GitHub Projects

- **[Citus](https://github.com/citusdata/citus)**  
  **PostgreSQL extension** (not a fork) that **shards tables by `tenant_id`**—the natural dimension for B2B SaaS . **Scale**: start single-node, add nodes online with **zero downtime**; **online shard rebalancer** . **Performance**: **20×–300× faster** parallelized queries via parallelism and columnar compression . **Best for**: B2B SaaS wanting tenant-based sharding on standard Postgres—accepting extension management.

- **[TiDB (open source)](https://github.com/pingcap/tidb)**  
  **Both isolation models in one cluster**—schema-per-tenant (database-per-tenant in TiDB terms) and shared schema with `tenant_id` filtering . **Placement Policies** isolate storage per tenant; **Resource Groups** cap CPU . **Shared schema caveat**: TiDB has **no row-level security**—isolation is enforced in application queries and views . **Best for**: teams wanting MySQL-compatible distributed SQL with per-tenant storage and compute isolation.

- **[YugabyteDB (open source)](https://github.com/yugabyte/yugabyte-db)**  
  **Distributed SQL with PostgreSQL compatibility**—AMP builds serverless multitenancy on top with scale-to-zero and fleet management . **Best for**: teams wanting open-source distributed SQL with a path to agent-operated multitenant fleets.

### Additional Strong Open-Source Options

- **PostgreSQL RLS (native)** — Row-Level Security policies enforce tenant isolation at the database level—no application bugs can leak data . **Caveat**: misconfigured RLS policies can cause silent leaks or performance issues .
- **PgBouncer** — Connection pooler for multitenant Postgres—Neon provides up to 10,000 pooled connections per compute ; YugabyteDB AMP includes a built-in Connection Manager .

**Frameworks for building custom systems**: For **tenant-based sharding on Postgres**, **Citus** shards by `tenant_id` with online rebalancing and 20×–300× parallel speedups . For **both schema and shared-schema models in one distributed SQL engine**, **TiDB** provides Placement Policies for storage isolation and Resource Groups for CPU caps—accepting no native RLS . For **serverless scale-to-zero multitenancy with agent operation**, **YugabyteDB AMP** offers per-workload CPU caps and fleet management . For **application-level RLS on managed Postgres**, **Amazon Aurora** and **Supabase** document pool/bridged/silo trade-offs and tiered graduation paths . **No open-source project matches Neon's one-API-call per-tenant project provisioning**  or **CockroachDB Cloud's virtualized cluster isolation with sub-second cold starts** .

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Isolation models are a spectrum, not a binary**: **Pooled** (shared tables + RLS) is cheapest and simplest but has noisy-neighbor risk and weaker compliance isolation . **Bridged** (schema-per-tenant) provides stronger isolation at higher operational overhead . **Silo** (database-per-tenant) gives hard isolation and eliminates noisy neighbors—but costs **4–10×** pooled and complicates centralized monitoring . Most SaaS starts pooled and promotes specific enterprise customers to schema or database isolation as contractual carve-outs .
- **RLS is not free**: Misconfigured RLS policies can cause **silent leaks**—and complex policies can hurt performance . TiDB has **no row-level security**—shared-schema isolation lives entirely in application queries .
- **Scale-to-zero changes the cost model**: Neon idle projects cost **storage only—no compute** . CockroachDB Basic/Standard scale to zero with sub-second cold starts . YugabyteDB AMP scales to zero for bursty agent workloads . Plan compute versus storage costs against your actual activity patterns.
- **Oracle Multitenant is the only supported architecture in 21c+**: PDBs are created from seed, cloned, plugged via XML, or proxied—service-name collisions on the listener are possible if two PDBs share a name .

---

**Made for database architects, platform engineers, and SaaS builders evaluating multitenant database isolation and provisioning infrastructure.**  
Let's make multitenant choices more open, isolation-aware, and honestly scoped.
