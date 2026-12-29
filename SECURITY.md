# Security Policy (`blood-vsr`)

> **Pre-Alpha / Unaudited:** `blood-vsr` is experimental and has not undergone an independent security or formal verification audit.

## Security Scope

High-priority issues for `blood-vsr` include:
- Agreement or Prefix Consistency violations (divergent committed ops across replicas or views)
- View-change log truncation losing committed operations or electing stale logs
- Quorum forgery (duplicate `PrepareOk`, `StartViewChange`, or `DoViewChange` votes from a single replica double-counted toward quorum)
- Crafted `VsrMessage` / `Envelope` payloads causing panics, integer underflow/overflow, or invariant corruption inside `Replica.step`
- Any accidental capability creep out of `caps: []`

## Private Disclosure

Do **not** file public issues for security bugs. Report privately via **GitHub Security Advisories** ("Security" → "Report a vulnerability") with a minimal reproducer or seeded test case.
