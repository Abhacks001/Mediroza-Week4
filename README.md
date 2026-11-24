# Networkwalks B084 — Week 4 Cybersecurity Project

## Project Overview

An authorised black-box cybersecurity assessment
focused on reconnaissance, vulnerability assessment,
security configuration review, evidence collection,
and professional penetration testing documentation.

## Testing Environment

- Kali Linux 2026.3
- Oracle VirtualBox
- Windows
- Firefox

## Tools Used

- curl
- OpenSSL
- dig
- WHOIS
- WhatWeb
- Maltego
- theHarvester

## Milestone 1 — Activities Completed

- HTTP response and security header assessment.
- TLS certificate inspection and verification.
- DNS record investigation.
- SPF and DMARC analysis.
- CAA and DNSSEC assessment.
- Initial DKIM investigation.
- WHOIS domain registration analysis.
- Web technology fingerprinting.
- Maltego infrastructure mapping.
- Passive OSINT reconnaissance.
- Manual application assessment.
- Authentication security assessment.
- HTML source code assessment.
- Evidence collection and documentation.

## Preliminary Security Findings

- Missing recommended HTTP security headers.
- DMARC policy configured as p=none.
- No observed CAA records.
- Unsigned DNSSEC configuration.
- PHP version information disclosure.
- CMS version information disclosure.
- Missing observed HttpOnly cookie attribute.
- No explicit SameSite cookie attribute.

These findings represent potential security
hardening opportunities rather than confirmed
exploitable vulnerabilities.

## Documentation

- notes/m1-summary.md
- notes/m1-maltego.md
- notes/m1-theharvester.md
- notes/m1-application-assessment.md
- notes/m1-authentication-assessment.md
- notes/m1-source-assessment.md

Detailed reconnaissance notes and raw evidence
are maintained locally.

## Evidence Management

Sensitive evidence is excluded from Git tracking.
Selected documentation is maintained in a private
GitHub repository.

## Security and Ethics

Testing is limited to authorised activities.
Confidential information must be protected.

No authentication bypass or access to confidential
patient records has been performed to date.

## Project Status

- Initial reconnaissance: Completed.
- Supplementary reconnaissance: Completed.
- Application assessment: Completed.
- Preliminary authentication assessment: Completed.
- HTML source assessment: Completed.
- Milestone 1 full objective: Outstanding.
- Milestone 2 — PDF decryption: Pending.
- Milestone 3 — Financial information: Pending.
- Milestone 4 — Penetration testing report: In progress.

## Limitations

No designated test credentials have been provided.
Server-side authentication security remains unverified.
No exploitable vulnerability has been confirmed.
