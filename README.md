
# Catalog Microservice — MSOA

## Description
An independent e-commerce microservice responsible for
product consultation and catalog management.

## Technologies
- Python and FastAPI
- SQLite
- REST API V1 and V2
- Apache Kafka
- Docker
- Kubernetes
- NGINX

## Features
- Product listing and consultation
- API versioning
- Asynchronous event publishing with Kafka
- Docker containerization
- Kubernetes deployment with three replicas
- Weighted Round Robin load balancing
- Automatic Pod recovery

## REST Endpoints

| Method | Endpoint |
|--------|----------|
| GET | /products |
| GET | /products/{product_id} |
| GET | /v2/products |
| GET | /v2/products/{product_id} |
| POST | /products/{product_id}/consultations |

## Docker Hub

Image: `ouatile/catalog-service:1.0`

## Kubernetes

kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

## NGINX

Weighted Round Robin with weights 1, 2 and 3.

Pod IP addresses must be updated in the NGINX
configuration and ConfigMap for each new cluster.

## External Dependencies

Kafka is managed separately as shared infrastructure.
The Kafka bootstrap server is configurable through
the KAFKA_BOOTSTRAP_SERVERS environment variable.

## Author

Yousra Ouatile
Master Big Data & Data Science
Module: Microservice-Oriented Architectures (MSOA)
