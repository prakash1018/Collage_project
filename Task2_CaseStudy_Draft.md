# Task 2.1 draft: Wikimedia data engineering approach

Wikimedia combines event-driven ingestion with batch analytics. Sources include MediaWiki and web applications, including Varnish web-request logs; records are semi-structured JSON governed by JSON Schema. EventGate validates and produces events to Kafka, which buffers streams. Gobblin moves data into Hadoop HDFS; Spark and Presto process the lake, Hive catalogs datasets, and Druid/AQS serves aggregated analytics. Airflow schedules workflows. This hybrid separates continuous capture from high-throughput refinement and lets multiple consumers reuse streams. Kafka partitions distribute reads and writes, while HDFS and Spark distribute storage and computation, supporting scale-out (Apache Airflow, 2026; Apache Hadoop, n.d.; Apache Kafka, 2026).

JSON plus JSON Schema suits Wikimedia’s polyglot, open-source environment: events remain readable without specialist Avro clients, while Git-managed schemas and compatibility checks replace a central registry. The trade-off is repeated field-name overhead and weaker typing; Wikimedia must maintain its own schema distribution and evolution tools. Avro with a schema registry offers compact binary records and reader/writer schema resolution, but adds client coupling and governance overhead. It could suit tightly controlled high-volume streams, while JSON is easier for broad community integration (Apache Avro, n.d.; JSON Schema, n.d.). HDFS with batch Spark/Presto also adds latency and operational complexity compared with a managed lakehouse or stream-processing service.

Event and web-request logs can expose user behaviour. Apply data minimisation, pseudonymisation, purpose limits, retention rules, schema review and role-based access; publish only approved aggregates and audit exports.

## Task 2.2 references (Harvard style; case study itself omitted)

Apache Airflow (2026) ‘Architecture overview’. Apache Airflow Documentation. Available at: https://airflow.apache.org/docs/apache-airflow/stable/core-concepts/overview.html (Accessed: 16 November 2026).
Apache Avro (n.d.) ‘Specification’, version 1.12.0. Apache Avro Documentation. Available at: https://avro.apache.org/docs/1.12.0/specification/ (Accessed: 16 November 2026).
Apache Hadoop (n.d.) ‘HDFS Architecture’. Apache Hadoop Documentation. Available at: https://hadoop.apache.org/docs/r3.4.3/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html (Accessed: 16 November 2026).
Apache Kafka (2026) ‘Introduction’. Apache Kafka Documentation. Available at: https://kafka.apache.org/documentation.html (Accessed: 16 November 2026).
JSON Schema (n.d.) ‘Specification’. Available at: https://json-schema.org/specification (Accessed: 16 November 2026).
