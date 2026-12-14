\# Task 3 – Infrastructure as Code (IaC) with Terraform



\## Objective

Provision a local Docker container using Terraform.



\## Tools Used

\- Terraform

\- Docker Desktop

\- Windows PowerShell

\- Git and GitHub



\## Project Description

This project demonstrates Infrastructure as Code (IaC) using Terraform. The Docker provider is used to download an Nginx image and create a Docker container.



\## Implementation Steps



1\. Installed Terraform on Windows.

2\. Verified Docker Desktop was running.

3\. Created a Terraform project directory.

4\. Created the `main.tf` configuration file.

5\. Configured the Docker provider.

6\. Defined an Nginx Docker image resource.

7\. Defined a Docker container resource named `terraform-nginx`.

8\. Mapped host port 8081 to container port 80.

9\. Executed `terraform init` to initialize Terraform.

10\. Executed `terraform validate` to validate the configuration.

11\. Executed `terraform plan` to preview infrastructure changes.

12\. Executed `terraform apply` to create the Docker container.

13\. Verified the container using `docker ps`.

14\. Verified resources using `terraform state list`.

15\. Executed `terraform destroy` to remove the Terraform-managed infrastructure.



\## Terraform Commands Used



```powershell

terraform init

terraform validate

terraform plan

terraform apply

terraform state list

terraform state show docker\_container.nginx\_container

terraform destroy

```



\## Expected Outcome



Successfully provisioned an Nginx Docker container using Terraform and verified the infrastructure using Docker and Terraform state commands. Finally, destroyed the Terraform-managed resources.



\## Project Files



\- `main.tf` – Terraform configuration.

\- `.terraform.lock.hcl` – Provider dependency lock file.

\- `README.md` – Project documentation.

\- `execution-logs.txt` – Execution evidence.



\## Conclusion



This task demonstrates the basic concepts of Infrastructure as Code (IaC), Terraform providers, resource management, Terraform state, infrastructure provisioning, and infrastructure destruction.

