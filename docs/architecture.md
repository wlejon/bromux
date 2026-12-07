# bromux Architecture & Reference

Technical reference for bromux's server/client design, IPC security, SSH relay transport, public headers, CLI, and test suite. For the binary wire framing and message schemas, see [protocol.md](protocol.md).

## Server & Session Architecture

- **Server-side emulation**: The server owns one [bropty](https://github.com/wlejon/bropty) `Terminal` per PTY session. Clients receive screen state (rows, cursor, modes, title, palette), never a raw byte replay. Reattaching sends a single full snapshot; subsequent updates are per-client dirty-row diffs with scroll detection, and scrollback is fetched on demand.
- **Multi-client sessions**: Multiple clients can attach to the same session under a configurable resize policy (`latest`, `smallest`, `largest`, or `fixed`). Attachments can also be `read-only` or `no-resize`.
- **Forwarded events**: Title, cwd (OSC 7), bell, notifications (OSC 9 / 777 / 99), progress, OSC 133 marks, and OSC 52 clipboard writes/queries behind a per-session clipboard policy.
- **Flow control**:
  - A flooding session receives a bounded slice per event-loop turn so it cannot starve other sessions.
  - A slow or stalled client receives fewer, larger frames: every frame diffs directly to the latest terminal state under an acknowledgement window, preventing backlog buildup.
  - Disconnected or dead clients cost nothing.
- **Daemon lifecycle**:
  - The first client auto-starts a detached server process.
  - The server exits cleanly after an idle timeout once no clients or active sessions remain.
  - Concurrent startup races resolve to a single server owner, and orphaned or crashed sockets are safely reclaimed.
- **Event loop**: Self-contained `poll` + self-pipe on POSIX and I/O Completion Ports (IOCP) on Windows—no libuv, Asio, or external event-loop dependencies.

## Local IPC Security & SSH Transport

Platform support is verified in CI across GCC, Clang, and MSVC:

| Platform | Compiler | Local IPC | Event Loop | PTY Substrate |
|----------|----------|-----------|------------|---------------|
| **Linux** (x86-64, AArch64) | GCC 12+, Clang 16+ | Unix domain sockets (mode `0600` in `0700` dir, `SO_PEERCRED`) | `poll` + self-pipe | bropty POSIX PTY |
| **Windows** (x86-64) | MSVC 2022+ | Named Pipes (`\\.\pipe\bromux-<SID>-<name>`, restricted DACL, remote clients rejected) | I/O Completion Ports (IOCP) | bropty ConPTY |
| **macOS** (Apple Silicon, Intel) | Apple Clang | Unix domain sockets (mode `0600`, `getpeereid()`) | `poll` + self-pipe | bropty POSIX PTY |

### Transport details

- **POSIX local sockets**: Created with mode `0600` inside a private `0700` directory; peer credentials are verified via `SO_PEERCRED` (Linux) or `getpeereid()` (macOS/BSD).
- **Windows named pipes**: Protected by a DACL admitting only the current user SID, rejecting remote callers via `PipeMode::RejectRemoteClients`, with the client verifying the server process owner.
- **SSH remote attach**: `ssh host bromux proxy` relays raw protocol bytes over stdio to the remote host's local server. Transport security is delegated entirely to SSH, adding no custom crypto and no `libssh` dependency.

### Default endpoints

| Platform | Default endpoint |
|----------|------------------|
| **POSIX** | `$XDG_RUNTIME_DIR/bromux/<name>.sock`, fallback `${TMPDIR:-/tmp}/bromux-<uid>/<name>.sock` |
| **Windows** | `\\.\pipe\bromux-<user SID>-<name>` |

The default server name is `default`. Override it with `-L name` or the `BROMUX_SOCKET` environment variable.

## Core Headers & Client Notes

| Header | Role |
|--------|------|
| `bromux/client.h` | `Client`, `ConnectOptions`, `SessionSpec`, `ClientEvent`, `ScreenModel` |
| `bromux/server.h` | `Server`, `ServerConfig`, daemon lifecycle, session and client management |
| `bromux/stream.h` | `Stream`, local Unix socket, Windows named pipe, and SSH proxy streams (brolink's, under bromux names) |
| `bromux/screen_model.h`, `bromux/screen_source.h` | Client-side screen state and `bropty::RowSource` adapter for viewport, search, and selection |
| `bromux/protocol.h`, `bromux/wire.h` | Wire protocol messages, framing, and serialization |
| `bromux/codec.h` | Screen/row/command frame op codec (`FrameMsg::ops`) and client-side decoding containers |
| `bromux/image_codec.h` | Inline image wire encoding/decoding (`Op_Images` / `Op_ImageData`, protocol minor 1) |
| `bromux/paths.h` | Per-user local socket / named pipe endpoint resolution (`$BROMUX_SOCKET`, `kDefaultServerName`) |
| `bromux/tee.h` | Session input/output recording and verification replay |

### Client behavior

- **Input & resizing**: Driven via `send_key`, `send_text`, `paste`, `send_mouse`, `focus`, and `resize`.
- **On-demand scrollback**: `fetch_history(session, start, count)` retrieves history asynchronously. Rows use absolute identifiers that survive eviction (`ScreenModel::history_first_row()`, `history_epoch()`).
- **Terminal views**: `view(session)` returns a `bropty::TerminalView` over the remote session so viewports, selection, copy, regex search, and hyperlinks work identically to a local `bropty::Terminal`.
- **Thread safety**: `Client` is not thread-safe and should run on the UI/render thread; internal stream readers operate asynchronously.

## Command-Line Interface

```text
bromux server [-L name|--socket addr] [--daemon] [--idle-exit SEC] [--log FILE]
              [--tee-dir DIR] [--clipboard deny|write|readwrite]
bromux proxy  [-L name|--socket addr]              # remote end invoked by ssh
bromux ls | new | attach | kill | kill-server  [target] ...
bromux version
target: -L name | --socket addr | --ssh [user@]host [--remote-bromux PATH] [--ssh-arg ARG]...
```

Examples:
- `bromux new -- htop` — spawns a session and prints its numeric ID.
- `bromux attach 1` — attaches to session 1 in the current terminal (`Ctrl-]` detaches).
- `bromux ls --ssh me@box` — lists running sessions on remote host `box`.

## Dependencies & CMake Options

bromux builds on `brolink` (shared local IPC and SSH transport), [bropty](https://github.com/wlejon/bropty), [brosearch](https://github.com/wlejon/brosearch) (via bropty), and optionally [broimage](https://github.com/wlejon/broimage) with [bromath](https://github.com/wlejon/bromath) for decoding compressed Kitty and iTerm2 inline images (`BROMUX_WITH_BROIMAGE`).

There are no git submodules; each `bro_dependency()` resolves via `cmake/bro_deps.cmake` in order:

1. An existing target in a parent superbuild (e.g., `bro`).
2. A sibling working tree (`../brolink`, `../bropty`, ...) or `-DFETCHCONTENT_SOURCE_DIR_<NAME>=<path>`.
3. The head of the dependency's `main` branch, fetched from GitHub at configure time.

### CMake options & build targets

- **Targets**: `bromux` static library (`bromux::bromux` / `bromux`) and `bromux_cli` executable (binary named `bromux`).
- `BROMUX_BUILD_TESTS`: Build the test suite (default `ON` top-level, `OFF` embedded).
- `BROMUX_WITH_BROIMAGE`: Decode compressed inline images via `broimage` (default `ON`).
- `BROMUX_COVERAGE`: Build with gcov coverage instrumentation on GCC/Clang (default `OFF`).

## Test Suite & CI Notes

Every test is a real ctest executable that verifies invariants in Release builds without relying on `assert()`.

| Test | Coverage |
|------|----------|
| `test_wire` | Binary primitives, framing, all message types, fuzzed input |
| `test_codec` | Row and screen diff codecs against random terminals, scroll operations, malformed packets |
| `test_source` | `ScreenSource` and `bropty::TerminalView` over remote streams, async history arrivals, epoch numbering, eviction |
| `test_server` | Session management, input routing, resize policies, forwarded events, clipboard policies, metadata/blobs, frame diffs, disconnects |
| `test_minor1` | Protocol minor-1 features (Feed, foreground process, OSC 133/22/99, inline image streaming) and minor-0 backward compatibility |
| `test_oracle` | Random VT streams and real shells under multi-client churn; `vi` session testing on POSIX |
| `test_flow` | Flood fairness across sessions, stalled client ack windows, abrupt client kills |
| `test_daemon` | Auto-start, background persistence, idle exit timeout, concurrent start races, crashed server cleanup, CLI and proxy operations |
| `test_remote` | End-to-end oracle stream verification over live `ssh host bromux proxy` |
| `process_census_before`, `process_census_after` | CTest fixture setup/cleanup (`proc_census`) verifying no test leaves behind orphaned servers, helpers, or ConPTY hosts |

### CI skips & environment variables

- **`test_remote`**: Skipped by default (exit code `77`) unless `BROMUX_TEST_SSH` is set:

| Variable | Purpose |
|----------|---------|
| `BROMUX_TEST_SSH` | Target `[user@]host` |
| `BROMUX_TEST_SSH_BROMUX` | Optional absolute path to `bromux` binary on remote host |
| `BROMUX_TEST_SSH_CHILD` | Optional path to `mux_child` test helper on remote host |
| `BROMUX_TEST_SSH_ARGS` | Optional extra `ssh` command-line arguments |

- **Windows CI**: `test_remote` is skipped because the test driver manages recordings via POSIX shell utilities (`mkdir`, `cat`, `rm` under `/tmp`).
- **Linux & macOS CI**: Automatically runs `test_remote` over loopback via `.github/ci/ssh-localhost.sh`, which spins up an isolated local `sshd` with a temporary key pair (forwarding and PTY disabled).
- **Serial execution (`-j 1`)**: End-to-end server tests run serially in CI so `process_census` can verify that zero orphaned daemon servers or child PTY processes remain afterward.
