# Lab 17 — Brute-force attack simulation using Acccheck and Medusa

**Objective:** Evaluate password-guessing exposure in a controlled Active Directory lab over SMB and SSH.

**Environment:** Hyper-V, Kali Linux, Windows Server 2022, domain `lab.test`.

**Tools:** Acccheck, Medusa 2.3, Active Directory PowerShell.

**Result:** Acccheck reported successful SMB authentication for three distinct accounts across the recorded tests; Medusa reported successful SSH authentication for two domain users. Passwords are omitted from the documentation.

[Evidence and analysis](docs/brute-force-analysis.md)
