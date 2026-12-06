# SECINTS-2026-006: Prototype pollution in smart-merge (npm)

| | |
|---|---|
| **Package** | [smart-merge](https://www.npmjs.com/package/smart-merge) (npm) |
| **Affected versions** | <= 0.1.7 (all published versions) |
| **Fixed version** | none (last release 2016) |
| **Weakness** | CWE-1321: Improperly Controlled Modification of Object Prototype Attributes |
| **Severity** | High, CVSS 3.1 7.3 (`AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L`) |
| **CVE** | requested from the MITRE CVE Program |
| **Reporter** | SECINTS (office@secints.com) |

## Description

The recursive merge function (`quickMerge` in `index.js`) iterates over source keys with `for..in`
and assigns them to the target without excluding `__proto__`, `constructor` or `prototype`. When
an application merges parsed JSON from an untrusted source, a `__proto__` key writes properties
onto `Object.prototype`, which then appear on every object in the process.

## Impact

Depending on how the application uses object properties, this can lead to authorization bypass,
denial of service, or further impact where a downstream code path reads inherited properties.

## Remediation

No fixed version is available. Do not merge untrusted input with smart-merge. Use a maintained
merge utility that rejects prototype keys, or skip `__proto__`, `constructor` and `prototype` and
copy own properties only.

## Timeline

- 2026-06-27: Discovered and verified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notified by email, with a disclosure date of 2026-11-30
- 2026-11-30: Disclosure deadline passed without response or fix
- 2026-12-06: Public disclosure

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Discovered and reported by SECINTS.
