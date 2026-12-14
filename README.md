# ws

A WebSocket ([RFC 6455](https://datatracker.ietf.org/doc/html/rfc6455)) echo
server for Linux, written in C++26 on `epoll`. The frame parser and generator,
SHA-1 and Base64 for the opening handshake are implemented in this repository
rather than taken from a library; the only dependencies are
[spdlog](https://github.com/gabime/spdlog) and
[Catch2](https://github.com/catchorg/Catch2), both fetched by Meson.

It is a learning project, not a general-purpose WebSocket library.

## Contents

| Path | What it is |
|---|---|
| `src/echo_server` | the server: `epoll` loop, handshake, ping/pong, close, echo |
| `src/ws` | frame parsing and generation |
| `src/util` | SHA-1, Base64, byte buffer, string helpers |
| `src/test_client` | a client that sends fragmented messages and checks the echo |
| `tests/` | Catch2 unit tests |
| `tools/test.html` | a browser page for trying the server by hand |

## Build and run

Needs a C++26-capable compiler (built here with gcc 16.2.1), Meson and Ninja.

```sh
meson setup build
meson compile -C build
build/echo_server 8000      # port defaults to 8000
build/test_client 8000      # in another shell; sends 7 fragmentation cases
```

Optimised or debug builds with a specific compiler:

```sh
meson setup build_gcc --native-file=gcc_release.ini     # or clang_release.ini
meson compile -C build_gcc
```

(`gcc_debug.ini` and `clang_debug.ini` for debug builds.)

## Tests

```sh
meson test -C build
```

## Licence

BSD-2-Clause, see `LICENSE`.
