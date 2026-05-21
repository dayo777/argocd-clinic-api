# ArgoCD Clinic API

This directory contains the ArgoCD Application manifest for running and managing the [Clinic API Helm chart](https://github.com/dayo777/helm-clinic-api) using ArgoCD.

## Overview

This repository provides a declarative approach to deploy and manage the Clinic API application on Kubernetes clusters using ArgoCD. The `application.yaml` file defines the ArgoCD Application resource that automatically synchronizes your Kubernetes cluster with the Helm chart repository.

## Getting Started

### Prerequisites

- ArgoCD installed on your Kubernetes cluster
- Access to the source Helm chart repository: https://github.com/dayo777/helm-clinic-api.git
- MongoDB connection URI configured in the `application.yaml` file (update the `mongodb.uri` value with your own cluster connection string)
- Your Kubernetes cluster's IP address whitelisted in your MongoDB cluster's network access settings to allow database connections

### Installation

Apply the ArgoCD Application manifest to your cluster:

```bash
kubectl apply -f application.yaml
```

This will create an ArgoCD Application resource named `clinic-booking` in the `argocd` namespace.

## Configuration

The application is configured with:

- **MongoDB**: Connection string and database name for the Clinic API
- **Tracing**: OpenTelemetry endpoint for distributed tracing
- **Namespace**: Deploys to the `testns` namespace
- **Sync Policy**: Automated synchronization with pruning and self-healing enabled

Modify the Helm values in `application.yaml` under `spec.source.helm.values` to customize the deployment.

## ArgoCD Features

This application is configured with:

- **Automated Syncing**: Automatically detects and applies changes from the repository
- **Auto Pruning**: Removes resources that are no longer defined in the repository
- **Self Healing**: Automatically syncs the cluster state if it diverges from the desired state
- **Auto-create Namespace**: Creates the target namespace if it doesn't exist

## Monitoring

Monitor the synchronization status in the ArgoCD UI or using the ArgoCD CLI:

```bash
argocd app get clinic-booking
```

Check deployment logs:

```bash
kubectl logs -n testns -l app=clinic-api
```
