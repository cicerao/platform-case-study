# 3. One open table format for the gold layer

## The situation

From 2021 the platform had more than one engine, each there for a reason. Snowflake ran on two sites, held the warehouse, and shared data with partners. Databricks ran on one site, the forestry operation. Athena served one solution of the biomass and pine forest unit. All three needed the same curated tables.

A second problem sat under that one. The ERP was upgraded about once a month, and an upgrade could change a table's columns without notice. Every time, pipelines broke and someone spent hours repairing them.

## What was on the table

Keep a copy of the gold tables in each engine's own format and synchronize them. Or keep one copy in an open format that every engine reads.

## What I chose

Apache Iceberg for the gold layer, on object storage, read by Snowflake, Databricks, and Athena. One copy of the data, one place where a table's schema is defined.

For the ERP changes I paired two things. Iceberg schema evolution, so a new or renamed column is a metadata change and not a rewrite of the table. And a data contract with the owner of the ERP, so a change was announced before it shipped.

## What it cost

Iceberg tables need care that a managed warehouse hides: compaction of small files, cleanup of old snapshots, and a partition layout chosen with the queries in mind. I cut Athena cost by reworking partitions and compacting files, which is work I would not have had on a single engine.

The contract cost conversations. A format does not make another team tell you what they are about to change.

## What it bought

A schema change from the ERP went from hours of repair to close to immediate. How much a company gains from this depends on how mature its data already is. Here the starting point was painful, so the gain was large.

And the engine stopped being a one way door. When the next platform arrived, the gold layer did not have to move.

## What I take from it

The format solved the mechanics. The contract solved the cause. I would not do one without the other.
