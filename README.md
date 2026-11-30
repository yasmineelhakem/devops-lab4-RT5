
# FastAPI GitOps Platform: Kubernetes, Argo CD & Observability

A local Kubernetes project demonstrating **GitOps-based application deployment, automated synchronization, self-healing, monitoring, and alerting** using Kind, Argo CD, Prometheus, and Grafana.

The project deploys a FastAPI application on a local Kubernetes cluster and manages its lifecycle through Argo CD. Prometheus collects application and cluster metrics, while Grafana provides dashboards for monitoring application health, Kubernetes resources, and GitOps activity.


## Overview

The objective of this project is to build and operate a complete local GitOps environment using Kubernetes.

Instead of manually deploying and managing application resources, the project uses **Git as the single source of truth**. Argo CD continuously monitors the repository and reconciles the Kubernetes cluster with the desired state defined in Git.

The platform includes:

- A FastAPI application exposing Prometheus-compatible metrics.
- A local Kubernetes cluster running on Kind.
- Kustomize for Kubernetes manifest organization and environment-specific configuration.
- Argo CD for continuous delivery and GitOps automation.
- An App of Apps pattern to manage multiple Argo CD applications.
- Prometheus for metrics collection and alert evaluation.
- Grafana for dashboards and visualization.
- PrometheusRule resources for monitoring and alerting.


## Architecture

The platform follows a GitOps architecture in which Git stores the desired state of the infrastructure and applications.

```text
                   GitHub Repository
                          |
                    Argo CD (GitOps)
                          |
                  App of Apps Pattern
                          |
          +---------------+----------------+
          |               |                |
      FastAPI App      Monitoring     Prometheus
       Application      Stack          Alerts
          |               |
       Kustomize       Helm Chart
          |               |
          |         +-----+------+
          |         |            |
          |     Prometheus    Grafana
          |         |
          +---------+
              Metrics
```

### Main Components

| Component | Responsibility |
|---|---|
| Kind | Local Kubernetes cluster |
| Kubernetes | Container orchestration |
| FastAPI | Application and application metrics |
| Kustomize | Kubernetes manifest management |
| Argo CD | GitOps continuous delivery |
| App of Apps | Centralized management of Argo CD applications |
| Prometheus | Metrics collection and alert evaluation |
| Grafana | Monitoring dashboards and visualization |
| ServiceMonitor | Prometheus target discovery and scraping |
| PrometheusRule | Alerting rule definitions |

## Key Features

### 1. GitOps with Argo CD

Argo CD continuously monitors the Git repository and compares the desired state stored in Git with the actual state of the Kubernetes cluster.

The project uses:

- Automated synchronization.
- Self-healing to automatically revert manual changes made directly to the cluster.
- The App of Apps pattern to manage multiple applications from a central Argo CD application.

### 2. Kubernetes Configuration with Kustomize

Kustomize organizes the Kubernetes configuration into reusable base manifests and environment-specific overlays.

The base configuration defines the application resources, while the local overlay provides the configuration required for the Kind environment.

### 3. Automated Application Deployment

Changes pushed to the Git repository are detected by Argo CD and automatically synchronized with the Kubernetes cluster.

This removes the need to manually apply every application configuration change.

### 4. Self-Healing and Drift Detection

When a resource is modified manually in the cluster, Argo CD detects the difference between the live state and the desired Git state.

With automated synchronization and self-healing enabled, Argo CD restores the configuration defined in Git.

---

## Deployment Guide

### Prerequisites

Install the following tools:

- Docker
- Kind
- kubectl
- Helm
- Git

### 1. Create the Kind Cluster

```bash
kind create cluster --config kind/kind-config.yaml
kind get clusters
```

Verify the cluster:

```bash
kubectl cluster-info
kubectl get nodes
```

Point kubectl to the `devops-tp4` cluster:

```bash
kubectl cluster-info --context kind-devops-tp4
```

To check the current cluster:

```bash
kubectl config current-context
```

### 2. Build and Load the FastAPI Image

Then build the image:

```bash
docker build -t fastapi-obs:v1 .
```

Check that it exists:

```bash
docker images
```

Load it into the Kind cluster:

```bash
kind load docker-image fastapi-obs:v1 \
  --name devops-tp4
```

This makes the image available to the Kubernetes nodes.


### 3. Validate and Deploy the FastAPI Manifests

Validate the manifests without applying them:

```bash
kubectl kustomize k8s/overlays/local
```

Then check that Kubernetes accepts the configuration:

```bash
kubectl apply -k k8s/overlays/local --dry-run=server
```

**What is `--dry-run=server` in Kubernetes?**

- `--dry-run=server` means: **"Ask the Kubernetes API server to validate what I want to do, but don't actually make the changes."**

It's like checking a form before submitting it.

If validation succeeds, deploy:

```bash
kubectl apply -k k8s/overlays/local
```

Check the resources:

```bash
kubectl get all -n fastapi
```

If the Pods are running, access the application:

```bash
kubectl port-forward -n fastapi service/fastapi-service 8000:80
```

Open another terminal and test:

```bash
curl http://localhost:8000/
curl http://localhost:8000/health
curl http://localhost:8000/metrics
```

### 4. Install Argo CD

Create the Argo CD namespace:

```bash
kubectl create namespace argocd
```

Install Argo CD:

```bash
kubectl apply --server-side --force-conflicts -k argocd/install/
kubectl get pods -n argocd
```

Retrieve the Argo CD UI password:

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
-  -o jsonpath="{.data.password}" | base64 -d
echo
```


Username: `admin`

### 5. Access the Argo CD Dashboard

Forward the Argo CD API server port:

```bash
kubectl port-forward svc/argocd-server \
  -n argocd 8080:443
```

Open:

```text
https://localhost:8080
```

### 6. Deploy the GitOps Applications

Apply the root App of Apps Application manifest:

```bash
kubectl apply -f argocd/bootstrap/app-of-apps.yaml
```

Argo CD then manages the child applications defined in the repository, including:

- `fastapi-app`
- `monitoring`
- `prometheus-alerts`

Check their synchronization and health:

```bash
kubectl get applications -n argocd
```
---

## GitOps Workflow

The main deployment workflow is:

1. Modify a Kubernetes manifest in the repository.
2. Commit and push the changes to Git.
3. Argo CD detects the new repository revision.
4. Argo CD compares the desired configuration with the live cluster.
5. Automated synchronization applies the changes.
6. Argo CD continuously monitors the application state.


### Self-Healing Demonstration

To demonstrate self-healing, modify a Deployment directly in Kubernetes:

```bash
kubectl scale deployment fastapi --replicas=4 -n fastapi
```

Argo CD detects the drift and restores the replica count declared in Git.

This demonstrates the importance of Git as the single source of truth.

---

## Monitoring and Observability

The project integrates Prometheus and Grafana to monitor both application behavior and Kubernetes infrastructure.

### Prometheus

Prometheus collects metrics from:

- The FastAPI application through its `/metrics` endpoint.
- Kubernetes components and workloads.
- Argo CD.

A ServiceMonitor is configured to allow Prometheus to discover and scrape the FastAPI application.

The following PromQL query can be used to verify the availability of scraped targets:

```promql
up{namespace="fastapi"}
```

### Grafana

Grafana provides a centralized dashboard containing monitoring panels organized into several areas.

The dashboard includes:

| Dashboard Area | Metrics and Information |
|---|---|
| Argo CD Application Status | Application synchronization and health |
| Argo CD Sync Activity | Successful and failed synchronization activity |
| FastAPI Kubernetes Health | Pod and workload availability |
| Container Restarts | Container restart activity |
| CPU and Memory | Resource consumption |
| Application Metrics | HTTP request rate and application behavior |

The dashboard can be exported as JSON and stored in the repository for reuse.

---

## Alerting

PrometheusRule resources define alert conditions for application and GitOps failures.

The project includes the following alert rules:

| Alert | Description |
|---|---|
| FastAPIScrapeDown | Detects when Prometheus cannot scrape the application |
| FastAPITargetsMissing | Detects missing application monitoring targets |
| FastAPIPodCrashLooping | Detects application pods entering CrashLoopBackOff |
| FastAPIPodImagePullBackOff | Detects image pull failures |
| FastAPIContainerRestartingFrequently | Detects frequent container restarts |
| ArgoCDApplicationOutOfSync | Detects applications that remain OutOfSync |
| ArgoCDApplicationDegraded | Detects degraded Argo CD applications |

The alert rules are evaluated by Prometheus and can be inspected through the Prometheus Alerts interface.

---

## Failure Scenarios and Recovery

Several scenarios were tested to validate the behavior of the platform.

### Scenario 1: Automated Continuous Deployment

The application must be deployed with automated synchronization enabled.

First, check the live deployment and the value stored in Git:

```bash
kubectl get deployment fastapi -n fastapi
grep -n "replicas:" k8s/base/deployment.yaml
```

The Git manifest currently declares three replicas. Change it to four:

```yaml
spec:
  replicas: 4
```

Commit and push the change:

```bash
git add k8s/base/deployment.yaml
git commit -m "Scale FastAPI to four replicas"
git push
```

Watch the Deployment in the terminal:

```bash
kubectl get deployment fastapi -n fastapi -w
kubectl get pods -n fastapi -w
```

No `kubectl apply` is used in this scenario. Argo CD synchronizes the change because the application has `automated`, `prune`, and `selfHeal` enabled.

Before starting the drift test, restore the Git manifest to three replicas and push the correction:

```yaml
spec:
  replicas: 3
```

```bash
git add k8s/base/deployment.yaml
git commit -m "Restore FastAPI to three replicas"
git push
```

Wait until `fastapi-app` shows `Synced` and `Healthy`, and confirm the live Deployment has three replicas.

### Scenario 2: Drift Detection and Self-Healing

This scenario changes only the live cluster. Git continues to declare three replicas.

Manually increase the live Deployment from three replicas to four:

```bash
kubectl scale deployment fastapi -n fastapi --replicas=4
```

Watch the live state return to three replicas:

```bash
kubectl get deployment fastapi -n fastapi -w
```

In the Argo CD UI, comment on the following sequence:

1. Argo CD detects that the live Deployment has four replicas while Git declares three.
2. The application temporarily becomes `OutOfSync`.
3. The `selfHeal: true` policy starts reconciliation automatically.
4. Argo CD restores the live Deployment from four replicas to three.
5. The application returns to `Synced` and `Healthy`.

Verify the live state:

```bash
kubectl get deployment fastapi -n fastapi
kubectl get pods -n fastapi
```

The Deployment must match the replica count declared in Git. Git remains the single source of truth.

### Scenario 3: Sync Status vs Health Status

Temporarily introduce an invalid container image in Git:

```yaml
containers:
  - name: fastapi
    image: invalid.example/fastapi:does-not-exist
    imagePullPolicy: IfNotPresent
```

Commit and push the change:

```bash
git add k8s/base/deployment.yaml
git commit -m "Test invalid FastAPI image"
git push
```

Watch the Pod status:

```bash
kubectl get pods -n fastapi -w
kubectl describe pod -n fastapi
```

In the Argo CD UI, explain the distinction:

- **Sync status: `Synced`** means the Kubernetes manifest in the cluster matches the desired declaration in Git.
- **Health status: `Degraded`** means Kubernetes cannot start or maintain the application Pod.
- **Pod status: `ErrImagePull` or `ImagePullBackOff`** means the declared image is missing or cannot be pulled.

This demonstrates that a successful GitOps synchronization does not guarantee application health.

Do not leave this image in Git. Restore the valid image:

```yaml
image: fastapi-obs:v1
```

Commit and push the correction before the rollback demonstration.

### Prometheus Rule Test

The repository contains the `FastAPIPodImagePullBackOff` rule in `monitoring/alerts/prometheus-rules.yaml`.

This rule is managed by the `prometheus-alerts` Argo CD application.

Create a temporary Pod with a deliberately invalid image:

```bash
kubectl run alert-test \
  --image=invalid.example/nonexistent:0.0.1 \
  --restart=Never \
  -n fastapi
```

Watch the Pod:

```bash
kubectl get pod alert-test -n fastapi -w
```

Wait for `ImagePullBackOff`, then wait at least two minutes for the rule's `for: 2m` interval.

Forward Prometheus and open it:

```bash
kubectl port-forward -n monitoring \
  service/monitoring-kube-prometheus-prometheus 9090:9090
```

Open `http://localhost:9090/alerts` and show:

1. `FastAPIPodImagePullBackOff` transitions from `Pending` to `Firing`.
2. The alert has `severity="warning"`.
3. The alert annotations describe the image-pull failure.

Delete the test Pod:

```bash
kubectl delete pod alert-test -n fastapi
```

After Prometheus observes that the condition is no longer true, the alert returns to `Inactive`.

### Scenario 4: History and Rollback

This scenario should start from a visible bad configuration, for example the invalid image, or from a previously synchronized incorrect revision.

In the Argo CD UI:

1. Open `fastapi-app`.
2. Temporarily disable **Auto-Sync** to prevent the cluster from immediately returning to the invalid Git revision.
3. Select **History and Rollback**.
4. Identify a stable revision that precedes the invalid image change.
5. Select **Rollback**.
6. Confirm the rollback.



- Rollback restores the application from a previous Argo CD deployment revision.
- If Auto-Sync remains enabled, the application can automatically resync the current Git revision and replace the rolled-back cluster state.
- Disabling Auto-Sync for the rollback keeps the stable revision active temporarily, while Git must be corrected for a durable recovery.

For a durable fix, correct the manifest in Git and push it. After the fix:

```bash
git add k8s/base/deployment.yaml
git commit -m "Restore FastAPI stable image"
git push
```

After pushing the correction, re-enable **Auto-Sync** for `fastapi-app`.

In the presentation, verify that Argo CD returns to:

- **Sync: `Synced`**
- **Health: `Healthy`**
- **Image: `fastapi-obs:v1`**

---

## Useful Commands

### Kubernetes

```bash
kubectl get nodes
kubectl get pods -A
kubectl get all -n fastapi
kubectl get all -n monitoring
```

### Argo CD

```bash
kubectl get applications -n argocd
kubectl get pods -n argocd
```

### Prometheus Access

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-kube-prometheus-prometheus 9090:9090
```

Open:

```text
http://localhost:9090
```

Useful pages:
- `/alerts` — active alerts
- `/rules` — configured alerting and recording rules

### Grafana Access

```bash
kubectl port-forward -n monitoring \
  svc/monitoring-grafana 3000:80
```

Open:

```text
http://localhost:3000
```

### Cleanup

To remove the local Kind cluster:

```bash
kind delete cluster --name devops-tp4
```

---

## Project Objectives

This project demonstrates practical skills in:

- Kubernetes application deployment and management.
- GitOps principles and continuous delivery with Argo CD.
- Declarative infrastructure configuration using Kustomize.
- Automated synchronization and self-healing.
- Application and infrastructure observability.
- Prometheus metrics collection and PromQL.
- Grafana dashboard design.
- Alert definition and failure detection.
- Troubleshooting Kubernetes workload failures.
- Application recovery and deployment rollback.

The result is a reproducible local GitOps environment that brings together application deployment, infrastructure management, observability, and operational reliability.

