---
title: 'Designing Amazon S3 - A Filesystem for the Cloud'
summary: 'Notes from Arpit class on designing amazon s3 - a filesystem for the cloud'
authors:
  - 'Adewole Caleb'
date: '2026-12-15'
topics:
  - 'Amazon S3'
  - 'Filesystem'
  - 'Cloud'
  - 'Storage'
  - 'Routing'
  - 'Access Control'
  - 'Partitioning'
  - 'Replication'
type: 'Blog'
image: '![image](../../../blobs/cover64.webp)'
---

Amazon S3 is a object storage service that provides scalable, durable, and secure storage for data. It is a key component of the Amazon Web Services (AWS) cloud platform. At the core of S3 is a key-value store where the key is the object name and the value is the object data (content of the file). The key requirement when designing are blob storage, network file system, and scalablity and cost. 

However, the biggest challenge are storage and space , routing, hot partition and access control.  The most important design decision will be imagining how blob are represented as logical and virtual files in the filesystem.

## One question is S3 read heavy or write heavy ?

> My opinion is that write heavy because the foundational approach to using S3 is to upload a file and then read it back. The reason for this is that most system write all sort of things to s3 like logs, metadata, and other data which might not be read or used every time .

Only a few percentage of read is done on the data stored compared to the ones written. Therefore, optimization on write is important while reading is slow, this way we can ensure massive data.

## Design Goals

The key features and guarantees that we want from this systems are :

1. Strong Consistency - Every read will return the latest written data and Every write will be visible to all readers.
`WRITE(f,"ball") -> READ(f) -> "ball"` i.e writing the word ball will always return the word ball.

2. Global Availability - Data should be accessible across all regions under the same namespace with no regional boundaries.

3. Disaster Recovery - Protection against flood, fire, Tornado and Earthquake.

4. Multi-tenancy - Load on one customer should not affect other customers. 

5. Cost Efficiency - Given the scale, keep the system cost efficient. Customer share the same infrastructure and resources so spining up seperate infrastructure for each customer is not efficient.


## Architecture

The idea starts from the storage device itself, which is a simple hard disk drive (HDD) or solid-state drive (SSD) on a server rack. This helps us in building the location of the data using storage stamp and location id. The storage stamp is a cluster of N racks with several storage nodes in each rack hosting several petabytes of data. Depending on the configuration, each storage stamp is max utilized for 70% - 80% of its capacity. 20% is kept reserved for handling rack failure within the stamps.

> Each rack has redundant networking and power supply to ensure availability and reliability.

This allows us to create a global and usable partitioned namespace that is addressable non-conflicting regardless of the storage nodes in this format: `S3:/<bucket_name>/<key_fragament_1>/<key_fragament_2>/.../<key_fragament_n>`. This is what is used by a location service to track and manage the namespace (storage stamps) and replication of account/namespace across the storage stamps as a means of redundancy (Disaster Recovery).

Every location service is deployed across multiple regions each having a mapping of storage stamps and their location by also updating the domain name system (DNS) to point to the location service.


```mermaid
flowchart TB
    Note1["Redundancy is pre-req for availability"]
    Note2["Even Location Svc is deployed multi-region<br/>& aware of everything"]

    User(("User"))
    Loc["Location Svc<br/>B1 → SS1<br/>B4 → SS4"]
    DNS["DNS"]

    VIP1["VIP"]
    VIP2["VIP"]

    subgraph C1["B1, B2, B3"]
        direction LR
        A1["Node"] ~~~ A2["Node"] ~~~ A3["Node"] ~~~ A4["..."] ~~~ A5["Node ✗"]
    end

    subgraph C2["B4, B5, B6, B7"]
        direction LR
        N1["Node"] ~~~ N2["Node"] ~~~ N3["Node"] ~~~ N4["..."] ~~~ N5["Node"]
    end

    Note2 -.-> Loc

    User --> VIP1
    User --> VIP2
    User <--> DNS
    DNS <--> Loc

    Loc --- VIP1
    Loc --- VIP2

    VIP1 --- C1
    VIP2 --- C2

    classDef failed stroke:#ff6b6b,stroke-width:3px,stroke-dasharray:4 4
    classDef note fill:none,stroke:none
    class A5 failed
    class Note1,Note2 note

    linkStyle 9,10 stroke:#ff6b6b,stroke-width:2px
    linkStyle 11,12 stroke:#e6d65c,stroke-width:2px

```
Location service can add new storage stamps to the system as needed to handle the growing data. If when a storage stamp gets full, a new storage stamp is added to the system. New accounts or bucket are mapped to the new stamp and if one account is huge some part of the data is moved to the new stamp or a split of namespace of existing one is relocated via load balancing.

# Inside the storage stamp

Hardware  wise storage stamp has three layers which are Stream, Partition and frontend. These are not microservices but rather a group of services (server) that solves one problem. 

- Stream Layer (Files) : Distributed file system with replication similar to the idea of the distributed filesystem (DFS) like [Hercules](https://github.com/caleberi/hercules-dfs/tree) with some servers having replication factor of at least 3 and running on regular VM.

```mermaid
flowchart TD
    Clients["Clients<br/>(Gateway)"]
    Master["Master Server<br/>(Metadata)"]

    subgraph CSN["Chunkserver Network"]
        direction LR
        C1["Chunk 1"]
        C2["Chunk 2"]
        C3["Chunk 3"]
    end

    Client["Client"]

    Clients -->|"(1) Request metadata"| Master
    Master -->|"(2) Return chunk locations"| Clients
    CSN -.->|"Heartbeats"| Master
    CSN -->|"(3) Read/Write data"| Client

```

- Frontend 

Frontend are a set of servers within a storage stamp the accepts incoming requests and responds with the required response. These are stateless servers that:

1. Accepts incoming requests and forwards them to the appropriate partition server.
2. Authenticates and checks the authorization.
3. Routes the request to partition server using a range based cached partition map.

When reading or writing large data, it is not possible to send large data like 1GB or 10GB in a single request. Therefore, we need to send the data in chunks. Hence frontend servers can stream the large file to and from the stream /  partition layer.

Streaming requires sending data over persistent connection without buffering the data ensuring that the frontend server is stateless and cannot hold the data in memory.

```mermaid
flowchart LR
    subgraph Input["Incoming items"]
        direction TB
        I1[item 1]
        I2[item 2]
        I3[item 3]
        I4[...]
    end

    subgraph Workers["Workers"]
        direction TB
        W1[Worker 1]
        W2[Worker 2]
        W3[Worker 3]
    end

    subgraph Partition["Partition server"]
        direction TB
        P1[Partition 1]
        P2[Partition 2]
    end

    Input --> W1
    Input --> W2
    Input --> W3

    W1 --> P2
    W2 --> P1
    W3 --> P1

    N["bulk keys:<br/>ii|123|abc.jpg<br/>ii|123|pqn.jpg"]
    W1 -.-> N
    W2 -.-> N
    W3 -.-> N
```

> Create a TCP server that can create 1GB file and send as and when available

