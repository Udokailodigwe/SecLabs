# OWASP ZAP — evidence and analysis

This controlled web application security lab assessed OWASP Mutillidae II on an Ubuntu VM at `http://10.0.0.152` using ZAP from Kali Linux.

## Investigation workflow

### 01 — Install OWASP ZAP on Kali

Updated package indexes and installed `zaproxy`; the terminal shows the installation completed.

![ZAP installation](../evidence/01-zaproxy-installation.png)

### 02 — Prepare Ubuntu and Kali lab

Verified Ubuntu services and worked with the Docker Mutillidae II container. Docker reported that the `nowasp` container name was already in use, so this screenshot does not prove a fresh container launch.

![Ubuntu and Kali setup](../evidence/02-ubuntu-kali-lab.png)

### 03 — Open the vulnerable web application

Confirmed Mutillidae II was reachable at `http://10.0.0.152`. Its login page shows security level **0 (Hosed)**, an intentionally vulnerable training setting.

![Mutillidae II ready](../evidence/03-mutillidae-login.png)

### 04 — Launch OWASP ZAP

Opened ZAP 2.17.0 on Kali and reviewed the quick-start interface.

![ZAP quick start](../evidence/04-zap-quick-start.png)

### 05 — Configure the target and scan

Entered `http://10.0.0.152` in ZAP's automated scan interface and selected AJAX spidering with Firefox.

![Target configuration](../evidence/05-target-scan-configuration.png)

### 06 — Review spider and active-scan activity

Reviewed ZAP's request history and scan activity beside the Mutillidae II User Lookup (SQL) page. The screenshot shows 827 requests and six new alerts at that point, not the final report total.

![Scan activity](../evidence/06-spider-scan-activity.png)

### 07 — Open the HTML report

Opened the generated ZAP HTML report alongside the target application.

![Report cover](../evidence/07-zap-report-cover.png)

### 08 — Review report scope

Confirmed the exported report included `http://10.0.0.152` and high, medium, low and informational risk levels.

![Report parameters](../evidence/08-report-parameters.png)

### 09 — Examine risk summary

The recorded report review shows **18 alert types**: five high, five medium, six low and two informational.

![Risk summary](../evidence/09-report-risk-summary.jpg)

### 10 — Examine example findings

Reviewed reported cookie flags, server-header information disclosure and a missing `X-Content-Type-Options` header. These automated alerts require validation before treating them as confirmed vulnerabilities.

![Alert details](../evidence/10-report-alert-details.jpg)

[Watch the recorded report review](../evidence/11-report-review.mp4)

## Findings

| Evidence | Observed result |
| --- | --- |
| Target | Mutillidae II at `http://10.0.0.152` |
| Configuration | Security level 0 (Hosed) |
| Scanner | OWASP ZAP 2.17.0 |
| Report | HTML export dated December 1, 2026 |
| Alert types | 18: 5 high, 5 medium, 6 low, 2 informational |
| Examples | Cookie flags, exposed server information, missing security header |

## Purpose and lessons learned

The lab demonstrated how to deploy a vulnerable target, discover application endpoints, run automated ZAP scans and interpret risk-rated alerts. **Automated findings require manual validation**, and a completed scan is not evidence of successful exploitation.

**Evidence limits:** The screenshots and recorded report review show ZAP operation and reported alerts; they do not independently verify SQL injection, credential compromise or remediation.
