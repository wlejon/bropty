# bropty — Agent Guide

## Role & API Surface
- **Role**: Headless C++20 terminal emulation library (VT/xterm parser, cell grid, reflowing scrollback, inline images, input encoders, and POSIX/ConPTY process transport).
- **Namespace**: `bropty` (headers under `include/bropty/`).
- **JS API status**: C++-only — no `<name>_api` target or Bronze bindings. `bro` wraps `bropty` in `src/terminal/`.
- **Consumers**: `bro` (`<terminal>`), `bromux`, and `helmapps`.

## Build & Test
```bash
# Linux / macOS (Ninja)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 4
ctest --test-dir build --output-on-failure -j 2

# Windows (MSVC / Visual Studio 2022)
cmake -B build
cmake --build build --config Release --parallel 4
ctest --test-dir build -C Release --output-on-failure -j 2
```
- `bench_pty` is built when tests are enabled (`tests/bench_pty.cpp`) but is not registered with ctest.
- On Windows, PTY process tests share ctest `RESOURCE_LOCK conpty` so desktop-heap ConPTY tests serialize while unit tests run in parallel.

## CMake Targets & Options
- **Targets**: `bropty` (alias `bropty::bropty`, static library); optional tool `bropty_gen_unicode`.
- **Options**:
  - `BROPTY_BUILD_TESTS` (`ON` top-level or when `BRO_BUILD_TESTS` is set; `OFF` embedded) — build ctest suite.
  - `BROPTY_BUILD_TOOLS` (`OFF`) — build `bropty_gen_unicode`.
  - `BROPTY_COVERAGE` (`OFF`) — enable atomic gcov instrumentation (GCC/Clang, top-level only).

## Dependencies
- Resolved via `cmake/bro_deps.cmake` (existing target → sibling `../<name>` → GitHub `main` head; no git submodules or commit pins):
  - `brosearch` (`GITHUB wlejon/brosearch`, `PRIVATE`) for `RegexMatcher`; transitively pulls `brass`.
- System: `Threads::Threads`; `librt` (`shm_open`) on older glibc.
- Test-only vendored references under `tests/third_party/` (`libvterm`, `libsixel`, `stb`) are never linked into `bropty`.

## Directory Map
- `include/bropty/` — public C++20 headers (`terminal.h`, `session.h`, `pty.h`, `frame.h`, `view.h`, `row_source.h`, `graphics.h`, `input.h`, `modes.h`, `ring_buffer.h`, `search_regex.h`, `version.h`, etc.).
- `src/` — VT parser, grid/scrollback, inline graphics codecs, input encoders, and POSIX (`pty_posix*.cpp`) / ConPTY (`pty_win.cpp`) backends.
- `tests/` — ctest executables, `pty_child` helper, image/Unicode fixtures, and test-only vendored oracles.
- `tools/` — `gen_unicode.cpp` (regenerates `src/unicode_tables.inc`).
- `docs/architecture.md` — detailed architecture and test reference.

## Invariants
- Keep every source and documentation file strictly under 1,000 lines; decompose modules that grow beyond this limit.
- Edit sibling dependencies in their standalone checkout (`../brosearch`, `../brass`), never inside a build tree's `_deps/<name>-src`.
- Tests must report failures via non-zero exit codes (`tests/check.h`), never relying solely on `assert()` so Release builds verify everything.
- Keep `bropty` strictly headless: zero rendering, windowing, or scripting dependencies.
- Keep Kitty file/temp-file/shm image transmission modes disabled by default for SSH safety.
