# E-bank: microservices with a Jenkins pipeline

A small banking application split into services, with a Jenkins pipeline that builds the images and deploys them to Kubernetes.

```
 git ──► Jenkins ──► build images (in parallel) ──► Docker Hub ──► kubectl apply ──► Kubernetes

 Angular client ──► gateway ──► customer-service ──► MySQL
                        └─────► account-service ───► PostgreSQL
                                     └──► calls customer-service

 All services use discovery-service (Eureka) and config-service.
```

| Part | Technology |
|---|---|
| Services | Java 17, Spring Boot 3.4, Spring Cloud |
| Client | Angular, served by NGINX |
| Pipeline | `Jenkinsfile` |
| Deployment | `docker-compose.yml` for one machine, `k8s/` for a cluster |

## Run the pipeline

Jenkins needs Docker, `kubectl` and two credentials: `dockerhub` and `kubeconfig`. Change `DOCKER_HUB_USERNAME` in the `Jenkinsfile` and the image names in `k8s/` to your own account. The manifests expect a namespace named `cicd`.

## Limits

- Only `config-service` and `discovery-service` are active in the pipeline. The other services are commented out.
- Images use the `latest` tag, so a rollback to an exact version is not possible yet.
- The pipeline does not run tests or security scans.
- Database passwords in `docker-compose.yml` and `k8s/` are demo values written in plain text.
