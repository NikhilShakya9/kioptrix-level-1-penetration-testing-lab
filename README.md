# Kioptrix Level 1 — Penetration Testing Lab

**Network Reconnaissance | Vulnerability Assessment | Linux Security**

A foundational cybersecurity laboratory assessment of the intentionally vulnerable Kioptrix Level 1 virtual machine, focusing on network service enumeration, legacy software vulnerabilities, attack surface analysis, and defensive security recommendations.

## Project Overview

| Attribute | Details |
|---|---|
| Target | Kioptrix Level 1 |
| Environment | Local virtual laboratory |
| Assessment type | Vulnerability assessment and penetration testing |
| Target operating system | Linux |
| Primary tool | Nmap |
| Exploitation framework considered | Metasploit |
| Vulnerability references | CVE-2003-0201, CVE-2002-0082 |
| Documented outcome | Service enumeration and vulnerability analysis |

## Scope and Authorization

This project was conducted against an intentionally vulnerable virtual machine in a local laboratory environment for educational purposes.

The assessment focused on identifying exposed network services, investigating potentially vulnerable software components, and evaluating their associated security risks.

No external production systems were included in the assessment scope.

## Assessment Objectives

- Identify exposed network services and software versions.
- Investigate vulnerabilities associated with legacy software.
- Evaluate potential attack vectors.
- Understand the security implications of outdated infrastructure.
- Identify appropriate defensive remediation measures.

## Phase 1: Network Reconnaissance

Nmap was used to perform network reconnaissance, service version detection, default script scanning, and TCP port enumeration.

### Documented Service Enumeration Results

| Port | Service | Observed software |
|---|---|---|
| 22/TCP | SSH | OpenSSH 2.9p2 |
| 80/TCP | HTTP | Apache HTTP Server 1.3.20 |
| 139/TCP | NetBIOS Session Service | Samba smbd |

Additional application information recorded during enumeration:

- Apache environment: Unix / Red Hat Linux.
- SSL module: mod_ssl 2.8.4.
- Cryptographic library: OpenSSL 0.9.6b.
- Samba workgroup: MYGROUP.
- SSH protocol identification: 1.99.

The results indicated a legacy Linux environment containing outdated network-facing software components.

## Phase 2: Vulnerability Analysis

The identified services and software versions were examined for known security vulnerabilities.

### Finding KIO-01: Potential Samba Buffer Overflow

| Attribute | Details |
|---|---|
| Vulnerability identifier | CVE-2003-0201 |
| Affected component | Samba |
| Vulnerability category | Buffer overflow |
| Associated service | TCP port 139 |
| Potential impact | Remote code execution |
| Validation status | Unconfirmed |

The Samba service was identified as a potential candidate for the trans2open buffer overflow vulnerability.

The exact Samba version was not retained in the original assessment documentation. Consequently, service identification alone is insufficient to establish vulnerability applicability.

### Finding KIO-02: Potential OpenSSL Buffer Overflow

| Attribute | Details |
|---|---|
| Vulnerability identifier | CVE-2002-0082 |
| Affected component | OpenSSL |
| Observed version | OpenSSL 0.9.6b |
| Associated application | Apache with mod_ssl |
| Vulnerability category | Buffer overflow |
| Potential impact | Remote code execution |
| Validation status | Unconfirmed |

The recorded OpenSSL version was identified as a candidate for further vulnerability investigation.

The presence of a potentially affected software version does not independently establish exploitability. Runtime configuration, protocol support, and patch status must also be considered.

## Phase 3: Attack Vector Assessment

The original assessment selected the Samba service as the primary candidate for controlled vulnerability validation using the Metasploit Framework.

This decision was based on the exposed service and its association with a known historical vulnerability.

However, the retained documentation does not include successful exploitation output, shell access evidence, or root identity verification.

Therefore, successful exploitation and privilege escalation are not claimed as verified project outcomes.

## Findings Summary

| ID | Security concern | Potential impact | Status |
|---|---|---|---|
| KIO-01 | Potential Samba buffer overflow | Remote code execution | Requires validation |
| KIO-02 | Potential OpenSSL buffer overflow | Remote code execution | Requires validation |
| KIO-03 | Legacy network-facing software | Increased exposure to known vulnerabilities | Observed |

The assessment highlights the security risks associated with unsupported software, exposed legacy services, and insufficient infrastructure maintenance.

## Remediation Recommendations

### 1. Software Lifecycle Management

- Replace unsupported operating systems and software.
- Upgrade Samba, Apache, OpenSSH, and OpenSSL to supported releases.
- Maintain an accurate software and dependency inventory.
- Establish a regular security patch management process.

### 2. Network Hardening

- Restrict access to network services based on operational requirements.
- Disable unnecessary legacy services.
- Apply host-based firewall policies.
- Segment vulnerable or legacy systems from sensitive infrastructure.

### 3. Secure Protocol Configuration

- Disable obsolete cryptographic protocols.
- Use supported TLS and SSH configurations.
- Review authentication and encryption settings against current security baselines.

### 4. Security Monitoring

- Monitor network connections and service activity.
- Collect authentication and application logs.
- Investigate unexpected processes and abnormal service behavior.
- Conduct periodic vulnerability assessments.

## Assessment Limitations

- The assessment was limited to one intentionally vulnerable virtual machine.
- Original scan output and terminal screenshots are not included in this repository.
- The exact Samba version was not documented.
- Identified CVEs represent potential vulnerabilities requiring further validation.
- Successful exploitation and root-level access were not verified in the retained documentation.
- Remediation recommendations were not implemented or independently tested.

## Learning Outcomes

- Network reconnaissance and service enumeration.
- Identification of legacy software components.
- CVE-based vulnerability research.
- Distinguishing potential vulnerabilities from validated findings.
- Attack surface analysis.
- Software lifecycle management and network hardening.
- Evidence-based cybersecurity reporting.

## References

- [VulnHub](https://www.vulnhub.com/)
- [CVE-2003-0201 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2003-0201)
- [CVE-2002-0082 — NVD](https://nvd.nist.gov/vuln/detail/CVE-2002-0082)
- [Nmap Documentation](https://nmap.org/docs.html)

---

**Author:** Nikhil Shakya

**Project category:** Foundational cybersecurity laboratory

[GitHub Profile](https://github.com/NikhilShakya9) | [Hybrid Cloud Security Operations Lab](https://github.com/NikhilShakya9/hybrid-cloud-security-operations-lab)
