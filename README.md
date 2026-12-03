# EdgeProof

An independent student engineering lab exploring pre-deployment validation of embedded Linux applications. Not affiliated with or endorsed by Axis Communications.

## Status
Milestone 0 — learning and design. No device tests or working validator claimed yet.

## Goal
Learn to build an official ACAP example, understand its manifest and package, then implement a small read-only validator with reproducible tests.

## Principles
- Evidence before claims; document sources and actual results.
- Simplicity before complexity; no cloud or database in the MVP.
- Understand every change, including AI-assisted code.
- Treat unknown compatibility as UNKNOWN, never PASS.
- Never execute untrusted packages or expose credentials.

## Milestones
1. M0: verify Git, WSL2 and Docker on Windows; build official Hello World example and record the SDK version, command and output.
2. M1: implement a Python CLI that validates JSON manifest syntax and selected documented fields using synthetic fixtures.
3. M2: inspect package contents safely; detect missing declared files and unsafe paths, with bounded resource use.
4. M3: add source-backed compatibility rules and regression tests; distinguish FAIL from UNKNOWN.
5. M4: document limitations and reproduce results in CI. Device validation is optional and requires authorized access.

## First experiment
Run `git --version`, `wsl --status`, `docker --version` and `docker info`. Record results locally, redacting sensitive details. Follow the [official first application guide](https://developer.axis.com/acap/get-started/create-your-first-acap-application/) and [SDK examples](https://github.com/AxisCommunications/acap-native-sdk-examples). Pin the example revision and SDK image; verify the target OS/architecture before building. Do not copy upstream code without respecting its license.

## Acceptance gate
M0 is complete only after an actual build is reproduced and documented. No camera access or commercial readiness is assumed.

## Research leads
- https://developer.axis.com/acap/
- https://github.com/AxisCommunications/acap-native-sdk-examples/issues/497 (reported behavior; reproduction pending)

See `docs/engineering-plan.md` for detailed acceptance criteria and risks.
