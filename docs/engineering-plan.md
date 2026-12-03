# Engineering plan

## Scope and gates
- M0: Record Windows/WSL/Docker versions, pin upstream example and SDK, reproduce a build and record evidence.
- M1: Implement a read-only Python CLI and validate JSON syntax and documented manifest fields. Test valid, malformed and unsupported inputs.
- M2: Inspect package inventories without executing contents. Reject unsafe paths, impose size/member limits, and test malformed archives.
- M3: Add versioned compatibility rules backed by official documentation. Missing evidence returns UNKNOWN. Test boundary versions and unsupported targets.
- M4: Release a reproducible local MVP with automated tests, documented limitations and stable JSON output.

## Optional specialist extension
Binary/ABI analysis is not an MVP dependency. A Linux specialist may review ELF headers, target architecture, dynamic dependencies, symbol versions and cross-compilation assumptions. Do not equate ELF inspection with proof of runtime compatibility.

### Handoff checklist
Provide a reproducible build, pinned tool versions, synthetic ELF fixtures, known target profiles, sample reports, failing tests, and explicit questions. Request review of tool selection, ABI assumptions and false-negative risks. No participant commitment is assumed.

## Risk controls
Use bounded read-only parsers, never execute untrusted binaries, redact secrets, respect upstream licenses, and label unverified rules UNKNOWN. Device tests require permission and compatible hardware. Do not claim industrial certification or affiliation.

## Definition of done
Each milestone requires reproducible commands, passing relevant tests, documented sources and limitations. No invented measurements or device results. The core release must remain usable without optional specialist work or hardware access.
