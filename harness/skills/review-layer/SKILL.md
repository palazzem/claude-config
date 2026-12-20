---
name: review-layer
description: Takes one written layer, the change behind one pull request, through its single cycle of agent reviews, with every finding fixed or answered. Use once a layer is written and before its pull request is published, with or without a spec. Not for a pull request already published, unless the user asks for its review cycle again.
---

# Review Layer

## Overview

Agents review a layer once, between its last commit and its pull request. The order is fixed, so that each review reads the code the one before it settled. How to review, which findings hold, and how to fix them is judgement.

## When to Use

- A layer is written, its tests pass, and its pull request is not published. With several layers, bottom first: a layer's cycle ends before the next one's starts.
- Not after publication: a human is the reviewer from then on. The user's feedback, a failed check, or a rebase is fixed and tested, never reviewed again, unless the user asks. A request for one review runs that one alone, with its fixes.

## Workflow

`<branch>` is the layer and `<base>` the branch it builds on. The session starts every reviewer itself and makes every fix.

1. **Assess.** One from-scratch assessment answers a single question: is this what it would be if designed from scratch today, with its logic and components shared wherever another page, route, or component could use them, given what the repository already has? It reports where the layer is not, and what the shared form would be. Rewrite the layer on its findings, moving code to a layer below, adding a layer, or cutting the stack again where they call for it.
2. **Review.** One simplification review, which applies `agent-skills:code-simplification`, and one code review, started in one turn. Fix their findings.
3. **Secure.** One security review. Fix its findings.

A layer that step 1 adds gets a cycle of its own. A layer whose cycle has ended keeps it, also when code moves into it.

### Brief

A reviewer receives these and nothing else — never the session's reasoning, its own findings, another review's findings, or a list of things to check:

1. The review to make: the question of step 1, or the name of the review.
2. The range, `<base>...<branch>`. It names branches, never `HEAD`, and the bottom layer's `<base>` is `origin/<trunk>`.
3. The spec issue's number and the plan's path, when the work has them.
4. What the project's rules add to that review.
5. This line: "The review is read-only: no edits, commits, branch switches, or pushes."

### Fixing findings

Each finding is fixed, or left with the reason. A finding that removes code, a dependency, or a configuration entry with no loss of what the work requires is fixed whatever its severity.

1. Commit the fix on the layer that owns the code.
2. Below the top of a stack: `gh stack rebase --upstack --no-trunk`, then return to the layer.
3. Run the full test suite on the layer fixed and on every layer above it.
4. Write what the review changed, and what was left and why, in the layer's PR body. A cycle that was interrupted goes on from the first review the body does not name.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "The fixes were large; review them again to be safe." | The cycle runs once. The test suite guards the fixes, and a human reviews the pull request. |
| "The user's comment changed real code, so the rule is to review it." | The user is reviewing it. A new cycle costs four agents to read what a person is already reading. |
| "Run the security review with the others; it saves a turn." | It must read the code that ships, and the first two reviews change it. |
| "Tell the reviewer what to look at." | A list narrows the review to what the session already thought of. |

## Red Flags

- A review started on a published pull request without the user's request.
- The same review run twice on one layer.
- A range ending in `HEAD`.
- A reviewer asked to start agents, or to run a skill that does.

## Verification

- [ ] Four agents ran on the layer, one per review, each briefed with the range and the read-only line.
- [ ] Every finding is fixed in a commit or left with its reason, and the PR body says which.
- [ ] The full test suite passed after the last fix, on the layer and on every layer above it.
