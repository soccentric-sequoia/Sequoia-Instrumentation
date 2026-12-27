# Getting started with Sequoia-Instrumentation

## Prerequisites
Docker, or for `BUILD_IN_DOCKER=0` a C++17 toolchain, CMake and protoc/gRPC on the host.

## Build
```bash
make build
make build BUILD_IN_DOCKER=0   # host toolchain
```

## Run
There is no run target. On a device the image starts `instr-istate.service`. On a build host the integration harness runs the whole topology:

```bash
./build-host-debug/test/integration_harness
```

## Test
```bash
make test
make check-format
make tidy
```

## Troubleshooting
- The Makefile builds in Docker by default, although the older description in [overview.md](overview.md) says host-native with no Docker.
- The Makefile header and `make help` still say "Arches Instrumentation".
