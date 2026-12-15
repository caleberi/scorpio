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

This allows us to create a global and usable partitioned namespace that is addressable non-conflicting regardless of the storage nodes in this format: `S3:/<bucket_name>/<key_fragament_1>/<key_fragament_2>/.../<key_fragament_n>`. E