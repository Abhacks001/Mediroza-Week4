
# Milestone 1 — theHarvester OSINT Reconnaissance

## Objective
To gather publicly available information associated with medirozahospital.com using passive open-source intelligence (OSINT).

## Tool Information
- Tool: theHarvester
- Version: 4.11.1
- Operating System: Kali Linux
- Target: medirozahospital.com
- Data Source: crtsh (Certificate Transparency)

## Methodology
A passive OSINT search was conducted using theHarvester and the crtsh data source.

Command executed:

theHarvester -d medirozahospital.com -b crtsh -l 20 -q

The search was limited to 20 results. No DNS brute-forcing, active vulnerability scanning, or exploitation was performed.

## Results

| Information Type | Results Returned |
|---|---|
| IP Addresses | 0 |
| Email Addresses | 0 |
| People | 0 |
| Hostnames | 0 |

## Observations
The crtsh search returned no results for the target domain.

This does not establish that the domain has no subdomains, email addresses, or other publicly available information. Results may depend on source coverage, connectivity, and certificate indexing.

## Limitations
- Only the crtsh source was queried.
- No additional OSINT providers were evaluated.
- No findings were independently verified.
- No confidential information was accessed.

## Evidence
Evidence file: evidence/m1-theharvester.txt

## Conclusion
theHarvester was successfully executed for passive OSINT reconnaissance. No information was returned by the selected source during this assessment.

The results have been preserved for the Milestone 1 reconnaissance report.
