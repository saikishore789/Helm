# Helm

# What is Helm?

**Helm** is the **package manager for Kubernetes**.

Think of Helm like:

| Platform   | Package Manager |
| ---------- | --------------- |
| Ubuntu     | apt             |
| RHEL       | yum             |
| Python     | pip             |
| Node.js    | npm             |
| Kubernetes | Helm            |

Instead of manually deploying dozens of Kubernetes YAML files, Helm lets you package them into a **Chart** and deploy them with a single command.

---

# Why Do We Need Helm?

Imagine deploying:

* Deployment
* Service
* Ingress
* ConfigMap
* Secret
* HPA
* ServiceAccount

Manually:

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
kubectl apply -f ingress.yaml
kubectl apply -f configmap.yaml
kubectl apply -f secret.yaml
```

As applications grow, managing hundreds of YAML files becomes difficult.

Helm solves this by packaging everything together.

```bash
helm install myapp ./mychart
```

---

# Helm Architecture

![Image](https://images.openai.com/static-rsc-4/za-M1NP-FDhOe41dbz5S8TkvJEeuOZL8u3LY3Kg2alkn1JUQNkXPelF9jQQt58ljtJTtZfXdzta_qKCRw7o8gUuDQJcuyjQ2WVDxkwmuLyTMuzUsKd0_Hehj_d1815nHX2bwRTLstW1CDx-vGTxJHU7Qi1Xlv9leuZ7iB3hmEUvWCFAsFgCY0XRF54-7aX2y?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/xIODFm3sUWU4Ed3Gc38ewzq79iu1KxIzi2o7qJeasfY18KuML6AvwtkEAktz8S7Q6C2PnsOvkwJu4rHpYQJXXrdkFNQH9ha-4htjclT4dhSu0DjVEry3lV4e1OQ2zDpT1jDWvvgwj4Et-rjQ8aN5p01kaUAZQTpwu7LX6k4JJPiHO8Xoc9qXoqLiUWVanQgc?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/FEmnI_soo_C_WkJlrF8RCHviYXQrQWVfzVpMATjpmMbxthUhF9qZdFfXcihLoeuiXFB1nhBQy5HuNBW-RWll6K4928NoRloQB7QPcN2S0ubi9-HiykecRd_2BME6Q1HXEqOd5x6qO60450Eg0TP1sDrsJmOrmuitXUNpwx1_OESIc_asoQzisElKk0PN9oA9?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/WtqcoJS0IM3cQmWeHQymJJHPtRQPSPULXrs4uofsjfOZovwk14x2e1-8CaJGtQjU80k20nHqk_tqfNJWsd_t0xT-9ROCdD22MIjcM46yMftx1IET0TzlsJF47Re3NZWeIUOkv4XbtMz2QYupAfx97r3eenWaE3UuyWJTR2XB0CAzrih52oM3oMJYUsjK0PHq?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/V8FFGmNhUXXSg0SlZUmgJgovOECh9ONCVosrxIoN0Rn3BHyvoqZIvWAq2cjVWnBPDoN9f5sth1UrcxmTdutsQdDQVmxeNkiUrV9Uiggf_iR_z-pDm3nWV2vAm85vKk39r3XqBjQgAwp-fW7O5n3Jwyt6LqIMjz4kjBSlUsrd1VSdYv5O8pDq5VKZbAEZTr6X?purpose=fullsize)

![Image](https://images.openai.com/static-rsc-4/1Na16MfrPsCmZ3xwgkQHkqgc2q17wtYMfYsU7pS-sgi8qdCix6_Due0PAWtUVqwsNzK6M7H2KbsXs68IpkhGQIESD6Oq7-x5e3r_VnFTHcpk2vLTuVoRvFHzK8bs4K-DkTOkaJiXzwWEe5nkTGhLPTmsjPCqfktdI-i1F7vNa9wFgGjRn5xgZ9ABtbV4hWev?purpose=fullsize)

### Main Components

### 1. Chart

A Chart is a package containing Kubernetes manifests.

Example:

```text
nginx-chart/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
```

---

### 2. Values

Values are variables used in templates.

Example:

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: "1.25"
```

---

### 3. Templates

Templates contain Kubernetes YAML with placeholders.

Example:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Release.Name }}
spec:
  replicas: {{ .Values.replicaCount }}
```

---

### 4. Release

When a chart is installed:

```bash
helm install webapp nginx-chart
```

A **Release** is created.

```text
Chart + Values = Release
```

---

# How Helm Works

Developer:

```bash
helm install myapp ./chart
```

Helm:

1. Reads values.yaml
2. Renders templates
3. Generates Kubernetes YAML
4. Applies manifests to cluster

Result:

```text
Helm Chart
      ↓
Template Rendering
      ↓
Kubernetes YAML
      ↓
AKS Cluster
```

---

# Create Your First Helm Chart

### Create Chart

```bash
helm create webapp
```

Generated structure:

```text
webapp/
├── Chart.yaml
├── values.yaml
├── charts/
└── templates/
```

---

### Install Chart

```bash
helm install webapp ./webapp
```

Verify:

```bash
helm list
```

Output:

```text
NAME     NAMESPACE REVISION STATUS
webapp   default   1        deployed
```

---

# Helm Templates Example

### values.yaml

```yaml
replicaCount: 3

image:
  repository: nginx
  tag: "1.25"
```

### deployment.yaml

```yaml
spec:
  replicas: {{ .Values.replicaCount }}

  containers:
  - image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
```

Generated output:

```yaml
replicas: 3

containers:
- image: nginx:1.25
```

---

# Environment-Specific Deployments

### Dev

```yaml
replicaCount: 1
```

### Prod

```yaml
replicaCount: 10
```

Install:

```bash
helm install webapp ./chart -f dev-values.yaml
```

or

```bash
helm install webapp ./chart -f prod-values.yaml
```

---

# Common Helm Commands

### Install

```bash
helm install myapp ./chart
```

---

### Upgrade

```bash
helm upgrade myapp ./chart
```

---

### Rollback

View revisions:

```bash
helm history myapp
```

Rollback:

```bash
helm rollback myapp 2
```

---

### Uninstall

```bash
helm uninstall myapp
```

---

### List Releases

```bash
helm list -A
```

---

# Why Helm is Useful

## 1. Reusability

One chart can be used for:

```text
Development
Testing
UAT
Production
```

by changing values.

---

## 2. Versioning

Track releases:

```text
Revision 1
Revision 2
Revision 3
```

Rollback easily.

---

## 3. Easy Application Installation

Install popular software in minutes.

Examples:

* NGINX Ingress Controller
* Prometheus
* Grafana
* cert-manager

Example:

```bash
helm install ingress-nginx ingress-nginx/ingress-nginx
```

---

## 4. Parameterization

Instead of creating:

```text
deployment-dev.yaml
deployment-test.yaml
deployment-prod.yaml
```

use:

```yaml
replicaCount: 1
```

or

```yaml
replicaCount: 10
```

---

# Real-Time AKS Example

Suppose your team manages an Azure Kubernetes Service cluster.

You deploy:

```text
Frontend
Backend
Redis
Ingress
```

Using Helm:

```bash
helm install ecommerce ./ecommerce-chart
```

Everything is deployed together.

---

# Helm vs Kustomize

| Feature            | Helm | Kustomize |
| ------------------ | ---- | --------- |
| Templates          | Yes  | No        |
| Variables          | Yes  | Limited   |
| Package Manager    | Yes  | No        |
| Release Tracking   | Yes  | No        |
| Rollbacks          | Yes  | No        |
| Built into kubectl | No   | Yes       |

---

# Helm + GitOps

Tools like:

* Argo CD
* Flux

can deploy Helm charts automatically.

Workflow:

```text
Git Repository
      ↓
Helm Chart
      ↓
ArgoCD
      ↓
AKS Cluster
```

---

# Helm Interview Questions

### Difference Between Chart and Release?

**Chart** = Package/template

**Release** = Running instance of a chart

Example:

```bash
helm install app1 nginx-chart
helm install app2 nginx-chart
```

One chart → Two releases.

---

### How to See Rendered YAML?

```bash
helm template myapp ./chart
```

---

### Dry Run Before Deployment

```bash
helm install myapp ./chart --dry-run
```

---

# Summary

Helm is Kubernetes' package manager that:

✅ Packages Kubernetes manifests into reusable charts
✅ Supports environment-specific configuration through values files
✅ Tracks releases and revisions
✅ Supports upgrades and rollbacks
✅ Simplifies deployment of complex applications
✅ Is widely used in AKS, EKS, GKE, and enterprise Kubernetes environments




