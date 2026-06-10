# 🔍 Sysmon & Wazuh Endpoint Detection Lab

> **Advanced endpoint monitoring using Sysmon v15.2 and Wazuh SIEM — covering process creation monitoring, PowerShell detection, failed authentication alerting, and File Integrity Monitoring across 6 structured phases.**

---

## 📊 Lab Summary

| Metric | Value |
|---|---|
| Monitored Endpoint | WIN10-PRO (Windows 10 Pro) |
| SIEM Platform | Wazuh 4.8.0 (Docker on Ubuntu 22.04) |
| Telemetry Tool | Sysmon v15.2 — Microsoft Sysinternals |
| Phases Completed | 6 of 6 ✅ |
| Screenshots Captured | 30 |
| MITRE Techniques Detected | 6 |
| Detection Scenarios | Process creation, PowerShell, Auth failures, FIM |

---

## 🎯 Objective

Deploy Sysmon on a Windows endpoint integrated with Wazuh SIEM to enhance host visibility and validate detection of common attacker techniques. Covers the full endpoint detection workflow — from telemetry collection through SIEM alert generation — simulating real SOC analyst operations.

**Target roles:** SOC Analyst · Detection Engineer · Blue Team Analyst · Threat Hunter

---

## 🏗️ Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                VirtualBox Host-Only Network                   │
│                     192.168.56.0/24                           │
│                                                               │
│  ┌──────────────────────────┐      ┌──────────────────────┐   │
│  │  WIN10-PRO               │      │  Ubuntu SIEM Server  │   │
│  │  192.168.56.120          │─────►│  192.168.56.102      │   │
│  │                          │      │                      │   │
│  │  Windows 10 Pro          │      │  Wazuh Docker Stack  │   │
│  │  Sysmon v15.2            │      │  - wazuh-manager     │   │
│  │  Wazuh Agent v4.8.0      │      │  - wazuh-indexer     │   │
│  │  FIM: C:\FIM-Test        │      │  - wazuh-dashboard   │   │
│  └──────────────────────────┘      └──────────────────────┘   │
└──────────────────────────────────────────────────────────────┘
```

---

## ✅ Phase Completion Status

### Phase 1 — Sysmon Installation & Configuration
- [x] Sysmon v15.2 downloaded from Microsoft Sysinternals
- [x] Installation files extracted on Windows endpoint
- [x] Sysmon installed with XML configuration file
- [x] Sysmon service verified as running

### Phase 2 — Process Generation & Monitoring Setup
- [x] Wazuh agent configured to collect Sysmon Operational logs
- [x] Agent restarted to apply configuration changes
- [x] Notepad, Calculator, PowerShell launched to generate process events
- [x] Sysmon Event ID 1 events confirmed visible in Wazuh dashboard

### Phase 3 — PowerShell Detection Validation
- [x] PowerShell -NoProfile execution detected
- [x] PowerShell -ExecutionPolicy Bypass detected
- [x] Encoded PowerShell command (-EncodedCommand) detected
- [x] Wazuh Sysmon Event ID 1 alerts confirmed with full process metadata

### Phase 4 — Failed Authentication Detection
- [x] Multiple failed login attempts generated on WIN10-PRO
- [x] Windows Event ID 4625 alerts confirmed in Wazuh
- [x] Expanded event details showing failure reason and user context
- [x] Detection rule validated for invalid credentials

### Phase 5 — File Integrity Monitoring Configuration
- [x] C:\FIM-Test directory created on endpoint
- [x] Wazuh agent FIM configuration updated for real-time monitoring
- [x] Agent restarted to apply FIM settings
- [x] Monitored file modified to trigger FIM event
- [x] FIM dashboard confirmed file change detected
- [x] Alert detail showing changed hashes and timestamps confirmed

### Phase 6 — FIM Validation
- [x] Monitored file location confirmed within FIM directory
- [x] File contents inspected that triggered the integrity alert
- [x] End-to-end FIM workflow validated

---

## 🗺️ MITRE ATT&CK Coverage

| Technique ID | Name | Tactic | Detection Method | Status |
|---|---|---|---|---|
| T1059.001 | PowerShell | Execution | Sysmon Event ID 1 — process creation with bypass/encoded flags | ✅ Detected |
| T1110 | Brute Force | Credential Access | Windows Event ID 4625 — repeated failed logon | ✅ Detected |
| T1565.001 | Stored Data Manipulation | Impact | FIM alert — hash and timestamp changes | ✅ Detected |
| T1036 | Masquerading | Defense Evasion | Sysmon parent-child process tracking | ✅ Detected |
| T1547 | Boot/Logon Autostart | Persistence | Sysmon service and startup monitoring | ✅ Detected |
| T1078 | Valid Accounts | Initial Access | Auth events correlated with failures | ✅ Detected |

---

## 🔐 Detection Scenarios

### PowerShell Attack Simulation
```powershell
# NoProfile execution
powershell -NoProfile

# Execution policy bypass
powershell -ExecutionPolicy Bypass

# Encoded command (obfuscated payload)
powershell -EncodedCommand <Base64>
```
**Detection:** Sysmon Event ID 1 → Wazuh Rule 92057 → Level 12 alert

---

### Failed Authentication
```
Multiple failed logon attempts → Windows Event ID 4625
```
**Detection:** Wazuh Level 5 alert — "Logon failure - Unknown user or bad password"

---

### File Integrity Monitoring
```powershell
# Create monitored directory and file
mkdir C:\FIM-Test
echo "test" > C:\FIM-Test\monitored.txt

# Modify to trigger FIM
Add-Content C:\FIM-Test\monitored.txt "modified"
```
**Detection:** Wazuh FIM alert — MD5/SHA1/SHA256 hash changes + timestamp

---

## 📸 Screenshots

### Phase 1 — Sysmon Installation
| File | Description |
|---|---|
| [`Phase-1/screenshots/01_sysmon_download.png`](Phase-1/screenshots/01_sysmon_download.png) | Sysmon v15.2 download from Microsoft Sysinternals |
| [`Phase-1/screenshots/02_sysmon_extracted.png`](Phase-1/screenshots/02_sysmon_extracted.png) | Extracted Sysmon installation files |
| [`Phase-1/screenshots/03_sysmon_binaries.png`](Phase-1/screenshots/03_sysmon_binaries.png) | Sysmon binaries and config files ready |
| [`Phase-1/screenshots/04_sysmon_installed.png`](Phase-1/screenshots/04_sysmon_installed.png) | Successful Sysmon installation |
| [`Phase-1/screenshots/05_sysmon_service_running.png`](Phase-1/screenshots/05_sysmon_service_running.png) | Sysmon service verified running |

### Phase 2 — Process Generation
| File | Description |
|---|---|
| [`Phase-2/screenshots/01_notepad_launch.png`](Phase-2/screenshots/01_notepad_launch.png) | Notepad launched — process creation event |
| [`Phase-2/screenshots/02_calculator_launch.png`](Phase-2/screenshots/02_calculator_launch.png) | Calculator launched — Sysmon activity |
| [`Phase-2/screenshots/03_powershell_launch.png`](Phase-2/screenshots/03_powershell_launch.png) | PowerShell launched — monitored event |
| [`Phase-2/screenshots/04_wazuh_config_updated.png`](Phase-2/screenshots/04_wazuh_config_updated.png) | Wazuh agent config updated for Sysmon |
| [`Phase-2/screenshots/05_wazuh_agent_restart.png`](Phase-2/screenshots/05_wazuh_agent_restart.png) | Agent restarted to apply config |
| [`Phase-2/screenshots/06_sysmon_events_dashboard.png`](Phase-2/screenshots/06_sysmon_events_dashboard.png) | Sysmon events visible in Wazuh dashboard |
| [`Phase-2/screenshots/07_event_detail.png`](Phase-2/screenshots/07_event_detail.png) | Detailed Sysmon event information |

### Phase 3 — PowerShell Detection
| File | Description |
|---|---|
| [`Phase-3/screenshots/01_ps_noprofile.png`](Phase-3/screenshots/01_ps_noprofile.png) | PowerShell -NoProfile execution |
| [`Phase-3/screenshots/02_ps_bypass.png`](Phase-3/screenshots/02_ps_bypass.png) | PowerShell -ExecutionPolicy Bypass |
| [`Phase-3/screenshots/03_ps_encoded.png`](Phase-3/screenshots/03_ps_encoded.png) | Encoded PowerShell command |
| [`Phase-3/screenshots/04_wazuh_eventid1.png`](Phase-3/screenshots/04_wazuh_eventid1.png) | Wazuh Sysmon Event ID 1 alerts |
| [`Phase-3/screenshots/05_ps_alert_detail.png`](Phase-3/screenshots/05_ps_alert_detail.png) | Detailed PowerShell alert metadata |

### Phase 4 — Failed Authentication
| File | Description |
|---|---|
| [`Phase-4/screenshots/01_failed_login_dashboard.png`](Phase-4/screenshots/01_failed_login_dashboard.png) | Wazuh dashboard — multiple Event ID 4625 alerts |
| [`Phase-4/screenshots/02_failed_login_detail.png`](Phase-4/screenshots/02_failed_login_detail.png) | Expanded failed auth event details |
| [`Phase-4/screenshots/03_event4625.png`](Phase-4/screenshots/03_event4625.png) | Windows Security Event ID 4625 |
| [`Phase-4/screenshots/04_detection_rule.png`](Phase-4/screenshots/04_detection_rule.png) | Wazuh detection rule for invalid credentials |

### Phase 5 — FIM Configuration & Detection
| File | Description |
|---|---|
| [`Phase-5/screenshots/01_fim_directory_created.png`](Phase-5/screenshots/01_fim_directory_created.png) | C:\FIM-Test directory and file created |
| [`Phase-5/screenshots/02_wazuh_fim_config.png`](Phase-5/screenshots/02_wazuh_fim_config.png) | Wazuh agent FIM config updated |
| [`Phase-5/screenshots/03_agent_restart.png`](Phase-5/screenshots/03_agent_restart.png) | Agent restarted after FIM config |
| [`Phase-5/screenshots/04_file_modified.png`](Phase-5/screenshots/04_file_modified.png) | File modified to trigger FIM event |
| [`Phase-5/screenshots/05_fim_dashboard.png`](Phase-5/screenshots/05_fim_dashboard.png) | FIM activity in Wazuh dashboard |
| [`Phase-5/screenshots/06_fim_alert_detail.png`](Phase-5/screenshots/06_fim_alert_detail.png) | Detailed FIM alert |
| [`Phase-5/screenshots/07_fim_hashes.png`](Phase-5/screenshots/07_fim_hashes.png) | Changed hashes and timestamps |

### Phase 6 — FIM Validation
| File | Description |
|---|---|
| [`Phase-6/screenshots/01_monitored_file.png`](Phase-6/screenshots/01_monitored_file.png) | Monitored file in FIM directory |
| [`Phase-6/screenshots/02_file_contents.png`](Phase-6/screenshots/02_file_contents.png) | File contents that triggered FIM alert |

---

## 📁 Repository Structure

```
Sysmon-Wazuh-Endpoint-Lab/
│
├── Phase-1-Sysmon-Installation/
│   └── screenshots/
│
├── Phase-2-Process-Monitoring/
│   └── screenshots/
│
├── Phase-3-PowerShell-Detection/
│   └── screenshots/
│
├── Phase-4-Auth-Monitoring/
│   └── screenshots/
│
├── Phase-5-FIM-Configuration/
│   └── screenshots/
│
├── Phase-6-FIM-Validation/
│   └── screenshots/
│
├── reports/
│   └── Sysmon_Wazuh_Lab_Report_Pranay_Nath.docx
│
└── README.md
```

---

## 🔍 Key Findings

- **All 3 PowerShell attack patterns detected** — -NoProfile, -ExecutionPolicy Bypass, and -EncodedCommand all triggered Wazuh alerts via Sysmon Event ID 1 process creation telemetry
- **FIM detected file modification in real time** — MD5, SHA1, and SHA256 hashes all updated in the Wazuh alert alongside file timestamps, confirming tamper-evident monitoring
- **Event ID 4625 detection validated** — failed authentication alerts fired consistently at Level 5, establishing the baseline for brute-force detection rules
- **End-to-end telemetry pipeline confirmed** — Sysmon → Wazuh Agent → Wazuh Manager → Dashboard within seconds of each event generation

---

## 🔗 Related Projects

- [Project 1 — Home SOC Lab](https://github.com/PranayNathCyber/HOME-SOC-LAB)
- [Project 2 — Active Directory Lab](https://github.com/PranayNathCyber/Active-Directory-Lab)

---

## 👤 Author

**Pranay Nath**
M.S. Cybersecurity | University of North Texas | Expected Dec 2026
OPT/STEM OPT Eligible — 3 years, no sponsorship required

[![LinkedIn](https://img.shields.io/badge/LinkedIn-pranay--nath-blue?logo=linkedin)](https://linkedin.com/in/pranay-nath)
[![GitHub](https://img.shields.io/badge/GitHub-PranayNathCyber-black?logo=github)](https://github.com/PranayNathCyber)
[![Email](https://img.shields.io/badge/Email-nathpranoy%40gmail.com-red?logo=gmail)](mailto:nathpranoy@gmail.com)

---

## 📚 References

- [Wazuh Documentation](https://documentation.wazuh.com/)
- [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon)
- [MITRE ATT&CK Framework](https://attack.mitre.org/)
- [SwiftOnSecurity Sysmon Config](https://github.com/SwiftOnSecurity/sysmon-config)
- [Windows Security Event IDs](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/)
