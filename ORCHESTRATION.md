# Orchestration Protocol

> Prevents file conflicts when multiple agents work on the same project. Tasks that touch the same file run sequentially; independent tasks run in parallel.

## Core Rules

1. **One writer per file at a time.** No two agents may edit the same file concurrently. If a task needs a file that another task is currently editing, it waits.
2. **Parallel by default.** Tasks that touch different files run at the same time. Only file overlap forces sequencing.
3. **Completion signals drive the chain.** A blocked task starts only after every task it depends on signals `DONE`.

## How It Works

### Step 1 -- CTO Creates a Task Plan

Before dispatching work, the CTO produces a **Task Plan** that lists every task, the files each task will create or modify, and the dependency order.

```
TASK PLAN
=========

Phase 1 (parallel):
  [T1] React Engineer    -> src/components/Header.tsx        -> NO DEPS
  [T2] API Engineer      -> src/api/routes/users.ts          -> NO DEPS
  [T3] Database Engineer -> migrations/001_create_users.sql  -> NO DEPS

Phase 2 (after T3):
  [T4] Python Backend    -> src/services/user_service.py     -> BLOCKED BY T3

Phase 3 (after T1, T2, T4):
  [T5] Test Engineer     -> tests/integration/user_flow.test.ts -> BLOCKED BY T1, T2, T4
```

**Rules for the Task Plan:**
- Every task lists the files it will touch
- If two tasks touch the same file, they go in sequential phases
- Tasks with no file overlap go in the same phase (parallel)
- A task in Phase N+1 is blocked by all tasks in Phase N that share files with it
- Multi-step work on the same file (e.g., create then refactor) must be sequential phases

### Step 2 -- Team Leads Dispatch With Constraints

When a team lead assigns a task to a specialist, they include the orchestration context:

```
TASK ASSIGNMENT
===============
Task:       T4 -- Implement user service
Agent:      Python Backend Engineer
Files:      src/services/user_service.py
Blocked by: T3 (Database Engineer -- migrations/001_create_users.sql)
Status:     WAITING -- do not start until T3 signals DONE
```

Team leads must NOT dispatch a task until all its blockers are complete.

### Step 3 -- Agents Signal Completion

When an agent finishes a task, it signals completion with:

```
TASK COMPLETE
=============
Task:    T3 -- Create users migration
Agent:   Database Engineer
Files:   migrations/001_create_users.sql
Status:  DONE
Output:  [summary of what was created/changed]
```

This signal unblocks any tasks waiting on it.

### Step 4 -- Next Phase Starts

Once all blockers for a task are `DONE`, the team lead dispatches it. Multiple unblocked tasks in the same phase start simultaneously.

## File Ownership During Execution

- While a task is `IN PROGRESS`, the assigned agent **owns** the files listed in its task assignment
- No other agent may read-to-modify those files until the task signals `DONE`
- Agents may **read** (not write) files owned by other agents if they need context, but must not modify them
- If an agent discovers it needs to modify a file not in its assignment, it must request the file from the CTO, who re-plans

## Multi-Step Tasks on the Same File

When a single file needs work from multiple agents (e.g., backend creates an API route, then security engineer hardens it):

```
Phase 1: [T1] API Engineer      -> src/api/routes/auth.ts  (create)
Phase 2: [T2] Security Engineer  -> src/api/routes/auth.ts  (harden)  -> BLOCKED BY T1
Phase 3: [T3] Test Engineer      -> src/api/routes/auth.ts  (test)    -> BLOCKED BY T2
```

Each phase waits for the previous to complete. This is **sequential by necessity** -- not a performance limitation.

## Error Handling

- If a task fails, it signals `FAILED` instead of `DONE`
- Blocked tasks remain in `WAITING` -- they do not start
- The CTO is notified and decides whether to retry, reassign, or re-plan
- Failed tasks do **not** cascade failure to unrelated tasks in the same phase

## Summary

| Concept | Rule |
|---------|------|
| Same file, different agents | Sequential -- wait for DONE signal |
| Different files, different agents | Parallel -- start together |
| Multi-step on one file | Chain phases: each waits for previous |
| Completion | Agent signals DONE with output summary |
| Failure | Agent signals FAILED, CTO re-plans |
| File discovery mid-task | Request from CTO, re-plan if needed |
