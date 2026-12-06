# SECINTS-2026-002: OS command injection in pdf-merge (npm)

| | |
|---|---|
| **Package** | [pdf-merge](https://www.npmjs.com/package/pdf-merge) (npm) |
| **Affected versions** | <= 1.2.0 (all published versions) |
| **Fixed version** | none (package unmaintained, upstream repository deleted) |
| **Weakness** | CWE-78: Improper Neutralization of Special Elements used in an OS Command |
| **Severity** | Critical, CVSS 3.1 9.8 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| **CVE** | requested from the MITRE CVE Program |
| **Reporter** | SECINTS (office@secints.com) |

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

- 2026-06-27: Discovered and verified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notification sent to the npm maintainer address; the email bounced. The
  GitHub repository no longer exists, so no maintainer channel was reachable.
- 2026-11-30: Disclosure deadline passed without a fix
- 2026-12-06: Public disclosure

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Discovered and reported by SECINTS.
