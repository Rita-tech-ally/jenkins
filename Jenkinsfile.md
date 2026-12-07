<p align="center">
  <img width="222" height="111" alt="OTMS Logo" src="https://github.com/user-attachments/assets/52da3d55-e27c-4b2b-8fb7-0e34af0ca088" />
</p>

# OTMS Database Monitoring - Dashboard Design and Requirements

---

## Author Information

| **Author** | **Created on** | **Version** | **L0 Reviewer** | **L1 Reviewer** | **L2 Reviewer** |
| ---------- | -------------- | ----------- | --------------- | --------------- | --------------- |
| Yogesh     | 07-12-2026     | v1.0        | Anitha          | Prashant/Prince | Sandeep/Ravindra |

---

## Table of Contents

1. [Introduction](#1-introduction)
2. [Need for Database Monitoring](#2-need-for-database-monitoring)
3. [Monitoring Architecture and Dashboard Designing Flow](#3-monitoring-architecture-and-dashboard-designing-flow)
4. [Dashboard Layout and Wireframes](#4-dashboard-layout-and-wireframes)
5. [Dashboard Panels and Visualizations](#5-dashboard-panels-and-visualizations)
6. [Dashboard Filters and Design Standards](#6-dashboard-filters-and-design-standards)
7. [Conclusion](#7-conclusion)
8. [Contact Information](#8-contact-information)
9. [References](#9-references)

---

## 1. Introduction

This document defines the **dashboard design, layout structure, panels, visualizations, and filtering standards** for centralized database monitoring in **OTMS (OT-Microservices)**.

The dashboards cover **ScyllaDB** and **PostgreSQL** across **Dev, QA, and Production** environments using **Prometheus** for metric collection and **Grafana** for visualization.

---

## 2. Need for Database Monitoring

| Requirement | Purpose |
| :--- | :--- |
| **Availability & Node Health Visibility** | Immediately detect down database instances, unreachable exporters, or degraded ScyllaDB cluster nodes |
| **Latency & Throughput Tracking** | Monitor read/write latency, query response times, and request/transaction rates under normal and peak workloads |
| **Capacity & Resource Planning** | Track CPU, memory, disk utilization, disk I/O, and database growth before storage or memory exhaustion occurs |
| **Concurrency & Contention Analysis** | Identify PostgreSQL connection exhaustion, blocked sessions, deadlocks, and long-running transactions |
| **Overload & Maintenance Detection** | Spot ScyllaDB compaction backlogs, request shedding, and PostgreSQL dead tuples or replication lag early |
| **Alert Correlation & Root-Cause Analysis** | Provide visual historical context when Alertmanager triggers Warning or Critical alerts |

---

## 3. Monitoring Architecture and Dashboard Designing Flow

### 3.1 Database Monitoring Architecture

```text
+-------------------+       +-------------------+       +-------------------+
|     ScyllaDB      |       |    PostgreSQL     |       |  Database Hosts   |
| (Native :9180)    |       |                   |       |                   |
+---------+---------+       +---------+---------+       +---------+---------+
          |                           |                           |
          |                           v                           v
          |                 +-------------------+       +-------------------+
          |                 | postgres_exporter |       |   Node Exporter   |
          |                 |     (:9187)       |       |     (:9100)       |
          |                 +---------+---------+       +---------+---------+
          |                           |                           |
          +---------------------------+---------------------------+
                                      |
                                      v  (Scrape every 15s–30s)
                          +-----------------------+
                          |      Prometheus       |
                          |       (:9090)         |
                          +-----------+-----------+
                                      |
                        +-------------+-------------+
                        |                           |
                        v                           v
            +-----------------------+   +-----------------------+
            |  Grafana Dashboards   |   |     Alertmanager      |
            |       (:3000)         |   |       (:9093)         |
            +-----------------------+   +-----------+-----------+
                                                    |
                                              +-----+-----+
                                              |           |
                                              v           v
                                            Slack       Email
```

### 3.2 Step-by-Step Dashboard Designing Flow

| Step | Designing Phase | Description |
| :--- | :--- | :--- |
| **1** | **Identify Critical DB Metrics** | Map required availability, latency, throughput, resource, and internal health metrics for ScyllaDB and PostgreSQL |
| **2** | **Verify Metric Collection & Labels** | Confirm Prometheus scrapes ScyllaDB native metrics, `postgres_exporter`, and `node_exporter` with `environment`, `database`, and `instance` labels |
| **3** | **Define Top-Down Dashboard Hierarchy** | Structure dashboards from high-level health KPIs $\rightarrow$ workload & latency trends $\rightarrow$ DB internals $\rightarrow$ host resource utilization |
| **4** | **Create Wireframes (Excalidraw)** | Design clean, scannable dashboard layouts separating ScyllaDB and PostgreSQL operational views |
| **5** | **Select Appropriate Visualizations** | Match each metric to Stat panels, Gauges, Time Series graphs, or Bar/Table panels based on data behavior |
| **6** | **Configure Filters & Threshold Colors** | Add dynamic dropdown variables (`environment`, `cluster` / `database`, `instance`) and color thresholds (`<80%` Green, `≥80%` Warning, `≥90%` Critical) |
| **7** | **Validate Baseline & Alert Alignment** | Verify panel accuracy under workload, establish performance baselines, and align visual thresholds with Alertmanager rules |

---

## 4. Dashboard Layout and Wireframes

> **Design Note:** Excalidraw wireframes for both dashboards are stored under `docs/assets/` (`scylladb-dashboard-wireframe.png` and `postgresql-dashboard-wireframe.png`).

### 4.1 ScyllaDB Monitoring Dashboard Layout

- **Dashboard Name:** `OTMS - ScyllaDB Monitoring`
- **Top Filter Bar:** `Environment` | `Cluster` | `Instance` | `Time Range (Last 1h)` | `Auto-Refresh (15s)`

```text
+-----------------------------------------------------------------------------+
|                        OTMS - SCYLLADB MONITORING                           |
+-----------------------------------------------------------------------------+
| Environment: [All]   Cluster: [All]   Instance: [All]   Range: [Last 1h]    |
+-----------------------------------------------------------------------------+
|  Node Status  |  Cluster Health  | Active Connections |   Disk Usage (%)    |
|      UP       |   3 / 3 Nodes    |         48         |        42.5%        |
+-----------------------------------------------------------------------------+
|                                      |                                      |
|      Read & Write Throughput         |       Read & Write Latency (ms)      |
|      (Time Series - Req/sec)         |       (Time Series - p95 / p99)      |
|                                      |                                      |
+--------------------------------------+--------------------------------------+
|                                      |                                      |
|      Pending Compactions             |     Dropped / Rejected Requests      |
|      (Time Series - Count)           |     (Time Series - Request Shedding) |
|                                      |                                      |
+--------------------------------------+--------------------------------------+
|                        |                        |                           |
|   CPU Utilization (%)  | Memory Utilization (%) |   Disk I/O (IOPS / B/s)   |
|   (Time Series)        | (Gauge / Time Series)  |   (Time Series)           |
|                        |                        |                           |
+------------------------+------------------------+---------------------------+
```

### 4.2 PostgreSQL Monitoring Dashboard Layout

- **Dashboard Name:** `OTMS - PostgreSQL Monitoring`
- **Top Filter Bar:** `Environment` | `Database` | `Instance` | `Time Range (Last 1h)` | `Auto-Refresh (15s)`

```text
+-----------------------------------------------------------------------------+
|                       OTMS - POSTGRESQL MONITORING                          |
+-----------------------------------------------------------------------------+
| Environment: [All]   Database: [All]   Instance: [All]   Range: [Last 1h]   |
+-----------------------------------------------------------------------------+
|   DB Status   |  Exporter Status | Connection Usage % |  Cache Hit Ratio %  |
|      UP       |        UP        |   35% (35 / 100)   |        99.2%        |
+-----------------------------------------------------------------------------+
|                                      |                                      |
|      Transaction Throughput          |        Query Latency (ms)            |
|      (Time Series - TPS)             |        (Time Series)                 |
|                                      |                                      |
+--------------------------------------+--------------------------------------+
|                                      |                                      |
|  Long-Running Txns & Blocked Locks   |     Deadlocks & Dead Tuples          |
|  (Time Series / Stat)                |     (Time Series - Count)            |
|                                      |                                      |
+--------------------------------------+--------------------------------------+
|                                      |                                      |
|    Database Size & Growth (GB)       |        Replication Lag (sec)         |
|    (Time Series / Stat)              |        (Time Series)                 |
|                                      |                                      |
+--------------------------------------+--------------------------------------+
|                        |                        |                           |
|   CPU Utilization (%)  | Memory Utilization (%) |   Disk Usage (%) & I/O    |
|   (Time Series)        | (Time Series)          |   (Gauge / Time Series)   |
|                        |                        |                           |
+------------------------+------------------------+---------------------------+
```

---

## 5. Dashboard Panels and Visualizations

### 5.1 ScyllaDB Dashboard Panels

| Row / Section | Panel Name | Metric / Data Tracked | Visualization | Purpose & Visual Thresholds |
| :--- | :--- | :--- | :--- | :--- |
| **Overview KPIs** | **Node Availability** | Node `UP` / `DOWN` status (`up`) | Stat Panel | Instant health check (`1` = Green/UP, `0` = Red/DOWN) |
| **Overview KPIs** | **Cluster Health** | Healthy nodes vs. total nodes (`scylla_gossip_live` / `dead`) | Stat Panel | Detect degraded cluster membership immediately |
| **Overview KPIs** | **Active CQL Connections** | Current client connections (`scylla_transport_current_connections`) | Stat Panel | Monitor OTMS service connection load |
| **Overview KPIs** | **Disk Utilization (%)** | Root/data partition usage % | Gauge | Prevent storage exhaustion (`<80%` Green, `≥80%` Yellow, `≥90%` Red) |
| **Performance** | **Read & Write Throughput** | Read and write requests/sec | Time Series | Track database read/write workload trends |
| **Performance** | **Read & Write Latency** | Coordinator read/write latency (ms) | Time Series | Detect query response time degradation against baseline |
| **DB Internals** | **Pending Compactions** | Active/pending compaction tasks | Time Series | Identify compaction backlog before read latency spikes |
| **DB Internals** | **Dropped / Rejected Requests** | Request shedding rate (requests/sec) | Time Series | Detect overload conditions (`>0` indicates request shedding) |
| **Host Resources** | **CPU Utilization (%)** | Host CPU usage % | Time Series | Detect compute bottlenecks on ScyllaDB nodes |
| **Host Resources** | **Memory Utilization (%)** | Host/DB memory usage % | Gauge / Time Series | Monitor memory pressure (`≥85%` Warning) |
| **Host Resources** | **Disk I/O** | Read/write IOPS and throughput (bytes/sec) | Time Series | Identify storage I/O bottlenecks during compaction or heavy writes |

### 5.2 PostgreSQL Dashboard Panels

| Row / Section | Panel Name | Metric / Data Tracked | Visualization | Purpose & Visual Thresholds |
| :--- | :--- | :--- | :--- | :--- |
| **Overview KPIs** | **Database Availability** | PostgreSQL instance status (`pg_up`) | Stat Panel | Instant DB availability check (`1` = UP, `0` = DOWN) |
| **Overview KPIs** | **Exporter Health** | `postgres_exporter` target reachability | Stat Panel | Separate collector failure from actual database downtime |
| **Overview KPIs** | **Connection Utilization (%)** | Active connections vs. `max_connections` | Gauge | Prevent connection exhaustion (`<80%` Green, `≥80%` Yellow, `≥90%` Red) |
| **Overview KPIs** | **Buffer Cache Hit Ratio (%)** | Shared buffer hit percentage | Gauge | Measure memory cache effectiveness (target `>95%`) |
| **Performance** | **Transaction Throughput** | Commits and rollbacks per second (TPS) | Time Series | Track overall database transactional workload |
| **Performance** | **Query Latency** | Average/tail query execution time (ms) | Time Series | Identify slow query degradation |
| **Contention** | **Long-Running Transactions** | Max active transaction duration (seconds) | Time Series / Stat | Catch stuck or unclosed transactions early |
| **Contention** | **Locks & Blocked Sessions** | Count of waiting/blocked sessions | Time Series | Detect transaction lock contention |
| **Maintenance** | **Deadlocks** | Deadlock count over time | Time Series | Identify concurrent transaction conflicts |
| **Maintenance** | **Dead Tuples** | Dead tuple count across tables | Time Series | Track autovacuum efficiency and table bloat risk |
| **Storage & HA** | **Database Size & Growth** | Total DB size (GB) & daily growth rate | Stat / Time Series | Forecast storage capacity requirements |
| **Storage & HA** | **Replication Lag** | Primary-to-replica lag (seconds / bytes) | Time Series | Monitor replica synchronization health (where configured) |
| **Host Resources** | **CPU, Memory & Disk Usage** | Host CPU %, Memory %, Disk %, and Disk I/O | Gauge / Time Series | Correlate database slowdowns with underlying host limits |

---

## 6. Dashboard Filters and Design Standards

### 6.1 Dynamic Dashboard Variables

| Variable | Label / Filter Source | Purpose |
| :--- | :--- | :--- |
| **`$environment`** | `environment` (`dev`, `qa`, `production`) | Isolate metrics by OTMS deployment environment |
| **`$cluster` / `$database`** | `cluster` (ScyllaDB) / `datname` (PostgreSQL) | Filter metrics for a specific cluster or database schema |
| **`$instance`** | `instance` (host IP or node name) | Drill down into an individual database node |
| **`$__rate_interval`** | Built-in Grafana interval variable | Automatically adjust rate windows cleanly across zoom levels |

### 6.2 Visual Design & Usability Standards

- **Threshold Color Coding:** Panels use consistent threshold colors matching OTMS alerting rules — **Green** (Normal), **Yellow/Orange** (Warning: Disk/Connections `≥80%`, Memory `≥85%`), and **Red** (Critical: Disk/Connections `≥90%`, Node/DB Down).
- **Top-Down Scannability:** Critical availability and saturation gauges appear in the top row so engineers can assess database health within seconds.
- **Collapsible Rows:** Panels are grouped into collapsible rows (*Overview KPIs*, *Performance*, *DB Internals / Contention*, *Host Resources*) to keep dashboards uncluttered and fast to load.
- **Alert Annotations:** Grafana dashboards display alert state transitions directly on Time Series graphs to correlate metric spikes with fired alerts.

---

## 7. Conclusion

This document outlines the dashboard design, architecture flow, wireframes, panel specifications, and filtering standards for monitoring **ScyllaDB** and **PostgreSQL** in OTMS. Implementing these structured Grafana dashboards provides clear operational visibility, supports baseline analysis, and accelerates incident troubleshooting alongside Prometheus and Alertmanager.

---

## 8. Contact Information

| Name | Email |
| :--- | :--- |
| Yogesh | yogesh.snaatak@mygurukulam.co |

---

## 9. References

| Reference | Link |
| :--- | :--- |
| **Grafana Dashboards Documentation** | https://grafana.com/docs/grafana/latest/dashboards/ |
| **Grafana Visualizations Documentation** | https://grafana.com/docs/grafana/latest/panels-visualizations/ |
| **Grafana Template Variables** | https://grafana.com/docs/grafana/latest/dashboards/variables/ |
| **Prometheus Documentation** | https://prometheus.io/docs/introduction/overview/ |
| **ScyllaDB Monitoring Documentation** | https://monitoring.docs.scylladb.com/ |
| **PostgreSQL Exporter Documentation** | https://github.com/prometheus-community/postgres_exporter |
