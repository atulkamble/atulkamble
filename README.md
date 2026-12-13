# Atul Kamble

**Cloud Solutions Architect | DevOps Trainer | Microsoft Certified Trainer (MCT)**  
Founder & CEO of [Cloudnautic](https://cloudnautic.in) · Pune, India

**7+ years of experience** · **5,000+ learners trained** · **100+ workshops and webinars delivered**

[Portfolio](https://atulkamble.com) · [LinkedIn](https://www.linkedin.com/in/atuljkamble/) · [YouTube](https://www.youtube.com/@AtulKamble) · [atul_kamble@icloud.com](mailto:atul_kamble@icloud.com)

## Professional summary

I design infrastructure on Amazon Web Services (AWS) and Microsoft Azure. I also train engineering teams in AWS, Azure, DevOps, Azure DevOps, and Red Hat Enterprise Linux (RHEL).

In my labs, a successful deployment is the halfway point. Learners test the running application, trace failures through logs and metrics, and verify that the right alert fires.

## Technical skills

<p align="center">
<img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/amazonwebservices/amazonwebservices-original-wordmark.svg" width="42" height="42" alt="AWS" title="AWS" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/azure/azure-original.svg" width="42" height="42" alt="Microsoft Azure" title="Microsoft Azure" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/azuredevops/azuredevops-original.svg" width="42" height="42" alt="Azure DevOps" title="Azure DevOps" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/redhat/redhat-original.svg" width="42" height="42" alt="Red Hat" title="Red Hat" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/terraform/terraform-original.svg" width="42" height="42" alt="Terraform" title="Terraform" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/ansible/ansible-original.svg" width="42" height="42" alt="Ansible" title="Ansible" />
<br />
<img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/docker/docker-original.svg" width="42" height="42" alt="Docker" title="Docker" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/kubernetes/kubernetes-original.svg" width="42" height="42" alt="Kubernetes" title="Kubernetes" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/jenkins/jenkins-original.svg" width="42" height="42" alt="Jenkins" title="Jenkins" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/githubactions/githubactions-original.svg" width="42" height="42" alt="GitHub Actions" title="GitHub Actions" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/prometheus/prometheus-original.svg" width="42" height="42" alt="Prometheus" title="Prometheus" /> &nbsp; <img src="https://raw.githubusercontent.com/devicons/devicon/v2.17.0/icons/grafana/grafana-original.svg" width="42" height="42" alt="Grafana" title="Grafana" />
</p>

- **AWS architecture** — VPC networking, IAM roles, EC2, S3, Elastic Load Balancing, Auto Scaling, Lambda, ECS, Fargate, and Amazon Elastic Kubernetes Service (EKS).
- **Microsoft Azure** — Virtual Networks, Microsoft Entra ID, role-based access control (RBAC), private endpoints, Azure Kubernetes Service (AKS), Azure Monitor, and Kusto Query Language (KQL).
- **DevOps and automation** — Infrastructure as Code (IaC) with Terraform, Bicep, and AWS CloudFormation. Configuration management with Ansible. Container orchestration with Docker, Kubernetes, and Helm.
- **Azure DevOps** — Azure Boards, Azure Repos, Azure Pipelines, Azure Artifacts, multistage YAML pipelines, agent pools, templates, and deployment approvals.
- **RHEL administration** — Bash scripting, systemd, LVM, SELinux, firewalld, journalctl, and centralized logging with rsyslog.
- **Continuous integration and continuous delivery (CI/CD)** — GitHub Actions, Jenkins, Maven, JUnit, SonarQube, and JaCoCo.
- **Observability** — Prometheus metrics, Grafana dashboards, and Alertmanager notifications.

## Featured projects

### How the Azure deployment works

In the [AKS web app project](https://github.com/atulkamble/terraform-aks-webapp-deployment), Terraform provisions the infrastructure. Azure Pipelines builds and publishes the NGINX image, then deploys the application to AKS.

```mermaid
flowchart LR
  T[Terraform] -->|Provisions| R[Azure Container Registry]
  T -->|Provisions| K[AKS cluster]
  P[Azure Pipelines] -->|Pushes image| R
  P -->|Deploys workload| K
  K -->|Pulls image| R
```

### More hands-on projects

| Project | What you’ll practice |
| --- | --- |
| [Amazon EKS](https://github.com/atulkamble/github-actions-project) | Run an inventory app locally with Docker, deploy it to EKS, and explore GitHub Actions authentication with AWS OIDC. |
| [CloudOps dashboard](https://github.com/atulkamble/cloudops-dashboard) | Run NGINX, Flask, and MySQL with Docker Compose, then explore the ECS Fargate deployment templates. |
| [AWS web servers](https://github.com/atulkamble/ansible-terraform-webservers) | Provision EC2 instances with Terraform and configure separate Apache and NGINX host groups with Ansible. |
| [Azure Data Factory](https://github.com/atulkamble/Azure-Data-Factory-DataFlow-Project) | Filter employee records, calculate salaries with a 10% bonus, and verify that the output CSV contains three rows. |
| [Azure Boards](https://github.com/atulkamble/AzureBoards) | Trace a low-stock alert from a user story to the code that flags inventory below five units. |
| [RHEL web server](https://github.com/atulkamble/RHEL-Project-01) | Install Apache, publish a test page, and verify HTTP access. |
| [RHEL centralized logging](https://github.com/atulkamble/RHEL-Project-02) | Forward logs from multiple RHEL servers to a central rsyslog collector. |

[Browse all repositories](https://github.com/atulkamble?tab=repositories)

## Jenkins learning path

[Set up your Linux build agent](https://github.com/atulkamble/jenkins-pipeline-examples), then follow the labs in order or jump to a topic.

1. [Git checkout](https://github.com/atulkamble/jenkins-pipeline-examples/blob/main/labs/01-git/README.md) — Confirm which commit Jenkins built.
2. [Docker](https://github.com/atulkamble/jenkins-pipeline-examples/blob/main/labs/02-git-docker/README.md) — Tag an image with the commit SHA and run a smoke test.
3. [Java and Maven](https://github.com/atulkamble/jenkins-pipeline-examples/blob/main/labs/03-java-maven/README.md) — Publish JUnit results and archive a runnable JAR.
4. [SonarQube](https://github.com/atulkamble/jenkins-pipeline-examples/blob/main/labs/04-sonarqube/README.md) — Review JaCoCo coverage and check the quality gate.
5. [Monitoring and alerts](https://github.com/atulkamble/jenkins-pipeline-examples/blob/main/labs/05-observability/README.md) — Check Prometheus and Grafana, then trigger an alert and verify it reaches Alertmanager.

## Certifications and badges

- **Trainer** — Microsoft Certified Trainer (MCT)
- **Microsoft Certified** — Azure Solutions Architect Expert · DevOps Engineer Expert
- **Microsoft Certified** — Azure Administrator Associate, Azure AI Engineer Associate
- **Microsoft Fundamentals** — Azure (AZ-900), Azure AI (AI-900), Azure Data (DP-900), Security, Compliance, and Identity (SC-900)
- **AWS** — AWS Certified Solutions Architect – Associate
- **Badge** — GitHub Copilot Proficient

## Education

- Master of Technology (M.Tech) in Information Technology
- Master of Business Administration (MBA) in Information Technology Management

## Training and consulting

I offer architecture reviews and hands-on training online, in classrooms in Pune, and in hybrid formats. [Email me](mailto:atul_kamble@icloud.com) with your team's experience, target platform, and the project you want to build.
