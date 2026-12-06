# Lab 16 — OWASP ZAP web application assessment

**Objective:** Assess a deliberately vulnerable web application using OWASP ZAP, from deployment and crawling to scan report review.

**Environment:** Hyper-V, Ubuntu (`10.0.0.152`), Kali Linux and OWASP Mutillidae II.

**Tools:** Docker, Nmap, OWASP ZAP 2.17.0, Firefox.

**Result:** Mutillidae II was accessible over HTTP; ZAP scanning and HTML report review were documented. The report lists **18 alert types** (5 high, 5 medium, 6 low, 2 informational). Scanner alerts are not independently verified exploits.

[Evidence and analysis](docs/zap-assessment.md)
