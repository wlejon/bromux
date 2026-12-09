# bromux

[![CI](https://github.com/wlejon/bromux/actions/workflows/ci.yml/badge.svg)](https://github.com/wlejon/bromux/actions/workflows/ci.yml)

Reusable C++20 terminal multiplexer library and CLI. A detached server owns PTY sessions and runs their terminal emulators; clients attach to receive screen snapshots and incremental dirty-row diffs, so sessions survive UI crashes and restarts.

Part of the [Bro ecosystem](https://github.com/wlejon/bro/blob/main/docs/ecosystem.md), providing session persistence for `<terminal>` and the terminal app in [helmapps](https://github.com/wlejon/helmapps).

Builds on [brolink](https://github.com/wlejon/brolink), [bropty](https://github.com/wlejon/bropty), [brosearch](https://github.com/wlejon/brosearch), and optionally [broimage](https://github.com/wlejon/broimage) (with [bromath](https://github.com/wlejon/bromath) when `BROMUX_WITH_BROIMAGE=ON`), with no `bro` or `bronze` dependency.

## Quick Start

```cpp
#include <bromux/client.h>
#include <iostream>

int main() {
    bromux::ConnectOptions opt;  // default server; auto-starts if not running
    std::string err;
    auto c = bromux::Client::connect(opt, &err);
    if (!c) {
        std::cerr << "Connect failed: " << err << "\n";
        return 1;
    }
    // Or remote over SSH:
    // auto c = bromux::Client::connect_ssh({.host = "me@box"}, opt, &err);

    bromux::SessionSpec spec;  // empty command launches user's default shell
    spec.meta = {{"name", "build"}};
    auto info = c->create_session(spec);
    c->attach(info->id, 120, 40);

    std::vector<bromux::ClientEvent> events;
    for (;;) {
        c->wait(std::chrono::milliseconds(16));
        events.clear();
        c->dispatch(events);  // applies incoming frames, sends acks
        if (const bromux::ScreenModel* m = c->screen(info->id)) {
            (void)m->row(0);  // bropty::RowView; plus cursor(), modes(), title()
        }
    }
}
```

## Highlights

- **Server-side emulation**: Runs a `bropty::Terminal` per session; clients receive state snapshots, per-client dirty-row diffs with scroll detection, and on-demand scrollback via `bropty::TerminalView`.
- **Multi-client & flow control**: Supports resize policies (`latest`, `smallest`, `largest`, `fixed`), read-only/no-resize attachments, bounded flood slices, and ack-windowed diffs so slow clients never build a backlog.
- **Secure local IPC & SSH relay**: Mode `0600` Unix sockets with `SO_PEERCRED` (Linux) / `getpeereid()` (macOS/BSD), user-SID DACL named pipes on Windows, and remote attach over `ssh host bromux proxy` with no custom crypto or `libssh`.
- **Zero-dependency event loop & daemon**: Built-in `poll` + self-pipe (POSIX) and IOCP (Windows), auto-starting detached daemon, race-free startup, crashed-socket reclamation, and idle exit.
- **CLI included**: `bromux new`, `bromux attach` (`Ctrl-]` detaches), `bromux ls --ssh me@box`, `bromux server`, and `bromux proxy`.

## Building

Tested in CI on Linux (GCC/Clang), Windows (MSVC), and macOS (Apple Clang). Produces the `bromux` static library (`bromux::bromux`) and `bromux_cli` executable (`bromux`). Dependencies resolve automatically via `cmake/bro_deps.cmake` with no submodules.

```bash
# Linux / macOS (Ninja)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure -j 1

# Windows (MSVC / Visual Studio 2022)
cmake -B build
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure -j 1
```

### Embedding in CMake

Link `bromux::bromux` via `add_subdirectory()` (or `bro_dependency(bromux ...)` in Bro projects); bromux pulls in its dependencies unless already configured:

```cmake
add_subdirectory(path/to/bromux)
target_link_libraries(my_terminal PRIVATE bromux::bromux)
```

CMake options:
- `BROMUX_BUILD_TESTS`: Build the ctest suite (`ON` by default; skipped when embedded unless `BRO_BUILD_TESTS=ON`).
- `BROMUX_WITH_BROIMAGE`: Link `broimage` into the `bromux` server executable to decode compressed inline images (`ON`).
- `BROMUX_COVERAGE`: Enable gcov coverage on GCC/Clang (`OFF`).

## Documentation

- [docs/architecture.md](docs/architecture.md) — server/session design, IPC security, SSH transport, header reference, CLI & endpoints, and test/CI notes.
- [docs/protocol.md](docs/protocol.md) — versioned, length-prefixed binary wire protocol (v2.1).

## License

MIT; see [LICENSE](LICENSE).
