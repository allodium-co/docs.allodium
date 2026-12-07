---
title: Spark
description: Spark is experimental. It doesn't apply row filters or column masks, isn't allowed on tables that have them, and has no stability promise.
order: 1
---

# Spark

**Spark is experimental.** Trino is the supported engine. Spark doesn't
apply row filters or column masks, and it isn't allowed on tables that have
them. It has no stability promise. See [Engines](/docs/engines).

A Spark cluster runs in your data plane. You create it from the workspace,
with the number and size of its executors and the size of its driver, and
reach it over Spark Connect, for example from a marimo notebook. It uses
the same catalog as your SQL warehouses.

## What experimental means

- **No row filters or column masks.** Row filters and column masks apply in
  Trino only. Spark doesn't apply them, so it isn't allowed on a table that
  has them. Query those tables from a SQL warehouse.
- **No stability promise.** Spark clusters, their settings and how you
  connect to them can change or be removed in any release, without notice
  and without a migration path. Don't build production pipelines that
  depend on them.

## What Spark can read

Spark isn't yet part of governed multi-user workspaces.

Spark executors read storage with a key that covers the whole bucket. Your
catalog grants, row filters and column masks don't limit what Spark code can
read: anyone who can run Spark code in a workspace can read the data of
every table in the bucket, including the rows a filter hides and the values
a mask hides.

Use Spark only in a workspace where everyone who can run Spark code may read
all of its data.
