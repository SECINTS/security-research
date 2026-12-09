# SECINTS-2026-001: Usage note for @shelf/aws-lambda-libreoffice (npm): arguments are passed to a shell

> **Status (2026-12-09): no vulnerability, no CVE.** The MITRE CVE Program declined to assign a CVE.
> Its position: `convertTo` is not documented as accepting untrusted input, so sanitising the
> arguments is the caller's responsibility. The use of a shell had already been discussed in
> [issue #114](https://github.com/shelfio/aws-lambda-libreoffice/issues/114), where the author
> recommended sanitising file names on the caller side. An earlier version of this page described the
> behaviour as a critical vulnerability; that classification was wrong and has been withdrawn.
> This page is kept as a note for developers who use the package.

| | |
|---|---|
| **Package** | [@shelf/aws-lambda-libreoffice](https://www.npmjs.com/package/@shelf/aws-lambda-libreoffice) (npm) |
| **Versions** | all versions up to and including 8.0.5 |
| **Classification** | usage note; relevant to CWE-78 only in applications that pass untrusted data |
| **Severity** | not rated (depends entirely on the calling application) |
| **CVE** | declined by MITRE (request 2085959) |
| **Author** | SECINTS (office@secints.com) |

## What developers should know

`convertTo(filename, format)` builds a command line for LibreOffice and runs it through
`child_process.exec`, i.e. through a shell. Neither argument is escaped by the package. If an
application passes values that an outside party can influence, for example the original name of an
uploaded file or an output format taken from a request, shell metacharacters in those values are
executed by the shell.

## Recommendations for applications

- Allowlist the output format (for example `/^[a-z0-9]+$/`).
- Generate the file name yourself instead of keeping an uploaded name, or sanitise it, for example
  with [filenamify](https://github.com/sindresorhus/filenamify) as suggested by the author in issue #114.
- Never pass values from an event payload or request directly to `convertTo`.

## Suggestion to the maintainers

Calling LibreOffice through `execFile` or `spawn` with an argument array instead of a shell string,
and deleting the temporary file with `fs.unlink`, would remove this hazard for all callers.

## Timeline

- 2026-06-27: Behaviour identified by SECINTS
- 2026-08-09: CVE requested from the MITRE CVE Program (request 2085959)
- 2026-11-08: Vendor informed by email
- 2026-12-08: Published as a vulnerability advisory
- 2026-12-09: CVE declined by MITRE (caller responsibility, see issue #114); page reclassified as a
  usage note
