# Autonomous Revenue Orchestration

This directory is the machine-readable control plane for the revenue sprint.

## Temporary bootstrap host

This branch is in a PUBLIC repository only because it is the currently shared GitHub surface visible to ChatGPT. Until migrated to a private shared repository:

- NEVER store secrets, API keys, tokens, credentials, customer PII, prospect email addresses, payment metadata, private business data, or unpublished customer deliverables here.
- Agent task packets must use synthetic fixtures or abstract identifiers only.
- Live prospect/order/customer state remains outside this public bootstrap surface.
- The control-plane design is intentionally portable so the entire `orchestration/` directory can be moved to a private repository without semantic changes.

## Roles

- ChatGPT: authoritative planner, independent reviewer, auditor, and task dispatcher.
- Codex: implementation agent for assigned Codex-owned surfaces.
- Claude Code: implementation agent for assigned Claude-owned surfaces and adversarial review when specified.
- Local dispatcher: executes queued tasks unattended on the user's Mac after it is built and installed.

## Directories

- `state.json`: authoritative machine-readable orchestration state.
- `task-ledger.json`: task status and dependency ledger.
- `schemas/`: task and handoff contracts.
- `inbox/codex/`: Codex assignments.
- `inbox/claude/`: Claude Code assignments.
- `outbox/codex/`: Codex completion packets.
- `outbox/claude/`: Claude Code completion packets.
- `audits/`: ChatGPT review verdicts.
- `locks/`: dispatcher ownership/lease records once local runtime exists.

## State transition rule

An agent may report completion, but it may not self-certify acceptance.

`QUEUED -> CLAIMED -> RUNNING -> PENDING_AUDIT -> PASS | PASS_WITH_FOLLOWUPS | FAIL`

A failed task returns to a repair assignment. Dependent work may not advance past a failed audit.

## Handoff rule

Every agent completion packet must identify:

- task id
- agent
- status
- branch
- commit SHA
- files changed
- tests/checks run
- exact results
- interfaces changed
- assumptions
- blockers
- security/privacy notes
- runtime
- `NEXT_AGENT_CAN_SAFELY_DO`

ChatGPT audits the actual diff/commit/tests rather than relying on the summary.

## Merge rule

No implementation code is auto-merged merely because an agent reports success or tests are green. Merges require the configured audit policy and explicit authorization level.

## Current launch gate

The first objective is to build and acceptance-test the local dispatcher so Claude Code and Codex can consume inbox tasks, work in isolated worktrees, push completion packets, and survive retries/restarts without duplicate execution.