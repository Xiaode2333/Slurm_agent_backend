# Acceptance and coverage

## Claude transport loss and recovery, 2026-10-27

Simultaneous SSH connection closures were observed while the actual supervisor
and native Claude processes remained alive. The old wrapper surfaced this as
native exit1. The updated wrapper/supervisor negotiate authenticated same-PID
transport recovery, numbered/deduplicated stdin and bounded acknowledged output
replay. Initial launch uncertainty, changed identity/token, expired replay,
exhausted retries and already-settled offline SDK callbacks fail closed without
spawning a new process or fabricating approvals. See the
[protocol limits](claude_backend.md#transport-interruptions-and-safe-reconnect).

The active-process lost-input-ack regression fails against the previous server.
Real wrapper/supervisor tests with a connection-cutting proxy now cover active
and already-exited native processes, input-ack and output loss, exactly-once
stdin submission, no duplicated UTF-8 output, original exit-code propagation,
unknown launch refusal, bounded unavailable-server retry and wrong-token
rejection. Hook integration additionally refuses replay after offline IDE
callbacks have already been settled. This proxy evidence does not identify why
a site's SSH daemon closed a connection or establish recovery from every real
network outage.

The final isolated priority CPU verification passed 56 Codex/harness Node,
42 Claude Node and 56 Python tests, plus all syntax checks. A separate real
Claude 2.1.311 detached Read-only model turn still passed with the new supervisor.
A user-authorized 40GiB/one-CPU/zero-GPU replacement allocation then started both
services on the existing Tunnel node, eliminating the SSH hop. Actual Codex
0.163.0 initialize/history and Claude 2.1.311 auth/SDK initialize passed. Only the
old agent-backend allocation was canceled; the Tunnel was preserved. Backend
readiness is distinct from a window's helper reload/connection acceptance.

## Detached Claude IDE hooks, 2026-10-27

Read-only investigation found native processes surviving Tunnel loss while
waiting minutes for official-extension PreToolUse callbacks. The supervisor now
recognizes the inspected Claude extension 2.1.311 by complete bundle hash,
manifest/native version and exact SDK hook registration. Only its three
editor-only callbacks get neutral continuation results while detached; native
permissions, security hooks, unknown registrations, MCP and dialogs are not
approved or bypassed. Attached behavior is unchanged. See the
[behavior and limitations](claude_backend.md#detached-editor-only-hooks), including
the loss of editor autosave/diagnostics while offline and the version boundary.

The new integration regression fails against the previous server with
`detached tool pipeline stalled`. It passes against the fix for socket loss,
EOF, explicit detach and SIGTERM-style detach, including an already-pending
hook, later offline hooks, append-only audit evidence, permission requests
remaining pending, stale-client rejection and same-PID reattachment. Unit tests
cover unknown bundles/registrations, security/MCP/dialog non-interference,
callback cancellation, native denial preservation and fragmented UTF-8/JSONL.

An isolated formal one-CPU verification allocation passed all 56 Codex/harness,
33 Claude and 56 Python tests plus shell/JavaScript/Python syntax checks. A
separate real Claude 2.1.311 model turn in that allocation initialized the exact
SDK hooks and detached before reading a temporary fixture. Native Read finished
successfully with one IDE callback handled offline and no pending client
request. This verifies real native hook-response acceptance for Read; the three
hook types and reconnection paths have fixture-based coverage, not a live
browser-disconnection or real Edit/Write acceptance claim.

The running production supervisor/native PIDs and installed component hashes
were preserved. No connector installation, extension setting, production
registry or running backend was changed. This is source-only until the user
manually starts a new backend from it; existing sessions do not hot-load it.

This package was extracted on 2026-10-06 from a working Slurm deployment.
The original compatibility target was Codex CLI 0.160.1, official extension
26.930.61225, Node 22.23.2, VS Code 1.140.0 and ws 8.22.0.
These observations describe the original environment, not a fresh deployment of
this public repository on another cluster.

## Observed in the original environment

- One-command connection applied the official extension's CLI setting, reloaded
  once and returned a backend identity and session counts. Repeating the command
  did not reload or restart the backend.
- Existing conversations appeared in the native sidebar and could be opened.
  The relay includes CLI, VS Code and app-server origins in default history
  filters, while preserving explicit filters.
- An active conversation retained its original thread and turn after its relay
  was terminated. Reconnection restored history and ongoing progress without
  restarting the backend.
- A remote TUI resumed an app-server-created thread and received its completion.
- Waiting-for-input and failed-turn states were displayed in the official UI.
- A Welcome window with no workspace folder connected using its project terminal.
- An independently authenticated Tunnel window connected and opened existing
  history in the official sidebar.
- The repaired cold-start path reached backend readiness, completed browser
  device authentication, printed the Tunnel URL and started a VS Code server.

## Automated regression coverage

Node tests exercise private Unix WebSocket transport, backend process identity,
stale/version/ambiguity rejection, pagination and live status, project aliases,
UTF-8 fragments, large frames, bidirectional requests, disconnect handling,
ordered stdout backpressure, launcher quoting, Node selection, interrupted
SQLite indexing, helper discovery and settings/reload/restore.

Python tests cover launcher contracts, Tunnel startup before component
installation, cached and new browser authentication, failed credential
persistence, and the real tmux pane lifetime with redirected logs.
The public repository runs these focused tests; unrelated simulation tests and
their result artifacts are not included.
Tests and JavaScript/Python compilation checks run locally with
`scripts/check_backend.sh`; the automatic GitHub Actions workflow was removed
at the user's request.

## Multi-project and native harness implementation, 2026-10-06

The updated Node suite passes 24 cases and the Python launcher suite passes nine.
Coverage includes shared-project selection, independent host bindings, a chat
view activating before its helper, indexed lists versus explicit repair,
WAL-consistent backups/restoration, controller/observer isolation, event replay,
UTF-8 JSONL framing and buffered attach input.

A formal priority CPU task verified two project directories against one real
Codex server, including a relayed new thread with omitted cwd. The local SQLite
benchmark completed 32 direct and 32 relayed queries without errors. Installed
OpenCode health/project attachment selection, Pi RPC reconnection, Claude
stream-json process persistence and native Pi/Claude tmux exit passed. No model
prompt or fabricated tool approval was sent.

Two actual official-extension windows completed initialize and sidebar-list
verification through their relay. After connecting the second project, both
current extension hosts still verified the same backend and their own project
directory; their application setting used the same dispatcher. The test uses synthetic projects, a private
loopback VS Code web server and an existing pinned official extension, rather
than a newly authenticated Tunnel. Existing live user allocations remain intact.

There is no measured browser rendering or model-generation speedup claim;
[performance evidence](performance.md) separates the loaded old backend from
fresh synthetic state.

## Split agent services and extension packaging, 2026-10-07

Published separate agent-partition Tunnel/server launchers and their local check
entrypoint. Both request one CPU, 8 GiB, seven days and no GPUs. Regression tests
cover independent tmux identities, service exit status/signal propagation,
cleanup and rejection of historical log entries as live ownership evidence.
An idle admin window no longer retains a dead Tunnel allocation.

Connector installation repairs mismatched official extension installations,
reports the actual in-memory extension version, and can repackage/retry a VSIX
when installation explicitly reports VS Code incompatibility. Packaging tests
verify both engine manifests against a simulated VS Code 1.100.2, retain the
minimum version declaration, remove obsolete archive entries and preserve the
standard VSIX XML namespace. Permission failures are not retried.

The complete local check passed 27 Node tests, 15 Python tests and all shell,
JavaScript and Python syntax/compilation checks. Both launcher `check` commands
passed; the Codex CLI emitted a nonfatal stale temporary-directory cleanup
warning. No new Slurm jobs or GitHub Actions were used for this publication.
Live sidebar connection after a window reload remains unverified for these
changes; installed CLI extension versions alone do not prove the loaded
window's version or connection.

## Native Claude executable lifetime, 2026-10-22

Native ELF launches now use private node-local byte snapshots rather than the
extension's shared-storage executable. The regression first failed against the
old server because its recorded executable was the extension source itself.
It now passes with a compiled ELF fixture: truncate/remove the original,
exchange native JSONL with the surviving child, replace the source with a new
version, and reattach to the original PID/version. Additional tests cover
partial-copy cleanup, source changes during copying, private permissions,
non-ELF launcher semantics, snapshot reuse and failure without fallback.
The local test command requires `cc` for this tiny fixture; production does not.

The complete local check passed 56 Codex/harness Node tests, 20 Claude Node tests
and 56 Python tests, plus JavaScript/shell/Python syntax checks. An installed
Claude Code 2.1.308 native binary also returned its expected version after being
copied by the new helper into an isolated temporary local directory. This was
only a version probe, not a model turn or a new backend deployment.

No running user backend, immutable installed component, connection setting or
registration was changed. The fix is source-only until a new allocation is
started manually. Live official-panel/model acceptance with the new supervisor
remains unverified; the regression establishes native executable isolation and
existing transport/lifetime behavior, not a fix for all upstream Bun crashes.

## Remaining limits

Native UI pagination beyond the original environment's small history list and
a historical CLI-origin conversation using a project-path alias were not
observed directly. Their protocol contracts have regression coverage.
Unit tests alone do not establish live sidebar or Tunnel acceptance on a new
cluster. Scheduling partitions, accounts, QOS, node networking and installed
versions remain site-specific.

Original usernames, hostnames, allocations, thread IDs, screenshots, credentials
and detailed private receipts are omitted from this public extraction.

## Claude official extension wrapper and combined allocation, 2026-10-12

Added Claude-only and combined Codex/Claude tmux allocations, each requesting
one CPU, 8 GiB, seven days and zero GPUs. The official Claude Code panel uses
its documented process-wrapper setting. The independent connector preserves
Codex settings and uses private window/process bindings. The combined worker
keeps Codex's existing SQLite lease and version/history readiness checks.

The complete local backend check and final focused regressions passed 44 existing
Codex/harness Node tests, ten Claude tests and 26 Python tests, plus all
JavaScript/shell/Python syntax checks. Coverage includes explicit version pins,
CLI mismatches and the official SDK's equals-form session arguments. Tests cover native initialize/control bytes,
turn retention after client loss, native resume exclusion, failure exit codes,
SSH identity/quoting, allocation environment ownership, private descriptors,
window-specific evidence, setting restoration and either combined service exiting.

A separate formal one-CPU CPU allocation started both real services against a
private temporary project. Installed Claude Code 2.1.291 supplied supervisor
startup discovery; extension-bundled Claude Code 2.1.296 supplied actual process
launches. Native authentication and a matching SDK initialize control response
passed with exit zero, without a model prompt. Codex 0.162.1 passed actual
initialize and history requests in the same allocation. An independent client
on another compute node passed the same real Claude authentication/initialize
checks through strict batch-mode SSH. Existing user allocations were preserved.
The corrected finite verification allocation completed with exit zero and shut
down its own services after validation. A real tmux regression covers TERM
interrupting the allocation's blocking wait; using Bash builtin wait prevents
foreground tmux from deferring the cleanup trap.

The actual Claude panel's visual interaction and a model/tool turn were not
exercised in this pass. Native protocol acceptance and mocked helper/window
checks do not establish complete UI acceptance. On disconnect, a submitted turn
can finish and be resumed from native history; a new SDK process cannot attach
to a still-running process as it can to Codex's app-server. Permission/tool
responses that require a lost UI remain pending rather than being auto-approved.

## Component version update, 2026-12-07

- Codex CLI 0.163.0 -> 0.174.0 at the default Bouchet path. The new release is
  installed side by side under `$HOME/.local/share/codex-cli/0.174.0`, and
  `$HOME/.npm-global/bin/codex` now links to it. The 0.163.0 npm package stays
  in place because a running allocation still executes it; normalize with an
  ordinary `npm install -g` (bin link replaced) only when no backend runs it.
- A devel allocation ran `server.cjs` against 0.174.0 with a throwaway socket,
  descriptor and SQLite: version detection, app-server readiness, the startup
  history import and a `thread/list` request passed (61 s cold startup).
- Official extension pin 26.930.61225 -> 26.51201.41126. That build bundles CLI
  0.174.0-alpha.17, still exposes `chatgpt.cliExecutable` and requires VS Code
  ^1.96.2. The connector/sidebar has not yet been exercised against it in a real
  window; the IME workaround does not apply to it (see backend.md).
- VS Code CLI 1.149.0 at the new versioned path (the previous `1.140.0`
  directory had self-updated to 1.142.0).
- Claude CLI 2.1.325 -> 2.1.337 through the native updater, matching the
  official extension's bundled CLI.
- Local checks: Codex 56/56 and Claude 46/46 Node tests; pytest 60 passed and
  1 skipped on the committed tree.
- Running allocations were not restarted and keep their recorded versions
  until replaced.

## Codex CLI update, 2026-12-14

- Reason: `gpt-6.3-astra` was missing from the sidebar model list. The
  ChatGPT models endpoint filters by the requesting CLI's `client_version`;
  `gpt-6.3-astra` declares `minimal_client_version` 0.177.0, so a 0.174.0
  app-server never receives it. `config.toml` was not the cause.
- Codex CLI 0.174.0 -> 0.177.4 side by side under
  `$HOME/.local/share/codex-cli/0.177.4`; `$HOME/.npm-global/bin/codex` now links
  there. The 0.174.0 tree stays because the running allocation still executes it.
- Inside an agent allocation, `server.cjs` with `CODEX_BACKEND_CLI` at the new
  binary, a throwaway project, socket, descriptor and SQLite: version detection,
  readiness and the startup `thread/list` import passed (72 s cold startup);
  `model/list` returned `gpt-6.3-astra` first and as default.
- 0.177.4 accepts both extension startup flags the launcher allowlists
  (`features.code_mode_host`, `features.windows_sandbox_service`). Extension
  pin unchanged at 26.51201.41126.
- Local checks: Codex 56/56 Node tests with 0.177.4 on the default path.
- The model appears in a bound sidebar only after a new backend allocation
  starts on 0.177.4; unbound windows use the default CLI at their next start.

## Claude CLI check, 2026-12-14

- Claude sessions run the official extension's bundled native CLI, passed by
  `claudeProcessWrapper` and snapshotted per session. Extension 2.1.346 bundles
  2.1.346, equal to npm `latest`, so the Claude backend needed no update.
- Standalone `$HOME/.local/bin/claude` (terminal use and the no-bundle fallback)
  2.1.337 -> 2.1.346 through the native updater. Claude Node tests 46/46.
- The detached IDE-hook fallback still recognizes only extension 2.1.311.
  2.1.346 adds PreToolUse callbacks that return `deny`/`ask` permission
  decisions (agent use of `getOpenEditors`, terminal reads), so it must not be
  extended to 2.1.346 by hash alone; newer bundles keep native behavior and may
  wait for a client while detached.

## In-place Codex restart in a combined allocation, 2026-12-14

Allocation 37232810 (`both`) switched its Codex backend to 0.177.4 without
ending the job or the Claude backend. Any backend window exit normally signals
`backend-exited`, and the allocation's waiter subshell turns that into
`service-exited`, ending the job. Procedure used, with no Codex rollout written
for over an hour beforehand:

1. `SIGKILL` only the Codex waiter subshell (child of `allocation.sh`, parent of
   `tmux wait-for backend-exited`); its orphaned tmux client absorbs the later
   signal, so the channel is not left pre-woken.
2. `SIGTERM` the `sqlite-store.cjs` node process: app-server stopped, final
   SQLite snapshot synced, descriptor `stopped`, exit 0, allocation still running.
3. `tmux respawn-pane -t agent:codex-backend` reran the original window command;
   `BACKEND_READY` on 0.177.4 in about 10 s (warm storage).
4. After readiness, started a detached replacement waiter
   (`wait-for backend-exited; wait-for -S service-exited`) so the original
   lifetime rule applies again.

Live `model/list` returned `gpt-6.3-astra` as default; `thread/list` passed. The
SSH transport fingerprint includes the backend PID and version, so remote
windows rerun `connect_codex_backend.sh` (and reload) to bind the new backend.
