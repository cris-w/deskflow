# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Deskflow is a cross-platform software KVM (keyboard/mouse sharing, no video). One **server** (primary) shares its input devices over a TCP connection (port 24800, optionally TLS) to one or more **clients** (secondaries). It runs on Windows, macOS, Linux, and BSD. Written in C++20 with Qt 6.

A key terminology distinction in this codebase: **Server/Client** describes the TCP connection direction (who listens vs. who dials), while **Primary/Secondary** describes input flow (whose keyboard/mouse is in use vs. who receives the events). They usually align (Primary = Server) but the protocol allows them to be separate.

## Build, Test, Install

Requires CMake 3.24+, Qt 6.7.0+, OpenSSL 3.0+. On Linux/BSD also libportal 0.9.1+ and libei 1.3+. GoogleTest is fetched if not present.

```sh
cmake -S. -Bbuild                       # configure (add -DVCPKG_QT=ON on Windows if using vcpkg-managed Qt)
cmake --build build                     # build everything; runs tests post-build unless SKIP_BUILD_TESTS=ON
cmake --install build                   # install to CMAKE_INSTALL_PREFIX
cmake --build build --target package    # cpack package (deb/rpm/dmg/wix depending on platform)
```

Useful CMake options: `BUILD_TESTS` (default ON), `SKIP_BUILD_TESTS` (skip running tests at build time), `BUILD_X11_SUPPORT` (Linux/BSD), `BUILD_OSX_BUNDLE` (macOS), `ENABLE_COVERAGE`, `APPLE_CODESIGN_DEV=<identity>` for local dev signing on macOS. Non-Debug builds add `-DNDEBUG`; only Debug exposes verbose logging defaults and a test menu in the GUI.

### Running tests

Tests are individual executables registered via `create_test()` in `src/unittests/*/CMakeLists.txt`. They run automatically after `cmake --build` via a `run_tests` custom target, or manually:

```sh
ctest --test-dir build/src/unittests --output-on-failure   # all tests
ctest --test-dir build/src/unittests -R KeyMapTests        # one test by regex
build/src/unittests/deskflow/KeyMapTests                   # run a test binary directly
```

On headless Linux CI, prefix with `QT_QPA_PLATFORM=minimal` (the build target does this automatically).

## Architecture

Three deliverables come out of `src/apps/`:

- **`deskflow-core`** — the headless server/client process. Single binary that becomes either `ServerApp` or `ClientApp` based on CLI flags (parsed in `CoreArgParser`). Uses `QSharedMemory` for single-instance enforcement and exposes a `CoreIpcServer` over a local socket that the GUI talks to.
- **`deskflow-gui`** — the Qt Widgets configuration UI. Talks to `deskflow-core` over IPC (`CoreIpcClient`), and on Windows also to the daemon (`DaemonIpcClient`). `MainWindow` is the entry point; `CoreProcess` (in `src/lib/gui/core/`) launches and supervises the core process.
- **`deskflow-daemon`** — Windows-only privileged service that survives user logoff/UAC transitions and re-spawns `deskflow-core` in the active session via `DaemonApp` / `MSWindowsWatchdog`.

`src/lib/` is split into static libraries that map to CMake targets. **Layering matters** — lower layers must not depend on higher ones:

- `arch/` — OS abstraction (logging, threading, networking, daemon). Real implementations live under `arch/unix/` and `arch/win32/`; selection is at compile time via `CMakeLists.txt`.
- `base/` — `EventQueue`, `Log`, `Stopwatch`, `String`/`Unicode`, jobs. The event queue is the central dispatcher used by both client and server.
- `mt/` — threading primitives (`Thread`, `Mutex`, `CondVar`, `Lock`).
- `io/` — `IStream` and stream filters used to compose the network protocol layers.
- `net/` — sockets, TLS (`SecureSocket`), `SocketMultiplexer`, fingerprint pinning (`FingerprintDatabase`).
- `common/` — small headers shared everywhere: `Settings` (QSettings wrapper), enums, version info, protocol constants. `Constants.h.in` and `VersionInfo.h.in` are configured at build time.
- `deskflow/` — the core protocol and app glue. `ProtocolTypes.h` / `ProtocolUtil.h` define wire format. `App`/`ClientApp`/`ServerApp` are the app entry classes. `KeyMap`, `KeyState`, `Clipboard`, `Screen`, `PlatformScreen` provide the platform-neutral state model. The `ipc/` subfolder defines the local IPC the GUI uses.
- `client/` — `Client` (state machine for the secondary side) and `ServerProxy` (decodes incoming protocol messages from the server).
- `server/` — `Server` (input dispatcher and screen layout manager), `ClientListener`, `Config` (server config file model), `InputFilter` (hotkeys/actions), `PrimaryClient`, and `ClientProxy1_0`…`ClientProxy1_8` — **one proxy class per protocol version** for backward compatibility. When adding protocol features, add a new versioned `ClientProxy1_N` rather than mutating an existing one.
- `platform/` — concrete `IPlatformScreen` and clipboard implementations: `MSWindows*` (Win32), `OSX*` (Cocoa, Obj-C++), `XWindows*` (X11), `Ei*` + `Portal*` + `Wl*` (Wayland via libei/libportal).
- `gui/` — Qt Widgets layer for `deskflow-gui`. Organized into `config/`, `core/`, `dialogs/`, `widgets/`, `validators/`, `ipc/`.

### Protocol versioning

Wire format details are in `src/lib/deskflow/ProtocolTypes.h` and `docs/dev/protocol_reference.md`. Versions are tracked as 1.0 through 1.8 with the server negotiating down to a `ClientProxy1_N` matching the client's reported version on the `Hello`/`HelloBack` handshake. Backward compatibility is a hard requirement — never delete or repurpose an existing message code.

## Code Style

- C++20, no compiler extensions (`-std=c++20` strict). `CMAKE_CXX_EXTENSIONS OFF`.
- clang-format config in `.clang-format` is enforced — LLVM base, 120-col limit, `AlignAfterOpenBracket: BlockIndent`, braces on their own line for classes/functions/enums/structs, none for control statements. Use the same clang-format version as CI (see header comment in `.clang-format`).
- `-DQT_NO_KEYWORDS` is set globally — use `Q_SIGNAL`, `Q_SLOT`, `Q_EMIT` (not `signals`/`slots`/`emit`). This is required to coexist with glib via libportal.
- Qt 6.7+ APIs only. Network code uses Qt::Network; UI is Qt Widgets (not QML).
- SPDX license headers at top of every source file. The project is REUSE-compliant (`REUSE.toml`).
- macOS files using Cocoa are Objective-C++ (`.mm`) or Objective-C (`.m`); Windows-only files use the `MSWindows*` prefix; X11/Wayland files use `XWindows*`, `Wl*`, `Ei*`, or `Portal*` prefixes.
