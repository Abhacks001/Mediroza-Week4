
# Milestone 1 — Reconnaissance Summary

## Project
Networkwalks B084 — Week 4 Cybersecurity Project

## Target
https://medirozahospital.com

## Testing Environment
- Kali Linux 2026.3
- Oracle VirtualBox
- Tools: curl, OpenSSL, dig

## Objective
Conduct initial authorised, low-impact
reconnaissance of the target's publicly
accessible web and DNS configuration.

## Activities Completed
1. HTTP response and server identification
2. TLS certificate inspection
3. TLS connection and certificate verification
4. HTTP security header assessment
5. DNS A and MX record enumeration
6. SPF and DMARC configuration inspection
7. DNS NS and SOA record inspection
8. CAA record assessment
9. DNSSEC DNSKEY and DS record assessment
10. Initial DKIM investigation

## Preliminary Findings

### Finding 1 — HTTP Security Headers
The inspected homepage response did not
include HSTS, CSP, X-Frame-Options or
X-Content-Type-Options.

Classification: Potential hardening opportunity

### Finding 2 — DMARC Policy
The domain publishes a DMARC policy
with p=none.

Classification: Potential hardening opportunity

### Finding 3 — CAA Configuration
No CAA record was returned for the
queried domain name.

Classification: Potential hardening opportunity

### Finding 4 — DNSSEC Configuration
No DNSKEY or DS records were returned
during the DNSSEC investigation.

The domain appears not to have a
DNSSEC-secured delegation.

Classification: Potential hardening opportunity

## Additional Observations
- HTTPS connection negotiated TLS 1.3.
- Certificate verification succeeded.
- The domain publishes an SPF record.
- DKIM status remains undetermined.
- DNS connectivity issues were observed
  in Kali and resolved after a VM restart.

## Limitations
- Findings are based on selected DNS queries
  and HTTP responses.
- No exploitation was performed.
- No patient information was accessed.
- DKIM signing could not be verified.
- Findings require administrator review
  before remediation decisions.

## Conclusion
Initial reconnaissance identified several
potential security hardening opportunities.

No exploitable vulnerability was confirmed
during this phase.

## Status
Milestone 1 initial reconnaissance completed.
