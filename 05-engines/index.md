---
title: Engines
description: Trino is the supported engine. Spark is experimental, and doesn't apply row filters or column masks.
order: 5
---

# Engines

A workspace runs two engines in your data plane: Trino, in your SQL
warehouses, and Spark, in your Spark clusters. They aren't supported on the
same footing.

| Engine | Status | Row filters and column masks |
| ------ | ------ | ---------------------------- |
| Trino  | Supported | Applied to every query |
| Spark  | [Experimental](/docs/engines/spark), with no stability promise | Not applied, and Spark isn't allowed on tables that have them |

## Trino is the supported engine

Trino runs your SQL, from the SQL editor and from notebooks. Every query runs as the user who sent it, and their
catalog grants decide which tables it can read. See
[SQL access](/docs/governance-and-security/sql-access).

Row filters and column masks apply in Trino only. A row filter decides which
rows a query returns. It isn't a barrier against a user who writes their own
SQL to probe for rows they can't see, so a sensitive value also needs a
column mask.

## Spark is experimental

Experimental means:

- **No row filters or column masks.** Spark doesn't apply them, and it isn't
  allowed on a table that has them. Use Trino for those tables.
- **No stability promise.** Spark clusters, their settings and how you
  connect to them can change or be removed in any release, without notice.

See [Spark](/docs/engines/spark) before you use it.
