# Terraform on Google Cloud Platform (GCP)

## Project Overview

This repository contains multiple hands-on Terraform projects built on Google Cloud Platform (GCP) as part of my DevOps learning journey.

The projects demonstrate Infrastructure as Code (IaC) concepts including:

* Terraform Providers
* Variables
* Outputs
* Resource Creation
* State Management
* Plan, Apply, and Destroy Lifecycle
* Google Kubernetes Engine (GKE)
* Google Compute Engine (GCE)

---

## Technologies Used

* Terraform
* Google Cloud Platform (GCP)
* Google Kubernetes Engine (GKE)
* Google Compute Engine (GCE)
* Kubernetes
* Google Cloud CLI (gcloud)
* Ubuntu (WSL)
* Git & GitHub

---

## Repository Structure

```text
terraform-gcp-gke-cluster/
│
├── gke-cluster/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
│
├── vm-practice/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── terraform.tfvars
│
├── README.md
└── .gitignore
```

---

# Project 1: Google Kubernetes Engine (GKE) Cluster

## Description

This project provisions a Google Kubernetes Engine (GKE) cluster using Terraform.

### Resources Created

* GKE Cluster
* Node Pool
* Kubernetes Worker Nodes

### Input Variables

* project_id
* region
* zone
* cluster_name
* node_count
* machine_type

### Outputs

* cluster_name
* cluster_endpoint

### Commands Used

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```

### Example Output

```text
cluster_name     = "noor-gke-cluster"
cluster_endpoint = "35.xxx.xxx.xxx"
```

---

# Project 2: Google Compute Engine VM Practice

## Description

This project demonstrates Terraform Variables, Outputs, and complete Infrastructure Lifecycle Management by creating a Google Compute Engine Virtual Machine.

### Resources Created

* Compute Engine VM
* Default VPC Network
* Public IP Address

### Variables Used

```hcl
variable "vm_name" {}
variable "machine_type" {}
```

### Outputs Used

```hcl
output "vm_name" {}
output "vm_id" {}
output "machine_type" {}
```

### Terraform Lifecycle Demonstrated

```bash
terraform init
terraform validate
terraform plan
terraform apply
terraform output
terraform destroy
```

### Example Output

```text
vm_name      = "terraform-practice-vm"
machine_type = "e2-micro"
```

---

## Authentication Setup

Login to Google Cloud:

```bash
gcloud auth login
```

Configure Application Default Credentials (ADC):

```bash
gcloud auth application-default login
```

Set Active Project:

```bash
gcloud config set project noor-devops-project-497909
```

---

## Skills Demonstrated

* Infrastructure as Code (IaC)
* Terraform Fundamentals
* Terraform Variables
* Terraform Outputs
* Terraform State Management
* Terraform Resource Lifecycle
* Google Cloud Platform (GCP)
* Google Kubernetes Engine (GKE)
* Google Compute Engine (GCE)
* Kubernetes Infrastructure Provisioning
* Git & GitHub Version Control

---

## Learning Outcomes

Through these projects, I gained hands-on experience with:

* Terraform Configuration Language (HCL)
* Terraform Providers
* Variables and Outputs
* Resource Creation and Destruction
* Google Cloud Authentication (ADC)
* Kubernetes Infrastructure Deployment
* Compute Engine VM Provisioning
* Infrastructure Automation
* GitHub Project Management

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

when prompted.

---

## Future Enhancements

* Terraform Modules
* Remote State using GCS Bucket
* Kubernetes Namespace Deployment
* Kubernetes Deployment Resource
* Kubernetes Service Resource
* Helm Provider Integration
* NGINX Deployment on GKE
* CI/CD Pipeline Integration
* Monitoring and Logging Setup

---

## Author

**Noor Mohammad**

DevOps Engineer | AWS | GCP | Terraform | Docker | Kubernetes | Jenkins | Linux

GitHub: https://github.com/noormohammad161996-cloud
