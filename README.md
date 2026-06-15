# Detection Rules

A curated library of Sigma detection rules covering Windows endpoints, Linux servers, AWS, Azure, and network-layer telemetry. Each rule maps to MITRE ATT&CK techniques and follows the official Sigma v2 specification.

**🔗 Companion project:** [Sentinel Watch SOC Triage Console](https://github.com/TechPro369/soc-triage-console)

![Status](https://img.shields.io/badge/status-active-success)
![License](https://img.shields.io/badge/license-MIT-blue)
![Sigma](https://img.shields.io/badge/sigma-v2-orange)
![ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-v15-red)

---

## Why Sigma?

Detection rules tied to a single SIEM vendor (Splunk SPL, Microsoft KQL, Elastic EQL) lock detection content into that platform. Sigma is the open, vendor-agnostic standard that lets a single rule definition convert to any major SIEM via the [sigma-cli](https://github.com/SigmaHQ/sigma-cli) toolchain. Detection-as-code, in its most portable form.

This repository demonstrates working knowledge of:
- Sigma rule structure and syntax
- MITRE ATT&CK technique mapping
- False-positive analysis
- Log source taxonomy
- Detection coverage across endpoint, network, and cloud

---

## Repository Structure

```
detection-rules/
├── windows/         Windows endpoint detections (Sysmon, Security event log)
├── linux/           Linux server detections (auditd, syslog)
├── cloud/
│   ├── aws/         AWS CloudTrail detections
│   └── azure/       Azure AD and M365 detections
├── network/         Network-layer detections (Zeek, Suricata, JA3)
└── README.md
```

---

## Rule Index

| Rule | Platform | MITRE Technique | Severity |
|---|---|---|---|
| LSASS Access from Non-Standard Process | Windows | T1003.001 | Critical |
| PowerShell Encoded Command Execution | Windows | T1059.001 | High |
| Scheduled Task Created via schtasks.exe | Windows | T1053.005 | Medium |
| WMI Event Subscription Persistence | Windows | T1546.003 | High |
| SSH Brute Force from Single Source | Linux | T1110.001 | Medium |
| Suspicious Cron Job Modification | Linux | T1053.003 | Medium |
| AWS Root Account Activity | AWS | T1078.004 | Critical |
| AWS CloudTrail Logging Disabled | AWS | T1562.008 | Critical |
| Azure Impossible Travel Sign-In | Azure | T1078.004 | High |
| Azure OAuth Application Consent Grant | Azure | T1528 | High |
| Cobalt Strike Default Named Pipe | Network | T1572 | Critical |
| Suspicious DNS TXT Record Query | Network | T1071.004 | Medium |

---

## How to Use These Rules

### Convert to your SIEM

```bash
# Install sigma-cli
pip install sigma-cli

# Add your target backend (Splunk shown)
sigma plugin install splunk

# Convert a rule
sigma convert -t splunk -p splunk_windows windows/lsass_access_non_standard_process.yml
```

Supported backends include Splunk, Microsoft Sentinel, Elastic, QRadar, CrowdStrike, and more. See the [sigma-cli docs](https://github.com/SigmaHQ/sigma-cli) for the full list.

### Test before deploying

Every rule in this repo includes a `falsepositives` field. Tune the rule against 30 days of production telemetry before enabling it in alerting mode. Detection engineering is iterative — expect to refine each rule 2-3 times before it's ready for production.

### Contributing

Have a rule to add, or a tuning suggestion for an existing one? PRs welcome. Each rule must include:
- Valid Sigma v2 syntax (validated via `sigma check`)
- At least one MITRE ATT&CK tag
- A populated `falsepositives` field
- Tested log source compatibility

---

## References

- [Sigma Specification](https://github.com/SigmaHQ/sigma-specification)
- [SigmaHQ Rule Repository](https://github.com/SigmaHQ/sigma) — the canonical community rule library
- [MITRE ATT&CK Enterprise Matrix](https://attack.mitre.org/matrices/enterprise/)
- [Florian Roth's detection content](https://github.com/Neo23x0)

---

## About

Maintained by **Biruk Aregu**. Companion to [Sentinel Watch SOC Triage Console](https://github.com/TechPro369/soc-triage-console). See [birukaregu.com](https://birukaregu.com) for more projects.

## License

MIT — free to use, adapt, and integrate into your own detection content.
