# Building a Cybersecurity SOC Home Lab with Wazuh SIEM & Telegram Alerting

## 📌 Project Overview
An end-to-end Security Operations Center (SOC) home lab designed to monitor enterprise infrastructure, detect malicious activities in real-time, and automate incident notification. The lab actively monitors an endpoint, captures security logs, and routes critical alerts to a Telegram channel via custom API integration.

## 🛠️ Infrastructure & Architecture
- **SIEM Platform:** Wazuh Server (Manager & Dashboard)
- **Target Endpoint:** Windows 11 Enterprise (Monitored via Wazuh Agent)
- **Attacker Machine:** Kali Linux
- **Automation:** Telegram Bot API for real-time alerting

---

## 🚀 Phase 1: Security Monitoring & Agent Deployment
- Deployed and configured the Wazuh SIEM manager.
- Installed and registered the Wazuh Agent on the Windows 11 endpoint to collect Security, System, and Application logs.
- Hardened network communications and verified live telemetry feed on the Wazuh Dashboard.

## 💥 Phase 2: Attack Simulation & Detection Mechanics
To validate the detection capabilities, several malicious activities were simulated from the Kali Linux machine and directly on the host:
1. **Network Discovery:** Executed reconnaissance using aggressive network scanning tools.
2. **Account Manipulation:** Unauthorized local user creation (`net user attacker_test /add`).
3. **Defense Evasion:** Executed suspicious PowerShell processes bypassed commands.

### 📈 Detection Results on Wazuh:
- **Rule 60109 (Level 8):** Successfully captured "User account enabled or created".
- **Rule 92213 (Level 15 - Critical):** Triggered an elite alert for "Executable file dropped in folder commonly used by malware".

---

## 🤖 Phase 3: Active Incident Alerting via Telegram
- Integrated Wazuh alerts with a custom Telegram Bot via webhook/API scripts.
- Configured a threshold filter to instantly route high-severity alerts (`Level >= 3` or `Level 15`) to the SOC Telegram channel.

### 📸 Evidence of Success (SIEM & Telegram Integration)
*[Insert your screenshot here, showing the correlation between Wazuh dashboard events and the Telegram notifications as shown in image {258B6EE5-3DF8-47BE-8B72-0F03504340B2}.jpg]*

---

## 🔑 Key Takeaways & Skills Demonstrated
- **SIEM Management:** Centralized log analysis, rule architecture, and agent configuration.
- **Incident Response & Automation:** Integrating security tools with messaging APIs for faster response times.
- **Endpoint Auditing:** Analyzing Windows Event IDs (such as account creation and suspicious shell execution).