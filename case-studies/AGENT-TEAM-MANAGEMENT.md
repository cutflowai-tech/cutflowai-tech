# Agent Team Management — Coordinated AI Implementation

## The problem

Parallel AI coding agents can create conflicts, overwrite user work, use unreviewed dependencies, or produce individually correct changes that fail when combined.

## What I built

I developed reusable agent skills that coordinate Claude Code and Codex workers. The system creates isolated workspaces, assigns exact file ownership, tracks sessions and failures, requires review approval, detects source changes after the baseline, keeps a merge journal, and runs combined validation before delivery.

The second generation adds provider selection, reviewed skill discovery, stronger recovery behavior, and clearer separation among worker completion, integration, packaging, and actual delivery.

## Tools and capabilities demonstrated

- Multi-agent task decomposition
- Git worktrees and isolated non-Git copies
- Baseline and ownership conflict detection
- Review and integration gates
- Session tracking, recovery, and managed cleanup
- Reproducible offline test fixtures

## Controls

Isolation reduces edit conflicts but is not treated as a security sandbox. Agents do not automatically deploy, install unreviewed code, or bypass the coordinator’s responsibility for acceptance.

## Status

The current generation is suitable for public portfolio review. The earlier generation remains private as superseded implementation history.

