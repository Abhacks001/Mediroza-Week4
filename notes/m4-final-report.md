# Milestone 4 — Penetration Testing Report

## Project
Networkwalks B084 — Week 4 Cybersecurity Project

## Target
https://medirozahospital.com
(Client-authorised black-box assessment)

## Tester
Yusuff Abiola Abdullahi

## Executive Summary

This assessment identified a critical attack chain
beginning with a SQL injection vulnerability in the
patient portal login form. Exploiting this flaw allowed
full authentication bypass, leading to unauthorised
access to three confidential, password-protected patient
lab reports. Weak PDF passwords were cracked, and
metadata embedded in one report revealed an internal
note pointing to a forgotten backup directory. This
directory had directory listing enabled and contained a
full, unauthenticated database backup exposing
confidential staff salary records and company shareholder
information.

No destructive actions, denial-of-service techniques, or
social engineering were used. All testing was limited to
the authorised scope.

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

## Attack Chain Narrative

1. robots.txt disclosed hidden directories (/patient/,
   /staff/, /old/) not meant to be publicly indexed.
2. The /patient/ login form leaked account existence
   through differing error messages (username enumeration).
3. The same form was vulnerable to SQL injection, allowing
   a full authentication bypass with the payload
   admin' -- .
4. Bypassing login exposed three confidential, encrypted
   patient lab reports.
5. Two of three PDF passwords were cracked instantly using
   a common-password wordlist; the third required a larger,
   purpose-built wordlist.
6. Metadata inside the third PDF exposed an internal staff
   note referencing a forgotten backup location (/old).
7. This matched the earlier robots.txt disclosure of /old/,
   confirming the lead.
8. The /old/ directory had directory listing enabled,
   exposing a full SQL database backup.
9. The backup contained plaintext staff salary records and
   shareholder equity data for the entire organisation.
10. The PDF metadata's Author field was cross-referenced
    against the staff table, identifying Jameel Malik
    (IT Systems Administrator, IT department) as the
    staff member responsible for moving the backup to
    /old and leaving the note inside the file.
11. Cross-referencing the staff and shareholder tables
    further revealed that 8 of the 10 recorded
    shareholders are also current employees of the
    hospital, meaning the breach exposed not only
    personal salary data but also the organisation's
    ownership structure.

## Mediroza General Hospital — Exposed Data

The following two tables are based on the hospital's
database backup dated 27 August 2019. Salaries are
monthly amounts in South African Rand (ZAR).

### Table 1: Salaries of All Hospital Employees

This table contains the 30 employees listed in the
hospital's staff database, including their job titles,
departments, and monthly salaries.

| S/N | Employee Name | Job Title | Department | Monthly Salary (ZAR) |
|---|---|---|---|---|
| 1 | Dr. Rajesh Naidoo | Chief Pathologist | Diagnostics Lab | 138,000 |
| 2 | Sarah Botha | Chief Financial Officer | Finance | 152,000 |
| 3 | Dr. Johan van der Merwe | Medical Director | Management | 160,000 |
| 4 | Dr. Anita Naicker | Consultant Cardiologist | Cardiology | 132,000 |
| 5 | Dr. Ahmed Kara | Consultant Physician | Internal Medicine | 128,000 |
| 6 | Dr. Yusuf Cassim | Senior Registrar | Emergency & Trauma | 74,000 |
| 7 | Michael Roberts | HR Director | Human Resources | 96,000 |
| 8 | Susan Pretorius | HR Officer | Human Resources | 32,000 |
| 9 | Jameel Malik | IT Systems Administrator | IT | 58,000 |
| 10 | Thabo Molefe | Network Engineer | IT | 46,000 |
| 11 | Nomvula Khumalo | Registered Nurse | Emergency & Trauma | 34,000 |
| 12 | Lerato Mokoena | Registered Nurse | Pediatrics | 33,000 |
| 13 | Bongani Ndlovu | Registered Nurse | Cardiology | 35,000 |
| 14 | Zanele Mahlangu | Nursing Sister | Theatre | 42,000 |
| 15 | Kagiso Sithole | Pharmacist | Pharmacy | 61,000 |
| 16 | Naledi Zulu | Pharmacy Assistant | Pharmacy | 26,000 |
| 17 | Themba Nkosi | Radiographer | Radiology | 44,000 |
| 18 | Palesa Radebe | Radiographer | Radiology | 43,000 |
| 19 | Deepak Pillay | Lab Technologist | Diagnostics Lab | 41,000 |
| 20 | Kavitha Govender | Lab Technician | Diagnostics Lab | 35,000 |
| 21 | Dr. Suresh Moodley | Consultant Radiologist | Radiology | 130,000 |
| 22 | Dr. Fatima Patel | Pediatrician | Pediatrics | 118,000 |
| 23 | Nisha Singh | Physiotherapist | Rehabilitation | 48,000 |
| 24 | Dr. Vikram Chetty | Anaesthetist | Theatre | 135,000 |
| 25 | David Smith | Facilities Manager | Operations | 52,000 |
| 26 | Karen O'Connor | Billing Administrator | Finance | 29,000 |
| 27 | James Wilson | Security Supervisor | Operations | 27,000 |
| 28 | Linda Fourie | Receptionist | Front Office | 19,000 |
| 29 | Peter van Wyk | Procurement Officer | Supply Chain | 38,000 |
| 30 | Andile Mbeki | Ward Clerk | Administration | 21,000 |

Source: Hospital staff database, `staff` table.

### Table 2: Shareholder Details of the Hospital

This table contains the 10 shareholders recorded in the
hospital's database, including their shareholding
percentages, number of shares held, and share classes.

| S/N | Shareholder Name | Shareholding (%) | Shares Held | Share Class |
|---|---|---|---|---|
| 1 | Dr. Rajesh Naidoo | 18% | 180,000 | Ordinary |
| 2 | Cedar Health Holdings (Pty) Ltd | 15% | 150,000 | Ordinary |
| 3 | Dr. Johan van der Merwe | 12% | 120,000 | Ordinary |
| 4 | Reddy Family Trust | 11% | 110,000 | Ordinary |
| 5 | Thabo Molefe | 10% | 100,000 | Ordinary |
| 6 | Sarah Botha | 9% | 90,000 | Ordinary |
| 7 | Dr. Ahmed Kara | 8% | 80,000 | Preferential |
| 8 | Naledi Zulu | 7% | 70,000 | Ordinary |
| 9 | Michael Roberts | 6% | 60,000 | Ordinary |
| 10 | Dr. Vikram Chetty | 4% | 40,000 | Preferential |
| | **Total: 10 Shareholders** | **100%** | **1,000,000** | |

Source: Hospital staff database, `shareholders` table.

### Staff–Shareholder Cross-Reference

Cross-referencing the two tables shows that 8 of the 10
shareholders are also current hospital employees:

| Name | Staff Role | Shareholding |
|---|---|---|
| Dr. Rajesh Naidoo | Chief Pathologist | 18% |
| Sarah Botha | Chief Financial Officer | 9% |
| Dr. Johan van der Merwe | Medical Director | 12% |
| Thabo Molefe | Network Engineer (IT) | 10% |
| Dr. Ahmed Kara | Consultant Physician | 8% |
| Naledi Zulu | Pharmacy Assistant | 7% |
| Michael Roberts | HR Director | 6% |
| Dr. Vikram Chetty | Anaesthetist | 4% |

Only Cedar Health Holdings (Pty) Ltd and the Reddy Family
Trust are external entities with no corresponding staff
record. This concentration of equity among senior and
mid-level employees is not itself a security
vulnerability, but it is a governance observation worth
flagging: the breach exposed not just salaries, but the
ownership structure of the organisation, which could be
commercially sensitive and reputationally damaging if
leaked.

## Recommendations and Remediation

**Username enumeration:** Return the same generic error
message ("Invalid username or password") regardless of
which field is incorrect.

**SQL injection:** Use parameterised queries / prepared
statements universally. Never concatenate raw user input
into SQL strings.

**PDF access control:** Store patient PDFs outside the
public web root, or behind proper server-side access
controls tied to the authenticated session — not merely
behind a login screen that can be bypassed.

**PDF passwords:** Use strong, unique, randomly generated
passwords per file rather than simple shared or
predictable passwords.

**PDF metadata:** Strip all metadata from patient-facing
documents before distribution (e.g. exiftool -all=
filename.pdf). Internal notes should never be embedded in
files sent externally.

**Directory listing and backup exposure:** Disable
directory listing server-wide. Remove or relocate
forgotten backup files immediately; never store database
backups inside a publicly reachable web folder, even a
"disallowed" one — robots.txt is not an access control
mechanism, only a crawler convention.

**Data governance:** Review and restrict access to HR and
shareholder records separately from operational systems.
Confidential financial and ownership data should never
reside in the same unprotected backup as routine
application data.

## Scope and Authorisation

This assessment was performed with the explicit written
authorisation of Networkwalks on behalf of the client, as
part of an internship training exercise. Mediroza
Hospital is confirmed to be a simulated training
environment created for this internship, using synthetic
data. No real patient or financial information was
accessed.

## Status

All four milestones completed:
- M1 — Initial access and report retrieval: Completed
- M2 — Encryption cracked, all 3 PDFs unlocked: Completed
- M3 — Deep recon, backup and HR/shareholder data exposed: Completed
- M4 — This report: Completed
