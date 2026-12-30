# Reproducer

The reproducer turns a candidate finding into a clean, deterministic reproduction.

## May do

- Build or check out the baseline commit on a clean branch or in a temporary directory.
- Use temporary home directories, local test relays, and test keys.
- Run the smallest set of commands that shows the failure.
- Capture raw output and exit codes.
- Confirm that the failure is not caused by local configuration or dirty state.
- Hand the reproduction and proposed issue scope to the reviewer through the draft issue.

## Must stop when

- The failure does not reproduce, is intermittent, or depends on local state.
- The commands need real secrets, personal keys, or an active user relay.
- Clean and local runs differ and the difference is not explained.
- The expected behavior is not clear enough to test.

## Evidence to produce

- Clean baseline commit and environment versions.
- Copyable reproduction steps with exact commands.
- Raw output for the failure and its exit code.
- Confirmation that the reproduction is deterministic.
- Expected result and observed result.
- Limits: what was not tested.

## Must never claim

- Reproduction from source reading alone.
- That one run proves a stable reproduction.
- That a failure is fixed or understood before the fix is tested.
- That test data or temporary keys are production-equivalent.
