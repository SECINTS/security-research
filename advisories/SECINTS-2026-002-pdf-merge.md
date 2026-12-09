# SECINTS-2026-002: OS command injection in pdf-merge (npm)

> **Prior report (correction 2026-12-09):** This issue is not a new finding. It was first reported
> publicly via huntr.dev on 2020-09-06 by Mik317
> ([418sec/huntr#522](https://github.com/418sec/huntr/issues/522)); a fix covering both the
> `execOptions` option and the password option was proposed in
> [418sec/pdf-merge#1](https://github.com/418sec/pdf-merge/pull/1) but never released upstream.
> SECINTS found the issue again independently in 2026 and confirmed that the latest version 1.2.0
> is still affected. An earlier version of this page did not mention the 2020 report.

| | |
|---|---|
| **Package** | [pdf-merge](https://www.npmjs.com/package/pdf-merge) (npm) |
| **Affected versions** | <= 1.2.0 (all published versions) |
| **Fixed version** | none (package unmaintained, upstream repository deleted) |
| **Weakness** | CWE-78: Improper Neutralization of Special Elements used in an OS Command |
| **Severity** | Critical, CVSS 3.1 9.8 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| **CVE** | none assigned; requested from the MITRE CVE Program with credit to the original reporter |
| **Original report** | Mik317 via huntr.dev, 2020-09-06 |
| **Confirmed still affected** | SECINTS (office@secints.com), 2026 |

## Description

pdf-merge merges PDF files by building a command line for PDFtk and running it through
`child_process.exec`, which passes the string to a shell. Input file paths are shell-escaped, but
the optional per-file password (`inputPw`) is inserted into the command string without escaping.
Shell metacharacters in that value are therefore interpreted by the shell.

## Impact

An application that passes an attacker-influenced value as `inputPw` (for example a password that
a user supplies for an uploaded, protected PDF) allows execution of arbitrary operating system
commands with the privileges of the Node.js process.

## Remediation

No fixed version exists and the upstream repository has been deleted. Users should **migrate to a
maintained alternative**. If that is not possible immediately, never pass untrusted data as
`inputPw`, or patch the module to escape the password argument and to invoke PDFtk via
`execFile` with an argument array instead of a shell string.

## Timeline

- 2020-09-06: First reported publicly via huntr.dev (418sec/huntr#522); proposed fix
  418sec/pdf-merge#1, never released upstream
- 2026-06-27: Found again independently by SECINTS, confirmed in version 1.2.0
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notification sent to the npm maintainer address; the email bounced. The
  GitHub repository no longer exists, so no maintainer channel was reachable.
- 2026-11-30: Disclosure deadline passed without a fix
- 2026-12-06: Advisory published
- 2026-12-09: Earlier report identified; credit corrected

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Originally reported by Mik317 via huntr.dev (2020). Independently found again and confirmed in the
latest version by SECINTS (2026).
