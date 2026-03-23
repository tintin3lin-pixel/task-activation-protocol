# Task Activation Protocol

## Purpose
Convert a requested task into an execution object that can be:
- tracked
- verified
- resumed
- reviewed
- extended into the next task

## Core requirements
Every task must satisfy four properties:
- **Traceable**
- **Verifiable**
- **Advanceable**
- **Valuable**

## Required fields when creating a task
1. `goal`
2. `value`
3. `deliverable`
4. `acceptance_criteria`
5. `verification`
6. `started_at`
7. `checkpoints`
8. `deadline`
9. `subtasks`
10. `next_task`

## Checkpoint mechanism
At every checkpoint, the agent must check:
- whether an expected artifact already exists
- whether part of the acceptance criteria is already satisfied
- whether the task is blocked
- whether the task must be shrunk into a smaller MVP first
- whether outside input is required

## Required after delivery
Every delivery must be followed by:
- completion status: `done` / `partial` / `blocked`
- verification result
- newly exposed problem(s)
- next task card or next-task trigger

## Forbidden states
- No `value` -> task cannot enter execution
- No `acceptance_criteria` -> task cannot be promised
- No `verification` -> task cannot be marked `done`
- No `checkpoint` -> task is structurally weak
- No `next_task` -> delivery is incomplete as a workflow unit

## Design principle
A task is not complete when something was produced.
A task is complete when:
1. an artifact exists,
2. it is verified,
3. the remaining gap is understood,
4. the next task is defined.
