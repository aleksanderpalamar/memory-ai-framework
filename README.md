# Memory AI Framework

Shared memory for continuing the same task when switching between AI agents such as Claude Code and Codex.

[Leia em português](README.pt-BR.md)

![Proposed architecture: Claude Code, Codex, and other agents use MCP, an API, or adapters to reach a six-module memory framework backed by shared persistent memory.](docs/architecture.svg)

> **Status:** Planning. No prototype, installation instructions, or release yet.

## Why this exists

When I switch agents mid-task, I have to explain what changed, which decisions I made, and where I stopped. I currently ask agents to keep everything in one `Note.md` file. It works at first, but every session makes the file longer, each new agent has to reread it, and deleting it wipes out the timeline.

The framework would keep memory with the project. The next agent would get the context it needs to resume while the full history stays available separately.

## From `Note.md` to shared memory

The framework column describes the intended design, not features that are already implemented.

| Feature | `Note.md` | Framework |
| --- | --- | --- |
| Activity logging | Manual | Automated |
| Context retrieval | Read the entire file | Selective and context-aware |
| History | One file | Independent events |
| Growth | Text accumulates | Memory consolidation |
| Data loss | Single point of failure | Backups and recovery |
| Token usage | Grows as the file grows | Controlled |
| Multiple agents | Limited support | Native support |
| Traceability | Manual | Automatic |
| Task continuity | Depends on instructions | Built into the framework |

## Proposed architecture

- **AI agents:** Claude Code, Codex, and other agents save and retrieve task context.
- **Universal communication interface:** MCP, an API, and agent-specific adapters connect agents to the same memory layer.
- **Memory framework:** The Memory Engine coordinates memory operations. The Session Manager tracks sessions, the Context Manager scopes what belongs in the current task, and the Retrieval Engine finds relevant records. Memory Consolidation keeps summaries useful as history grows, while Integrity Control tracks provenance and checks that records stay consistent.
- **Shared persistent memory:** Events, decisions, tasks, knowledge, and checkpoints survive across sessions. Updating the current summary does not erase earlier records.

## First experiment

Start a task in Claude Code, save a local checkpoint, and open Codex in the same checkout. Give Codex only this instruction:

> Continue where we left off.

The test passes if Codex identifies the task, relevant files, test status, and next action without a manual recap or rereading the entire `Note.md`. Then repeat the handoff in the opposite direction and verify that a different branch does not pick up the wrong checkpoint.

Start with explicit checkpoint writes, automatic restore at session start, and local storage scoped to the repository, branch, and task. Keep raw transcripts and credentials out of the store. Cross-device sync, semantic search, and additional agent integrations are outside this first experiment.

