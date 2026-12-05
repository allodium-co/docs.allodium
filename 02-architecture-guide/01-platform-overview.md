---
title: Platform Overview
description: What the control plane actually holds, what the data plane holds, and how a query really runs.
order: 1
---

# Platform Overview

Allodium is two cooperating systems, but not split the way "control plane
vs. data plane" often implies. The **control plane** holds tenancy and
workspace state, who your users are, and the desired shape of your compute.
It does not hold your data or your catalog. The **data plane** runs on your
own standard Kubernetes 1.30+ with S3-compatible storage. It holds the data,
runs the catalog, and runs the compute that answers queries.

## How a query really runs

```mermaid
flowchart LR
    Browser["Your browser<br/>(SQL editor, catalog browser)"]

    subgraph CP["Control plane"]
        Pages["Workspace pages"]
        Realm["Sign-in realm<br/>(brokers your identity provider)"]
        Dispatcher["Desired-state dispatcher"]
    end

    subgraph DP["Your data plane"]
        Gateway["Auth gateway"]
        Agent["Agent"]
        Notebooks["Notebook sessions"]
        Trino["Trino warehouses"]
        Spark["Spark clusters"]
        Catalog["Catalog (Polaris)"]
        QueryLog["Query history"]
        Storage[("Object storage")]
    end

    Browser -->|"pages, data-plane token"| Pages
    Pages -->|"token exchange"| Realm
    Browser -->|"query + DPoP proof"| Gateway
    Notebooks -->|"query + DPoP proof"| Gateway
    Gateway --> Trino
    Gateway --> Catalog
    Gateway --> QueryLog
    Trino --> Catalog
    Trino --> Storage

    Dispatcher -->|"desired state"| Agent
    Agent -->|"observed status + usage samples"| Dispatcher
    Agent --> Trino
    Agent --> Spark
    Agent --> Notebooks
```

A query does not route through the control plane. In the workspace's SQL
editor, your browser sends the query straight to the warehouse's address
under your data plane's own domain (`wh-<warehouse id>.<your domain>`), and
reads the results back the same way. The control plane serves the editor
page, and nothing the editor runs. Code in a notebook queries the same way,
from its session in your cluster, as the user who owns it.

Every one of those requests enters your data plane through one entry point:
its auth gateway. The gateway accepts only an access token from your
tenant's sign-in realm in the control plane, which brokers your own
identity provider. The token is short-lived, and it is issued for this one
workspace's data plane, so it is no good against any other workspace. It is
also bound by DPoP to a key your browser generated and cannot export: the
gateway refuses the token without a fresh proof signed by that key, so a
copied token is useless on its own. Once both check out, the gateway routes
the request to the warehouse. Trino verifies the token again and runs the
query as the user it names, under the grants in your catalog.

The control plane takes part in sign-in, not in the query. It exchanges your
session for the data-plane token and hands that token to your browser. It
never sees the query text, the results, or the tables involved. The catalog
browser works the same way, against your catalog at `catalog.<your domain>`.
The editor's query history comes from your data plane's own query log,
read from the browser through the same gateway.

## What actually crosses the control-plane/data-plane boundary

The control plane and the agent in your cluster talk over one stream, which
the agent opens outbound from your cluster.

- **Down: the desired state.** The compute shape of each Trino warehouse and
  Spark cluster: sizes, autoscaling bounds and replica counts. And each
  notebook session: which tool and size, whether it should be running, its
  idle timeout, and the identity-provider subject of the user who owns it.
- **Up: observed status and usage.** The phase of each of those workloads,
  a status message and the agent's version. And a **usage sample every
  minute**: the CPU, memory and GPU each workload requests and how many of
  its replicas are running, for billing.

The shared wire contract has no field for query text, query results, table
or column metadata, catalog grants, or storage credentials. See
[the trust boundary](/docs/architecture-guide#the-trust-boundary) for what
that deliberately excludes.

Outside that stream, the control plane holds your user identities, from the
sign-ins it brokers to your identity provider, and the management log: who
started, stopped or scaled what. Query history and the query audit records
stay in your data plane.

## What this buys you

Because your data, catalog, and compute all live in infrastructure you
control, a data plane in a given region keeps its data there regardless of
where the control plane itself runs. It also limits blast radius: the agent
in your cluster keeps reconciling the compute you've already declared even
if the control plane is briefly unreachable, and a control-plane restart
doesn't touch running Trino or Spark workloads.
