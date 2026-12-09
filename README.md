# bropty

[![CI](https://github.com/wlejon/bropty/actions/workflows/ci.yml/badge.svg)](https://github.com/wlejon/bropty/actions/workflows/ci.yml)

Headless C++20 terminal library: VT/xterm emulation, cell grid and scrollback, inline image protocols, input encoders, and cross-platform PTY plumbing. Zero rendering, windowing, or scripting dependencies.

Part of the [Bro ecosystem](https://github.com/wlejon/bro/blob/main/docs/ecosystem.md), powering `<terminal>` in `bro`, the terminal app in [helmapps](https://github.com/wlejon/helmapps), and [bromux](https://github.com/wlejon/bromux) sessions.

Embeds standalone into any C++20 emulator, multiplexer, or test harness. Its direct sibling dependency is [brosearch](https://github.com/wlejon/brosearch) for regex scrollback search (which transitively pulls in [brass](https://github.com/wlejon/brass) for DFA JIT compilation).

## Quick Start

```cpp
#include <bropty/session.h>
#include <iostream>

int main() {
    bropty::TerminalOptions opts{.cols = 80, .rows = 24};
    bropty::Session session(opts);

    std::shared_ptr<bropty::IPtyProcess> pty = bropty::create_pty();
    bropty::PtyConfig config;
#if defined(_WIN32)
    config.command = "cmd.exe";
#else
    config.command = "/bin/bash";
#endif
    pty->set_wakeup([] { /* wake host event loop */ });
    if (!pty->spawn(config)) {
        std::cerr << "Failed to spawn PTY: " << pty->last_error() << "\n";
        return 1;
    }
    session.attach_pty(pty);

    while (!pty->eof()) {
        session.update();  // budgeted (~4ms) PTY feed; replies routed back to PTY
        const bropty::Terminal& t = session.terminal();
        for (int y = 0; y < t.rows(); ++y) {
            bropty::RowView row = t.row(y);  // cells, styles, clusters, dirty flags
            (void)row;
        }
    }
}
```

## Highlights

- **VT/xterm emulation**: Williams-style parser with strict UTF-8, Unicode 17 grapheme clustering (Mode 2027), logical-line reflow across screen and scrollback, OSC 133 shell marks, OSC 22 pointer shapes, and OSC 9/777/99 notifications.
- **Inline graphics**: Kitty graphics protocol (transmission, placements, Unicode placeholders, animation), Sixel, and iTerm2 (OSC 1337) with bounded memory and safe SSH defaults.
- **Input encoding**: Kitty keyboard protocol (all 5 enhancement flags), xterm legacy/`XTMODKEYS` modes, full mouse encodings, safe bracketed paste, and focus reporting.
- **Renderer-ready snapshots**: Copy-on-write `Frame` snapshots via a lock-free triple-buffered `FrameChannel`, plus `RowSource`-backed `TerminalView`, selection, links, and linear-time regex search.
- **Resilient PTYs**: POSIX PTY (Linux `clone(CLONE_VM)` supervisor, macOS kqueue exit watches) and Windows ConPTY (kill-on-close job objects) with backpressured I/O and non-hanging teardown.

## Building

Tested in CI on Linux (GCC 12+, Clang 16+), Windows (MSVC 2022+), and macOS (Apple Clang). There are no git submodules; CMake resolves `brosearch` via `cmake/bro_deps.cmake` (existing target, `../brosearch`, or fetched at configure).

```bash
# Linux / macOS (Ninja)
cmake -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
ctest --test-dir build --output-on-failure

# Windows (MSVC / Visual Studio 2022)
cmake -B build
cmake --build build --config Release
ctest --test-dir build -C Release --output-on-failure
```

### Embedding in CMake

Link `bropty::bropty` via `add_subdirectory()` (or `bro_dependency(bropty ...)` in Bro projects); bropty pulls in `brosearch` automatically unless already present:

```cmake
add_subdirectory(path/to/bropty)
target_link_libraries(my_terminal PRIVATE bropty::bropty)
```

CMake options:
- `BROPTY_BUILD_TESTS`: Build the ctest suite (`ON` by default; skipped when embedded unless `BRO_BUILD_TESTS=ON`).
- `BROPTY_BUILD_TOOLS`: Build offline tools such as `bropty_gen_unicode` (`OFF`).
- `BROPTY_COVERAGE`: Enable gcov coverage on GCC/Clang (`OFF`).

## Documentation

- [docs/architecture.md](docs/architecture.md) — full header reference, VT/xterm extensions, inline image protocols, keyboard/input encoders, PTY/ConPTY internals, and test suite breakdown.

## License

MIT; see [LICENSE](LICENSE). Test-only code vendored under `tests/third_party/` is never linked into the library:

- [libvterm](https://github.com/neovim/libvterm) 0.3.3 (MIT, Paul Evans) — differential oracle.
- [libsixel](https://github.com/libsixel/libsixel) (MIT) — reference decoder.
- [stb_image / stb_image_write](https://github.com/nothings/stb) (Public Domain / MIT).
- `tests/data/GraphemeBreakTest.txt` — [Unicode License v3](https://www.unicode.org/license.txt).
