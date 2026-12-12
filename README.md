![Awesome Cloud SIEM & Threat Detection Banner](assets/banner.svg)

# 🚀 Awesome Cloud SIEM & Threat Detection

## 🛡️ Top Cloud SIEM, Detection-as-Code & Threat Detection Tools Ecosystem

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection?style=flat-square&color=gold" alt="Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection/network/members"><img src="https://img.shields.io/github/forks/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection?style=flat-square&color=blue" alt="Forks"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection/issues"><img src="https://img.shields.io/github/issues/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection?style=flat-square&color=orange" alt="Issues"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection/blob/main/LICENSE"><img src="https://img.shields.io/github/license/ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection?style=flat-square&color=green" alt="License"/></a>
  <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square" alt="PRs Welcome"/>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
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



> The global Cloud SIEM, Next-Gen SIEM, and Autonomous SOC market exceeds **$14 billion+** in 2026 and is projected to surpass **$36 billion by 2033** (**14.2%+ CAGR**), catalyzed by AI SOC analysts, OCSF normalization, and the shift from legacy on-prem SIEMs to cloud-native security data lakes. The sector is **moderately concentrated** at the enterprise tier—led by hyperscalers and major security vendors (**Microsoft Sentinel**, **Google SecOps / Chronicle**, **Cisco Splunk ES**, **CrowdStrike Falcon LogScale**, **Datadog Cloud SIEM**, **Panther**, **Sumo Logic**)—while remaining **moderately fragmented** across specialized Detection-as-Code, security data lake, and open-source ecosystems (**Wazuh**, **Sigma**, **OpenSearch**, **Security Onion**, **Suricata**, **Zeek**).



---



## ☁️ SaaS / Hosted Platforms



Below is a detailed comparison of commercial Cloud SIEM, UEBA, Security Data Lake, and Autonomous SOC platforms. Platforms are **sorted by size (market cap/valuation/parent scale, descending)**:



| Product | Company Size (Valuation / Funding / Scale) | Focus & Core Features | Query Languages, Schemas & Detections | Pricing & Starting Tiers | Free Tier & Free Trial Limits |

|:---|:---|:---|:---|:---|:---|

| **[Microsoft Sentinel](https://microsoft.com)** | **~$3T+ Parent Market Cap** (NASDAQ: MSFT) | 🔷 Cloud-native SIEM and SOAR platform powered by Microsoft Security Copilot, unified Defender XDR, and security data lake tiers. | KQL (Kusto Query Language), MITRE ATT&CK analytics, UEBA, SOAR Playbooks | **Pay-as-you-go** (Analytics Logs from **~$4.30/GB**; Commitment tiers from **$296/day** for 100 GB/day) | **Permanent Free Tier**: Office 365 & Azure Activity logs **free forever** + **31-day free trial** (up to 10 GB/day) |

| **[Google Security Operations (Chronicle)](https://google.com)** | **~$2T+ Parent Market Cap** (NASDAQ: GOOGL) | ☁️ Planet-scale Cloud SIEM and SOAR powered by Google infrastructure, Gemini AI, Mandiant threat intel, and 12-month hot retention. | YARA-L 2.0, UDM (Unified Data Model), Mandiant Intel, curated Google Cloud detections | **~$1.95/GB/year** (Standard), **~$2.40/GB/year** (Enterprise), **~$4.60/GB/year** (Enterprise Plus) | **No permanent free tier**; tailored enterprise sandbox + free GCP/Workspace audit log ingest (up to 10 GB/day on qualifying tiers) |

| **[Cisco Splunk Enterprise Security (Cloud)](https://splunk.com)** | **~$220B+ Parent Market Cap** (NASDAQ: CSCO; $28B acquisition) | 🟢 Enterprise Cloud SIEM analytics powerhouse featuring Risk-Based Alerting (RBA), SPL querying, SOAR, and 2,500+ ecosystem apps. | SPL (Search Processing Language), CIM (Common Information Model), RBA, MITRE ATT&CK | **Workload / Ingest-based** (Starts around **~$150/GB/day** annual ingest or SVC compute-unit tiers) | **No permanent free tier**; **14-day Splunk Cloud free trial** (up to 5 GB/day ingest) |

| **[CrowdStrike Falcon LogScale & Next-Gen SIEM](https://crowdstrike.com)** | **~$90B+ Public Market Cap** (NASDAQ: CRWD) | 🦅 High-speed index-free log management (formerly Humio) and AI-native SIEM unifying Falcon endpoint/cloud telemetry with third-party logs. | LogScale Query Language, Charlotte AI SOC, OCSF & CrowdStrike Threat Graph | **~$5.95/GB** (AWS Marketplace PAYG for third-party ingested data; native Falcon telemetry included) | **15-day full-platform free trial** + **10 GB/day free third-party ingest** (7-day retention) for Falcon Insight XDR customers |

| **[Datadog Cloud SIEM](https://datadoghq.com)** | **~$40B+ Market Cap** (NASDAQ: DDOG) | 🐕 Real-time Cloud SIEM analyzing operational logs, cloud audit trails, and identity events in one stream without separate SIEM pipelines. | Datadog Query Syntax, 500+ OOTB MITRE ATT&CK rules, Watchdog AI, Case Management | **$5/million analyzed log events** (Cloud SIEM ingested & analyzed; separate from log retention) | **No permanent free tier**; **14-day full-feature free trial** across Cloud SIEM & Log Management |

| **[Sumo Logic Cloud SIEM](https://sumologic.com)** | **~$1.7B Acquisition Scale** (Francisco Partners private equity) | 🔵 Multi-tenant SaaS Cloud SIEM and log analytics platform automating alert triage, entity correlation, and MITRE ATT&CK threat mapping. | Sumo Logic Search Language, Rule Tuning Expressions, automated Insight clustering | **~$0.225–$0.25/credit** (Cloud Flex Credits; Enterprise Security / Suite required for Cloud SIEM) | **Permanent Free Tier**: Free plan with **1 GB/day log ingest** + **30-day Cloud SIEM Enterprise trial** |

| **[Panther](https://panther.com)** | **$1.4B Valuation** ($140M+ raised, Series B unicorn) | 🐆 Cloud-native SIEM built for Detection-as-Code in Python and YAML, normalizing logs into an open Snowflake or S3 security data lake. | Python & YAML Detections, SQL Data Lake querying, OCSF schemas, Git CI/CD workflows | **$50,000/year per 1 TB/month** ingestion (AWS Marketplace 12-month contract; includes 1-year retention) | **No permanent free tier**; **14-day free trial** with pre-built Python/YAML detection packs |

---

## 🛠️ Open-Source GitHub Projects

### ⭐ Top Open-Source Repositories (Ranked by Stars)

| Repository | Category | Description | GitHub_Stars |
|:---|:---|:---|:---|
| **[osquery](https://github.com/osquery/osquery)** | 🖥️ Endpoint Telemetry | SQL-powered operating system instrumentation, monitoring, and analytics framework for Windows, macOS, and Linux. | [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers) |
| **[Wazuh](https://github.com/wazuh/wazuh)** | 🛡️ Unified XDR & SIEM | Open-source security platform providing XDR, SIEM, FIM, vulnerability detection, and cloud security posture management. | [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers) |
| **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** | 🌐 Collaborative IPS & Threat Intel | Open-source, collaborative behavior-based threat detection engine and crowdsourced IP reputation network. | [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers) |
| **[Sigma](https://github.com/SigmaHQ/sigma)** | 📜 Detection-as-Code | Generic, open signature format and rule repository enabling portable threat detections across SIEMs. | [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers) |
| **[YARA](https://github.com/VirusTotal/yara)** | 🔍 Malware Pattern Matching | The pattern-matching Swiss Army knife for malware researchers, threat hunters, and detection engineers. | [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers) |
| **[Falco](https://github.com/falcosecurity/falco)** | ☸️ Cloud-Native Runtime Security | CNCF graduated runtime security engine detecting anomalous kernel, container, and Kubernetes activity in real time. | [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers) |
| **[Zeek](https://github.com/zeek/zeek)** | 📡 Network Security Monitor | Powerful passive network traffic analyzer generating rich, structured security logs for threat hunting and forensics. | [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers) |
| **[Graylog](https://github.com/Graylog2/graylog2-server)** | 📊 Log Management & SIEM | Centralized log management and security analytics platform for ingesting, parsing, and alerting on machine data. | [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers) |
| **[Suricata](https://github.com/OISF/suricata)** | 🚨 Network IDS / IPS / NSM | High-performance network threat detection engine supporting IDS, IPS, NSM, and offline PCAP processing. | [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers) |
| **[MISP](https://github.com/MISP/MISP)** | 🧠 Threat Intelligence Platform | Open-source threat intelligence sharing platform for collecting, correlating, and distributing IOCs and TTPs. | [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers) |
| **[Security Onion](https://github.com/Security-Onion-Solutions/securityonion)** | 🧅 Threat Hunting & NSM Suite | Turnkey Linux distribution for threat hunting, enterprise security monitoring, and log management. | [![GitHub_Stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers) |
| **[Velociraptor](https://github.com/Velocidex/velociraptor)** | 🦖 Digital Forensics & IR (DFIR) | Advanced endpoint visibility, live forensic collection, and threat hunting platform using VQL. | [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers) |
| **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** | 🪵 Windows Event Log Forensics | Rapidly search and hunt through Windows forensic artifacts (EVTX, MFT, Registry) using Sigma rules. | [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers) |
| **[Hayabusa](https://github.com/Yamato-Security/hayabusa)** | ⚡ Sigma-Based EVTX Threat Hunter | Sigma-based threat hunting and fast forensics timeline generator for Windows Event Logs. | [![GitHub_Stars](https://img.shields.io/github/stars/Yamato-Security/hayabusa?style=social&color=white)](https://github.com/Yamato-Security/hayabusa/stargazers) |
| **[Shuffle](https://github.com/Shuffle/Shuffle)** | 🤖 Open-Source SOAR | General-purpose Security Orchestration, Automation, and Response (SOAR) platform for automating SOC playbooks. | [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers) |
| **[OpenSearch Security Analytics](https://github.com/opensearch-project/security-analytics)** | 🔎 OpenSearch SIEM | Open-source SIEM and threat detection plugin for OpenSearch with built-in Sigma rule correlation. | [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/security-analytics?style=social&color=white)](https://github.com/opensearch-project/security-analytics/stargazers) |

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Cloud-SIEM-Threat-Detection&type=date&legend=top-left)

---

## 💖 Support

Thank you for visiting **Awesome Cloud SIEM & Threat Detection**! 🙏

If you find this curated directory helpful, please consider:
- ⭐ **Starring** the repository on GitHub
- 🍴 **Forking** it to customize or contribute
- 📢 **Sharing** it with your SecOps, Detection Engineering, and Threat Hunting teams
- 💬 Joining our [Discord community](https://discord.gg/jc4xtF58Ve)
- ☕ **Buying me a coffee** via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)

---

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request or Issue to suggest new Cloud SIEM platforms, Detection-as-Code tools, or open-source threat detection repositories.

---

## ⚖️ Disclaimer

Pricing, free tier limits, and market valuations are based on publicly available information and may change over time. Always verify current terms directly with the respective vendors.
