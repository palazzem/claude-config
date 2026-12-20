---
name: deliver
description: Delivers an approved spec as pull requests ready for a human to review and merge, one concern per PR. Use when a spec exists and the user wants it built and published in one run instead of stepping through `/plan`, `/build`, `/code-simplify`, `/review`, and `/ship` by hand, or to resume a delivery that stopped. Not for writing the spec — run `/spec` first — and not for building one task at a time under the user's eye, which is `/build`.
---

# Deliver

## Overview

One workflow takes a spec to pull requests under watch, whatever the number of layers: a delivery is a stack of layers, one PR and one concern each, so the human who merges gets small PRs.

## When to Use

- A spec exists and the change should be built and published in one run.
- A delivery stopped: re-invoke to resume it (see Resuming).
- Not without a spec: stop and tell the user to run `/spec`. Not for a PR already published, which is `harness:shepherd`; not for one task at a time, which is `/build`.

## Definitions

| Term | Meaning |
|---|---|
| `<spec>` | The spec issue's number, given as the skill's argument. |
| `<name>`, `<run-dir>` | As the Run artifacts rule defines them; `<run-dir>` goes with the worktree when `harness:shepherd` removes it. |
| `<trunk>` | The repository's default branch. Ranges use `origin/<trunk>`; `gh` commands take `<trunk>`. |
| `<base>` | The branch a layer builds on: the layer below, or `origin/<trunk>` for the bottom layer. |

## Workflow

The session plans, builds, and fixes. The plan and the task list on disk, never the conversation, say where the run is: tick each task and checkpoint as it is done, so that the run survives a compacted context.

1. **Spec.** Stop without a spec issue, or when it is closed. Read it with `gh issue view <spec>`. Nothing is presented to the user before the hand-back, except the stops below and what the reviews report. With a worktree `.claude/worktrees/<name>`, the run is in flight (see Resuming); without one, open it as the Run artifacts rule says.
2. **Plan.** Read the code each requirement touches, then write the plan and the task list with `agent-skills:planning-and-task-breakdown`, cut as the Layers rule says. Verify four things before any layer opens: every requirement is met by a task; no task does work the spec does not ask for; every boundary between adjacent layers has a row in the Boundaries table; every row's fact holds — the kinds are as stated, and an `outcome`'s consumer exists in the spec or the code.
3. **Layers.** Bottom first, one at a time: a layer opens only when the checkpoint of the one below is ticked.
   1. **Open.** Open the layer's branch in the run's worktree as One Layer or Several says.
   2. **Build.** For each task in plan order, `agent-skills:incremental-implementation` and `agent-skills:test-driven-development`, with `agent-skills:source-driven-development` where a library is involved: failing test, minimum code, full test suite, build, commit, tick the task. One commit per task. When the next task opens a boundary the plan missed, end the layer there, as the Layers rule says.
   3. **Simplify.** Apply `agent-skills:code-simplification` to `git diff <base>...<branch>`, running the tests after each change, and commit the result apart from the tasks.
   4. **Write the PR body** to `<run-dir>/pr/<branch>.md`: the repository's pull request template, every section filled. Without a template: why the layer exists, what it changes, how it was verified, how to roll it back, and the documentation the build relied on.
   5. **Review.** Invoke `harness:review-layer`, then tick the checkpoint.
4. **Publish.** `<title>` comes from the plan, `<body>` is `<run-dir>/pr/<branch>.md`, ending with the issue references the Layers rule names. The commands are in One Layer or Several.
5. **Watch.** In the same turn, invoke `harness:shepherd`: one watch covers every layer published.
6. **Hand back.** Once the monitor is armed, report to the user: the PRs, each with its size; each success criterion of the spec as met or unmet, with its evidence; where a layer differs from the plan; and every review finding left, with the reason.

### Stops

Stop and put the question to the user, with what each way forward changes and a recommendation, whenever one of these appears in the plan, the build, or a review:

- The plan or the spec conflicts with what the code, the platform, or its documentation shows.
- The plan or the build adds a component — a layer, a tool, a module, a resource — the spec does not define. A layer cut at a boundary the plan missed is not one.
- The spec does not settle a question, a test cannot be made to pass, or a build breaks with no obvious fix.
- A step is high-risk or cannot be undone.

## One Layer or Several

A stack of one is a stack in concept, but `gh-stack` needs two layers. This table is the only place the run tells one layer from several.

| Step | One layer | Two or more |
|---|---|---|
| Open | `git switch -c <branch>`: the worktree's branch is the layer. | As the Layers rule says. When one layer becomes two, `gh stack init <branch>` first adopts the worktree's branch as the bottom layer. |
| Publish | `git push -u origin <branch>`, then `gh pr create --base <trunk> --title "<title>" --body-file <body>`. | In the order the stacked-PR rule gives, with each layer's `<title>` and `<body>`. |

A change that belongs to a lower layer is made there: `gh stack checkout <branch>`, commit, `gh stack rebase --upstack --no-trunk`, then the full test suite on that layer and on every layer above it. A conflict follows the `gh-stack:gh-stack` skill's conflict workflow.

## Resuming

| State | Then |
|---|---|
| No worktree `.claude/worktrees/<name>` | The run has not started: begin at Spec. |
| The worktree exists | It is in flight: find it with `git worktree list` and `EnterWorktree` with its path, never a second one. Continue, without asking again: with no plan in `<run-dir>`, from Plan; with a plan and the worktree's HEAD detached, verify the plan and go on from Layers; otherwise at the first layer whose checkpoint is unticked. |
| That layer has unticked tasks | Build them, and go on from there. |
| That layer has every task ticked | Go on from the first of Simplify, Write the PR body, and Review that is not finished. |
| Every checkpoint ticked | With no PR, Publish. With a PR on the branch, Watch. |

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "The layers are small; build them all, then review." | A fix in a lower layer rebases every layer built on it. A layer's checkpoint is ticked before the next opens. |
| "Only one task is left after the boundary; finish it here." | The layer ended at its boundary. The task left is a layer: open it. |
| "This layer will run long; cut it now so the PRs stay small — or the review calls it too large, but it is one concern." | Size is a fact, not a reason: a boundary needs a kind change or an outcome. The size goes in the hand-back, and an oversized PR is the user's exception to grant. |
| "The context is filling up; hand the rest to an agent." | The plan and the task list hold the state. A compacted session reads them and goes on. |
| "Publish drafts now and finish the fixes on the PR." | A PR handed to a human is ready for review. Fix, then publish. |

## Red Flags

- A second worktree for the run.
- The plan presented to the user for approval, or a wait for approval after the spec's confirmation.
- A layer, tool, module, or resource the spec does not define, planned or built without the user's answer.
- A conflict between the spec and what the code, the platform, or its documentation shows, settled by the session alone.
- A task committed and not ticked.
- `gh stack submit` for a layer of more than one commit.

## Verification

- [ ] The plan was verified against the spec before the first layer opened.
- [ ] Every boundary between adjacent layers has a row in the plan's Boundaries table, the rows added during the build included, and no layer was cut on size.
- [ ] Every layer has a ticked checkpoint and a PR body file, and `git log --oneline <base>..<branch>` shows only its tasks, its simplification, and its fixes.
- [ ] After the last fix, the full test suite passed on every layer from the fixed one to the top.
- [ ] Every PR is open and not a draft, with the plan's title and the body file's text; the top layer's body closes `<spec>`, and every other layer's names it.
- [ ] The run opened its one worktree before its first artifact, wrote nothing in the main checkout, and `git log --name-only origin/<trunk>..<branch>` on the top layer and `git status --porcelain` show nothing under `<run-dir>`.
- [ ] `harness:shepherd`'s monitor is armed, and the hand-back holds every item of step 6.
