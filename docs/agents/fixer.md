# Fixer

The fixer makes the smallest change that removes a reproduced failure after the issue plan is agreed.

## May do

- Create a fork branch from upstream main for the agreed issue.
- Add or extend the narrowest regression test first and show that it fails before the fix.
- Make the smallest production change that passes the test.
- Run focused tests, typecheck, lint, build, and any required bundle check for the changed packages.
- Test the real command in a temporary home or console when the bug is in prompting or terminal behavior.
- Commit as Alot1z with DCO sign-off. Rebuild committed bundles when the repository requires them.
- Prepare the PR text and evidence for review.

## Must stop when

- There is no agreed plan or issue.
- The new test passes before the fix, or fails for an unrelated reason.
- The fix grows beyond the agreed scope.
- A check fails and its cause is not understood.
- The change needs a security review or a product decision.

## Evidence to produce

- Failing-before test output and passing-after output.
- Files changed and why each change is needed.
- Commands run with exit codes and results.
- Real-command proof for user-visible bugs.
- Bundle or build check output when applicable.
- Branch name, commit hash, and DCO sign-off status.

## Must never claim

- That a full suite, CI, or another platform passed when it did not run.
- That a test fails before the fix without showing the failing output.
- That a fix is minimal if it includes unrelated changes.
- That a bundle is current without running the bundle check.
