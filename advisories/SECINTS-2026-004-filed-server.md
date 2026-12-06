# SECINTS-2026-004: Path traversal in filed-server (npm)

| | |
|---|---|
| **Package** | [filed-server](https://www.npmjs.com/package/filed-server) (npm) |
| **Affected versions** | <= 1.3.7 (all published versions) |
| **Fixed version** | none at time of disclosure |
| **Weakness** | CWE-22: Improper Limitation of a Pathname to a Restricted Directory |
| **Severity** | High, CVSS 3.1 7.5 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) |
| **CVE** | requested from the MITRE CVE Program |
| **Reporter** | SECINTS (office@secints.com) |

## Description

The request handler maps the request path to the filesystem with
`path.join(basePath, decodeURIComponent(req.path))` (`lib/middleware.js`) and serves the result
without checking that it stays inside `basePath`. Because the path is percent-decoded first, both
literal and encoded `..` segments resolve to files outside the served directory.

## Impact

Any client that can reach the server can read or download files outside the served directory that
are readable by the server process, without authentication. The CLI listens on all interfaces by
default.

## Remediation

No fixed version is available. Do not expose filed-server to untrusted networks. A fix needs to
resolve the target path and reject it unless it equals the root or starts with `root + path.sep`.

## Timeline

- 2026-06-27: Discovered and verified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notified by email, with a disclosure date of 2026-11-30
- 2026-11-30: Disclosure deadline passed without response or fix
- 2026-12-06: Public disclosure

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Discovered and reported by SECINTS.
