---
name: review-layer
description: Takes one written layer, the change behind one pull request, through its single cycle of agent reviews, with every finding fixed or answered. Use once a layer is written and before it is pushed, with or without a spec, also when it joins a stack already published. Not for a layer whose cycle has ended, unless the user asks.
---

# Review Layer

## Overview

Agents review a layer once, between its last commit and its pull request. The order is fixed, so that each review reads the code the one before it settled. How to review, which findings hold, and how to fix them is judgement.

## When to Use

- A layer is written, its tests pass, its PR body file is written, and it is not pushed. With several layers, bottom first: a layer's cycle ends before the next one's starts.
- Not for a layer whose cycle has ended, unless the user asks. A request for one review runs that one alone, with its fixes.

## Workflow

`<branch>` is the layer, `<base>` the branch it builds on, and `<trunk>` the repository's default branch. The session starts every reviewer itself and makes every fix. As each review ends, its findings fixed, the session writes in the PR body file that it ran, what it changed, and what was left and why; a cycle that was interrupted goes on with the reviews the body does not record as ended.

1. **Assess.** One from-scratch assessment answers a single question: is this what it would be if designed from scratch today, with its logic and components shared wherever another part of the repository could use them, given what the repository already has? It reports where the layer is not, and what the shared form would be. Rewrite the layer on its findings. Code that belongs below goes to a new layer, or to one whose cycle has not ended, never to one whose cycle has: its reviews would not read it.
2. **Review.** One simplification review, which applies `agent-skills:code-simplification`, and one code review, started in one turn. Fix their findings.
3. **Secure.** One security review. Fix its findings.
4. **Report.** Once every layer of the work has ended its cycle, push, publish, and report what is left open (see Open findings).

A layer that step 1 adds gets a cycle of its own, before the cycle of the layer above it goes on.

### Brief

A reviewer receives these and nothing else — never the session's reasoning, its own findings, another review's findings, or a list of things to check:

1. The review to make: the question of step 1, or the name of the review and the skill it applies.
2. The range, `<base>...<branch>`. It names branches, never `HEAD`, and the bottom layer's `<base>` is `origin/<trunk>`.
3. The spec issue's number and the plan's path, when the work has them.
4. What the project's rules add to that review.
5. This line: "The review is read-only: no edits, commits, branch switches, or pushes."

### Fixing findings

Each finding is fixed, or left with the reason. One that would block a merge is fixed, and is left only when the session disputes it or cannot fix it. A finding that removes code, a dependency, or a configuration entry with no loss of what the work requires is fixed whatever its severity. The fix is committed on the layer that owns the code, as the stacked-PR rule says, and the full test suite runs after it. A layer whose cycle has ended takes corrections only; a fix that adds behaviour there goes to a new layer.

### Open findings

A finding is open when it was left and it blocks the merge, needs the user's decision, or is a security finding of medium severity or above. The user answers it on the pull request, where any agent that takes over the work reads the answer.

1. Before publication, name each one in the PR body, under the template's section for open findings or an `## Open findings` section: the file and the line, what is wrong, whether it blocks the merge, and the answer needed. "None." when there is none.
2. In the same turn as the publication, and before the watch is armed, comment each one on its line, in the pull request of the layer that owns the code: what is wrong, what it can cause, why it was left, and the question to answer, with a recommendation.

   ```bash
   gh api repos/{owner}/{repo}/pulls/<number>/comments -f commit_id="$(git rev-parse <branch>)" -f path=<file> -F line=<line> -f side=RIGHT -F body=@<comment file>
   ```

   A finding on no line of the diff goes on the file, with `-f subject_type=file` in place of the line and the side, or, when the diff does not hold the file, in `gh pr comment`. Each comment is marked as `harness:shepherd` says under Posting on the PR.
3. When an answer settles one, the body no longer lists it as open.

A vulnerability in code already on the trunk is never written on a pull request: it is reported to the user in the session.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "The fixes were large; review them again to be safe." | The cycle runs once. The test suite guards the fixes, and a human reviews the pull request. |
| "The user's comment changed real code, so the rule is to review it." | The user is reviewing it. A new cycle costs four agents to read what a person is already reading. |
| "Run the security review with the others; it saves a turn." | It must read the code that ships, and the first two reviews change it. |
| "Tell the reviewer what to look at." | A list narrows the review to what the session already thought of. |

## Red Flags

- A layer pushed before every layer of the work ended its cycle.
- A push held back for the user's answer on a finding.
- A review started on a layer whose cycle has ended, without the user's request.
- A range ending in `HEAD`.

## Verification

- [ ] One agent ran per review, four for a full cycle, each briefed with the range and the read-only line.
- [ ] Every finding is fixed or left with its reason, and the PR body names each review that ran and what it changed.
- [ ] Every open finding is in the PR body and in a comment on its line.
- [ ] The full test suite passed after the last fix, on the layer and on every layer above it.
