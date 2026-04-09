# agent-os

Generic agent framework semantics for the estate.

This repo is the canonical home for:
- fleet-level doctrine
- agent identity model
- capability model
- runtime-agnostic role and profile manifests

This repo is not the home for:
- principal-specific knowledge or CRM
- live per-instance runtime state
- operational tooling and renderers

Current scope:
- define the generic framework boundary
- hold the first generic role/profile manifests
- stay intentionally small until the adapter boundary is wired from runtime-specific ops tooling

Design rule:
- public-safe framework semantics belong here
- private principal overlays and live inventory belong elsewhere
