# SECINTS — Security Research & Coordinated Disclosure

**Entity:** SECINTS · Vienna, Austria · office@secints.com
**Principal researcher:** MSc IT-Security; ISO/IEC 27001 Lead Auditor; ISO 22301; NIS2 Officer

SECINTS performs defensive security research: discovering, verifying, and responsibly disclosing
vulnerabilities in open-source software.

## 2026 disclosure round

In 2026, SECINTS identified and reproduced **six previously undisclosed vulnerabilities** in
open-source npm and PyPI packages, including **two critical remote code execution** flaws. All six
were submitted to the **MITRE CVE Program on 2026-08-09** (lead finding: request **2085959**,
{CMI: MCID15900032}, from office@secints.com). Coordinated disclosure is in progress.

### Responsible-disclosure notice

Full technical advisories and proof-of-concept exploits are **withheld until approximately
2026-12-08** to allow remediation and vendor coordination. They are available to the affected
maintainers and to CVE Numbering Authorities on request (office@secints.com).

## Findings (summary)

| # | Package | Ecosystem | Class | Severity (CVSS 3.1) | Status |
|---|---------|-----------|-------|---------------------|--------|
| 1 | *name withheld* (maintained, ~20k downloads/week) | npm | OS command injection / RCE (CWE-78) | 9.8 Critical | Reported to MITRE (req. 2085959); vendor notification via pull request in progress; name + advisory on disclosure date |
| 2 | pdf-merge | npm | OS command injection / RCE (CWE-78) | 9.8 Critical | Reported to MITRE; upstream repo deleted / unmaintained, **users should migrate away**; advisory 2026-12-08 |
| 3 | httpserver | PyPI | Path traversal (CWE-22) | 7.5 High | Reported to MITRE; unmaintained; advisory 2026-12-08 |
| 4 | filed-server | npm | Path traversal (CWE-22) | 7.5 High | Reported to MITRE; unmaintained; advisory 2026-12-08 |
| 5 | where-in-json | npm | SQL injection (CWE-89) | 7.5 High | Reported to MITRE; advisory 2026-12-08 |
| 6 | smart-merge | npm | Prototype pollution (CWE-1321) | 7.3 High | Reported to MITRE; unmaintained (last release 2016); advisory 2026-12-08 |

## Remediation (high-level, safe to publish now)

- **Command injection (1, 2):** never build shell strings from caller input; use `execFile`/`spawn`
  with an argument array (no shell), and allowlist constrained parameters.
- **Path traversal (3, 4):** resolve the requested path and confirm it stays within the served root
  (`realpath` + prefix check) before any filesystem access.
- **SQL injection (5):** use parameterized queries; never concatenate values into SQL; validate
  identifiers.
- **Prototype pollution (6):** reject `__proto__` / `constructor` / `prototype` keys when merging
  untrusted input; copy own-properties only.

## Methodology and ethics

All testing was performed locally against the researcher's own installations (localhost, `/tmp`).
No third-party or production system was accessed. Proof-of-concept code only creates harmless local
markers or reads files placed by the test itself. Findings are handled under coordinated disclosure:
CVE Program / vendor first, public technical detail after a remediation window.

## Contact

Security contact: **office@secints.com** (SECINTS). Maintainers and CNAs may request full advisories
and PoCs ahead of the public date.
