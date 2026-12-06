---
title: Datasets
weight: 4
prev: /docs/probing/limitations/
next: /docs/datasets/enrich/
---

The **nxthdr** platform makes all collected data freely available to the research community. This section provides comprehensive documentation for accessing and querying our datasets, which include active measurement results, BGP routing data, and traffic flow information.

You can find the equivalent but more interactive documentation on our [website](https://nxthdr.dev/docs/datasets/).

### Data Licensing

These datasets are made available under the **Public Domain Dedication and License v1.0** whose full text can be found at: [http://opendatacommons.org/licenses/pddl/1.0/](http://opendatacommons.org/licenses/pddl/1.0/).

## Access & Authentication

To access the data, use basic HTTP authentication with the following public credentials:

```
Endpoint: https://nxthdr.dev/api/query/
Username: read
Password: read
```

These credentials are intentionally public and can be freely shared. Authentication exists solely to prevent automated scraping while allowing legitimate access.

You can query the datasets using:

* Command line: curl with SQL queries (examples below)
* ClickHouse client: Official CLI tool with native protocol
* Programming languages: HTTP libraries in Python, R, JavaScript, etc.
* Analytics platforms: Jupyter notebooks, R Studio, or custom applications

All queries must be compatible with ClickHouse SQL. See the examples below for each dataset to get started.


## Available Datasets

### Probing Dataset

The probing dataset is available in the `saimiris.replies` table. Active measurements using [saimiris](https://github.com/nxthdr/saimiris), whether scheduled via cron jobs or performed on demand by the users, are stored in a ClickHouse database. This data consists of traceroute-like and ping-like measurement results collected from multiple vantage points.

Each row corresponds to a measurement result, capturing the source and destination IP addresses of the sent packet, the reply, the hop count, and other relevant attributes. This dataset is ideal for network topology discovery, latency analysis, and path characterization.

**Example Query**

Find the top 10 destinations with the highest average RTT from the CDG agent in the last hour:

```sh
curl -X POST "https://nxthdr.dev/api/query/" \
  -u "read:read" \
  -H "Content-Type: text/plain" \
  -d "SELECT probe_dst_addr,
       count(*) as measurements,
       round(avg(rtt), 2) as avg_rtt_us
FROM saimiris.replies
WHERE time_received_ns >= now() - INTERVAL 1 HOUR
  AND agent_id = 'vltcdg01'
GROUP BY probe_dst_addr
ORDER BY avg_rtt_us DESC
LIMIT 10 FORMAT CSVWithNames"
```

### Peering Dataset

Each router of as215011, including those inside IXPs, sends BMP messages to [risotto](https://github.com/nxthdr/risotto), which records them in a ClickHouse database. The dataset comes in two forms:

* **Update log** (`bmp.updates`, 7 days): one row per announcement or withdrawal, with prefixes, AS paths, communities, and other attributes. Use it for routing dynamics: churn, convergence, path changes over time. Session events are in `bmp.peer_events` (Peer Up / Peer Down).
* **Current routing state**: the routes each router holds right now, rebuilt from the log. Use it to answer "what does as215011 see for this prefix, now?"

**Current routing state**

Query the routing state through these views, which apply the BGP session lifecycle (a Peer Down withdraws all the routes of that neighbor):

| View | Returns |
|---|---|
| `bmp.rib_prefix(prefix = '2001:db8::', len = 32)` | one prefix, on every router |
| `bmp.rib_source_asn(asn = 13335)` | every route originated by one AS |
| `bmp.rib_router(router = '<router address>', peer = '::')` | one router (`peer` = one neighbor's address, or `'::'` for all) |
| `bmp.rib_current` | every router (computes the whole state, slow: prefer the views above) |

Each row is one route as received from one neighbor, with two flags:

* `is_post_policy`: `false` for the route as the neighbor sent it, `true` after as215011's import filters (RPKI, PeerLab ownership checks). Filter on it, or every route is counted twice. Pre-policy rows exist for route-server and PeerLab sessions; transit sessions report accepted routes only.
* `stale`: the router stopped reporting (BMP session lost); the route is its last known state. `refreshing`: the neighbor is re-sending its routes after a reconnection.

{{< callout type="warning" >}}
Don't read the underlying `bmp.rib` table directly: it is raw storage that keeps the routes of neighbors that went down and of sessions that ended. It does not represent the current state.
{{< /callout >}}

**Example Queries**

How as215011 currently reaches a prefix, from every router (accepted routes only):

```sh
curl -X POST "https://nxthdr.dev/api/query/" \
  -u "read:read" \
  -H "Content-Type: text/plain" \
  -d "SELECT router_addr, peer_asn, as_path, next_hop, stale
FROM bmp.rib_prefix(prefix = '2a06:de00:50::', len = 48)
WHERE is_post_policy
FORMAT PrettyCompact"
```

Find prefixes with the most BGP communities in the last 24 hours (update log):

```sh
curl -X POST "https://nxthdr.dev/api/query/" \
  -u "read:read" \
  -H "Content-Type: text/plain" \
  -d "WITH concat(prefix_addr, '/', prefix_len) AS prefix
SELECT prefix,
       max(length(communities)) AS n_communities
FROM bmp.updates
WHERE time_received_ns >= now() - INTERVAL 1 DAY
GROUP BY prefix
ORDER BY n_communities DESC
LIMIT 5 FORMAT CSVWithNames"
```

### Traffic Dataset

The traffic dataset is available in the `flows.records` table. Each router of as215011 sends sFlow messages to [pesto](https://github.com/nxthdr/pesto), which records the flow samples in a ClickHouse database.

Each row represents a sampled network flow, capturing traffic statistics between source and destination endpoints. This dataset is more useful for internal troubleshooting, but is public for transparency and possible research use cases.


**Example Query**

Find the top 10 destination IP addresses by average bandwidth in the last 24 hours:

```sh
curl -X POST "https://nxthdr.dev/api/query/" \
  -u "read:read" \
  -H "Content-Type: text/plain" \
  -d "SELECT
  dst_addr,
  sum(bytes * sampling_rate) / (24 * 3600) as avg_bytes_per_second,
  count(*) as flow_records,
  sum(bytes * sampling_rate) as total_estimated_bytes
FROM flows.records
WHERE time_received_ns >= now() - INTERVAL 1 DAY
GROUP BY dst_addr
ORDER BY avg_bytes_per_second DESC
LIMIT 10 FORMAT CSVWithNames"
```
