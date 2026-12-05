```mermaid
flowchart LR
  n2["Debezium (CDC)"]
  n4[["Apache Kafka"]]
  n5[("Amazon S3")]
  n6(["PostgreSQL (OLTP / CDC)"])

  n2 -->|"SQL · 100 MB/s"| n4
  n4 -->|"SQL · 100 MB/s"| n5
  n6 -->|"SQL · 100 MB/s"| n2

  classDef knarrSource fill:#0c4a6e,stroke:#38bdf8,color:#f4f4f5
  classDef knarrQueue fill:#312e81,stroke:#a78bfa,color:#f4f4f5
  classDef knarrProc fill:#134e4a,stroke:#2dd4bf,color:#f4f4f5
  classDef knarrStorage fill:#451a03,stroke:#f59e0b,color:#f4f4f5
  classDef knarrSink fill:#500724,stroke:#ec4899,color:#f4f4f5
  classDef knarrOrch fill:#1e1b4b,stroke:#818cf8,color:#f4f4f5
  class n2 knarrProc
  class n4 knarrQueue
  class n5 knarrStorage
  class n6 knarrSource
```