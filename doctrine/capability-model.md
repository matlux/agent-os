# Capability Model

## Purpose
Capabilities describe what an agent can actually do in its current environment.

## Required ideas
A capability contract should declare:
- whether a capability is available
- the preferred interface
- relevant fallbacks
- operational constraints
- recovery steps
- what assumptions are invalid

## Example capability classes
- browser
- transcription
- gmail
- contacts
- github
- runtime-auth
- local-shell
- ssh
- rdp

## Design rule
Capabilities must describe machine reality, not bundled runtime assumptions.
If a runtime skill conflicts with a declared local capability contract, the local capability contract should win.

## Rendering model
`agent-os` defines capability semantics.
Runtime-specific ops tooling should later probe, validate, and render those semantics into runtime-facing bootstrap and prompts.
