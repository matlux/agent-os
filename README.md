# agent-os

Generic, public-safe agent framework semantics for the estate.

This repo is the canonical home for:
- fleet-level doctrine
- agent identity model
- capability model
- runtime-agnostic role archetypes
- adapter contracts

This repo is not the home for:
- principal-specific knowledge or CRM
- named fleet instances
- live per-instance runtime state
- operational tooling and renderers

Current scope:
- define the generic framework boundary
- hold the first generic role archetypes
- define generic capability and agent operating-method contracts
- stay intentionally small until runtime adapters consume it directly

Design rule:
- public-safe framework semantics belong here
- private fleet overlays and live inventory belong elsewhere

## Generic Contracts

- Capability model: `doctrine/capability-model.md`
- Local audio transcription: `capabilities/local-audio-transcription.md`
- Living Asset Memory: `methods/living-asset-memory.md`
- Living Asset Blueprint template: `templates/methods/living-asset-blueprint.md`

Executable reference implementations remain outside this semantic layer in a
runtime-neutral operational tooling repo.
