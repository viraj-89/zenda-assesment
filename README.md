# Zenda DevOps Assessment

## About the project

This project is a simple Spring Boot application deployed using Docker and Kubernetes.

I have used GitHub Actions for CI/CD and ArgoCD for GitOps deployment.

## Tools used

- Java 17
- Spring Boot
- Maven
- Docker
- Docker Hub
- GitHub Actions
- Kubernetes (Minikube)
- ArgoCD

## Application

The application has a health check API:

`/api/health`

It returns the application status.

## CI/CD

Whenever code is pushed to the main branch, GitHub Actions:

1. Downloads the source code.
2. Builds and tests the application.
3. Builds the Docker image.
4. Pushes the image to Docker Hub.

## Kubernetes

The application is deployed on Minikube with 2 replicas.

To deploy:

```bash
kubectl apply -f k8s/
```

To check pods:

```bash
kubectl get pods
```

To check service:

```bash
kubectl get svc
```

## ArgoCD

ArgoCD is connected to the GitHub repository and monitors the `k8s` folder.

Auto-sync, prune and self-heal are enabled.

To check application status:

```bash
kubectl get applications -n argocd
```

## Run locally

```bash
mvn spring-boot:run
```

Open:

- Homepage: `http://localhost:8080`
- Health API: `http://localhost:8080/api/health`

## Screenshots

Screenshots of the application, Docker, CI/CD, Kubernetes and ArgoCD are available in the `screenshots` folder.
