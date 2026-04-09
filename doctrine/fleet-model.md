# Fleet Model

## Purpose
A fleet is the collective of deployed agent instances across hosts.

## Core terms
- `fleet`: the collective operating system of agents
- `host`: a machine or node in the fleet
- `agent_instance`: one deployed agent runtime on a host
- `agent_type`: the runtime family used by an agent instance
- `profile`: a reusable intent/configuration shape for an agent instance

## Boundaries
Fleet doctrine should be generic across:
- principals
- hosts
- runtimes

Fleet doctrine should not depend on:
- Mathieu-specific knowledge
- one specific OpenClaw home directory
- one machine's current topology

## Rendering model
This repo defines the semantic layer.
Runtime-specific tooling should render these semantics into concrete runtime state.

Current intended render path:
- `agent-os` defines meaning
- `openclaw-ops-kit` materializes meaning for a specific runtime
- `openclaw-home` stores live instance-local resolved state
