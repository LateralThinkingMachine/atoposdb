# AtoposDB

**When evidence changes, see which decisions need review.**

AtoposDB · Native temporal graph database and workspace · In development

> [!NOTE]
> **Under construction.** The AtoposDB implementation is currently developed in a private repository. This public repository contains documentation and discussion.

AtoposDB is being developed as a native temporal graph database for people and AI agents to continue work across sessions, channels, and providers. Its purpose is to preserve connected knowledge, decisions, and evidence so earlier work can be inspected, corrected, compared, and reused.

No public engine package, runnable database release, or hosted workspace is provided here.

[Design walkthrough](https://lateralthinkingmachines.ai/#correction-example) · [Technical overview](https://lateralthinkingmachines.ai/overview/) · [AI Memory research](https://lateralthinkingmachines.ai/research/ai-memory/) · [Development directions](ROADMAP.md) · [Questions](https://github.com/LateralThinkingMachine/atoposdb/issues)

## Start with a correction

Imagine a planning agent recommends a Friday launch using a Thursday delivery estimate. The estimate is later corrected to Monday. The intended AtoposDB workflow preserves the original message and reply, records the correction, identifies the linked recommendation for review, and supplies the relevant permitted history when a supported agent continues the task.

This is a design example, not a running database demonstration. A historical database view, a retained delivery receipt, and evidence that an agent applied a correction correctly are separate observations. The [technical example](https://lateralthinkingmachines.ai/overview/#technical-example) explains those boundaries with illustrative records and expected results.

Teams can assemble these workflows with versioned storage, retrieval, messaging, and application logic. AtoposDB aims to maintain the connections among evidence versions, decisions, dependencies, and agent context within one coherent database and workspace. Comparative effort, cost, and outcome improvements still require measurement.

## AI Memory research

The [AI Memory research companion](https://lateralthinkingmachines.ai/research/ai-memory/) compares 31 selected graph and agent-memory offerings by supplied workflow and documented temporal representation and retrieval. It includes exact offering boundaries, primary sources, qualitative placement rationales, downloads, and a dated correction log.

Published by Lateral Thinking Machines, the team building AtoposDB. AtoposDB is in development and is not assigned a competitive position. The research is documentation/source review, not an executed product benchmark.

To challenge a placement, use the [AI Memory correction form](https://github.com/LateralThinkingMachine/atoposdb/issues/new?template=ai-memory-correction.yml). Include the evaluated offering and version, the exact interface, the disputed claim, and primary evidence or a reproducible example. Layout changes do not change research positions; substantiated evidence revisions can.

## What AtoposDB is for

An agent workflow can record decisions, supplied evidence, accepted corrections, and observed outcomes. AtoposDB's development direction is to keep those records connected to their history and available for later permitted work. Recorded delivery does not establish the model's internal reliance or correct application.

The database foundation is intended to support an independently usable engine, integrated components, and a complete collaborative workspace. These are development directions, not released offerings in this repository.

## Six concepts

### Continuity

People and agents should be able to build knowledge and carry it across sessions, channels, and providers. Preserve the context behind earlier work so a new session can continue from recorded experience.

[Explore continuity](https://lateralthinkingmachines.ai/overview/#continuity-title)

### Shared memory

Give authorized agents access to a shared, versioned record of project evidence while keeping individual and project memory distinct. Shared access does not guarantee identical answers or correct application; supported integrations must expose their delivery and capture boundaries.

[Explore shared memory](https://lateralthinkingmachines.ai/overview/#collaboration-title)

### Reconstruction

Trace the recorded knowledge, decisions, and evidence behind earlier work. Reconstruct what the system had recorded at the time, then examine later corrections. Historical database state does not establish what a person or agent knew or received. Reconstruction depends on retained records, supported semantics, and current access rights.

[Explore reconstruction](https://lateralthinkingmachines.ai/overview/#reconstruction-title)

### Situational awareness

Connect agents to project context, past decisions, and evidence that help them understand what has changed and decide what to do next. Historical context gives current work a basis for comparison.

[Explore situational awareness](https://lateralthinkingmachines.ai/overview/#awareness-title)

### Graph representations

We're building AtoposDB to support graph embeddings and representation learning over connected knowledge and its history. Compare patterns in relationships and events to find relevant past experience, then inspect the underlying context and evidence to decide what applies.

Build representations of graphs, subgraphs, and histories to explore structural similarity, retrieve related cases, and develop models that learn from connected information.

[Explore graph representations](https://lateralthinkingmachines.ai/overview/#shape-title)

### What if?

We're building AtoposDB as a foundation for AI thought experiments, scenario planning, and predictive modeling. Connect alternative scenarios to their assumptions, historical context, evidence, and model-generated outcomes. Compare possibilities while keeping simulated outcomes distinct from observed results, then revisit predictions as new evidence arrives.

Preserve scenario inputs, model versions, and results so experiments can be inspected, compared, and evaluated against real outcomes.

[Explore scenarios](https://lateralthinkingmachines.ai/overview/#scenarios-title)

## Development status

This repository currently contains a technical introduction, [development directions](ROADMAP.md), and [contribution guidance](CONTRIBUTING.md). The concepts above describe the intended product. Availability of an engine, integrations, examples, or workspace will be documented with the corresponding public release or working resource.

There is no installation command or runnable cookbook in this repository yet. Follow the [roadmap](ROADMAP.md) and use [GitHub Issues](https://github.com/LateralThinkingMachine/atoposdb/issues) for questions about the public direction.

## AtoposDB, Enny, and Lateral Thinking Machines

- **AtoposDB:** the database foundation for AI memory engineering.
- **Enny:** our mascot and planned memory companion for everyday interactions.
- **Lateral Thinking Machines:** the organization developing AtoposDB and Enny.

## Participate

Share a concrete continuity, evidence, or collaboration problem in [GitHub Issues](https://github.com/LateralThinkingMachine/atoposdb/issues). Documentation corrections are welcome through pull requests. See [CONTRIBUTING.md](CONTRIBUTING.md) for the scope of contributions to this repository.
