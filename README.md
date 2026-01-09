# ArgoCD Application Configuration

<p align="center">
  <img src="https://img.shields.io/badge/Argo%20CD-1e0b3e?style=for-the-badge&logo=argo&logoColor=#d16044" alt="ArgoCD"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/YAML-CB171E?style=for-the-badge&logo=yaml&logoColor=white" alt="YAML"/>
  <img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white" alt="GitLab"/>
</p>

<p align="center">
  <b>GitOps-based Continuous Deployment with ArgoCD</b>
</p>

---

## 📋 Overview

This repository contains Kubernetes manifests and ArgoCD application configurations for deploying applications using the **GitOps** methodology. ArgoCD continuously monitors this Git repository and automatically syncs the desired state to your Kubernetes cluster.

## 🏗️ Project Structure

```
├── app.yaml              # ArgoCD Application manifest (alternative)
├── application.yaml      # ArgoCD Application manifest
├── notes.md              # Setup commands and useful links
├── dev/
│   ├── deployment.yaml   # Kubernetes Deployment manifest
│   └── service.yaml      # Kubernetes Service manifest
└── README.md
```

## ⚙️ ArgoCD Application Features

| Feature | Status | Description |
|---------|--------|-------------|
| **Auto-Sync** | ✅ Enabled | Automatically syncs changes from Git to cluster |
| **Self-Heal** | ✅ Enabled | Reverts manual changes made to the cluster |
| **Prune** | ✅ Enabled | Removes resources deleted from Git |
| **Create Namespace** | ✅ Enabled | Automatically creates target namespace |

## 🚀 Getting Started

### Prerequisites

- Kubernetes cluster (Minikube, Kind, EKS, GKE, AKS, etc.)
- `kubectl` configured to access your cluster
- ArgoCD installed on your cluster

### 1️⃣ Install ArgoCD

```bash
# Create argocd namespace
kubectl create namespace argocd

# Install ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

### 2️⃣ Access ArgoCD UI

```bash
# Check ArgoCD services
kubectl get svc -n argocd

# Port forward to access the UI
kubectl port-forward svc/argocd-server 8080:443 -n argocd
```

Access the UI at: **https://localhost:8080**

### 3️⃣ Get Admin Credentials

```bash
# Get the initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 --decode && echo
```

> **Username:** `admin`  
> **Password:** Output from the command above

### 4️⃣ Deploy the Application

```bash
# Apply the ArgoCD Application manifest
kubectl apply -f application.yaml
```

## 📦 Application Details

| Property | Value |
|----------|-------|
| **Application Name** | `myapp-argo-application` |
| **Target Namespace** | `myapp` |
| **Source Repository** | GitLab Config Repo |
| **Source Path** | `dev/` |
| **Docker Image** | `nanajanashia/argocd-app:1.2` |
| **Replicas** | 2 |
| **Container Port** | 8080 |

## 🔗 Useful Links

| Resource | Link |
|----------|------|
| 📘 ArgoCD Getting Started | [Documentation](https://argo-cd.readthedocs.io/en/stable/getting_started/) |
| 🔐 ArgoCD CLI Login | [Documentation](https://argo-cd.readthedocs.io/en/stable/getting_started/#4-login-using-the-cli) |
| ⚙️ Declarative Setup | [Documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/) |
| 🐳 Docker Image | [Docker Hub](https://hub.docker.com/repository/docker/nanajanashia/argocd-app) |

## 🔄 GitOps Workflow

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Developer │────▶│  Git Push   │────▶│   ArgoCD    │────▶│ Kubernetes  │
│             │     │  (GitLab)   │     │   Syncs     │     │   Cluster   │
└─────────────┘     └─────────────┘     └─────────────┘     └─────────────┘
```

1. **Developer** pushes changes to the Git repository
2. **ArgoCD** detects changes in the repository
3. **ArgoCD** syncs the desired state to the Kubernetes cluster
4. **Self-healing** ensures the cluster state matches Git

## 📝 License

This project is open source and available under the [MIT License](LICENSE).

---

<p align="center">
  Made with ❤️ using ArgoCD and Kubernetes
</p>
