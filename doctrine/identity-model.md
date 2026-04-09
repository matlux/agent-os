# Identity Model

## Purpose
An agent identity should be durable, explicit, and separable from the runtime used to host it.

## Required concepts
- `agent_id`: stable logical identifier
- `principal`: who the agent ultimately serves
- `role`: the dominant operating role of the agent
- `agent_type`: runtime family used to execute the agent
- `host`: the machine/node where the instance runs
- `workspace_root`: the bot-visible working tree
- `knowledge_scope`: the durable knowledge boundary the agent may read/write
- `capability_scope`: which capability classes are expected or forbidden

## Design rule
Identity is not the same as runtime state.
A runtime may host an identity, but it should not define that identity semantically.

## Current intent
In v1, one Linux user maps to one primary agent instance.
That is an implementation choice, not the identity definition itself.
