# Milestone 2 — Crack the Encryption

## Objective
Extract the password hash from each encrypted PDF and
recover the passwords using the Networkwalks tools.

## Step 1 — Extract PDF hashes

Tool: Networkwalks Hash Calculator
https://networkwalks.com/hash-calculator/

Each of the three PDFs was uploaded individually. The
tool returned a $pdf$ format hash for each file, which
is the input required by the password cracker.

## Step 2 — Crack reports 1 and 2

Tool: Networkwalks Password Cracker
https://networkwalks.com/password-cracker/
Wordlist: Built-in (top 100 common passwords)

Results:
- patient_report_1.pdf → 123456
- patient_report_2.pdf → password

Finding: Both passwords are extremely weak and among
the most common passwords globally. This confirms the
lab used predictable, non-unique passwords for
distributing confidential patient data.

## Step 3 — Crack report 3

Attempt 1 — Built-in wordlist:
Result: Exhausted wordlist. No match. ACCESS DENIED.

Attempt 2 — JTR wordlist (larger, instructor-supplied):
Result: patient_report_3.pdf → !@#$%^&

![Report 2 unlocked and opened — P. Reddy](../screenshots/m2/01-report2-opened.png)

![Report 3 unlocked and opened — E. Thompson](../screenshots/m2/02-report3-opened.png)

Lesson: When a small wordlist fails, it does not mean the
file is unbreakable — it means the password is outside
the most common set. Switching to a larger, more
comprehensive wordlist (JTR) succeeded. Real attackers
maintain several wordlists of varying size and specificity
for exactly this reason.

## Step 4 — Decrypt and save unlocked copies

Tool: qpdf

Commands executed:
qpdf --password='123456'   --decrypt patient_report_1.pdf report1.pdf
qpdf --password='password' --decrypt patient_report_2.pdf report2.pdf
qpdf --password='!@#$%^&'  --decrypt patient_report_3.pdf report3.pdf


![qpdf decrypt commands for all three PDFs](../screenshots/m2/03-qpdf-decrypt-commands.png)

Result: Three unlocked, password-free copies created
(report1.pdf, report2.pdf, report3.pdf). An unlocked
copy is required because a still-encrypted PDF only
exposes the "Encryption" field to metadata tools — all
other metadata is hidden until the file is decrypted.

## Vulnerability Confirmed

4. Weak, crackable PDF passwords protecting confidential
   patient lab reports (High) — two of three passwords
   were in the top 10 most common passwords worldwide;
   the third was crackable with a moderately-sized
   wordlist.

## Evidence
- screenshots/m2/01-report2-opened.png
- screenshots/m2/02-report3-opened.png
- screenshots/m2/03-qpdf-decrypt-commands.png

## Status
Milestone 2 completed. All three PDFs successfully
decrypted and unlocked copies saved for metadata analysis.
