# Cloud SOC & Honeypot Architecture (Microsoft Azure)

## 📌 Project Overview
The objective of this project was to construct a vulnerable cloud environment (honeypot) in Microsoft Azure to attract and analyze live cyberattacks. By configuring a Security Operations Center (SOC) using Microsoft Sentinel, I ingested, parsed, and visualized threat telemetry in real-time. 

Observing automated scripts continuously probing an exposed virtual machine reinforces the necessity of zero-attack-surface engineering. Understanding attacker methodology is critical to designing secure web architecture, implementing strict Content Security Policies, and maintaining rigorous data privacy compliance.

## 🛠️ Architecture & Technologies Used
* **Cloud Infrastructure:** Microsoft Azure (Virtual Machines, Virtual Networks, Network Security Groups)
* **SIEM:** Microsoft Sentinel, Log Analytics Workspace (LAW)
* **Telemetry & Ingestion:** Azure Monitor Agent (AMA), Data Collection Rules (DCR), Windows Security Events
* **Query & Analysis:** Kusto Query Language (KQL)
* **Data Visualization:** Sentinel Workbooks, Custom GeoIP Watchlists

## 🚀 Deployment & Configuration Steps

### 1. Infrastructure Provisioning
Deployed a Resource Group containing a Virtual Network (VNet) and a Windows Virtual Machine. To create the honeypot, the Network Security Group (NSG) was intentionally misconfigured to allow all inbound traffic, and the local Windows Defender Firewall was disabled.

![Resource Group Created](images/ResourceGroupCreated.png)
![Security Rule Created](images/SecurityRuleCreated.png)
![Windows Defender Firewall Disabled](images/WindowsDefenderFirewall.png)

### 2. Log Analytics & SIEM Integration
Established a Log Analytics Workspace (LAW) to aggregate telemetry and integrated it with Microsoft Sentinel to act as the primary SIEM.

![Log Analytics Workspace](images/LogAnalyticsWorkspaceCreated.png)
![Link LAW to Sentinel](images/LinkLAWtoSENTINEL.png)

### 3. Data Ingestion via AMA
Configured Data Collection Rules (DCR) via the Azure Monitor Agent (AMA) to stream Windows Security Events—specifically targeting failed logon attempts (Event ID 4625).

![Windows Security Events via AMA](images/WindowSecurityEventsViaAMA.png)
![Event Logs](images/EventLogsEventIDs.png)

### 4. Threat Intelligence & Mapping
Created a custom `geoip` watchlist in Sentinel. Using Kusto Query Language (KQL), I correlated the raw attacker IP addresses from the security logs with the watchlist to extract geographic data.

![Watchlist Created](images/WatchlistCreated.png)
![Query Logs Using KQL](images/QueryLogsUsingKQL.png)
![Logs Using CSV](images/LogsUsingCSV.png)

### 5. Sentinel Workbook Visualization
Developed an interactive workbook in Microsoft Sentinel to visualize the threat intelligence on a global map, highlighting attack frequency and origin.

![Workbook Created](images/WorkbookCreated.png)

## 📊 Findings & Threat Intelligence
After exposing the honeynet, the telemetry revealed the following:
* **Automated Methodologies:** The speed and repetition of failed logins indicated the immediate use of automated password crackers scanning public IPs.
* **Credential Targeting:** Attackers heavily relied on default administrative credentials (e.g., "Administrator", "guest") and attempted randomized names to find a backdoor.
* **Attack Origins:** KQL correlations mapped high concentrations of brute-force attempts from specific international IPs.

## 💡 Strategic Takeaways
This exercise highlighted the speed at which exposed infrastructure is discovered by automated botnets. It demonstrates why relying on default configurations or "security by obscurity" is entirely ineffective, underscoring the importance of proactive threat monitoring, properly configured NSGs, and deeply hardened edge defenses.
