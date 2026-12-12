# Awesome-Cloud-SIEM-Threat-Detection

# Top Cloud SIEM & Threat Detection Tools Ecosystem

<p align="center">
  <a href="https://github.com"><img src="https://shields.io✔-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg"><img src="https://shields.io" alt="Discord" /></a>
  <img src="https://shields.io" alt="Stars"/>
  <img src="https://shields.io" alt="Forks"/>
  <img src="https://shields.io" alt="Issues"/>
  <img src="https://shields.io" alt="License"/>
  <img src="https://shields.io" alt="PRs Welcome"/>
  <a href="https://github.com"><img alt="GitHub followers" src="https://shields.io" /></a>
</p>

---

# 🚀 Awesome Cloud SIEM & Threat Detection

> 🌟 A curated directory of leading Cloud SIEM, UEBA & Autonomous SOC platforms, Detection-as-Code security lakes, and open-source SIEM/XDR (`Wazuh`, `OpenSearch Security Analytics`, `Security Onion`, `Graylog`), Detection-as-Code (`Sigma`, `YARA`, `Matano`), runtime & host telemetry (`Falco`, `osquery`, `Velociraptor`), and network threat detection (`Suricata`, `Zeek`, `CrowdSec`) repositories.

---

## 📌 Overview

Modern **Cloud SIEM & Threat Detection** platforms have evolved beyond legacy regex log indexers into **petabyte-scale security data lakes**, **Detection-as-Code pipelines**, and **AI-assisted autonomous SOC engines**. By normalizing cloud audit trails (**AWS CloudTrail**, **Azure Activity**, **GCP Audit**), identity logs (**Okta**, **Entra ID**), and endpoint/network telemetry into open schemas like **OCSF**, security teams detect lateral movement, credential abuse, and zero-day intrusions in real time.

This repository tracks the modern Cloud SIEM & Threat Detection landscape across two distinct layers:
- ☁️ **SaaS / Hosted Platforms**: Commercial Cloud SIEM, UEBA, Autonomous SOC, and Security Data Lake platforms (e.g., Microsoft Sentinel, Google Security Operations / Chronicle, Cisco Splunk Enterprise Security, CrowdStrike Falcon LogScale / Next-Gen SIEM, Datadog Cloud SIEM, Sumo Logic Cloud SIEM, Panther, Exabeam / LogRhythm, Securonix, Hunters).
- 🛠️ **Open-Source GitHub Projects**: Unified SIEM & XDR engines (`Wazuh`, `OpenSearch Security Analytics`, `Security Onion`, `Graylog`), Detection-as-Code rule frameworks (`Sigma`, `YARA`, `Matano`, `StreamAlert`), runtime & forensic threat hunting (`Falco`, `osquery`, `Velociraptor`, `Chainsaw`, `Hayabusa`), and network IDS & SOAR (`Suricata`, `Zeek`, `CrowdSec`, `Shuffle`, `MISP`).

---

## 📑 Table of Contents

- [💡 Core Cloud SIEM & Threat Detection Concepts](#-core-cloud-siem--threat-detection-concepts)
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
  - [Top Open-Source Repositories (Ranked by Stars)](#-top-open-source-repositories-ranked-by-stars)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [🤝 How to Contribute](#-how-to-contribute)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 💡 Core Cloud SIEM & Threat Detection Concepts

| Concept / Mechanism | Full Form / Standard | Primary Focus |
|:---|:---|:---|
| **Detection-as-Code & Sigma** | Version-Controlled Rules (`Sigma`, `Python`, `YARA-L`) + CI/CD Unit Tests | 📜 Writing portable, peer-reviewed threat detection logic in Git and compiling rules across SIEM backends. |
| **Security Data Lakes & OCSF** | Open Cybersecurity Schema Framework + Columnar Storage (`Iceberg / Parquet`) | 🧊 Decoupling hot detection streaming from low-cost multi-year object storage for instant threat hunting. |
| **UEBA, RBA & Agentic AI Triage** | User & Entity Behavior Analytics, Risk-Based Alerting & AI SOC Copilots | 🧠 Correlating low-fidelity signals into high-confidence MITRE ATT&CK attack chains while auto-investigating alerts. |

---

## 📊 Sector Overview & Market Dynamics

> The global Cloud SIEM, Next-Gen SIEM, and Autonomous SOC market exceeds **$14 billion+** in 2026 and is projected to surpass **$36 billion by 2033** (**14.2%+ CAGR**), catalyzed by AI SOC analysts, OCSF normalization, and the shift from legacy on-prem SIEMs to cloud-native security data lakes. Commercial leaders (**Microsoft Sentinel**, **Google SecOps / Chronicle**, **Cisco Splunk ES**, **CrowdStrike Falcon LogScale**, **Datadog Cloud SIEM**, **Panther**, **Securonix**, **Exabeam**, **Sumo Logic**, **Hunters**) dominate enterprise SOCs, while open-source platforms (**Wazuh**, **Sigma**, **OpenSearch**, **Security Onion**, **Suricata**, **Zeek**, **Matano**) empower SecOps engineers to build sovereign, transparent detection stacks.

---

## ☁️ SaaS / Hosted Platforms

Below is a detailed comparison of commercial Cloud SIEM, UEBA, Security Data Lake, and Autonomous SOC platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:

| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Query Languages, Schemas & Detections | Pricing & Starting Tiers | Free Tier & Free Trial Limits |
|:---|:---|:---|:---|:---|:---|
| **[Microsoft Sentinel](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Cloud-native SIEM and SOAR platform powered by Microsoft Security Copilot, unified Defender XDR, and security data lake tiers. | KQL (Kusto Query Language), MITRE ATT&CK analytics, UEBA, SOAR Playbooks | **Pay-as-you-go** (Analytics Logs from **~$4.30/GB**; Commitment tiers from **$296/day** for 100 GB/day) | **Permanent Free Tier**: Office 365 & Azure Activity logs **free forever** + **31-day free trial** (up to 10 GB/day) |
| **[Google Security Operations (Chronicle)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Planet-scale Cloud SIEM and SOAR powered by Google infrastructure, Gemini AI, Mandiant threat intel, and 12-month hot retention. | YARA-L 2.0, UDM (Unified Data Model), Mandiant Intel, curated Google Cloud detections | **Quote-based** (Metered by annual log ingest/day or active employees; Enterprise & Enterprise Plus) | **No permanent free tier**; tailored Google SecOps enterprise sandbox & Mandiant threat assessment |
| **[Cisco Splunk Enterprise Security (Cloud)](https://splunk.com)** | **~$220B+ Parent Market Cap** (NASDAQ: CSCO; $28B acquisition) | 🟢 Enterprise Cloud SIEM analytics powerhouse featuring Risk-Based Alerting (RBA), SPL querying, SOAR, and 2,500+ ecosystem apps. | SPL (Search Processing Language), CIM (Common Information Model), RBA, MITRE ATT&CK | **Workload / Ingest-based** (Starts around **~$150/GB/day** annual ingest or SVC compute-unit tiers) | **No permanent free tier**; **14-day Splunk Cloud free trial** (up to 5 GB/day ingest) |
| **[CrowdStrike Falcon LogScale & Next-Gen SIEM](https://crowdstrike.com)** | **~$90B+ Public Market Cap** (NASDAQ: CRWD) | 🦅 High-speed index-free log management (formerly Humio) and AI-native SIEM unifying Falcon endpoint/cloud telemetry with third-party logs. | LogScale Query Language, Charlotte AI SOC, OCSF & CrowdStrike Threat Graph | **Ingest / Asset-based** (Falcon LogScale & Next-Gen SIEM tiered by daily GB ingest & Falcon assets) | **No permanent free tier**; **15-day full-platform free trial** + Falcon LogScale Community Edition |
| **[Datadog Cloud SIEM](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Real-time Cloud SIEM analyzing operational logs, cloud audit trails, and identity events in one stream without separate SIEM pipelines. | Datadog Query Syntax, 500+ OOTB MITRE ATT&CK rules, Watchdog AI, Case Management | **$5/million analyzed log events** (Cloud SIEM ingested & analyzed; separate from log retention) | **No permanent free tier**; **14-day full-feature free trial** across Cloud SIEM & Log Management |
| **[Sumo Logic Cloud SIEM](https://sumologic.com)** | **~$1.7B Acquisition Scale** (Francisco Partners private equity) | 🔵 Multi-tenant SaaS Cloud SIEM and log analytics platform automating alert triage, entity correlation, and MITRE ATT&CK threat mapping. | Sumo Logic Search Language, Rule Tuning Expressions, automated Insight clustering | **Zero-Ingest / Scan-based** (Flex licensing metered by analytics scan volume & Cloud SIEM entities) | **Permanent Free Tier**: Free plan with **1 GB/day log ingest** + **30-day Cloud SIEM Enterprise trial** |
| **[Panther](https://panther.com)** | **$1.4B Valuation** ($140M+ raised, Series B unicorn) | 🐆 Cloud-native SIEM built for Detection-as-Code in Python and YAML, normalizing logs into an open Snowflake or S3 security data lake. | Python & YAML Detections, SQL Data Lake querying, OCSF schemas, Git CI/CD workflows | **Usage-based** (Metered by monthly log volume ingested in TB; Enterprise custom-quoted) | **No permanent free tier**; **14-day free trial** with pre-built Python/YAML detection packs |
