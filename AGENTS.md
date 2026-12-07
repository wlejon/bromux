# bromux — Agent Guide

## Role & API Surface
- **Role**: C++20 terminal multiplexer library and `bromux` CLI (detached server owning `bropty` sessions, diff-based client protocol, local IPC, and `ssh host bromux proxy` remote attach).
- **Namespace**: `bromux` (headers under `include/bromux/`).
- **JS API status**: C++-only — no `<name>_api` target or Bronze bindings. `bro` wraps `bromux` in `src/terminal/`.
- **Consumers**: `bro` (`<terminal>`), `helmapps`, and standalone `bromux` CLI.

## Build & Test
```bash
# Linux / macOS (Ninja)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure -j 1

# Windows (MSVC / Visual Studio 2022)
cmake -B build
cmake --build build --config Release --parallel 4
ctest --test-dir build -C Release --output-on-failure -j 1
```
- **Always run ctest with `-j 1`**: end-to-end tests spawn servers/helpers/ConPTYs and rely on the `process_census` fixture (`process_census_before` / `process_census_after`) to assert zero leaked processes.
- `test_remote` exits 77 (skipped) unless `BROMUX_TEST_SSH` is configured (Linux/macOS CI uses `.github/ci/ssh-localhost.sh`).

## CMake Targets & Options
- **Targets**: `bromux` (alias `bromux::bromux`, static library) and `bromux_cli` (output binary `bromux`).
- **Options**:
  - `BROMUX_BUILD_TESTS` (`ON` top-level or when `BRO_BUILD_TESTS` is set; `OFF` embedded) — build ctest suite.
  - `BROMUX_WITH_BROIMAGE` (`ON`) — link `broimage` + `bromath` into `bromux_cli` for compressed Kitty/iTerm2 image decoding.
  - `BROMUX_COVERAGE` (`OFF`) — atomic gcov instrumentation (GCC/Clang, top-level only).

## Dependencies
- Resolved via `cmake/bro_deps.cmake` (existing target → sibling `../<name>` → GitHub `main` head; no git submodules or commit pins):
  - `brolink` (`GITHUB wlejon/brolink`, `PUBLIC`) — local IPC, framing, event loop, SSH relay.
  - `brosearch` (`GITHUB wlejon/brosearch`) + `bropty` (`GITHUB wlejon/bropty`, `PUBLIC`) — terminal emulation substrate.
  - `bromath` (`GITHUB wlejon/bromath`) + `broimage` (`GITHUB wlejon/broimage`) — optional (`BROMUX_WITH_BROIMAGE=ON`) for `bromux_cli`.

## Directory Map
- `include/bromux/` — public headers (`client.h`, `server.h`, `stream.h`, `screen_model.h`, `screen_source.h`, `protocol.h`, `wire.h`, `codec.h`, `image_codec.h`, `paths.h`, `tee.h`).
- `src/` — server/session/dispatch/frames/images, client, row/command/image codecs, proxy, paths, tee.
- `tools/` — `bromux_cli` (`bromux.cpp`, `cli_attach.cpp`, `server_images.cpp`).
- `tests/` — ctest suite (`test_wire`, `test_codec`, `test_source`, `test_server`, `test_minor1`, `test_oracle`, `test_flow`, `test_daemon`, `test_remote`, `proc_census`).
- `docs/` — `architecture.md` and `protocol.md` (v2.1 wire spec).

## Invariants
- Keep every source and documentation file strictly under 1,000 lines; decompose oversized files.
- Edit sibling dependencies in `../brolink`, `../bropty`, `../brosearch`, `../broimage`, or `../bromath`, never inside `_deps/<name>-src`.
- Preserve peer-credential checks (`SO_PEERCRED` on Linux, `getpeereid()` on macOS/BSD, user-SID DACL + `PIPE_REJECT_REMOTE_CLIENTS` on Windows).
- Keep `COMPILE_PDB_NAME bromux_lib` on `bromux` and `ARCHIVE_OUTPUT_NAME bromux_cli` on `bromux_cli` so MSVC builds do not collide on `bromux.pdb`/`bromux.lib`.
