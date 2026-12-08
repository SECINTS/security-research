# SECINTS-2026-001: OS command injection in @shelf/aws-lambda-libreoffice (npm)

| | |
|---|---|
| **Package** | [@shelf/aws-lambda-libreoffice](https://www.npmjs.com/package/@shelf/aws-lambda-libreoffice) (npm) |
| **Affected versions** | <= 8.0.5 (latest at time of disclosure) |
| **Fixed version** | none at time of disclosure |
| **Weakness** | CWE-78: Improper Neutralization of Special Elements used in an OS Command |
| **Severity** | Critical, CVSS 3.1 9.8 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H`) |
| **CVE** | requested from the MITRE CVE Program (request 2085959) |
| **Reporter** | SECINTS (office@secints.com) |

## Description

The exported function `convertTo(filename, format)` in `src/convert.ts` builds a command string for
LibreOffice by string interpolation and runs it through `child_process.exec`, which passes it to a
shell. The `format` argument is inserted without quoting, and `filename` is inserted inside single
quotes without escaping. The cleanup step also passes `filename` to a shell (`rm '/tmp/...'`).
Shell metacharacters in either argument are therefore interpreted by the shell.

## Impact

An application that passes an attacker-influenced output format or input filename to `convertTo`
(for example a Lambda handler that takes them from the event payload or keeps the uploaded file
name) allows execution of arbitrary operating system commands in the Lambda environment, including
access to its credentials and IAM role.

## Remediation

No fixed version is available. Until one is released:
- Never pass untrusted data as `format` or `filename`. Allowlist `format` (for example
  `/^[a-z0-9]+$/`) and generate the file name yourself.
- A fix in the package needs to call LibreOffice through `execFile` or `spawn` with an argument
  array instead of a shell string, and to delete the temporary file with `fs.unlink`.

## Timeline

- 2026-06-27: Discovered and verified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program (request 2085959)
- 2026-10-25: Follow-up with MITRE
- 2026-11-08: Vendor notified by email (author and security contact), with a disclosure date of
  2026-12-08
- 2026-12-08: No response or fix; public disclosure

A proof of concept is available to the vendor and to CVE Numbering Authorities on request.

## Credit

Discovered and reported by SECINTS.
