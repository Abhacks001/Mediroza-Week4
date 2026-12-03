# Networkwalks B084 — Week 4 Cybersecurity Project

## Project Overview

An authorised black-box penetration test against an  hospital training environment (Mediroza General
Hospital), covering reconnaissance, web application
vulnerability exploitation, encrypted file cracking, deep
reconnaissance, and professional penetration testing
reporting.

This repository documents the full engagement from
initial recon through to the final report.

## Testing Environment

- Kali Linux 2026.3
- Oracle VirtualBox
- Windows
- Firefox

## Tools Used

- curl, OpenSSL, dig
- WHOIS, WhatWeb
- Maltego
- theHarvester
- Networkwalks Hash Calculator & Password Cracker
- qpdf
- exiftool

## Engagement Summary

| Milestone | Objective | Status |
|---|---|---|
| Pre-M1 | Infrastructure & application reconnaissance | Completed |
| M1 | Initial access via SQL injection login bypass | Completed |
| M2 | Crack encrypted PDF reports | Completed |
| M3 | Deep recon — metadata, exposed backup, HR/shareholder data | Completed |
| M4 | Final penetration testing report | Completed |

## Attack Chain (Summary)

1. `robots.txt` disclosed hidden directories: `/patient/`,
   `/staff/`, `/old/`.
2. Patient portal login leaked account existence via
   differing error messages (username enumeration).
3. Login form was vulnerable to SQL injection — bypassed
   using `admin' --`.
4. Bypass exposed 3 encrypted, confidential patient lab
   reports.
5. 2 of 3 PDF passwords cracked with a common-password
   wordlist; the 3rd required a larger wordlist.
6. Metadata in one report revealed an internal note
   pointing to a forgotten `/old` backup directory —
   matching the earlier robots.txt disclosure.
7. `/old/` had directory listing enabled, exposing a full
   SQL database backup.
8. The backup contained plaintext staff salary records
   (30 employees) and shareholder equity data
   (10 shareholders).
9. The PDF metadata's author (`j.malik`) was traced to
   Jameel Malik, IT Systems Administrator — the staff
   member who moved the backup and left the note.
10. Cross-referencing both tables showed 8 of 10
    shareholders are also current staff members.

## Findings Summary

| # | Vulnerability | Location | Risk |
|---|---|---|---|
| 1 | Username enumeration on login page | /patient/login.php | Medium |
| 2 | SQL injection login bypass | /patient/login.php | Critical |
| 3 | Encrypted PDFs accessible after login bypass | /patient/reports/ | High |
| 4 | Weak PDF passwords crackable with a wordlist | patient_report_*.pdf | High |
| 5 | Sensitive metadata left in patient PDF files | patient_report_3.pdf | Medium |
| 6 | Forgotten backup folder with directory listing enabled | /old/ | Critical |
| 7 | Confidential staff salaries and shareholder data in plain text | /old/mediroza_db_backup_2019.sql | Critical |

## Documentation

- `notes/m1-login-bypass.md` — Recon, enumeration, SQLi bypass, report download
- `notes/m2-pdf-cracking.md` — Hash extraction, password cracking, qpdf decryption
- `notes/m3-deep-recon.md` — Metadata analysis, backup discovery, staff/shareholder data, cross-reference
- `notes/m4-final-report.md` — Full professional penetration testing report
- `notes/m1-summary.md`, `m1-maltego.md`, `m1-theharvester.md`, `m1-application-assessment.md`, `m1-authentication-assessment.md`, `m1-source-assessment.md`, `m1-validation-plan.md`, `m1-header-validation.md` — Supplementary pre-engagement reconnaissance

Detailed raw evidence and command output remain stored
locally and are excluded from this repository via
`.gitignore`.

## Security and Ethics

This assessment was performed with explicit written
authorisation from Networkwalks as part of an internship
training exercise. Mediroza General Hospital is a
simulated training environment using synthetic data —
no real patient, staff, or financial information was
accessed.

These techniques must never be applied to any system
without explicit written permission from the owner.

## Project Status

**All milestones completed.** Full attack chain executed,
documented, and reported — from reconnaissance through to
final remediation recommendations.
