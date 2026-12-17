# Awesome-Database-Security-Auditing

## Top Database Security & Auditing Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Database Activity Monitoring (DAM), SQL Audit Logging, Identity-Aware Access Proxies, Vulnerability Assessment & Posture Management*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Database Security & Auditing**. These tools provide real-time Database Activity Monitoring (DAM), granular SQL session and object audit trails, identity-aware just-in-time access proxies, SQL injection firewalling, automated database vulnerability scanning, and least-privilege entitlement analytics across relational, NoSQL, and cloud-native databases.



**Examples** include Oracle Data Safe, Imperva Data Security, IBM Guardium, Cyral, Veza, StrongDM, Teleport, Varonis, BigID, and Satori (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, database audit plugins, zero-trust database proxies, cloud database security posture scanning, and SQL firewalling — ideal for DBAs, security engineers, SOC analysts, and compliance architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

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



## Open-Source GitHub Projects



- **[pgAudit (PostgreSQL Audit Extension)](https://github.com)**  

  Production-grade PostgreSQL extension providing granular session and object-level SQL audit logging required for financial, government, SOC 2, and ISO 27001 compliance.



- **[Teleport (Open-Source Community Edition)](https://github.com)**  

  Open-source identity-aware access proxy supporting PostgreSQL, MySQL, MongoDB, CockroachDB, and Redis with short-lived X.509 certificates and complete query audit logs.



- **[Boundary (HashiCorp)](https://github.com)**  

  Open-source identity-based access management tool enabling audited, just-in-time sessions to private databases without exposing static passwords or network ports.



- **[Acra (Cossack Labs)](https://github.com)**  

  Open-source database security suite and cryptographic proxy featuring an active SQL firewall, intrusion detection, query poisoning defense, and field-level encryption for PostgreSQL and MySQL.



- **[MariaDB Audit Plugin](https://github.com)**  

  Built-in open-source server plugin for MariaDB and MySQL recording user connections, executed queries, table accesses, and failed authentication events in structured logs.



- **[Percona Audit Log Plugin](https://github.com)**  

  Open-source audit logging plugin for Percona Server for MySQL providing configurable JSON/XML audit trails, user filtering, and query activity tracking.



- **[Prowler](https://github.com)**  

  Open-source cloud security posture management tool performing automated CIS, SOC 2, HIPAA, PCI-DSS, and GDPR security audits across AWS RDS, Aurora, DynamoDB, Azure SQL, and Cloud SQL.



- **[Steampipe](https://github.com)**  

  Zero-ETL security auditing tool allowing engineers to query cloud database configurations, IAM roles, encryption flags, and CIS compliance benchmarks using standard SQL.



- **[Cloud Custodian](https://github.com)**  

  CNCF rules engine for cloud governance and security auditing that detects publicly exposed databases, unencrypted storage, and non-compliant snapshots in real time.



- **[Open Policy Agent (OPA)](https://github.com)**  

  General-purpose policy-as-code engine used to enforce fine-grained query authorization and auditable decision logging across database proxies and data access layers.



- **[Apache Ranger](https://github.com)**  

  Centralized open-source security framework providing fine-grained access policies, dynamic column masking, and comprehensive audit logging across data platforms.



- **[Wazuh](https://github.com)**  

  Open-source security monitoring, SIEM, and XDR platform capable of ingesting, correlating, and alerting on PostgreSQL, MySQL, MongoDB, and Oracle database audit logs.



- **[Falco](https://github.com)**  

  CNCF cloud-native runtime security engine using eBPF to detect anomalous file access, unexpected shells, and suspicious network connections inside database containers and hosts.



- **[Osquery](https://github.com)**  

  Open-source operating system instrumentation framework exposing host configurations, listening database ports, file integrity, and running processes as SQL-queryable tables.



- **[OpenBao](https://github.com)**  

  Open-source secrets management engine providing dynamic, short-lived, automatically rotated database credentials with full cryptographic audit trails for every lease issued.



- **[ProxySQL](https://github.com)**  

  High-performance protocol-aware MySQL/MariaDB proxy featuring query rules, SQL firewalling, query digest logging, and connection multiplexing to shield backend databases.



- **[pgBouncer](https://github.com)**  

  Lightweight PostgreSQL connection pooler supporting TLS termination, HBA authentication enforcement, and centralized connection logging.



- **[Hoplite / Cartography (Lyft)](https://github.com)**  

  CNCF open-source infrastructure security asset graph that maps relationships between cloud databases, IAM principals, network security groups, and public exposure paths.



- **[InSpec (Chef)](https://github.com)**  

  Open-source compliance and security testing framework providing automated CIS hardening profiles for PostgreSQL, MySQL, MariaDB, MongoDB, and Oracle servers.



- **[Trivy (Aqua Security)](https://github.com)**  

  Comprehensive open-source vulnerability and misconfiguration scanner for auditing database container images, Kubernetes manifests, and Terraform IaC definitions before deployment.



### Additional Strong Open-Source Options



- **[Greenbone OpenVAS](https://github.com)** — Full-featured open-source vulnerability scanner capable of auditing exposed database ports, weak ciphers, and unpatched database versions.

- **[Lynis](https://github.com)** — Battle-tested open-source security auditing tool for Unix/Linux systems performing deep configuration checks on local PostgreSQL, MySQL, and Redis installations.

- **[SQLMap](https://github.com)** — Open-source penetration testing tool used by security teams to audit applications for SQL injection vulnerabilities and database takeover risks.

- **[Auditbeat (Elastic)](https://github.com)** — Lightweight open-source shipper for collecting Linux audit framework events and database configuration file integrity changes.

- **[Netdata](https://github.com)** — Real-time open-source infrastructure and database observability agent for detecting anomalous connection floods and query spikes.
