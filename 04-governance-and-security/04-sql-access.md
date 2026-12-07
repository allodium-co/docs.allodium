---
title: SQL Access
description: How your catalog grants decide what each user can read and write through SQL, how to create views others can read, and the limits that apply.
order: 4
---

# SQL Access

Every SQL query in a workspace runs as the user who sent it. The grants on
their groups' catalog roles decide which tables the query can read or
write. This page explains how that works, which grants a query needs, how
to create views other users can read, and the limits that apply.

## How a query is authorized

- **The query runs as the user.** A warehouse runs each query as the user
  named in their access token. A query can't ask to run as someone else.
- **The catalog sees the user too.** When a query needs a table, the
  warehouse asks the catalog for it with the same user's token. The catalog
  checks that user's grants, not the warehouse's.
- **Grants come from groups.** The catalog is Apache Polaris, running in
  your data plane. Each group you add is a Polaris principal role with the
  group's name. A user's access is the sum of the grants on the catalog
  roles their groups hold. See [grant groups access](03-grant-groups-access.md).
- **The warehouses have no access of their own.** They hold their own
  catalog principal, which they need to start, and it has no grants. The
  data plane removes any grant it finds on that principal every time you
  install or upgrade. A query can't fall back on the warehouse's access.

The SQL editor shows a denied query as access denied.

### What grants control today

Grants decide which tables a query can load from the catalog. They don't
yet limit storage: the warehouses read table files from your object store
with a key that covers the whole bucket. So file reads aren't yet scoped per
table.

## Which grants a query needs

| To                                        | The user's groups need                                    |
| ----------------------------------------- | --------------------------------------------------------- |
| Query a table                             | `TABLE_READ_DATA` on the table, or on its schema or the catalog |
| See the catalog and its schemas (`SHOW SCHEMAS`) | `NAMESPACE_LIST` on the catalog                    |
| See a schema's tables (`SHOW TABLES`)     | `NAMESPACE_READ_PROPERTIES` and `TABLE_LIST` on the schema |
| Query a view created with `SECURITY INVOKER` | `VIEW_READ_PROPERTIES` on the view, or on its schema or the catalog, and `TABLE_READ_DATA` on each table the view reads |

Metadata-only grants aren't enough. A user with `TABLE_READ_PROPERTIES` but
not `TABLE_READ_DATA` can open the table in the catalog, but a query on it
is denied.

Listing grants are separate from read grants. A user with only
`TABLE_READ_DATA` can query the table by its full name, such as
`lakehouse.sales.orders`. But `SHOW SCHEMAS`, `SHOW TABLES` and queries on
`information_schema` fail for them.

For a worked example, see
[one table](03-grant-groups-access.md#example-one-table).

## Views

Create views with `SECURITY INVOKER`, so that other users can read them:

```sql
CREATE VIEW lakehouse.sales.v_orders SECURITY INVOKER AS
SELECT id, item FROM lakehouse.sales.orders;
```

An invoker view runs with the reader's own grants. Anyone whose grants
cover the view (`VIEW_READ_PROPERTIES`) and the tables it reads
(`TABLE_READ_DATA`) can query it. No one sees more through the view than
they could read from its tables directly.

### Views created without SECURITY INVOKER

A view created without a `SECURITY` clause is a `SECURITY DEFINER` view.
That is the SQL engine's default, and no setting changes it. Only the
view's owner can read a definer view. Every other user gets this error,
even with grants on the view and on its tables:

```text
INVALID_VIEW: Failed analyzing stored view 'lakehouse.sales.v_orders': Failed to load view 'orders'
```

The name at the end is a table the view reads, not a missing view.

This is deliberate. A definer view runs as its owner, so it would otherwise
lend its readers the owner's grants. The warehouse runs it under the
owner's name but without the owner's access token, so the catalog refuses
it. A reader never gets the owner's access through a view.

Because the owner can still read their own definer view, it can look fine
until someone else queries it. To check a view, run
`SHOW CREATE VIEW lakehouse.sales.v_orders`: a definer view shows
`SECURITY DEFINER`. To fix it, recreate the view with `SECURITY INVOKER`.

### dbt

dbt-trino also creates views as `SECURITY DEFINER`, unless you set
`view_security`. Set it once for the whole project in `dbt_project.yml`:

```yaml
models:
  +view_security: invoker
```

Without it, only the identity that ran dbt, often a service account, can
read the views it builds. After you add the setting, run dbt again. It
rebuilds each view as an invoker view.

## Write time limit

A write must commit before the user's access token expires. This applies to
`INSERT`, `CREATE TABLE AS SELECT` and `MERGE`.

- **Tokens last about five minutes.** A write uses the token it was sent
  with, so it has whatever remains of that token's lifetime: at most about
  five minutes, and often less.
- **A longer write fails when it commits.** The error says the write isn't
  authorized. The write isn't committed, so the table is unchanged.
- **Reads aren't limited this way.** A read checks access with the catalog
  when the query starts.

Interactive SQL is the supported use. Keep each write to what commits in a
few minutes, and split a large load into several smaller `INSERT`
statements. A separate path for long-running writes isn't available yet.

## Spark

**Spark is experimental.** Trino is the supported engine. Spark doesn't
apply row filters or column masks, and it isn't allowed on tables that have
them. It has no stability promise. See [Engines](/docs/engines).

Spark isn't yet part of governed multi-user workspaces.

Spark executors read storage with a key that covers the whole bucket. Your
catalog grants don't limit what Spark code can read: anyone who can run
Spark code in a workspace can read the data of every table in the bucket.

Use Spark only in a workspace where everyone who can run Spark code may read
all of its data. See [Spark](/docs/engines/spark).
