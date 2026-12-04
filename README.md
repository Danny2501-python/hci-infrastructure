# HCI Data Platform Infrastructure

<picture>
  <source media="(prefers-reduced-motion: no-preference)" srcset="assets/project-cover-motion.webp">
  <img src="assets/project-cover.webp" alt="An isometric Kubernetes cluster with data platform services">
</picture>

Helm charts and Kubernetes manifests for the HCI data platform. The repository groups infrastructure by service.

| Layer | Components |
| --- | --- |
| Orchestration and development | [Airflow](airflow/), [Jupyter](jupyter/), [Gitea](gitea/) |
| Data and storage | [PostgreSQL](postgresql/), [MinIO](minio-dev/), [Kafka](kafka-dev/) |
| Lakehouse and query | [Iceberg REST](iceberg-rest-dev/), [Spark](spark-iceberg-dev/), [Trino](trino/) |
| Networking | [NGINX Ingress](ingress-nginx/), [MetalLB](metallb/) |

Start with the directory for the service you need. Deployment depends on target-cluster configuration and appropriate access.

## HCI platform components

- [Data ingestion and orchestration](https://github.com/Danny2501-python/hci-data_ops)
- [dbt models and analytics serving](https://github.com/Danny2501-python/hci-data_serving)
