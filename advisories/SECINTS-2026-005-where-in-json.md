# SECINTS-2026-005: SQL injection in where-in-json (npm)

| | |
|---|---|
| **Package** | [where-in-json](https://www.npmjs.com/package/where-in-json) (npm) |
| **Affected versions** | <= 1.1.2 (all published versions) |
| **Fixed version** | none at time of disclosure |
| **Weakness** | CWE-89: Improper Neutralization of Special Elements used in an SQL Command |
| **Severity** | High, CVSS 3.1 7.5 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) |
| **CVE** | requested from the MITRE CVE Program |
| **Reporter** | SECINTS (office@secints.com) |

## Description

The library's only export, `toWhereClause(filter)`, converts a JSON filter into an SQL `WHERE`
clause by wrapping each value in single quotes through string concatenation, without escaping or
parameterisation. This applies to plain string values as well as to the `$in`, `$nin`, `$regex`,
`$like` and `$nlike` operators. A value containing a single quote ends the literal and changes the
structure of the query.

## Impact

An application that builds queries from user-supplied filters allows an attacker to bypass row
filters and read data from other columns or tables. Depending on the database driver, data
modification may also be possible.

## Remediation

No fixed version is available. Do not pass untrusted input to `toWhereClause`. Use parameterised
queries instead, or escape every value and validate identifiers before building SQL.

## Timeline

- 2026-06-27: Discovered and verified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notified by email, with a disclosure date of 2026-11-30
- 2026-11-30: Disclosure deadline passed without response or fix
- 2026-12-06: Public disclosure

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Discovered and reported by SECINTS.
