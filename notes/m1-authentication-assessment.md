# Milestone 1 — Authentication Security Assessment

## Objective
Assess the patient portal's publicly observable
HTTP security and session cookie configuration.

## Tool Used
curl

## Methodology
An HTTP HEAD request was submitted to the
patient login page without providing credentials.

## Observations
- HTTP status: 200 OK.
- PHP version: 8.2.36.
- Web server: LiteSpeed.
- Session cookie: PHPSESSID.
- Secure cookie attribute: Present.
- HttpOnly cookie attribute: Not observed.
- SameSite cookie attribute: Not explicitly set.
- Cache-Control: no-store, no-cache,
  must-revalidate.

## Preliminary Findings

### Finding 1 — Technology Disclosure
The X-Powered-By header exposes the PHP version.

Recommendation:
Disable unnecessary technology version disclosure.

### Finding 2 — Session Cookie Configuration
The session cookie lacks an observed HttpOnly
attribute and an explicit SameSite attribute.

Recommendation:
Enable HttpOnly and configure an appropriate
SameSite policy.

### Finding 3 — Missing Security Headers
HSTS, CSP, X-Frame-Options and
X-Content-Type-Options were not observed.

Recommendation:
Implement appropriate HTTP security headers.

## Positive Security Observations
- HTTPS is enabled.
- The session cookie uses the Secure attribute.
- Cache prevention directives are present.

## Limitations
- Assessment was limited to an HTTP HEAD response.
- No credentials were submitted.
- No authentication bypass was attempted.
- No confidential information was accessed.
- No exploitable vulnerability was confirmed.

## Conclusion
Potential security hardening opportunities
were identified in the login page response.
Further validation is required.
