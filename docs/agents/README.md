# Agent roles and workflow

This directory defines the roles and the flow for Peer2Peer-remap work. The flow applies to every change published to `ix-infrastructure/Peer2Peer`. Follow the steps in order. Stop when a gate fails.

## Roles

| Role | File | Main output |
|---|---|---|
| Auditor | `auditor.md` | Candidate finding with command, output, and source location |
| Reproducer | `reproducer.md` | Deterministic reproduction on a clean base |
| Fixer | `fixer.md` | Smallest fix with a red/green regression test |
| Reviewer | `reviewer.md` | Review verdict on the issue draft or PR text and patch |
| PR writer | `pr-writer.md` | Issue or PR published from reviewed text |

One person or agent may fill more than one role. Each handoff still needs its artifact and its review.

## Flow

1. Auditor finds a candidate bug with a real command and its exact output.
2. Reproducer confirms the failure on a clean base and records the minimal steps.
3. The author writes the draft issue. It states the failure, command, output, expected behavior, scope, and proposed plan.
4. Reviewer reviews the draft issue against the reproduction evidence and the agreed plan.
5. PR writer opens the issue only after the reviewer approves the draft and the plan is agreed.
6. Fixer makes the smallest fix on a fork branch from upstream main. Add a test that fails before the fix and passes after. Rebuild any required committed bundle.
7. The author writes the PR text: summary, changed files, failing-before and passing-after evidence, linked issue, risks, and checks run. Reviewer reviews the PR text and the patch.
8. PR writer opens the PR from the fork branch only after the PR text review passes.
9. The author and PR writer answer every review comment in this shape: the ask, the change, the commit, and the proof. Reply to each comment.

## Gates

- No issue and no PR without a reproduced failure and an agreed plan. Nothing speculative goes in.
- Keep a fork branch mergeable against upstream main. Rebase only when needed. Never force push a branch after a review comment.
- Alot1z is the only author and committer. No co-author line, no attribution footer, and no tool names in commits, issues, or PR text.
- Run the publication gate before every commit, push, issue, or PR.
- Never push to upstream main. Open a PR from a fork branch, never from the fork main branch.
- Stop if evidence is missing, a command fails unexpectedly, or the scope grows.

## Handoffs and stop points

| From | Artifact | Reviewer gate | Stop if |
|---|---|---|---|
| Auditor | Candidate finding | Reproducer confirms | Not reproducible with a real command |
| Reproducer | Reproduction and draft issue | Reviewer approves draft and plan | Evidence is incomplete or the plan is not agreed |
| Issue | Agreed plan | Fixer starts only after the issue is open | No issue or no plan |
| Fixer | Fix and tests on a fork branch | Reviewer approves PR text and patch | Test does not fail before the fix, or the fix exceeds the plan |
| PR | Review comments | Author answers each comment | A comment has no ask, change, commit, or proof |
