<p align="center">
  <img src="assets/banner.svg" alt="Awesome Database Security and Auditing Banner" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Security-Auditing/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Database-Security-Auditing?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Database-Security-Auditing/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome Database Security & Auditing

> **Curated List of SaaS/Commercial Platforms & Open-Source GitHub Projects for Database Activity Monitoring (DAM), SQL Audit Logging, Identity-Aware Access Proxies, Vulnerability Assessment & Cloud Posture Management.**

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Security & Auditing**. These tools provide real-time **Database Activity Monitoring (DAM)**, granular **SQL session and object audit trails**, **identity-aware just-in-time (JIT) access proxies**, **SQL injection firewalling**, automated **database vulnerability scanning**, and **least-privilege entitlement analytics** across relational (PostgreSQL, MySQL, Oracle, SQL Server), NoSQL (MongoDB, Redis), and cloud-native data warehouses (Snowflake, BigQuery, Redshift).

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global **database security market** is valued at approximately **$7.8 billion to $9.0 billion in 2025** and is projected to reach **$9.6 billion to $10.0 billion by 2026** (growing at a ~12.4%–13.5% CAGR), driven by cloud migration, zero-trust adoption, and strict compliance mandates (SOC 2, HIPAA, PCI-DSS, GDPR). The sector is **moderately concentrated at the top**—with hyperscalers and enterprise incumbents (IBM, Oracle, Thales/Imperva) dominating integrated compliance—while remaining **highly fragmented in specialized niches** (DAM, DSPM, identity-aware proxies, and SQL masking), where agile startups frequently innovate before being acquired by larger platforms (e.g., Varonis acquiring Cyral, Commvault acquiring Satori, and Delinea acquiring StrongDM).

---

## ☁️ SaaS/Hosted Platforms

| Product | Description | Company Size (Revenue / Valuation) | Starting Pricing | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- | :--- |
| **[IBM Security Guardium](https://ibm.com)** | Comprehensive data security and compliance platform offering continuous database activity monitoring, vulnerability assessments, automated audit trails, and real-time threat blocking. | ~$67.54B annual revenue (FY 2025) | ~$25,000+/year (~$2,000+/month, AWS Marketplace / BYOL) | 30-day free trial via AWS Marketplace (Guardium Data Protection / Insights SaaS); 90-day built-in trial for Key Lifecycle Manager |
| **[Oracle Data Safe](https://oracle.com)** | Unified cloud database security control center for Oracle databases offering automated security assessments, user risk scoring, activity auditing, sensitive data discovery, and data masking. | ~$67.36B annual revenue (FY 2026) | $0/month base (included with OCI databases); paid overage beyond 1M audit records/month per target | Free forever up to 1M audit records/month & 1,000 work requests/month per target database (12-month online retention) |
| **[Imperva Data Security Fabric](https://imperva.com)** | Enterprise Database Activity Monitoring (DAM) and data protection platform providing real-time query auditing, anomaly detection, SQL injection blocking, and regulatory compliance reporting. | ~$500M annual revenue / $3.6B valuation (acquired by Thales) | ~$25,000+/year (AWS Marketplace Private Offer / BYOL) | No self-serve free tier; custom Proof of Concept (PoC) & guided live demo |
| **[Varonis Data Security Platform](https://varonis.com)** | Automated data security and DSPM platform monitoring database permissions, sensitive data exposure, and anomalous query behavior across cloud and on-premises data stores. | ~$623.5M annual revenue (FY 2025; ~$716M TTM 2026) | ~$60,000–$88,000/year (~$5,000+/month) median entry contract | No self-serve free tier; Free Risk Assessment (guided PoC with Critical Findings Report) |
| **[Cyral](https://cyral.com)** | Stateless, cloud-native database security and governance plane delivering identity-aware access control, real-time SQL query auditing, and dynamic masking without code or database modifications. | Acquired by Varonis (~$623.5M parent revenue) | ~$50/identity/month (entry estimate) | No permanent free tier; guided PoC / risk assessment trial via Varonis |
| **[BigID](https://bigid.com)** | AI-powered data intelligence and security platform identifying exposed PII/PHI, over-privileged database accounts, and security posture gaps across structured databases. | ~$1B–$1.25B valuation (>$100M ARR) | ~$25,000–$100,000+/year (AWS Marketplace / enterprise tiers) | No self-serve free tier; Free Risk Assessment / scoped PoC evaluation |
| **[Teleport (Enterprise / Cloud)](https://goteleport.com)** | Identity-native infrastructure access platform replacing static database credentials with short-lived certificates, RBAC, and complete SQL/NoSQL session recording. | ~$1.1B valuation (~$25M+ est. ARR) | ~$15/user/resource/month (historical Team tier; now MAU/TPR usage-based) | 14-day free trial of Teleport Enterprise Cloud (full managed cluster; Community Edition free self-hosted) |
| **[Veza](https://veza.com)** | Identity security and authorization platform mapping effective permissions from identity providers down to individual database tables, roles, and privileges to enforce least privilege. | ~$808M valuation (~$1B ServiceNow acquisition agreement) | ~$25,000+/year (AWS Marketplace Private Offer / per-identity & connector) | No self-serve free tier; guided Proof of Concept (PoC) / pilot evaluation |
| **[StrongDM](https://strongdm.com)** | Zero-trust privileged access management (PAM) platform centralizing authentication, authorization, and full query/session replay auditing across relational and NoSQL databases. | ~$270M valuation (~$15M–$38M est. ARR; acquired by Delinea) | ~$50–$70/user/month (billed annually, 20-user minimum) | 14-day free trial (full zero-trust PAM evaluation) |
| **[Satori](https://satoricyber.com)** | Data Security Platform (DataSecOps) acting as a transparent proxy layer for cloud data warehouses and databases to automate access control, dynamic masking, and audit logging. | ~$25.3M total funding (acquired by Commvault in Aug 2025) | ~$95,000/year average (~$25,000+ entry tier) | No self-serve free tier; structured Proof of Concept (PoC) & 30-min guided demo |

---

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Trivy (Aqua Security)](https://github.com/aquasecurity/trivy)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/trivy?style=social&color=white)](https://github.com/aquasecurity/trivy/stargazers)  
  Comprehensive open-source vulnerability and misconfiguration scanner for auditing database container images, Kubernetes manifests, and Terraform IaC definitions before deployment.

- **[HashiCorp Vault](https://github.com/hashicorp/vault)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/vault?style=social&color=white)](https://github.com/hashicorp/vault/stargazers)  
  Industry-standard secrets management platform generating dynamic, short-lived, automatically rotated database credentials with full cryptographic audit logging.

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation and security monitoring framework for auditing database host processes, open sockets, and configuration file integrity.

- **[Teleport (Open-Source Community Edition)](https://github.com/gravitational/teleport)** [![GitHub_Stars](https://img.shields.io/github/stars/gravitational/teleport?style=social&color=white)](https://github.com/gravitational/teleport/stargazers)  
  Open-source identity-aware access proxy supporting PostgreSQL, MySQL, MongoDB, CockroachDB, and Redis with short-lived X.509 certificates and complete query audit logs.

- **[Prowler](https://github.com/prowler-cloud/prowler)** [![GitHub_Stars](https://img.shields.io/github/stars/prowler-cloud/prowler?style=social&color=white)](https://github.com/prowler-cloud/prowler/stargazers)  
  Open-source cloud security posture management (CSPM) tool performing automated CIS, SOC 2, HIPAA, PCI-DSS, and GDPR security audits across AWS RDS, Aurora, DynamoDB, Azure SQL, and Cloud SQL.

- **[Bytebase](https://github.com/bytebase/bytebase)** [![GitHub_Stars](https://img.shields.io/github/stars/bytebase/bytebase?style=social&color=white)](https://github.com/bytebase/bytebase/stargazers)  
  Open-source database DevSecOps and schema change management platform featuring SQL review policies, role-based access control, data masking, and query audit logging.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF cloud-native runtime security engine detecting anomalous database container behavior, unexpected shell spawns, and unauthorized file/network access in real time.

- **[Checkov](https://github.com/bridgecrewio/checkov)** [![GitHub_Stars](https://img.shields.io/github/stars/bridgecrewio/checkov?style=social&color=white)](https://github.com/bridgecrewio/checkov/stargazers)  
  Static code analysis tool for Infrastructure-as-Code (Terraform, CloudFormation, Kubernetes) that catches insecure database configurations, public exposures, and missing encryption before deployment.

- **[MariaDB Audit Plugin](https://github.com/MariaDB/server)** [![GitHub_Stars](https://img.shields.io/github/stars/MariaDB/server?style=social&color=white)](https://github.com/MariaDB/server/stargazers)  
  Built-in open-source server plugin for MariaDB and MySQL recording user connections, executed queries, table accesses, and failed authentication events in structured logs.

- **[Steampipe](https://github.com/turbot/steampipe)** [![GitHub_Stars](https://img.shields.io/github/stars/turbot/steampipe?style=social&color=white)](https://github.com/turbot/steampipe/stargazers)  
  Open-source zero-ETL SQL query engine for cloud security posture auditing, enabling instant SQL queries across AWS RDS, Azure SQL, GCP Cloud SQL, and IAM permissions.

- **[Boundary (HashiCorp)](https://github.com/hashicorp/boundary)** [![GitHub_Stars](https://img.shields.io/github/stars/hashicorp/boundary?style=social&color=white)](https://github.com/hashicorp/boundary/stargazers)  
  Open-source identity-based access management tool enabling audited, just-in-time sessions to private databases without exposing static passwords or network ports.

- **[pgAudit (PostgreSQL Audit Extension)](https://github.com/pgaudit/pgaudit)** [![GitHub_Stars](https://img.shields.io/github/stars/pgaudit/pgaudit?style=social&color=white)](https://github.com/pgaudit/pgaudit/stargazers)  
  Production-grade PostgreSQL extension providing granular session and object-level SQL audit logging required for financial, government, SOC 2, and ISO 27001 compliance.

- **[Acra (Cossack Labs)](https://github.com/cossacklabs/acra)** [![GitHub_Stars](https://img.shields.io/github/stars/cossacklabs/acra?style=social&color=white)](https://github.com/cossacklabs/acra/stargazers)  
  Open-source database security suite and cryptographic proxy featuring an active SQL firewall, intrusion detection, query poisoning defense, and field-level encryption for PostgreSQL and MySQL.

- **[Percona Audit Log Plugin](https://github.com/percona/percona-server)** [![GitHub_Stars](https://img.shields.io/github/stars/percona/percona-server?style=social&color=white)](https://github.com/percona/percona-server/stargazers)  
  Open-source audit logging plugin for Percona Server for MySQL providing configurable JSON/XML audit trails, user filtering, and query activity tracking.

---

## 🤝 How to Contribute

Contributions are welcome! 🎉 Please open a Pull Request to add or update SaaS platforms or open-source database security tools. Keep descriptions factual, include official links, and follow the existing table/list formatting.

---

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Database-Security-Auditing&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Database-Security-Auditing&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Database Security & Auditing**! 🙏 If you found this curated list helpful:

- ⭐ **Star** this repository to help others discover it
- 🍴 **Fork** it to customize for your own security stack
- 📢 **Share** it with your security engineering, DBA, and DevSecOps teams
- ☕ **Buy me a coffee** via [GitHub Sponsors](https://github.com/sponsors/ishandutta2007)

---

## ⚠️ Disclaimer

All product names, logos, and brands are property of their respective owners. Pricing, valuation, and revenue figures are based on publicly available benchmarks and may change over time.
