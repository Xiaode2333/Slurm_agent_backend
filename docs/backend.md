# Persistent Codex backend

The supported backend runs inside a seven-day CPU allocation independently of
the official Codex sidebar, terminal UI and automatically started VS Code Tunnel.
It uses the existing login, configuration and persistent rollout storage.
The default CLI path is `$HOME/.npm-global/bin/codex` on Bouchet and
`$HOME/.local/bin/codex` on Grace; cluster/path overrides remain supported.
Startup detects the installed CLI version, then requires a matching live
app-server initialize response and a successful history request. Descriptors
retain the running version even after the installed CLI is updated. An optional
`CODEX_BACKEND_CLI_VERSION` explicitly pins a version; by default no release
number is pinned. Official extension compatibility is 26.51201.41126
(updated 2026-12-07 from 26.930.61225).

## Start the allocation

From the repository root:

```bash
bash scripts/codex_server_slurm.sh check
sbatch scripts/codex_server_slurm.sh
```

The example requests `priority`, two CPUs,
32 GiB, seven days and zero GPUs. Backend output appends to `codex_slurm.out`; Tunnel startup,
connection information, stdout and stderr append separately to `vscode_slurm.out`.
Both logs identify their allocation at startup. `check` is scheduler-neutral.
The Tunnel starts from a private allocation-local script snapshot before
backend component installation and Node/npm startup. Those operations can take
minutes on cold shared storage; they no longer delay the device-login prompt.
Replace the partition in the batch scripts with a CPU partition available at your site.
Supply account and QOS flags to `sbatch` if your cluster requires them.
The `check` command validates local dependencies; it does not validate site scheduling policy.

The Tunnel reuses saved credentials. If no readable credentials exist, watch
`vscode_slurm.out` for the GitHub device-login URL and code and complete the login
in your browser. The Tunnel then starts and writes its connection URL to that
log. Terminal input and interactive menus are disabled, and server license terms
are accepted on the command line, so startup requires no tmux interaction.
The `vscode` window checks `code tunnel user show`, runs device login only when
needed, verifies that the saved credentials can be read, then starts the Tunnel:

```bash
$HOME/.local/share/vscode-cli/1.149.0/code tunnel user login --provider github # only if needed
$HOME/.local/share/vscode-cli/1.149.0/code tunnel --accept-server-license-terms
```

Startup stages are written to the Tunnel log. The window keeps an unused
terminal descriptor open so tmux does not hang up the process when its input
and output streams are redirected; browser login still requires no terminal input.

Credentials use file storage under `${VSCODE_CLI_DATA_DIR:-$HOME/.vscode/cli}`.
The window sets `VSCODE_CLI_USE_FILE_KEYCHAIN=1`,
`VSCODE_CLI_DISABLE_KEYCHAIN_ENCRYPT=1` and `VSCODE_CLI_NONINTERACTIVE=1`.
VS Code's default token encryption uses the hostname, so an encrypted token
written on another node may require one browser login to replace it. New tokens
are stored without hostname encryption in a mode-600 file inside a mode-700
directory, allowing later allocations to reuse them across nodes. A revoked or
expired token can still require browser authentication.

Under Slurm, the startup helper separates reusable credentials from live state:
CLI locks, server PID/log files and the VS Code agent-host registry are kept in
a private allocation-local directory. Cached server binaries may be reused,
but their old PID/socket metadata is never copied. Refreshed login credentials
are saved atomically to the private credential directory. Tunnel names default
to the current node plus allocation ID, avoiding two nodes advertising one
endpoint. `VSCODE_TUNNEL_NAME` and `VSCODE_TUNNEL_LOG_LEVEL` override the name and
log level. Use a current desktop VS Code client or `vscode.dev`; the server
version is selected by the client, not the directory name of the installed CLI.
Old clients can start incompatible servers and cannot be upgraded by this helper.
The standalone agent launcher follows the exact tunnel pane's exit status;
a historical URL or surviving admin shell never counts as tunnel health.

For optional debugging, the startup output gives the node and allocation-specific
tmux server. Enter the allocation using `srun --jobid=<job-id> --overlap --pty bash`,
then attach using `tmux -L codex-<job-id> attach -t codex`. Windows are `server`,
`vscode` and `admin`.

There is no automatic Tunnel restart. The backend exit ends
the batch job; keeping an empty tmux shell alive does not retain the allocation.
`VSCODE_STOP` in the Tunnel log records the allocation's exit status, including
backend startup failures that interrupt an outstanding device login. Backend
startup stages appear in `codex_slurm.out`; the CLI version probe allows up to
120 seconds for a cold launch and checks the detected version against the live
server handshake. Agent server output also reaches the job-specific
`agent_tmux_server_<job-id>.out`, including backend startup failures.
For a standalone Tunnel, use [the Tunnel launcher](../scripts/vscode_slurm.sh).

## Connect the official sidebar

Open this project through the Tunnel, then run in its integrated terminal:

```bash
bash ./scripts/connect_codex_backend.sh
```

The command discovers the backend for the current allocation and canonical
project path, validates its process identity and socket, installs private
connection components and a small workspace helper extension, and applies the
official `chatgpt.cliExecutable` setting. The helper uses VS Code's configuration and command APIs. Because the official override is application-scoped, one dispatcher resolves private bindings by hostname and extension-host process identity; each project/window retains its own backend. First connection may
reload the window once. Repeated connections to the same backend do not reload.
The command **Codex Backend: Show Connection Status** reports live relay evidence.
The helper restores its per-host binding during eager activation before the
official extension's startup event; otherwise the shared dispatcher would start
an unbound local CLI during reload.
Restored chat views can activate even earlier; the dispatcher allows a bounded
five-second wait for the helper's explicit per-host decision. A registered
unbound window chooses the normal CLI immediately.
**Codex Backend: Use Local Codex in This Window** unbinds only the current window;
the shared dispatcher stays configured for other windows. Unbound windows use the normal CLI.
The shared Codex/Claude VSIX packager uses each helper's declared API floor
(`^1.95.0`) in both manifests, not the build host's `code --version`. Headless
or newer-client builds therefore stay compatible with supported older servers;
ordinary VS Code 1.x upgrades need no script edits. Archives are replaced
atomically, with helper identity preserved during concurrent packaging.
If the remote Codex installer rejects a stale package as incompatible, captured
output identifies the actual server version and triggers one rebuild/retry.
Targets outside the supported engine range require a client/connector update;
network/permission errors and a second rejection fail without further retries.
The connector never lowers its API floor or patches official-extension metadata
to bypass compatibility checks. Official extensions have their own requirements.

When upgrading an already active helper, run **Developer: Reload Window**
once after installation and repeat the connection command. Old helpers cannot
validate the new cross-node transport or apply a shared-project binding;
the connector identifies this migration case explicitly. Persistent/reused
terminals can replace their shell PID and CLI hook without opening a new
terminal object. The helper refreshes ownership on active-terminal and shell
integration changes, and the connector requests a registration refresh before
reporting a missing match. It never guesses a window from a project match alone.
Backend restart cannot fix stale frontend registrations. If a reload still
reports an old helper, compare the registered component with the freshly
installed component; installing a newer component after the reload requires
that newer extension to be activated before binding.

A Tunnel in another allocation or on another node can connect to the same
backend. Same-node Unix sockets remain the preferred direct transport. If no
local backend matches, the connector verifies remote descriptors over SSH and
uses `ssh-unix-v1`: an authenticated, encrypted OpenSSH stream-local forward
carrying the existing WebSocket/JSON-RPC protocol. No TCP listener, public port,
backend restart or new app-server is required. The nodes must share the private
backend/component registry and provide batch-mode SSH access with trusted host
keys. Authentication/host-key failure is an error, never an insecure fallback.

One backend may serve several projects. Run the connector from the intended
project directory, or pass `--project DIR`. A registered backend in the
terminal's own allocation takes precedence; otherwise a unique valid local
backend is preferred. Remote discovery verifies process start identity,
version and socket ownership on the actual backend node. Ambiguous remote
matches require an explicit selection:

```bash
CODEX_BACKEND_JOB=<backend-job-id> bash scripts/connect_codex_backend.sh
# Or select a registered backend's exact hostname:
CODEX_BACKEND_HOST=<backend-hostname> bash scripts/connect_codex_backend.sh doctor
```

The SSH forward has a private node-local socket and a per-client-host descriptor.
Reconnects reuse it only while the SSH PID/start identity and original backend
fingerprint still match. A real initialize response is required before a new
forward is registered. SSH liveness checks bound lost-node detection; transport
loss fails the client without replaying requests or starting a local backend.
The forward belongs to the client allocation and can survive a window reload,
not the end of that allocation. New client allocations establish a new forward.
`doctor` reports both the backend and client host plus the transport kind;
a successful probe is not proof of an authenticated sidebar connection.

Success requires a real official-extension initialize response and a successful
sidebar thread-list request through the relay. The command then prints the
allocation, backend PID and bounded history-page counts from the real sidebar receipt. `sessions=>=N`
indicates pagination, and `active_on_page` is not a total active-session count. A direct
socket probe alone does not qualify. An initialized relay without a completed
sidebar `thread/list` remains `configured-unverified`, even if a separate history
probe succeeds. If sidebar verification times out after initialize, inspect
**Output > Codex** and the Webview Developer Tools for frontend/account errors;
this is not evidence of a failed backend. The terminal permits 180 seconds for
reload plus the helper's 90-second verification so the helper's specific error
is returned instead of an earlier generic result-file timeout. These budgets
do not waive the genuine sidebar-history requirement.
A missing backend, stale descriptor, incompatible version or ambiguous match
produces an error and starts no backend.

The sidebar's normal history list includes CLI, VS Code and app-server-created
conversations. Open a running conversation there to resume its original thread
and receive subsequent notifications; history search/pagination remain native.
Default source filters are expanded to include app-server threads, while explicit
filters are preserved. Equivalent project symlink paths are normalized. The relay
does not create a turn when listing or resuming a thread.
New threads and one-shot commands that omit a working directory use the
connecting window's project; a resumed thread retains its own directory.

For terminal access, use the socket URL printed in the startup output:

```bash
$HOME/.npm-global/bin/codex --remote unix://<socket-path>
$HOME/.npm-global/bin/codex resume <thread-id> --remote unix://<socket-path>
```

## Lifecycle and private state

Unix sockets are node-local and user-private; cross-node clients reach them
only through the authenticated SSH transport described above. Backend descriptors, helper
registrations and connection receipts live in the private user directory
`$HOME/.local/state/codex-backend`. Immutable component copies share an integrity-checked dependency cache and live
under `$HOME/.local/share/codex-backend`; npm uses the committed lock file and
does not run dependency scripts. Runtime state, packaged extensions and
dependencies are excluded from Git.
A Tunnel Welcome window can connect through a terminal whose current directory
is the project, even without an open workspace folder. Terminal ownership is
matched by process identity as well as its CLI hook, including hooks replaced
by shell integration. Other windows retain their own registrations.
Installation selects Node 22 from the terminal PATH or the existing managed
user installation, so a different terminal Node version needs no path override.

SQLite indexes and goals work in the allocation's private node-local directory.
An exclusive lock owns the durable namespace under
`~/.local/state/codex-backend/sqlite/`. Consistent SQLite backup snapshots are saved
every 60 seconds and again at graceful exit, then restored at next startup.
Original durable databases are preserved separately from the snapshots. Shared
rollouts remain persistent. Abrupt node loss/SIGKILL can lose up to one backup
interval of SQLite-only state; this is not a promise of lossless process migration.
Existing allocations keep their current storage until a new allocation is started.

Closing a client disconnects only that client. Explicit stop requests are
forwarded normally. Approval/input requests retain the backend's policy; the
connector never supplies invented approvals or answers. Standalone client-owned
commands and tools can have their own disconnect behavior, distinct from an
assistant turn running on the backend.

Cancel the allocation explicitly to stop the service. There is no renewal or
cross-node migration. Persistent history can be resumed after a new allocation;
an interrupted process is not promised to resume continuously. Prefer CLI
updates between allocations. Existing allocations keep their recorded version;
new allocations detect the updated CLI and verify its live protocol. Ordinary
CLI updates need no script edits, but incompatible future protocol, configuration
or SQLite changes can still fail with a diagnostic. Official extension upgrades
remain a separate compatibility contract. The development-only CLI override is
not an official external-endpoint setting.

## Fast history and diagnosis

Default relay history requests use the state index and do not scan/repair rollout
files on each page. Explicit `useStateDbOnly:false` is preserved. To import
new history produced by a separate local CLI or refresh historical path aliases:

```bash
bash scripts/connect_codex_backend.sh refresh-history
bash scripts/connect_codex_backend.sh status
bash scripts/connect_codex_backend.sh doctor
```

Status separates backend availability from proof of this window's actual relay.
Doctor adds a bounded initialize probe without scanning thread history.

### Sidebar flicker and Chinese IME

A stable backend/relay does not establish Webview stability. If Chinese
composition is interrupted while English input works, check for replacement of
the composer and account-query error transitions before restarting services.
[Upstream issue 49917](https://github.com/openai/codex/issues/49917) describes a
conditional React wrapper that can remount the conversation on account errors.
The inspected 26.930.61225 build contains that pattern; this is not a claim that
all flicker or IME errors share one cause. The inspected 26.51201.41126 build
(the current pin) no longer has the conditional wrapper: its shell always mounts
the wrapper and passes the account-error state as an `enabled` prop, so the
workaround below does not apply to it (the tool refuses that version). Sustained
Chinese input on the new build is still to be confirmed in a real window.

An explicitly authorized local workaround keeps the router/children wrapper
mounted in both normal and account-error branches. It must preserve all earlier
permission, account-deactivation and recovery gates. Require exact version and
asset hashes, one unique expression match, syntax and boundary/gate checks, and
a private original-byte backup before applying it. The connector does **not**
automatically patch the official extension. Private backups and guarded rollback
manifests live under `$HOME/.local/state/codex-backend/webview-patches`; vendor
assets and runtime backups must not enter Git. Rollback must refuse an updated
or otherwise changed extension rather than overwriting it.

The opt-in tool runs on the Linux remote extension host and supports only the
exact inspected build and asset hashes above. Check the installed extension
before applying it; save the returned private manifest path for rollback:

```bash
node scripts/codex_backend/webview-ime.cjs check
node scripts/codex_backend/webview-ime.cjs apply
node scripts/codex_backend/webview-ime.cjs rollback /path/to/private/manifest.json
```

Pass the extension directory explicitly to `check` or `apply` if it is not at
the default remote-extension location. A different version or modified asset
is refused without replacement. Backend startup and connection never invoke
this tool automatically.

After saving unsent text, run **Developer: Reload Webviews**, not **Reload Window**,
to load the workaround, then test sustained Chinese input, candidate selection
and cursor movement. Source/fixture checks are not runtime IME acceptance.
Backend/SSH restart, logout and CLI downgrade are unnecessary for this change.
The workaround does not repair cloud-request failures and may be replaced by
extension reinstallation/update; re-inspect a new build rather than patching it
blindly. Remove the workaround when an upstream fix is verified locally.

## Model-capacity recovery

A root conversation whose turn ends with `Selected model is at capacity`
(`codex_error_info: server_overloaded`) stops until someone continues it.
A supervising agent (for example a Claude Code session on the same allocation)
can watch for that event and continue the same thread with its own model:

```bash
node scripts/codex_backend/capacity.cjs watch --timeout 7200 [--since ISO]
node scripts/codex_backend/capacity.cjs resume THREAD_ID [--delay SECONDS]
```

`watch` follows rollout files under `$CODEX_HOME/sessions` from their current
end (or a bounded tail after `--since`) and exits with one line:
`status=EVENT thread=... turn=...` (0), `status=TIMEOUT` (3) or
`status=FATAL` (4). Subagent failures are ignored; the parent receives them and
decides. `resume` runs on the backend node. It acts only when the thread's last
turn is still that capacity failure and the thread is not active; a later turn
or a user interruption (`turn_aborted`) yields `status=SKIP`. It then calls
`thread/resume` and `turn/start` with a short continuation message and no
model, effort or configuration override, so the thread keeps its recorded
model. Retry pacing (for example increasing `--delay` after repeated
failures) belongs to the supervisor.

## Verification

```bash
npm ci --ignore-scripts --prefix scripts/codex_backend
npm test --prefix scripts/codex_backend
python -m pytest -q tests/python/test_codex_backend.py
find scripts -name "*.sh" -exec bash -n {} \;
```

Node regression tests exercise real Unix WebSocket sockets, pagination and live
status, split UTF-8, large frames, server requests, disconnect errors, descriptor
ambiguity, helper settings/reload/restore and repeat connections. Passing transport tests alone does not establish sidebar or Tunnel acceptance.
Observed behavior and remaining coverage are summarized in the
[acceptance note](ACCEPTANCE.md).
