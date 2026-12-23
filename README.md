# Wazuh SOC Automation Lab on AWS

A cloud-based Security Operations Center (SOC) automation lab that combines Wazuh detection with Shuffle SOAR automation, VirusTotal enrichment, and TheHive case management — built on AWS.

> **Safety note:** This project is for defensive learning only. Detection testing (including credential-dumping simulation) was performed in an isolated lab environment on systems I own and control. No real systems, users, or networks were targeted.

## Overview

This lab demonstrates an end-to-end SOC workflow:

**Detect → Enrich → Automate → Case → Alert**

A Windows 11 endpoint sends Sysmon telemetry to a Wazuh Manager running on AWS EC2. A custom Wazuh rule detects credential-dumping behavior, the alert is forwarded to Shuffle SOAR via webhook, file hashes are extracted and enriched with VirusTotal, a case is created in TheHive, and an email alert is sent.

## Lab Architecture

| Component | Role |
| --- | --- |
| AWS EC2 | Hosts the Wazuh Manager |
| AWS VPC | Network isolation and connectivity for the lab |
| Wazuh Manager | Log collection, detection rules, and alerting (on EC2) |
| Windows 11 endpoint | Monitored target system |
| Sysmon (Olaf Hartong configuration) | Detailed endpoint telemetry on Windows 11 |
| Wazuh Agent | Forwards endpoint / Sysmon events to the Wazuh Manager |
| Shuffle SOAR | Automation workflow triggered by Wazuh alerts via webhook |
| VirusTotal | File-hash reputation enrichment |
| TheHive | Incident / case management |
| Email | Analyst alert notification |

## Detection

### Endpoint telemetry

- **Sysmon** installed on the Windows 11 endpoint using the **Olaf Hartong Sysmon configuration** for comprehensive event coverage.
- **Wazuh Agent** installed on the endpoint to forward Sysmon and system events to the **Wazuh Manager on AWS EC2**.

### Custom Wazuh rule

- **Rule ID:** `100002`
- **Detects:** Credential dumping behavior associated with **Mimikatz**
- **MITRE ATT&CK:** [T1003 — OS Credential Dumping](https://attack.mitre.org/techniques/T1003/)

When the custom rule fires, the alert is sent onward for automated response.

## Automation Workflow (Shuffle SOAR)

1. **Webhook trigger** — Wazuh sends the alert to Shuffle SOAR via webhook.
2. **SHA256 extraction** — Shuffle extracts the file's SHA256 hash from the alert using a regular expression (regex).
3. **VirusTotal enrichment** — the extracted SHA256 hash is checked against VirusTotal for reputation / detection information.
4. **TheHive case creation** — a case is created in TheHive containing the alert and enrichment details for analyst investigation.
5. **Email alert** — an email notification is sent so the analyst is alerted to the new case.

```text
Windows 11 (Sysmon + Wazuh Agent)
        |
        v
Wazuh Manager on AWS EC2  -- custom rule 100002 (Mimikatz / T1003)
        |
        v  webhook
Shuffle SOAR  -- SHA256 regex extraction
        |
        +--> VirusTotal enrichment
        +--> TheHive case creation
        +--> Email alert
```

## Skills Practiced

- **AWS EC2 / VPC** — deploying and networking cloud lab infrastructure
- **Wazuh / Sysmon** — endpoint monitoring, telemetry collection, and custom detection rules
- **Shuffle SOAR** — webhook-driven automation workflows and regex-based data extraction
- **VirusTotal** — threat-intelligence enrichment of file hashes
- **TheHive** — security incident case management
- **MITRE ATT&CK mapping** — T1003 OS Credential Dumping
- End-to-end SOC detection and response automation

## Screenshots and Configuration

![page-1](screenshots/page-1.png)

![page-2](screenshots/page-2.png)

![page-3](screenshots/page-3.png)

![page-4](screenshots/page-4.png)

![page-5](screenshots/page-5.png)

![page-6](screenshots/page-6.png)

![page-7](screenshots/page-7.png)

## Author

**Mohamed Kaif**

- GitHub: [@mohamed-kaifs](https://github.com/mohamed-kaifs)
- LinkedIn: [mohamed-kaifs](https://www.linkedin.com/in/mohamed-kaifs/)
