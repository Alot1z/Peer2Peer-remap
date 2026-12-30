# Peer2Peer CLI on Windows: audit report (2026-12-30)

## Scope and repository state

- Audited: installed `@peer2peer/cli` 0.1.6 and the source tree of `ix-infrastructure/Peer2Peer`.
- Environment: Windows 10 (19045), Node.js v22.23.5, interactive cmd.exe console (Windows PowerShell and Git Bash checked for the same refusal). Tests used isolated temporary `P2P_HOME` directories and a local relay on `127.0.0.1:18081`. The user's real home, keys, and relay on port 18080 were not touched.
- Fork `main`: HEAD `3c29633493e1ca507e4f0f6f15bf79e0b848d757`, ahead 0, behind 14 commits relative to `upstream/main` at `3de5cce0e7cef454144053e8e6485948ff005222`.
- Work branches (all created from `upstream/main` `3de5cce0e7cef454144053e8e6485948ff005222` in the fork; nothing was pushed to `main`):
  - `fix/windows-tty-confirm`: HEAD `2dfcf79af7532ae8a6f73b126f76977f82b938d7`
  - `fix/backup-restore-prompt-hidden`: HEAD `6d24bc3cedae9ce18a52b17b28ea1a3c4c715158`
  - `docs/audit-20261230-peer2peer`: this report.
- Plan: no ChatGPT or OpenAI app/connector was available in the session, and the GitHub Models inference endpoint failed. The plan was written directly and checked against the workspace rules (`agent-principles`, `trueline`, `hill-climb`, `security-and-hardening`, `verification-before-completion`).

## Confirmed findings

### 1. Windows terminal confirmation never prompts

- Issue: `https://github.com/ix-infrastructure/Peer2Peer/issues/172`
- Fix PR: `https://github.com/ix-infrastructure/Peer2Peer/pull/174` (branch `fix/windows-tty-confirm`, HEAD `2dfcf79af7532ae8a6f73b126f76977f82b938d7`)
- Status: reproduced in the installed 0.1.6 CLI and on `upstream/main`; fixed and tested on the fork branch.

Steps (isolated home, no `P2P_PERSON_TOKEN`, interactive cmd.exe outside an agent session):

1. Run `p2p backup show` (or `p2p invite label --no-circle`).
2. Observe immediate exit 1 with the refusal message and no prompt:
   `p2p: refused: \`p2p backup show\` shows your identity key (its backup phrase): confirm it with "yes" on your own terminal (it is read from the terminal itself, so a script or a process without one can't)`
3. Typing `yes` afterwards at the shell prompt runs Git for Windows' `yes.exe` when it is on `PATH`, flooding the console with `y`.

Expected: the prompt `... Type yes to go on: ` appears and waits; `yes` continues, `no` refuses.

Root cause: `packages/p2p/src/tty-confirm.ts` lines 15-17 open `CONIN$` and `CONOUT$` as bare names. On Windows, Node resolves them against the current directory: opening `CONIN$` throws `ENOENT` (path `<cwd>\CONIN$`), the catch returns `false`, and all `assertPersonForWidening` gates refuse; opening `CONOUT$` with `w` creates a 0-byte file named `CONOUT$` in the current directory.

Fix: open `\\.\CONIN$` and `\\.\CONOUT$` on `win32`; keep `/dev/tty` elsewhere. Added `packages/p2p/src/__tests__/tty-confirm.test.ts` and rebuilt `mods/claude/peer2peer/bin/p2p.mjs`.

Verified: new test fails before the fix and passes after; `typecheck`, `lint`, `build`, and `scripts/check-bundle.sh` pass; the built CLI in a real cmd console showed the prompt, waited, accepted `yes`, and issued an invite code on the local test relay. Not run: full p2p suite, relay tests, Windows CI.

### 2. `p2p backup restore` echoes the 24-word backup phrase on screen

- Issue: `https://github.com/ix-infrastructure/Peer2Peer/issues/173`
- Fix PR: `https://github.com/ix-infrastructure/Peer2Peer/pull/175` (branch `fix/backup-restore-prompt-hidden`, HEAD `6d24bc3cedae9ce18a52b17b28ea1a3c4c715158`)
- Status: reproduced in the installed 0.1.6 CLI and on `upstream/main`; fixed and tested on the fork branch.

Steps (fresh isolated home, interactive cmd.exe):

1. Run `p2p backup restore`.
2. At `Backup phrase (24 words, not shown): `, type a 24-word phrase (the audit used the public BIP-39 test vector, not a real identity's phrase).
3. Observed: all typed words appeared on the same line (wrapped at console width) before the expected `no_document` error; the phrase stayed in the terminal transcript.

Expected: the typed answer is not written to the terminal (the prompt says "not shown"; the comment in `bin.ts` says it must not land in scrollback or a screen share).

Root cause: `packages/p2p/src/bin.ts` lines 32-45 (`promptSecret`) creates the interface from `node:readline/promises` and overrides `_writeToOutput` on the wrapper. In Node 22 the promises wrapper keeps an internal readline interface, so the override does not stop the echo; the typed characters are written to stdout. An instrumented replica confirmed the test string appeared for `node:readline/promises` and not for `node:readline`; the real CLI echoed the full phrase.

Fix: added `packages/p2p/src/prompt/secret.ts` using the callback `node:readline` interface; `bin.ts` delegates to it. Added `packages/p2p/src/__tests__/secret-prompt.test.ts` and rebuilt the Claude mod bundle.

Verified: new test fails before the fix and passes after; `secret-prompt.test.ts`, `rereview.test.ts`, `person-only.test.ts`, and `cli.test.ts` pass (52 tests); `typecheck`, `lint`, `build`, and `scripts/check-bundle.sh` pass; the built CLI in a real cmd console read the test phrase without echoing it. Not run: full p2p suite, relay resilience/fuzz, Windows CI, macOS/Linux terminals.

## Areas checked with no confirmed bug

- Invite and join with two temporary identities on the local test relay using each home's `P2P_PERSON_TOKEN`: invite, join, and mutual friends worked.
- `p2p join --json` and `p2p friends --json`: stdout is valid JSON; notices ("Created your identity...", "joined via your code...") go to stderr.
- Session ids: `checkSid` allows `.` and `..` characters, but path-using callers (`running.ts` rejects them; cursor files append `.watch`/`.cursor`) show no traversal in the inspected paths.
- Relay reconnect (`relay-client.ts`): code inspection only (one pending timer per relay, backoff, auth re-read); not runtime-tested with a dropped relay.
- Windows relay installer (`scripts/install-relay.ps1`): not exercised; upstream notes it has not been tested on real Windows. Not counted as a finding.
- Installed shims: an older global npm `p2p.cmd` (0.1.1) had no confirmation gate and used a different home resolution; the active shim runs 0.1.6. Local setup difference, not an upstream finding.

## Limits

- Source references are from `upstream/main` at `3de5cce0e7cef454144053e8e6485948ff005222`.
- Tests were run on Windows with Node v22.23.5 only; no Windows CI runner is configured upstream yet.
- No ChatGPT/OpenAI connector was available to draft the plan; the plan and report were written directly.
