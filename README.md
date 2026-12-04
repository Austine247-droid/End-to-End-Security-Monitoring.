
# 🛡️ End-to-End Linux-Security Monitoring

## 📑 Table of Contents

1. 🔍 [Project Overview](#project-overview)
2. 🎯 [Project Scenario](#project-scenario)
3. ⚙️ [Project Tools](#project-tools)
4. 🚀 [Project Objectives](#project-objectives)
5. 🧠 [Skills Demonstrated](#skills-demonstrated)
6. 🏗️ [Proposed Architecture](#proposed-architecture)

---

## 🔍 Project Overview

**Enterprise Endpoint Security Monitoring, Threat Detection, and Incident Response.**

## 🎯 Project Scenario

Imagine you have just been employed as a SOC Analyst at a financial institution. The organisation runs several Linux servers that contain sensitive information and business applications.

The security team is concerned about:
- Employees abusing **administrative privileges**.
- Attackers attempting to compromise **SSH accounts**.
- Unauthorised modifications to sensitive system files.
- Malicious programs executing on servers.
- Attackers establishing **persistence**.
- Suspicious changes to **user accounts**.
- Attackers attempting to hide their activities.
- Successful **unauthorised access**.

Management wants a central security monitoring solution that collects endpoint activity, detects suspicious behaviour, and alerts the SOC team.
My responsibility is to deploy and configure a SIEM solution that monitors these activities and provides a detailed security monitoring report.

## ⚙️ Project Tools
- Wazuh
- Auditd
- Sysmon for Linux

## 🚀 Project Objectives
At the end of this project, I should be able to:

1. Deploy a centralised Wazuh **SIEM environment**.
2. Connect Ubuntu endpoints to the **Wazuh Manager**.
3. Collect authentication and system logs.
4. Configure **Auditd** to monitor sensitive system activities.
5. Configure **Sysmon for Linux** to collect detailed process and system telemetry.
6. Enable **Wazuh archives** to retain events beyond generated alerts.
7. Analyse successful and unsuccessful authentication attempts.
8. Identify suspicious **process executions**.
9. Detect **unauthorised privilege modifications**.
10. Detect **persistence mechanisms**.
11. Develop **custom Wazuh detection rules**.
12. Map detections to **MITRE ATT&CK**.
13. Investigate **alerts and write incident reports**.
14. Recommend appropriate **containment and remediation actions**.


## 🧠 Skills Demonstrated

| Skill Area | Evidence from the Project |
|---|---|
| **SOC Operations** | Security monitoring and alert analysis |
| **SIEM Administration** | Wazuh deployment and configuration |
| **Log Management** | Log collection, ingestion, and archive configuration |
| **Linux Security** | Auditd and Sysmon for Linux configuration |
| **Threat Detection** | Custom Wazuh XML detection rules |
| **Threat Hunting** | Searching and analysing raw security events |
| **Incident Response** | Investigation reports and remediation recommendations |
| **Detection Engineering** | Rule creation, testing, and optimisation |
| **MITRE ATT&CK** | Mapping detected activities to ATT&CK techniques |
| **Troubleshooting** | Wazuh agent, log collection, and rule debugging |


## 🏗️ Proposed Architecture

### 🖼️ Pictorial View

<p align="center">
  <img
    src="https://raw.githubusercontent.com/Austine247-droid/End-to-End-Security-Monitoring./main/architecture-pictorial-view.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 📑 Tabular View

| **Component** | **Technology** | **Role in the Lab** |
|---|---|---|
| SIEM & XDR Platform | Wazuh Manager & Dashboard (Ubuntu Server) | Centralised security event collection, log analysis, indexing, alert generation, and dashboard visualisation. |
| Target Host Agent | Wazuh Agent (Ubuntu Server) | Collects system logs, monitors file integrity (FIM), and forwards security events to the Wazuh Manager. |
| Kernel & System Telemetry | Auditd, Sysmon for Linux, and Wazuh Integration | Monitors system calls, process execution, user activity, privilege changes, and access to sensitive files. |
| Attack Simulation | Controlled Attack Scenarios | Simulates privilege escalation, persistence mechanisms, suspicious process execution, and unauthorised access to evaluate detection capabilities. |

