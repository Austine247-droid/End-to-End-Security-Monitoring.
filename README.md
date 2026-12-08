
# 🛡️ End-to-End Linux-Security Monitoring

## 📑 Table of Contents

1. 🔍 [Project Overview](#-project-overview)
2. 🎯 [Project Scenario](#-project-scenario)
3. ⚙️ [Project Tools](#️-project-tools)
4. 🚀 [Project Objectives](#-project-objectives)
5. 🧠 [Skills Demonstrated](#-skills-demonstrated)
6. 🏗️ [Proposed Architecture](#️-proposed-architecture)
7. 🧪 [Lab Setup](#-lab-setup)
8. 📋 [Planned Attack Scenarios](#-planned-attack-scenarios)
9. 🧩 [Custom Wazuh Detection Rules](#-custom-wazuh-detection-rules)
10. ⚔️ [Attack Simulation and Detection Testing](#️-attack-simulation-and-detection-testing)
   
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

<p align="left">
  <img
    src="https://raw.githubusercontent.com/Austine247-droid/End-to-End-Security-Monitoring./main/architecture-pictorial-view.png"
    alt="End-to-End Security Monitoring Architecture"
    width="700"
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

*The Wazuh login screen should appear. Log in using the generated administrator credentials.*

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

### 🔧 Install and Configure Auditd

Auditd (Linux Audit Daemon) is a Linux security auditing framework that monitors system activities and records security-related events.

In this lab, Auditd will be used to monitor sensitive system files, track process execution, and capture activities that could indicate privilege abuse or unauthorised system modifications.

**📦 Step 1: Install Auditd**

On the monitored Ubuntu machine, run:

```bash
sudo apt install auditd audispd-plugins -y
```

**⚙️ Step 2: Start and Enable Auditd**

Enable Auditd to start automatically during system boot:

```bash
sudo systemctl enable auditd
```

Start the service:

```bash
sudo systemctl start auditd
```

**✅ Step 3: Verify Auditd Status**

Check whether Auditd is running:

```bash
sudo systemctl status auditd
```

The service should report:

```text
Active: active (running)
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/auditd.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 🔍 Configure Audit Rules for Sensitive Files

For this lab, we will monitor sensitive Linux system files that control user accounts, password information, and administrative privileges.

**📁 Sensitive Files to Monitor**

| **File / Directory** | **Purpose** |
|---|---|
| `/etc/passwd` | Stores user account information. |
| `/etc/shadow` | Stores password hashes and account password information. |
| `/etc/sudoers` | Defines users and groups permitted to execute commands with elevated privileges. |
| `/etc/sudoers.d/` | Contains additional sudo permission configurations. |

**📝 Step 1: Create a Persistent Audit Rules File**

Create a dedicated rules file for the SOC lab:

```bash
sudo nano /etc/audit/rules.d/soc-lab.rules
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/auditd1.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>


**⚙️ Step 2: Add the Audit Rules**

Add the following rules:

```text
-w /etc/passwd -p wa -k passwd_changes
-w /etc/shadow -p wa -k shadow_tamper
-w /etc/sudoers -p wa -k privilege_tamper
-w /etc/sudoers.d/ -p wa -k privilege_tamper
-a always,exit -F arch=b64 -S execve -k process_exec
```

**📖 Understanding the Rules**

| **Rule Component** | **Meaning** |
|---|---|
| `-w` | Adds a watch on a specified file or directory. |
| `-p` | Specifies the permissions to monitor. |
| `w` | Monitors write activity. |
| `a` | Monitors changes to file attributes. |
| `-k` | Assigns a searchable key to the audit event. |
| `-a always,exit` | Creates a syscall audit rule evaluated when a system call exits. |
| `-F arch=b64` | Applies the rule to 64-bit system calls. |
| `-S execve` | Monitors process execution through the `execve` system call. |

**💡 Note:** I configured both file-monitoring rules and system-call monitoring rules to provide broader execution visibility and capture more comprehensive security telemetry.

The file watches help identify modifications to sensitive account and privilege configuration files, while the `execve` rule records process execution activity.

**🔄 Step 3: Load the Audit Rules**

Apply the newly created rules:

```bash
sudo augenrules --load
```

**🔎 Step 4: Verify the Loaded Rules**

Confirm that the rules have been successfully loaded:

```bash
sudo auditctl -l
```

The output should display the configured file watches and process execution monitoring rules.

<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/auditd2.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 🔗 Connect Auditd to the Wazuh Agent

After configuring Auditd, the next step is to forward its security events to the Wazuh Manager through the Wazuh Agent.

This integration allows Wazuh to collect and analyse Auditd events centrally, making them available for security monitoring, threat hunting, and custom detection rules.

**⚙️ Step 1: Configure Auditd Log Collection**

On the monitored Ubuntu machine, open the Wazuh Agent configuration file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/auditd-wazuh-agent.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

Inside the existing `<ossec_config>` element, add the following configuration:

```xml
<localfile>
  <log_format>audit</log_format>
  <location>/var/log/audit/audit.log</location>
</localfile>
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/auditd-wazuh-agent1.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>


**📖 Configuration Explanation**

- `<localfile>`: Defines a local log source that the Wazuh Agent should monitor.
- `<log_format>audit</log_format>`: Specifies that the log source contains Linux Audit events.
- `<location>`: Specifies the location of the Auditd log file.

**🔄 Step 2: Restart the Wazuh Agent**

Apply the configuration changes:

```bash
sudo systemctl restart wazuh-agent
```

**✅ Step 3: Verify the Wazuh Agent**

Check the agent service status:

```bash
sudo systemctl status wazuh-agent
```

The service should report:

```text
Active: active (running)
```

<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/auditd-wazuh-agent2.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 🎯 Expected Outcome

At this stage:

- Auditd is installed and running on the monitored Ubuntu endpoint.
- Sensitive system files are monitored for write and attribute changes.
- Process execution events are captured through the `execve` system call.
- Auditd events are configured for collection by the Wazuh Agent.
- Security telemetry can be forwarded to the Wazuh Manager for centralised analysis and detection engineering.


### 🕵️ Install and Configure Sysmon for Linux

Sysmon for Linux is a system monitoring tool developed by Microsoft. It provides detailed telemetry about system activities, including process creation, network connections, file operations, and other security-relevant events.

In this lab, Sysmon for Linux will provide additional endpoint visibility alongside Auditd, allowing the SOC analyst to investigate suspicious activities and improve threat detection capabilities.

### 📦 Register Microsoft's Repository

First, register Microsoft's package repository on the monitored Ubuntu machine.

**Step 1: Download Microsoft's Repository Package**

```bash
wget -q "https://packages.microsoft.com/config/ubuntu/$(lsb_release -rs)/packages-microsoft-prod.deb" -O packages-microsoft-prod.deb
```

**Step 2: Install the Repository Package**

```bash
sudo dpkg -i packages-microsoft-prod.deb
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/sysmon.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### ⚙️ Update Packages and Install Sysmon

Update the package list to include Microsoft's repository:

```bash
sudo apt-get update
```

Install Sysmon for Linux:

```bash
sudo apt-get install -y sysmonforlinux
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/sysmon1.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 📄 Download the Sysmon Configuration File

Sysmon uses a configuration file to determine which system activities and events it should monitor.

For this lab, we will use Microsoft's `collect-all.xml` configuration file to collect a broad range of available telemetry.

Download the configuration file:

```bash
sudo curl -sL https://raw.githubusercontent.com/microsoft/MSTIC-Sysmon/main/linux/configs/collect-all.xml -o /opt/sysmon-config.xml
```

The configuration file will be saved at:

```text
/opt/sysmon-config.xml
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/sysmon-configuration.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### 🚀 Install and Configure Sysmon

Install Sysmon and apply the downloaded configuration:

```bash
sudo sysmon -accepteula -i /opt/sysmon-config.xml
```
<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/sysmon-configuration-updated.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

### ✅ Verify Sysmon Installation and Log Generation

**Step 1: Check Sysmon Service Status**

Verify that the Sysmon service is running:

```bash
sudo systemctl status sysmon
```

The service should report:

```text
Active: active (running)
```

<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/sysmon-status.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

**Step 2: Monitor Sysmon Events**

View incoming system logs in real time:

```bash
sudo tail -f /var/log/syslog
```

<p align="left">
  <img
    src="https://github.com/Austine247-droid/End-to-End-Security-Monitoring./blob/main/sysmon-eventlog.png"
    alt="End-to-End Security Monitoring Architecture"
    width="900"
  />
</p>

This allows you to observe Sysmon-related log entries as system activities occur.


### 🔐 Configure File Integrity Monitoring (FIM)

In this lab, FIM will be configured to monitor sensitive Linux directories that contain system configurations, executable binaries, administrative scripts, and user-specific configuration files.

The following directories will be monitored:

| Directory | Description |
|---|---|
| `/etc/` | System configurations, user accounts, SSH, sudoers, cron, and service configurations. |
| `/usr/bin/` | Essential user commands and executable binaries. |
| `/usr/sbin/` | System administration binaries. |
| `/usr/local/bin/` | Locally installed executables and scripts. |
| `/usr/local/sbin/` | Locally installed administrative scripts. |
| `/root/` | Root user's configuration files and scripts. |
| `/home/` | Home directories of regular users, including changes to files and subdirectories. |

**Step 1: Edit the Wazuh Agent Configuration**

On the monitored Ubuntu endpoint, open the Wazuh Agent configuration file:

```bash
sudo nano /var/ossec/etc/ossec.conf
```

**Step 2: Configure the FIM Monitoring Directories**

Locate the existing `<syscheck>` section and update it to include the directories you want to monitor.

```xml
<syscheck>
  <disabled>no</disabled>
  <frequency>43200</frequency>
  <scan_on_start>yes</scan_on_start>

  <directories check_all="yes" realtime="yes">/etc/</directories>
  <directories check_all="yes" realtime="yes">/usr/bin/</directories>
  <directories check_all="yes" realtime="yes">/usr/sbin/</directories>
  <directories check_all="yes" realtime="yes">/usr/local/bin/</directories>
  <directories check_all="yes" realtime="yes">/usr/local/sbin/</directories>
  <directories check_all="yes" realtime="yes" report_changes="yes">/root/</directories>
  <directories check_all="yes" realtime="yes" report_changes="yes">/home/</directories>
</syscheck>
```
https://github.com/user-attachments/assets/264ca6fa-0520-4ef0-8dbc-d43023c8c3bb


https://github.com/user-attachments/assets/30ef432b-622f-447c-a1e6-26471b0d00a2


https://github.com/user-attachments/assets/d0693a68-c3c9-4da4-b95e-f787549aca4f


https://github.com/user-attachments/assets/37773927-50dc-4e74-beec-45a5bf039aaa

**Step 3: Restart the Wazuh Agent**

Save the configuration and restart the agent to apply the changes:

```bash
sudo systemctl restart wazuh-agent
sudo systemctl status wazuh-agent
```
**Step 4: Verify FIM Monitoring**

To verify that File Integrity Monitoring (FIM) is working, I performed a controlled file integrity test by creating, modifying, and deleting a test file inside the monitored `/etc/` directory.

**1. Create a Test File**

```bash
sudo touch /etc/fim-test.conf
```

**2. Add Content to the File**

```bash
echo "This is the test file" | sudo tee /etc/fim-test.conf
```

**3. Modify the File**

```bash
echo "This is an edited file" | sudo tee -a /etc/fim-test.conf
```

**4. Delete the Test File**

```bash
sudo rm /etc/fim-test.conf
```


https://github.com/user-attachments/assets/774acccd-e84c-4922-a415-9d7e178c0f17




https://github.com/user-attachments/assets/bf34adda-48d7-439c-83f1-b9fe52ec5bcc

**5. Verify the Generated Events**

Navigate to the Wazuh Dashboard and check the File Integrity Monitoring events.

The expected events include:

| Activity | Expected FIM Event |
|---|---|
| File creation | File added |
| File modification | File modified |
| File deletion | File deleted |



https://github.com/user-attachments/assets/4bf6d04c-643e-4464-aaea-08a3e60008db



## 📋 Planned Attack Scenarios

### MITRE ATT&CK Simulation & Detection Plan

This section outlines the attacks to simulate in the SOC lab to evaluate Wazuh, Auditd, and Sysmon's detection and monitoring capabilities on Linux.
Each simulation will help demonstrate how suspicious activities are generated, collected, analysed, and detected within the monitored Ubuntu environment.

## 🔓 1. Initial Access & Execution

These techniques help demonstrate how an attacker may gain access to a Linux server and execute commands after obtaining access.

| **S/N** | **MITRE ID** | **Attack Technique** | **Simulation to Perform** | 
|:---:|:---:|---|---|
| 1 | [T1110](https://attack.mitre.org/techniques/T1110/) | Brute Force | Simulate multiple failed SSH login attempts against the monitored Ubuntu server. | 
| 2 | [T1078](https://attack.mitre.org/techniques/T1078/) | Valid Accounts | Log in using a legitimate user account. | 
| 3 | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) | Create Account: Local Account | Create a new local Linux user. |
| 4 | [T1098](https://attack.mitre.org/techniques/T1098/) | Account Manipulation | Add an existing user to a privileged group such as `sudo`. |

## 🔄 2. Persistence

These techniques simulate how an attacker attempts to maintain access to a compromised Linux server, even after system restarts or the termination of an initial session.

| **S/N** | **MITRE ID** | **Attack Technique** | **Simulation to Perform** | 
|:---:|:---:|---|---|
| 5 | [T1053.003](https://attack.mitre.org/techniques/T1053/003/) | Scheduled Task/Job: Cron | Create a scheduled cron job in your lab environment. | Changes to crontab files and cron job creation. |
| 6 | [T1543.002](https://attack.mitre.org/techniques/T1543/002/) | Create or Modify System Process: Systemd Service | Create a test systemd service and enable it. | Creation or modification of service files and service activation. |
| 7 | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) | Create Account: Local Account | Create a new local user to simulate an attacker establishing another account. | New user creation and account modifications. |

## ⬆️ 3. Privilege Escalation

These techniques simulate attempts to obtain higher privileges on the monitored server, potentially allowing an attacker to perform administrative operations.

| **S/N** | **MITRE ID** | **Attack Technique** | **Simulation to Perform** | 
|:---:|:---:|---|---|
| 15 | [T1548.003](https://attack.mitre.org/techniques/T1548/003/) | Abuse Elevation Control Mechanism: Sudo and Sudo Caching | Execute administrative commands using `sudo` and examine privilege escalation events. | 
| 16 | [T1068](https://attack.mitre.org/techniques/T1068/) | Exploitation for Privilege Escalation | Examine a controlled, vulnerable lab scenario to understand privilege escalation detection. |

## 🔑 4. Credential Access

These techniques focus on attempts to access sensitive authentication information and obtain credentials that could be used to compromise additional accounts.

| **S/N** | **MITRE ID** | **Attack Technique** | **Simulation to Perform** |
|:---:|:---:|---|---|
| 17 | [T1003.008](https://attack.mitre.org/techniques/T1003/008/) | OS Credential Dumping: `/etc/passwd` and `/etc/shadow` | Simulate an authorised attempt to access protected password information. |
| 18 | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Brute Force: Password Guessing | Perform controlled SSH password-guessing attempts against a test account. |

