# SecLabs

Security operations lab portfolio. Each case folder documents the objective, environment, observed result, and screenshots in investigation order. Lab observations are not represented as production findings.

**Author:** Udoka

## Labs

| Lab | Case | Platform | Result |
| --- | --- | --- | --- |
| [01 — Windows failed logon (4625)](labs/01-windows-failed-logon-event-4625/) | Failed sign-ins for `admin*` accounts in Elastic | Hack The Box, Kibana Discover, Winlogbeat | 8 events on host `PAW` |
| [02 — Wazuh on Windows 11](labs/02-wazuh-windows11-vulnerability-detection/) | Wazuh server plus a Windows 11 agent | Wazuh manager, indexer, dashboard | 18 critical findings, CIS score 26% |
| [03 — Windows Server and Active Directory](labs/03-windows-server-active-directory/) | Domain `udokaudodigwe.com` on Hyper-V | Windows Server 2025, Windows 11, AD DS, DHCP, WDS | DC01 and domain-joined WKSTN01 |
| [04 — Nmap and Wireshark scan patterns](labs/04-nmap-wireshark-reconnaissance-scan-patterns/) | TCP connect versus half-open SYN scan | Kali, Nmap 7.99, Wireshark, Firefox | 22 open ports; handshake difference on port 80 |
| [05 — Tenable Nessus on Ubuntu](labs/05-tenable-nessus-ubuntu/) | Scanner deployment, three asset scans and remediation reporting | Nessus Essentials Plus, Ubuntu | 45 findings: 1 medium, 44 informational |
| [06 — OpenVAS assessment on Kali](labs/06-openvas-kali-vulnerability-assessment/) | GVM setup, scanning, result analysis | Kali, GVM/OpenVAS, Nmap-related checks | 12 displayed results: 1 medium, 1 low, 10 log; report at 84% |
| [07 — Nikto web server assessment](labs/07-nikto-web-server-assessment/) | HTTPS web server scanning and response validation | Kali, Nikto, curl | 16 reported items on personal site; HTTP 404 verified |
| [08 — Multi-tool vulnerability assessment](labs/08-multi-tool-vulnerability-assessment/) | Alpine host and web application assessment | OpenVAS, Wapiti, Nikto, WPScan, SQLmap | 5 Wapiti findings; 9 Nikto items; injection test inconclusive |
| [09 — OSINT and reconnaissance](labs/09-osint-reconnaissance-enumeration/) | Passive discovery and enumeration | theHarvester, Recon-ng, Shodan, Censys | 16 and 164 host records in separate outputs |
| [10 — Zeek network intrusion detection](labs/10-zeek-network-intrusion-detection/) | Network traffic monitoring and controlled scanning | Ubuntu, Zeek, Kali, Nmap, Apache2 | 3 open TCP ports; live connection logs reviewed |
| [11 — Metasploit reverse TCP exploitation](labs/11-metasploit-reverse-tcp-exploitation/) | Controlled Windows endpoint security testing | Kali, Metasploit, Windows Server 2008 R2 and 2022 | Two remote sessions; Defender quarantine observed |
| [12 — Cyber threat intelligence](labs/12-cyber-threat-intel-%20Case-studies/) | Historical campaign research and threat analysis | OSINT, MITRE ATT&CK Enterprise, CISA, Microsoft | Two campaign assessments with IOCs, hunting leads and response priorities |
| [13 — Cybersecurity incident management and response planning](labs/13-Incident-Response-Plan-management/) | AI-enabled threats, supply-chain compromise and cloud intrusion | Mandiant threat research, SIEM/EDR response planning | Proposed response plan with P1–P4 recovery targets and escalation procedures |
| [14 — Network attack simulation](labs/14-network-attack-simulation/) | ARP poisoning, HTTP interception, MAC flooding and phishing setup | Kali, Ubuntu, Windows Server 2022, Wireshark, SET | HTTP requests captured; TCP connectivity validated; email delivery failed |
| [15 — Digital forensics and Autopsy](labs/15-digital-forensics-autopsy/) | Alpine live artifacts, disk acquisition and offline forensic examination | Hyper-V, Alpine, Kali, Autopsy, dd | 10 GiB image acquired; three partitions identified; MD5 validation passed |
| [16 — OWASP ZAP web application assessment](labs/16-owasp-zap-mutillidae-web-assessment/) | Mutillidae II automated scanning and report review | Kali, Ubuntu, Docker, OWASP ZAP | 18 alert types (5 high, 5 medium, 6 low, 2 informational); not independently verified |
| [17 — Brute-force attack simulation](labs/17-brute-force-acccheck-medusa/) | Controlled SMB and SSH password-guessing assessment | Kali, Windows Server 2022, Acccheck, Medusa | 3 distinct SMB accounts and 2 SSH users authenticated in recorded tests |
| [18 — Nessus five-host vulnerability assessment](labs/18-nessus-four-host-vulnerability-assessment/) | Network scans and CVSS-based reporting for five VMs | Hyper-V, Nessus, Windows Server 2008 R2/2012 R2/2022, Ubuntu, Kali | 114 results; 8 scored findings (CVSS 2.0+) |

## Featured

- **[Windows Failed Logon Investigation (Event 4625)](labs/01-windows-failed-logon-event-4625/docs/log-investigations/event-4625-failed-logon.md)** — Kibana Discover and KQL against the `windows*` data view. 8 failed admin logons on host `PAW`.
- **[Wazuh on Windows 11](labs/02-wazuh-windows11-vulnerability-detection/docs/vulnerability-detection/windows11-host.md)** — Manager, indexer, and dashboard on Ubuntu; agent `Windows11-Host`; 18 critical package findings and a 26% CIS score.
- **[Windows Server and Active Directory](labs/03-windows-server-active-directory/docs/project.md)** — DC01 and WKSTN01: AD DS, DHCP, WDS, Marketing Lockdown, share permissions, and WinRM.
- **[Nmap and Wireshark scan patterns](labs/04-nmap-wireshark-reconnaissance-scan-patterns/docs/scan-patterns.md)** — Port discovery, SYN scanning, completed handshakes, and HTTP traffic.
- **[Tenable Nessus assessment](labs/05-tenable-nessus-ubuntu/docs/nessus-assessment.md)** — Verified scanner deployment, assessed three assets, and mapped remediation recommendations to scan findings.
- **[OpenVAS assessment on Kali](labs/06-openvas-kali-vulnerability-assessment/docs/kali-assessment.md)** — GVM start, scan tasks, progress, risk ratings, and DCE/RPC detection on a Windows host.

- **[Nikto web server assessment](labs/07-nikto-web-server-assessment/docs/nikto-assessment.md)** — Web server scanning and HTTP response validation.

- **[Multi-tool vulnerability assessment](labs/08-multi-tool-vulnerability-assessment/docs/assessment.md)** — Scanner comparison, evidence review and remediation recommendations.

- **[OSINT and reconnaissance](labs/09-osint-reconnaissance-enumeration/docs/reconnaissance.md)** — Asset discovery, source correlation and exposure review.

- **[Zeek network intrusion detection](labs/10-zeek-network-intrusion-detection/docs/zeek-analysis.md)** — Baseline traffic, controlled scanning and connection log analysis.

- **[Metasploit reverse TCP exploitation](labs/11-metasploit-reverse-tcp-exploitation/docs/exploitation-analysis.md)** — Windows endpoint exposure and Defender response.

- **[Cyber threat intelligence](labs/12-cyber-threat-intel-%20Case-studies/)** — MOVEit / Cl0p and SharePoint ToolShell / Storm-2603 campaign analysis, ATT&CK mapping and defensive recommendations.

- **[Cybersecurity incident management and response planning](labs/13-Incident-Response-Plan-management/)** — Threat-informed response procedures, recovery objectives, evidence handling and plan testing.

- **[Network attack simulation](labs/14-network-attack-simulation/docs/network-attack-analysis.md)** — ARP poisoning, HTTP exposure, MAC flooding and listener validation.

- **[Digital forensics and Autopsy](labs/15-digital-forensics-autopsy/docs/forensic-analysis.md)** — Live artifact collection, raw disk imaging, hashing and evidence integrity validation.

- **[OWASP ZAP web application assessment](labs/16-owasp-zap-mutillidae-web-assessment/docs/zap-assessment.md)** — Mutillidae II application discovery, automated scanning, risk-rated alert analysis and HTML report review.

- **[Brute-force attack simulation](labs/17-brute-force-acccheck-medusa/docs/brute-force-analysis.md)** — Controlled Active Directory password-guessing assessment over SMB and SSH; passwords omitted from documentation.

- **[Nessus five-host vulnerability assessment](labs/18-nessus-four-host-vulnerability-assessment/docs/vulnerability-assessment.md)** — Five Hyper-V VM scans, eight CVSS 2.0+ findings, remediation recommendations and report evidence.

## How a lab is stored

```text
labs/NN-short-name/
├── README.md                  objective, environment, result
├── docs/                      evidence-led walkthrough
├── queries/                   only where an actual query was documented
└── evidence/                  numbered screenshots in workflow order
```

Only observed results are reported. Interrupted scans, unverified findings, and future investigative steps are clearly distinguished from completed assessments.
