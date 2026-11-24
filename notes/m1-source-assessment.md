# Milestone 1 — Source Code Assessment

## Objective
Assess the publicly accessible HTML source
of the patient portal login page.

## Tool Used
Firefox View Page Source.

## Observations
- HTML5 document structure.
- Mediroza CMS version 1.4.2 disclosed
  through HTML metadata.
- Login form uses the POST method.
- HTTPS connection.
- Password masking enabled by default.
- Password autocomplete set to off.
- JavaScript controls password visibility.

## Preliminary Finding
Application version information is publicly
disclosed through HTML metadata.

## Recommendation
Remove unnecessary application version
information from publicly accessible pages.

## Positive Security Observations
- Credentials are submitted using POST.
- HTTPS provides encryption in transit.
- Password input is masked by default.

## Limitations
- Only publicly accessible HTML was inspected.
- Server-side PHP code was not accessible.
- No credentials were submitted.
- No patient records were accessed.
- No exploitable vulnerability was confirmed.

## Conclusion
The client-side source assessment identified
an information disclosure hardening opportunity.
Server-side authentication security remains
unverified.
