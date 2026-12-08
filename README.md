# SECINTS Security Research and Coordinated Disclosure

**Entity:** SECINTS · Vienna, Austria · office@secints.com
**Principal researcher:** MSc IT-Security; ISO/IEC 27001 Lead Auditor; ISO 22301; NIS2 Officer

SECINTS performs defensive security research: discovering, verifying, and responsibly disclosing
vulnerabilities in open-source software.

## 2026 disclosure round

In 2026, SECINTS identified and reproduced **six previously undisclosed vulnerabilities** in
open-source npm and PyPI packages, including **two critical remote code execution** flaws. CVE IDs
were requested from the **MITRE CVE Program on 2026-08-09** (lead finding: request **2085959**).
Maintainers were notified by email on 2026-11-08.

## Advisories

| ID | Package | Ecosystem | Class | Severity (CVSS 3.1) | Status |
|----|---------|-----------|-------|---------------------|--------|
| [SECINTS-2026-001](advisories/SECINTS-2026-001-shelf-aws-lambda-libreoffice.md) | @shelf/aws-lambda-libreoffice | npm | OS command injection / RCE (CWE-78) | 9.8 Critical | Disclosed 2026-12-08 |
| [SECINTS-2026-002](advisories/SECINTS-2026-002-pdf-merge.md) | pdf-merge | npm | OS command injection / RCE (CWE-78) | 9.8 Critical | Disclosed 2026-12-06; unmaintained, **migrate away** |
| [SECINTS-2026-003](advisories/SECINTS-2026-003-httpserver.md) | httpserver | PyPI | Path traversal (CWE-22) | 7.5 High | Disclosed 2026-12-06 |
| [SECINTS-2026-004](advisories/SECINTS-2026-004-filed-server.md) | filed-server | npm | Path traversal (CWE-22) | 7.5 High | Disclosed 2026-12-06 |
| [SECINTS-2026-005](advisories/SECINTS-2026-005-where-in-json.md) | where-in-json | npm | SQL injection (CWE-89) | 7.5 High | Disclosed 2026-12-06 |
| [SECINTS-2026-006](advisories/SECINTS-2026-006-smart-merge.md) | smart-merge | npm | Prototype pollution (CWE-1321) | 7.3 High | Disclosed 2026-12-06 |

None of the disclosed packages had a fix or a maintainer response by its disclosure deadline
(2026-11-30, and 2026-12-08 for SECINTS-2026-001).
Proof-of-concept code is not published; it is available to CVE Numbering Authorities and to the
affected maintainers on request (office@secints.com).

## Publications

| Date | Title |
|------|-------|
| 2026-12 | [Legacy Bitcoin Faucets in 2026: A Liveness Study of 2,475 Domains](publications/2026-legacy-bitcoin-faucets/) |

## Methodology and ethics

All testing was performed locally against the researcher's own installations. No third-party or
production system was accessed. Findings are handled under coordinated disclosure: CVE Program and
maintainers first, public advisories after a remediation window.

## Contact

Security contact: **office@secints.com** (SECINTS).
