# %project.name% Configurations

This repository contains all the configuration resources required for the %project.name% project to function properly and expose its business features.

## Repository Structure

- **`configuration/`** - Base Kubernetes configurations and resources
- **`environments/`** - Environment-specific configuration templates
- **`overlays/`** - Environment-specific customizations using Kustomize
- **`mlp.yaml`** - MLP cli specific configuration for secrets and deployment settings
- **`.github/workflows/`** - CI/CD pipeline definitions for automated deployment

## Environment Configuration

The project uses Kustomize for managing environment-specific configurations.

Each environment includes:
- Ingress routing configuration via Traefik IngressRoute
- Custom middleware for security headers
- API Gateway service exposure on port 8080

## Deployment

Deployments run through the GitHub Actions workflow in [`.github/workflows/pipeline.yml`](.github/workflows/pipeline.yml), triggered by the deployment event that Mia-Platform Console creates when you deploy an environment.

The workflow has one job per environment that existed when the project was created. Each job reads the cluster credentials from the GitHub secrets named in that environment's `cluster.kubeContextVariables` (Company › Project Default Configuration), for example `KUBE_DEV_URL`, `KUBE_DEV_TOKEN` and `KUBE_DEV_CA_PEM` for development and `KUBE_PROD_*` for production. Environments without `kubeContextVariables` use `KUBE_URL`, `KUBE_TOKEN` and `KUBE_CA_PEM`. An environment added after project creation has no job: its deploy fails until a job for it is added to the workflow. Every environment uses `NEXUS_USER`, `NEXUS_TOKEN` and `NEXUS_URL`.

Define these secrets once as organization secrets, with access to the project repositories, so that every new project finds them; repository secrets with the same names take precedence.

## Prerequisites

- Kubernetes cluster with Traefik ingress controller
- Mia-Platform Console access
- Nexus registry credentials for container image

