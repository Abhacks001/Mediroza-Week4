
# Milestone 1 — Maltego DNS Infrastructure Mapping

## Objective
To visualise publicly available DNS infrastructure associated with medirozahospital.com.

## Tool Information
- Tool: Maltego Desktop 4.14.0
- Operating System: Windows
- Method: Manual entity creation and relationship mapping
- Target: medirozahospital.com

## Methodology
Previously collected DNS reconnaissance results were manually entered into Maltego. No automated transforms or active scans were performed.

## DNS Infrastructure Identified

| Record | Value | Priority |
|---|---|---|
| A | 199.188.201.16 | N/A |
| MX | mx1-hosting.jellyfish.systems | 5 |
| MX | mx2-hosting.jellyfish.systems | 10 |
| MX | mx3-hosting.jellyfish.systems | 20 |
| NS | dns1.namecheaphosting.com | N/A |
| NS | dns2.namecheaphosting.com | N/A |

## Graph Summary
- Total entities: 7
- Total relationships: 6
- Root entity: medirozahospital.com

## Observations
The domain's previously observed DNS records identify an IPv4 address, three mail exchangers and two authoritative name servers.

The mail exchangers use Jellyfish Systems hostnames, while the authoritative name servers use Namecheap Hosting hostnames.

These observations do not independently establish security vulnerabilities or ownership of the underlying infrastructure.

## Limitations
- DNS information was collected during earlier reconnaissance.
- DNS records may change over time.
- No Maltego transforms were executed.
- No access to internal systems or confidential records was attempted.

## Evidence
- Mediroza-DNS-Infrastructure.mtgx
- Mediroza-DNS-Infrastructure.png

## Conclusion
Maltego was used to create a visual representation of previously observed DNS infrastructure. The resulting graph supports the reconnaissance documentation for Milestone 1.
