# Security Research

Independent security research focused on identifying and responsibly disclosing vulnerabilities in open-source software.

This repository documents vulnerabilities that have already been publicly disclosed. Private reports, embargoed vulnerabilities, and confidential proof-of-concept material are not published here.

## Published CVEs

| CVE | Project | Vulnerability | Severity | Role |
| --- | --- | --- | --- | --- |
| [CVE-2026-55600](./advisories/CVE-2026-55600.md) | [Part-DB](https://github.com/Part-DB/Part-DB-server) | Stored HTML injection in BOM validation results | Moderate | Reporter |
| [CVE-2026-56723](./advisories/CVE-2026-56723.md) | [Zammad](https://github.com/zammad/zammad) | Missing authorization on ticket attachment download | High (7.1) | Reporter |
| [CVE-2026-100853](./advisories/CVE-2026-100853.md) | [AzuraCast](https://github.com/AzuraCast/AzuraCast) | On-Demand download endpoint authorization bypass | High (CVSS v4.0: 8.2) / Medium (CVSS v3.1: 5.9) | Reporter |

## Other Published Security Advisories

These vulnerabilities were publicly disclosed through GitHub Security Advisories and credit `ikkyu3` as a reporter, but do not currently have a public CVE ID.

| Advisory | Project | Vulnerability | Severity | Role |
| --- | --- | --- | --- | --- |
| [GHSA-vrrg-xfww-2wgm](https://github.com/bigcapitalhq/bigcapital/security/advisories/GHSA-vrrg-xfww-2wgm) | [BigCapital](https://github.com/bigcapitalhq/bigcapital) | Incomplete RBAC enforcement allows unauthorized access to financial reports | Medium | Reporter |

## Research Principles

- Responsible disclosure
- Coordinated disclosure with maintainers
- Reproducible vulnerability research
- Public disclosure only after vendor or advisory publication
