# SECINTS-2026-003: Path traversal in httpserver (PyPI)

| | |
|---|---|
| **Package** | [httpserver](https://pypi.org/project/httpserver/) (PyPI) |
| **Affected versions** | <= 1.1.0 (all published versions) |
| **Fixed version** | none at time of disclosure |
| **Weakness** | CWE-22: Improper Limitation of a Pathname to a Restricted Directory |
| **Severity** | High, CVSS 3.1 7.5 (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) |
| **CVE** | requested from the MITRE CVE Program |
| **Reporter** | SECINTS (office@secints.com) |

## Description

The static file handler maps the request path to the filesystem by URL-decoding it and joining it
to the served directory (`os.path.join(self.folder, unquote(location))` in
`httpserver/httpserver.py`). The resulting path is neither normalised nor checked to remain inside
the served directory, so requests containing `..` path segments resolve to files outside of it.

## Impact

Any client that can reach the server can read files outside the served directory that are
readable by the server process, without authentication.

## Remediation

No fixed version is available. Do not expose the server to untrusted networks. A fix needs to
resolve the target with `os.path.realpath` and reject any path for which
`os.path.commonpath([root, target]) != root`.

Note: the package uses `asyncio.get_event_loop()` at startup and therefore only runs on Python
3.11 and earlier. The traversal flaw itself does not depend on the Python version.

## Timeline

- 2026-06-27: Discovered and verified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notified by email, with a disclosure date of 2026-11-30
- 2026-11-30: Disclosure deadline passed without response or fix
- 2026-12-06: Public disclosure

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Discovered and reported by SECINTS.
