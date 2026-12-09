# SECINTS-2026-006: Prototype pollution in smart-merge (npm)

> **Prior report (correction 2026-12-09):** This issue is not a new finding. It was first reported
> publicly via huntr.dev in May 2021
> ([Mohamed-amin/smart-merge#6](https://github.com/Mohamed-amin/smart-merge/issues/6)), again in
> 2022 ([#7](https://github.com/Mohamed-amin/smart-merge/issues/7)), and by other researchers in
> October and November 2026 (#9, #10, #11). It was never fixed. SECINTS found the issue again
> independently and confirmed that the latest version 0.1.7 is still affected. An earlier version of
> this page did not mention these reports.

| | |
|---|---|
| **Package** | [smart-merge](https://www.npmjs.com/package/smart-merge) (npm) |
| **Affected versions** | <= 0.1.7 (all published versions) |
| **Fixed version** | none (last release 2016) |
| **Weakness** | CWE-1321: Improperly Controlled Modification of Object Prototype Attributes |
| **Severity** | High, CVSS 3.1 7.3 (`AV:N/AC:L/PR:N/UI:N/S:U/C:L/I:L/A:L`) |
| **CVE** | none assigned; requested from the MITRE CVE Program with credit to the original report |
| **Original report** | via huntr.dev, May 2021 (smart-merge#6) |
| **Confirmed still affected** | SECINTS (office@secints.com), 2026 |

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

- 2021-05-17: First reported publicly via huntr.dev (smart-merge#6); reported again 2022 (#7)
- 2026-06-27: Found again independently by SECINTS, confirmed in version 0.1.7
- 2026-10/11: Reported again by other researchers (#9, #10, #11)
- 2026-08-09: CVE requested from the MITRE CVE Program
- 2026-11-08: Maintainer notified by email, with a disclosure date of 2026-11-30
- 2026-11-30: Disclosure deadline passed without response or fix
- 2026-12-06: Advisory published
- 2026-12-09: Earlier reports identified; credit corrected

A proof of concept is available to CVE Numbering Authorities and to the maintainer on request.

## Credit

Originally reported via huntr.dev (2021). Independently found again and confirmed in the latest
version by SECINTS (2026).
