<h1 align="center">Hi, I'm Eka 👋</h1>
<p align="center">
  <b>DevOps Engineer</b> · Kubernetes · GitOps · CI/CD · DevSecOps · Observability<br/>
  Jakarta, Indonesia
</p>
<p align="center">
  <a href="https://www.linkedin.com/in/ekajatirasa"><img src="https://img.shields.io/badge/LinkedIn-ekajatirasa-0A66C2?logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:ekajatirasa@gmail.com"><img src="https://img.shields.io/badge/Email-ekajatirasa%40gmail.com-D14836?logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### About me

I build the delivery platform that application teams ship on: pipelines, Kubernetes, GitOps and the security and monitoring around them.

- 🚢 **DevOps Engineer at PLN Icon Plus** — I own CI/CD and GitOps delivery for an enterprise platform of **20+ .NET and Node.js microservices** on on-prem Kubernetes (RKE2).
- 🧩 Built **reusable pipeline templates** (Azure DevOps and GitLab CI) so every service gets the same build → scan → deploy flow without copy-pasted YAML.
- 🔁 Designed **GitOps delivery with Argo CD ApplicationSets and one generic Helm chart** — onboarding a service is a single values file.
- 🔐 Run **DevSecOps gates** in the pipeline: SAST, SCA and DAST (Fortify, Sonatype Nexus IQ, SonarQube).
- 📈 Keep services observable with **Prometheus, Grafana, ELK and Datadog**.

### ⭐ Featured project

#### [k8s-gitops-platform](https://github.com/ekajatirasa/k8s-gitops-platform)

[![ci-orders-api](https://github.com/ekajatirasa/k8s-gitops-platform/actions/workflows/ci-orders-api.yml/badge.svg)](https://github.com/ekajatirasa/k8s-gitops-platform/actions/workflows/ci-orders-api.yml)
[![ci-catalog-api](https://github.com/ekajatirasa/k8s-gitops-platform/actions/workflows/ci-catalog-api.yml/badge.svg)](https://github.com/ekajatirasa/k8s-gitops-platform/actions/workflows/ci-catalog-api.yml)
[![platform-checks](https://github.com/ekajatirasa/k8s-gitops-platform/actions/workflows/platform-checks.yml/badge.svg)](https://github.com/ekajatirasa/k8s-gitops-platform/actions/workflows/platform-checks.yml)

A production-style delivery platform you can run on a laptop with `make up` — the same patterns I use at work, rebuilt with open-source tools:

- **Reusable GitHub Actions workflows** (parent/child) for Node.js and .NET services
- **Security gates before anything ships** — Semgrep SAST, Trivy SCA + image scan, OWASP ZAP DAST
- **One generic Helm chart** with secure defaults (non-root, read-only FS, probes, HPA, PDB)
- **Argo CD ApplicationSets** — staging auto-syncs, production is promoted by pull request
- **Prometheus alerts + Grafana RED dashboard** shipped with the repo
- The same pipeline written for **Azure DevOps** and **GitLab CI**

### 🛠️ Tech stack

**Containers & orchestration**<br/>
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)
![RKE2](https://img.shields.io/badge/RKE2-0075A8?logo=rancher&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)
![Harbor](https://img.shields.io/badge/Harbor-60B932?logo=harbor&logoColor=white)

**CI/CD & GitOps**<br/>
![Azure DevOps](https://img.shields.io/badge/Azure_DevOps-0078D7?logo=azuredevops&logoColor=white)
![GitLab CI](https://img.shields.io/badge/GitLab_CI-FC6D26?logo=gitlab&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)
![Argo CD](https://img.shields.io/badge/Argo_CD-EF7B4D?logo=argo&logoColor=white)

**DevSecOps**<br/>
![SonarQube](https://img.shields.io/badge/SonarQube-4E9BCD?logo=sonarqube&logoColor=white)
![Fortify](https://img.shields.io/badge/Fortify-SAST%2FDAST-5A5A5A)
![Nexus IQ](https://img.shields.io/badge/Nexus_IQ-SCA-1B1C30?logo=sonatype&logoColor=white)
![Trivy](https://img.shields.io/badge/Trivy-1904DA?logo=aqua&logoColor=white)

**Observability**<br/>
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)
![Elastic Stack](https://img.shields.io/badge/ELK-005571?logo=elasticstack&logoColor=white)
![Datadog](https://img.shields.io/badge/Datadog-632CA6?logo=datadog&logoColor=white)

**Systems, cloud & scripting**<br/>
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Bash](https://img.shields.io/badge/Bash-4EAA25?logo=gnubash&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?logo=googlecloud&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-844FBA?logo=terraform&logoColor=white)
![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)

### 🌱 Currently

- Going deeper on **Terraform** and **Ansible** for infrastructure as code
- Next for k8s-gitops-platform: image signing with cosign, External Secrets, and canary releases with Argo Rollouts

---

<p align="center"><i>Always happy to talk Kubernetes, GitOps and platform engineering — say hi on <a href="https://www.linkedin.com/in/ekajatirasa">LinkedIn</a>.</i></p>
