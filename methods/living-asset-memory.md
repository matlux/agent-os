# Living Asset Memory

## Metadata

- Name: Living Asset Memory
- Handle: LAM
- Kind: reusable agent operating method
- Canonical home: `agent-os`
- Blueprint template: `templates/methods/living-asset-blueprint.md`

## Definition

Living Asset Memory, handle `LAM`, is the operating mode for AI-shaped
assets that need continuity beyond a single chat session.

When an agent is building or changing an asset, it also maintains a durable
markdown blueprint that records the asset's purpose, current state, design
decisions, procedures, gotchas, dependencies, and maintenance path.

The goal is that future agents can resume, reproduce, operate, or improve the
asset without relying on lost conversational context.

## Why It Exists

Most AI work does not produce a one-off artifact. It produces something that
later needs to be maintained: a report, workflow, software component, CRM
process, prompt pattern, deployment procedure, operational playbook, or
infrastructure slice.

Without LAM, the intelligence behind the asset remains trapped in chat history.

With LAM, the asset gains durable memory.

## Invocation

Explicit asset:

```text
Use LAM for this asset: <asset identity>.
```

Discovery mode:

```text
Start LAM discovery for this thread: infer the asset identity, propose candidate names/scopes/blueprint locations, and wait for confirmation before persisting.
```

Thread-local shorthand:

```text
Use LAM for the asset we are working on in this thread.
```

## Required Parameters

LAM needs these parameters before durable persistence begins:

- `asset_identity`: the named thing, process, system, document, report, tool,
  or workflow being worked on
- `blueprint_location`: the existing or proposed markdown file or folder where
  durable asset memory lives
- `scope`: what the asset includes and excludes
- `checkpoint_policy`: when the blueprint should be updated
- `automation_bias`: whether to prefer scripts, templates, tests, or
  deterministic procedures over prose where practical

If the asset identity or blueprint location is unclear, ask before creating
new durable files.

## Discovery Procedure

When LAM starts without a confirmed asset identity:

1. Inspect the conversation, plan, current working directory, existing docs,
   and touched files.
2. Propose two to four candidate asset names or handles.
3. For each candidate, state:
   - included scope
   - excluded scope
   - likely blueprint location
   - why the name fits
4. Wait for confirmation or revision before creating or updating durable
   files.

## Operating Rule

When LAM is active, the agent treats the asset and its blueprint as paired
outputs.

The asset is the thing being produced.

The Living Asset Blueprint is the durable memory that explains how to continue,
reproduce, maintain, and improve it.

## Blueprint Contents

Use the template in `templates/methods/living-asset-blueprint.md` unless an
asset already has a better local structure.

A useful blueprint normally records:

- purpose
- current state
- scope boundaries
- operating model
- architecture or process map
- important decisions and rationale
- dependencies and environment assumptions
- gotchas, failure modes, and constraints
- reproduction or continuation steps
- maintenance rhythm
- open questions
- changelog or checkpoint log

## Checkpoint Triggers

Update the blueprint after meaningful:

- implementation steps
- design decisions
- scope changes
- discoveries or constraints
- failures and recoveries
- handoffs
- release, deployment, publication, or delivery events
- conversion of manual steps into scripts, templates, tests, or runbooks

Do not record every conversational detail. Capture information that would help
a future agent or human resume, reproduce, audit, operate, or improve the
asset.

## Persistence Rule

Prefer updating an existing canonical blueprint over creating a new file.

If the correct durable home is unclear, ask before creating persistent files.

Do not store universal LAM doctrine inside a principal-specific knowledge repo
as the only copy. Principal-specific repos may adopt LAM and point back to this
canonical method.

## Automation Bias

When the work can be turned into a script, test, template, build step, query,
CI job, or deterministic procedure, prefer that over relying only on prose.

When full automation is premature, document the manual or agentic procedure
clearly enough that it can later be converted into software.

## Runtime Adapter Boundary

LAM is an agent operating method, not a feature of any one runtime.

Runtime-specific skills, prompts, or bootstrap files may invoke LAM, but they
must remain thin adapters that point to this method. They must not become the
only canonical copy or redefine the asset-memory contract independently.
