# Local Audio Transcription Capability

## Purpose

Define the runtime-agnostic contract for private, machine-local transcription
of audio or video inputs.

## Capability Class

- Name: local audio transcription
- Stable interface: `transcribe-audio`
- Execution boundary: the current host
- Privacy boundary: source media remains local

## Required Contract

A conforming host capability declares:

- whether transcription is available
- the preferred local interface
- the selected backend and model
- language, output-directory, and output-format overrides
- supported single-file and batch behaviour
- completed-output skip and deliberate replacement semantics
- fallback and recovery behaviour
- installation, cache, and runtime-state locations

The interface must report the selected backend and model before processing.

## Selection Semantics

1. An explicitly declared machine-local interface wins.
2. An explicitly requested supported backend wins within that interface.
3. Otherwise, select the best compatible host-native backend.
4. Use a documented local fallback when the preferred backend cannot complete.
5. Fail clearly when no local backend applies.

Runtime adapters must not override stronger host capability truth.

## Input And Output Semantics

- Accept at least one local media file.
- Directory batches should be supported where the implementation declares it.
- Handle whitespace and multiple periods in filenames safely.
- Process batch files independently when a backend cannot guarantee unique
  per-input naming.
- Use deterministic collision-safe output names.
- Skip complete output sets by default or require deliberate replacement.
- Reject or repair partial output sets explicitly; never silently treat them as
  complete.
- Leave source media unchanged.

## Privacy And Persistence

- Do not upload source media to a transcription service.
- Package and model retrieval may use their declared registries.
- Do not commit source media, transcripts, model weights, caches, virtual
  environments, or generated binary artifacts.
- Named-host enablement belongs in a private fleet overlay.
- Executable implementations and installers belong in a runtime-neutral
  operational tooling repo.
- Runtime-specific skills or prompts are optional adapters only.

## Host Profiles

Implementations may support profiles such as:

- Apple Silicon acceleration
- Linux CPU/GPU local inference
- a generic local fallback

Profile names and backend choices are implementation details. They do not
change the stable `transcribe-audio` interface or the privacy contract.

## Recovery Contract

A conforming implementation should expose a non-mutating readiness check and
report:

- detected host platform and architecture
- selected backend
- whether backend dependencies are installed
- default model
- runtime and cache locations
- the local-only source-media boundary

Installation should be on demand, reusable, untracked, and isolated from the
system Python environment.

## Reference Implementation

The estate reference implementation and its Living Asset Blueprint live in:

```text
$ESTATE_ROOT/platform/agent-ops-kit
```
