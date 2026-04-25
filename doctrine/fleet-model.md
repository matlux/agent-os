# Fleet Model

## Purpose
A fleet is the collective of deployed agent instances across hosts.

## Core terms
- `fleet`: the collective operating system of agents
- `host`: a machine or node in the fleet
- `agent_instance`: one deployed agent runtime on a host
- `agent_type`: the runtime family used by an agent instance
- `role`: a reusable operating archetype independent of principal-specific naming

## Boundaries
Fleet doctrine should be generic across:
- principals
- hosts
- runtimes

Fleet doctrine should not depend on:
- principal-specific knowledge or CRM
- one specific runtime home directory
- one machine's current topology

## Rendering model
This repo defines the semantic layer.
Runtime-specific tooling should render these semantics into concrete runtime state.

Current intended render path:
- `agent-os` defines meaning
- runtime-specific ops tooling materializes that meaning
- per-instance runtime homes store local resolved state
- private fleet repos bind roles to named instances and principals
