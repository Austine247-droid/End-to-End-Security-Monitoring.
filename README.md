
# 🛡️ End-to-End Linux-Security Monitoring

## 📑 Table of Contents

1. 🔍 [Project Overview](#project-overview)
2. 🎯 [Project Scenario](#project-scenario)
3. ⚙️ [Project Tools](#project-tools)
4. 🚀 [Project Objectives](#project-objectives)
5. 🧠 [Skills Demonstrated](#skills-demonstrated)
6. 🏗️ [Proposed Architecture](#proposed-architecture)
7. 🧪 [Lab Setup](#lab-setup)
   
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


## 🧪 Lab Setup

### 🖥️ Install Wazuh Server (Manager, Indexer & Dashboard)

On your Wazuh Server Ubuntu machine, run the Wazuh installation assistant.

**⚙️ Run the all-in-one installer:**

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

The `-a` option performs an all-in-one installation of the Wazuh central components.

After installation, the script displays the dashboard URL, administrator username, and generated password. The credentials are also saved inside the `wazuh-install-files.tar` archive.

**📋 Installation Summary:**

```text
INFO: --- Summary ---
INFO: You can access the web interface
https://192.168.100.88

User: admin
Password: <GENERATED_PASSWORD>

INFO: Installation finished.
```

> 🔐 **Security Note:** Keep your generated password secure. Never upload your credentials or the installation archive containing them to GitHub.

### ✅ Verify Wazuh Services

Confirm that all three core Wazuh services are running:

```bash
sudo systemctl status wazuh-manager wazuh-indexer wazuh-dashboard
```

All three services should report:

```text
Active: active (running)
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/wazuh-status.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

🌐 Next, open your browser and navigate to:

```text
https://192.168.100.88
```

The Wazuh login screen should appear. Log in using the generated administrator credentials.

<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/wazuh-dashboard.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 📦 Enable Wazuh Archives & View Them in the Dashboard

By default, Wazuh primarily indexes events that trigger an alert rule. Enabling Wazuh Archives allows you to retain raw events received from your agents, including events that do not trigger alerts.

This is particularly useful for threat hunting and investigating Auditd and Sysmon telemetry.

**⚙️ Step 1: Enable JSON Archiving in Wazuh Manager**

On the Wazuh Server, open the configuration file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

Locate the `<global>` block and set `<logall>` and `<logall_json>` to `yes`:

```xml
<global>
  <jsonout_output>yes</jsonout_output>
  <alerts_log>yes</alerts_log>
  <logall>yes</logall>
  <logall_json>yes</logall_json>
</global>
```

**📡 Step 2: Enable the Archives Module in Filebeat**

Open the Filebeat configuration file:

```bash
sudo nano /etc/filebeat/filebeat.yml
```

Locate the Wazuh module configuration and change `archives: enabled` from `false` to `true`:

```yaml
filebeat.modules:
  - module: wazuh
    alerts:
      enabled: true
    archives:
      enabled: true
```

**🔄 Step 3: Restart Wazuh Manager and Filebeat**

Apply the configuration changes by restarting both services:

```bash
sudo systemctl restart wazuh-manager filebeat
```

**🔎 Step 4: Create the Archives Index Pattern in Wazuh Dashboard**

1. Log in to the Wazuh Dashboard:

   `https://192.168.100.88`

2. Open the top-left navigation menu.

3. Navigate to **Dashboard Management → Index Patterns**.

4. Click **Create index pattern**.

5. Enter the following index pattern name:

   ```text
   wazuh-archives-*
   ```

6. Click **Next step**.

7. Select `timestamp` as the Time field.

8. Click **Create index pattern**.

🎯 **Expected Result:** The `wazuh-archives-*` index pattern should be available in the dashboard, allowing you to search and investigate archived security events.

🎥 **Video Demonstration:** 

https://github.com/user-attachments/assets/4b76e7bd-3e85-4e13-aa08-4d0a781b473a



