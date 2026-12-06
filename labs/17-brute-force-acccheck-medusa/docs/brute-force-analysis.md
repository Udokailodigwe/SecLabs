# Brute-force attack simulation — evidence and analysis

## Purpose

Assess how predictable passwords expose domain accounts to online dictionary-based password guessing in an authorized lab. Target: Windows Server 2022 (`10.0.0.147`), domain `lab.test`.

## Investigation workflow

### 01 — Initial SMB credential testing

Acccheck reported successful authentication for the Administrator account using a known test credential. A separate test with three sample usernames and three candidate passwords showed nine attempts without a displayed success.

![Initial Acccheck test](../evidence/01-acccheck-initial-test.png)

### 02 — Active Directory account testing

Acccheck reported successful matches for two domain users. Its `cracked` output contained successful combinations, including repeated Administrator entries from earlier tests. These are authentication results, not extracted passwords.

![Acccheck domain results](../evidence/02-acccheck-domain-results.png)

### 03 — SSH credential testing with Medusa

Medusa reported successful SSH authentication for the same two domain users. The Windows console also shows an earlier `sshd` service-not-found error; the screenshots do not establish when or how SSH was enabled. Server-side logs would be needed to corroborate the reported results.

![Medusa results](../evidence/03-medusa-ssh-results.png)

## Findings

| Tool | Protocol | Observed result |
| --- | --- | --- |
| Acccheck | SMB | Three distinct successful accounts across recorded tests |
| Medusa | SSH | Two successful account matches reported |
| Active Directory | Domain account verification | One test account enabled, unlocked and password not expired |

## Lessons learned

- Online dictionary attacks validate supplied candidate credentials; they do not extract stored passwords.
- Predictable or reused passwords increase exposure across remote authentication services.
- Monitor Windows events 4625, 4624, 4776 and 4740 where applicable, and correlate SSH logs with source addresses and timestamps.
- Enforce unique strong passwords, appropriate account lockout policies, restricted remote access and SSH key authentication where supported.

**MITRE ATT&CK:** T1110.001 — Password Guessing.

**Evidence limits:** Screenshots are cropped and masked for publication. Tool-reported successes were not independently corroborated with server logs. 
