# Terraform GCP GKE Cluster

## Project Overview

This project demonstrates how to provision and manage a Google Kubernetes Engine (GKE) cluster on Google Cloud Platform (GCP) using Terraform. The infrastructure is defined as code (IaC), enabling automated, repeatable, and scalable cloud resource provisioning.

The project creates a Kubernetes cluster along with a managed node pool that can be used for deploying containerized applications.

---

## Technologies Used

* Terraform
* Google Cloud Platform (GCP)
* Google Kubernetes Engine (GKE)
* Kubernetes
* Google Cloud CLI (gcloud)
* Ubuntu (WSL)

---

## Project Architecture

Terraform → Google Cloud Provider → GKE Cluster → Node Pool → Kubernetes Workloads

---

## Prerequisites

Before running this project, ensure the following are installed and configured:

* Terraform
* Google Cloud SDK (gcloud CLI)
* kubectl
* Google Cloud Account
* GCP Project with billing enabled
* Application Default Credentials (ADC) configured

---

## Project Structure

```text
terraform-gke-lab/
│
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars
├── .terraform.lock.hcl
└── README.md
```

---

## Terraform Configuration Files

### main.tf

Contains:

* Google Provider Configuration
* GKE Cluster Resource
* Node Pool Resource

### variables.tf

Contains input variables:

* project_id
* region
* zone
* cluster_name

### terraform.tfvars

Contains actual values used by Terraform:

```hcl
project_id   = "noor-devops-project-497909"
region       = "asia-south1"
zone         = "asia-south1-a"
cluster_name = "noor-gke-cluster"
```

### outputs.tf

Displays:

* Cluster Name
* Cluster Endpoint

---

## Authentication Setup

Login to Google Cloud:

```bash
gcloud auth login
```

Configure Application Default Credentials:

```bash
gcloud auth application-default login
```

Set active project:

```bash
gcloud config set project noor-devops-project-497909
```

---

## Initialize Terraform

```bash
terraform init
```

---

## Validate Configuration

```bash
terraform validate
```

---

## Review Execution Plan

```bash
terraform plan
```

---

## Deploy Infrastructure

```bash
terraform apply
```

Type:

```text
yes
```

when prompted.

---

## Verify GKE Cluster

List available clusters:

```bash
gcloud container clusters list
```

Example Output:

```text
NAME              LOCATION
noor-gke-cluster  asia-south1-a
```

---

## Project Outputs

Example:

```text
cluster_name = "noor-gke-cluster"
cluster_endpoint = "35.xxx.xxx.xxx"
```

---

## Resources Created

### GKE Cluster

```text
noor-gke-cluster
```

### Node Pool

```text
node-pool
```

### Machine Type

```text
e2-medium
```

### Region

```text
asia-south1
```

### Zone

```text
asia-south1-a
```

---

## Learning Outcomes

Through this project, I gained hands-on experience with:

* Infrastructure as Code (IaC)
* Terraform Providers
* Terraform State Management
* Google Cloud Platform (GCP)
* Google Kubernetes Engine (GKE)
* Kubernetes Infrastructure Deployment
* Authentication using Application Default Credentials (ADC)
* Terraform Planning and Provisioning Workflow

---

## Cleanup

To avoid unnecessary cloud charges:

```bash
terraform destroy
```

Type:

```text
yes
```

to remove all created resources.

---

## Author

**Noor Mohammad**

DevOps Engineer | Terraform | AWS | GCP | Docker | Kubernetes | Jenkins | Linux

GitHub: https://github.com/noormohammad161996-cloud

---

## Future Enhancements

* Kubernetes Namespace Deployment using Terraform
* Kubernetes Deployment Resource
* Kubernetes Service Resource
* Helm Provider Integration
* NGINX Application Deployment
* CI/CD Pipeline Integration
* Monitoring and Logging Setup
