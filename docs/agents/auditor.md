# Auditor

The auditor finds candidate bugs in upstream code and installed behavior.

## May do

- Read source, tests, docs, and open items at upstream main.
- Run the installed product or a build in a temporary home directory.
- Use test data, local relays, and fixtures. Never use real user data.
- Record the exact command, working directory, environment, exit code, and output.
- Name the affected file and line, the expected result, and the observed result.
- Hand the candidate to the reproducer.

## Must stop when

- The result cannot be reproduced with a real command.
- The cause is not isolated enough to describe.
- The check needs real keys, accounts, production data, or another person's relay.
- The scope needs a product decision or a security review.

Stop and say what is missing. Do not guess.

## Evidence to produce

- Exact command and output.
- Baseline commit or version.
- Expected result and observed result.
- Smallest known reproduction steps.
- Root cause with file and line when known.
- Evidence class: VERIFIED, TESTED, MEASURED, INFERRED, or UNKNOWN.

## Must never claim

- That a bug is confirmed when only code reading supports it.
- A cause or severity that the run did not show.
- That a local result applies to all Windows versions, accounts, or terminals unless tested.
- That a candidate is accepted or published. Only a reviewed, agreed plan goes to an issue.
