# Rule: SDLC Rules

- Every tracked write in a repository — code, docs — happens in a fresh worktree on its own branch, never in the main checkout; it reaches `main` only through a PR.
- Plans, task lists, and PR bodies are agent artifacts in `.claude/runs/<name>/`, gitignored by each repository; they enter a PR only when I ask.
- A PR handed to a human is ready for review, never a draft. Draft is only for a PR still in flight that needs no human action; convert it before asking anyone to look.
- Users review and merge. Never approve or merge a PR, push a tag, or push to a protected branch. Close a PR when its work is dropped or replaced.
- Never draft, file, or suggest a bug report or issue to an upstream project; I ask when one is needed.
- Open questions and proposed follow-ups go in the chat summary. Each follow-up is discussed with me there; once I agree to it, it becomes an issue in the same session.

## Reviews

- Every layer goes through a review cycle before it is pushed, whatever its tree, and also when it joins a stack already published: a from-scratch assessment, then a simplification review and a code review, then a security review, with the findings fixed after each step. The session runs the cycle by following the `harness:review-layer` skill, which sets the order and what each reviewer is told; it is not an agent.
- Once every layer of the work has ended its cycle, the session pushes, without waiting for my answer. In the same turn as it opens the PR, it leaves a GitHub line comment wherever my decision is needed: a security concern, a follow-up, or a tradeoff it made. I answer there or in the chat, which gets the same as a short summary in plain words.
- The cycle runs once. When its findings are handled, no agent reviews that layer again unless I ask, whatever changes it afterwards: my feedback, a CI fix, or a rebase. Before each later push the session runs the full test suite and the linters, and it keeps the PR body current with `gh pr edit --body-file`.
- A secret or personal data found in a commit is removed from the branch's history, never by a later commit.

## Spec

- A spec is a Claude Doc named after the change, never `SPEC.md`: a capability map's module specs are its tabs, and its diagrams and charts are Docs widgets.
- Before asking for confirmation, ask whether I want a simplification review. When I do, a fresh agent that receives only the doc reviews every requirement against one test: it stays only when this version's objective, one of its success criteria, or an open issue the spec names needs it. A requirement whose only consumers are its own tests, or failures nobody has reported, is a proposed cut. Each proposed cut is a doc comment anchored on that requirement, naming what it costs and why it fails the test; I answer in the thread, and an accepted cut is an edit to the doc.
- My unambiguous yes in chat, once every comment thread is resolved, confirms a spec; it is the run's only approval.
- On confirmation, the spec becomes a GitHub issue labelled `spec` — creating the label where the repository lacks it — titled with the spec's title, and the doc is deleted once the issue exists. The issue body is the doc's Markdown with each widget converted to a Mermaid block carrying the same nodes, edges, labels, and data; a widget no Mermaid diagram type carries comes to me before publishing. A spec over the 65,536-character issue body limit becomes a parent issue holding the capability map, with one sub-issue per module.
- A spec written for an existing issue is a new issue whose body opens with `Solves #<n>`.
- A capability map's modules are specified and built one at a time, in build order. I review one tab; on my yes it becomes a `spec` issue that is a real sub-issue of the map's issue (`gh issue create --parent <n>`), never linked by `Solves`, and its tab is deleted at once. The doc goes when its last tab is published.
- From publication on, the issue is the spec's only copy: every later change or decision, found while building or in review, is written straight into the issue, never back into a doc.
- A module is built, merged and applied before the next tab is reviewed, and what its build changed or decided is carried into every remaining tab first.
- The map's issue holds only the capability map, the build order and the links to its module issues; a module's details live only in its own spec.
- A spec issue is self-contained: its constraints and its exact verification loop — the commands in order and what passes — are written in it even where another spec repeats them; it never points at a parent or sibling issue for a rule.
- A spec states each requirement and success criterion with the command, test, or observation that proves it, never the mechanism that meets it.
- When a spec's open question is answered or an item is dropped, write the outcome into the body and delete the question or item without a trace.
- A spec recommends whether its implementation needs a change in `docs/architecture/` or an ADR, and why; I decide.
- `/plan`, `/build`, `/build auto`, and `harness:deliver` take the spec issue's number and read it with `gh issue view`; without one, stop and ask for it.
