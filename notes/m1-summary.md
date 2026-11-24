

# Milestone 1 — Reconnaissance Summary

## Project
Networkwalks B084 — Week 4 Cybersecurity Project

## Target
https://medirozahospital.com

## Testing Environment
- Kali Linux 2026.3
- Oracle VirtualBox
- Windows
- Maltego Desktop 4.14.0

## Objective
Conduct authorised, low-impact reconnaissance
of the target's publicly accessible infrastructure
and identify potential security hardening opportunities.

## Tools Used
1. curl — HTTP response and security header analysis.
2. OpenSSL — TLS certificate inspection and verification.
3. dig — DNS record and security configuration analysis.
4. WHOIS — Domain registration information.
5. WhatWeb — Web technology fingerprinting.
6. Maltego — Manual DNS infrastructure visualisation.
7. theHarvester — Passive OSINT reconnaissance.

## Activities Completed
- HTTP response and server identification.
- TLS certificate inspection and verification.
- HTTP security header assessment.
- DNS A, MX, NS and SOA record investigation.
- SPF and DMARC configuration inspection.
- CAA record assessment.
- DNSSEC DNSKEY and DS record assessment.
- Initial DKIM investigation.
- WHOIS domain registration analysis.
- Low-aggression web technology fingerprinting.
- Manual DNS infrastructure mapping using Maltego.
- Passive certificate transparency lookup using theHarvester.
- Evidence collection and GitHub documentation.

## Preliminary Findings

### Finding 1 — HTTP Security Headers
The inspected homepage HEAD response did not
include HSTS, CSP, X-Frame-Options or
X-Content-Type-Options.

Classification: Potential hardening opportunity.

### Finding 2 — DMARC Policy
The domain publishes a DMARC policy with p=none.

Classification: Potential hardening opportunity.

### Finding 3 — CAA Configuration
No CAA record was returned for the queried
domain name.

Classification: Potential hardening opportunity.

### Finding 4 — DNSSEC Configuration
No DNSKEY or DS records were returned.
WHOIS also reported unsigned DNSSEC status.

Classification: Potential hardening opportunity.

## Supplementary Reconnaissance

### WHOIS
Domain registration information was inspected.
Registrar, registration dates, name servers
and DNSSEC status were documented.

### WhatWeb
WhatWeb version 0.6.4 was executed using
aggression level 1.

The server returned HTTP 403 Forbidden.
LiteSpeed was identified from the response.

No attempt was made to bypass the restriction.

### Maltego
Maltego Desktop 4.14.0 was used on Windows
to manually visualise previously collected
DNS records.

The graph contains seven entities and six
relationships.

The editable graph and PNG evidence were saved.
No automated transforms were executed.

### theHarvester
theHarvester version 4.11.1 was executed
using the crtsh data source.

No IP addresses, email addresses, people
or hostnames were returned.

This result does not establish the absence
of publicly available information.

## Additional Observations
- HTTPS negotiated TLS 1.3.
- TLS certificate verification succeeded.
- The domain publishes an SPF record.
- DKIM status remains undetermined.
- DNS connectivity problems were investigated.
- NetworkManager DNS settings were updated.
- GitHub connectivity was restored.

## Evidence Management
Detailed evidence is retained locally.
Selected documentation is maintained in a
private GitHub repository.

## Limitations
- Findings are based on selected public sources
  and observed HTTP and DNS responses.
- No exploitation was performed.
- No confidential patient information was accessed.
- No access restrictions were bypassed.
- Findings require administrator verification.
- Public-source coverage may be incomplete.

## Conclusion
Reconnaissance identified several potential
security hardening opportunities and documented
publicly observable infrastructure.

No exploitable vulnerability was confirmed
during this phase.

## Project Status
- Initial reconnaissance: Completed.
- Supplementary reconnaissance: Completed.
- Evidence collection: Completed.
- Reconnaissance documentation: Completed.
- Full Milestone 1 objective: Outstanding.

Further testing requires confirmation of the
authorised scope and appropriate safeguards
for confidential information.
## Supplementary Application Assessments

The following assessments were completed:
- Manual application assessment.
- Authentication configuration assessment.
- Client-side HTML source assessment.

Detailed observations, preliminary findings,
recommendations and limitations are documented in:
- notes/m1-application-assessment.md
- notes/m1-authentication-assessment.md
- notes/m1-source-assessment.md

## Updated Milestone Status
- Application assessment: Completed.
- Authentication configuration assessment: Completed.
- Client-side source assessment: Completed.
- Vulnerability validation: Pending.
- Full Milestone 1 objective: Outstanding.
