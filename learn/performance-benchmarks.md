---
description: >-
  JWT credential issuance and verification performance on a single Sunbird RC
  node, with the workload and resources used in each test.
layout:
  width: wide
  title:
    visible: true
  description:
    visible: true
  tableOfContents:
    visible: true
  outline:
    visible: true
  pagination:
    visible: true
  metadata:
    visible: true
  tags:
    visible: true
  actions:
    visible: true
  anchors:
    visible: true
---

# Performance benchmarks

On one 16-vCPU Azure Kubernetes Service (AKS) node, Sunbird RC averaged **300 issuance requests per second**, with **99% completing within 380 ms**. In a separate verification test on the same node, it averaged **714 requests per second**, with **99% completing within 198 ms**.

## Credential API results

Each row covers a full 30-minute run, including a 60-second ramp-up. The p95 and p99 columns show how long 95% and 99% of requests took to complete. Replicas are credentials service pods. Threads are concurrent JMeter clients across both load generators.

| API    | Requests/s | p95 (ms) | p99 (ms) | Errors / requests | Replicas / threads |
| ------ | ---------: | -------: | -------: | ----------------- | -----------------: |
| Issue  |     300.07 |      287 |      380 | 1 in 540,187      |             5 / 40 |
| Issue  |     219.52 |      267 |      309 | 0 in 395,167      |             3 / 30 |
| Verify |     713.70 |      141 |      198 | 0 in 1,284,688    |             3 / 50 |
| Verify |     696.38 |      156 |      199 | 0 in 1,253,512    |             5 / 50 |

**Issuance.** Each successful request signed a new JWT credential and stored it in PostgreSQL. One connection dropped during the 40-thread run. An earlier five-replica run with 150 threads reached 312 requests/s at a higher p99 latency of 1,629 ms.

**Verification.** Clients repeatedly verified credentials by ID from a pool of 1,000 previously issued JWTs. Both configurations completed every request successfully.

## Test setup

| Item            | Configuration                                                                                                                                   |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Cluster         | One Standard\_D16as\_v5 node in Azure Central India, with 16 vCPU and 64 GiB RAM. All services and the database shared this node.               |
| Software        | Sunbird RC v2.1.0.1, nginx 1.28, PostgreSQL 18, and Vault 1.13.                                                                                 |
| Request path    | HTTP through nginx to the credentials service, with API authentication disabled.                                                                |
| Credentials     | One issuer and one schema, using the `jwt_vc_json` format.                                                                                      |
| Load generation | Apache JMeter 5.6 on two Azure worker VMs with 2 vCPU each. Concurrent threads determined the request rate.                                     |
| Storage         | PostgreSQL used a 128 GiB Premium SSD (P10) for the two issuance runs in the table and an 8 GiB Premium SSD (P2) for verification.              |
| Response checks | For issuance, JMeter checked for HTTP 201 and the expected credential format. For verification, it checked for HTTP 200 and an `ISSUED` status. |

### Service resources

CPU and memory requests and limits are per replica.

| Service                   | Replicas | CPU request / limit (vCPU) | Memory request / limit |
| ------------------------- | -------: | -------------------------: | ---------------------: |
| Credentials service       |   3 or 5 |                      1 / 2 |            2 GB / 2 GB |
| Identity service          |        1 |                    0.5 / 2 |            2 GB / 2 GB |
| Credential schema service |        1 |                    0.5 / 1 |            2 GB / 2 GB |
| nginx                     |        1 |                    0.5 / 2 |       64 MiB / 256 MiB |
| PostgreSQL                |        1 |                   0.25 / 1 |        512 MiB / 1 GiB |
| Vault                     |        1 |                  0.1 / 0.5 |      256 MiB / 512 MiB |

PostgreSQL allowed 100 connections. In the two tabulated issuance runs and the five-replica verification run, each credentials, identity, and credential schema service instance had a 10-connection pool limit.

## Resource usage

The table compares node usage during steady load for the two runs highlighted above. Memory is the working set.

| Metric                      | Issue (5 replicas, 40 threads) | Verify (3 replicas, 50 threads) |
| --------------------------- | -----------------------------: | ------------------------------: |
| Mean node CPU (vCPU)        |                            7.7 |                             4.6 |
| Peak node CPU (vCPU)        |                            7.9 |                             4.7 |
| Peak node memory (GiB)      |                            3.5 |                             3.0 |
| Peak PostgreSQL connections |                             81 |                              78 |

The credentials service limited issuance throughput. Each replica averaged about 1.1 vCPU. During verification, the bottleneck was nginx. Its single pod was throttled in 78–80% of CPU scheduling periods across the two verification runs at its configured 2-vCPU limit.

## Comparing these results with your deployment

Each configuration was measured once, with one API under load and one PostgreSQL instance. A deployment that mixes issuance and verification, authenticates clients, or replicates the database for high availability has a different workload. The latency figures include the network path from the Azure load generators.

To reproduce the tests, deploy Sunbird RC with the resources above, create an issuer and schema, and seed the verification pool. Run one API at a time with the listed thread counts and report throughput, latency, and errors over the full 30 minutes. [Sunbird RC repository](https://github.com/Sunbird-RC/sunbird-rc-core)
