# Sequoia-Instrumentation

## Overview
Sequoia-Instrumentation is a C++17 on-device management and observability suite for embedded Linux: a hub daemon, `istate`, and nine spoke daemons that talk to it over gRPC on Unix sockets. It builds with CMake, in Docker by default.

## How it fits
![How Sequoia-Instrumentation fits in](docs/diagrams/system.drawio.svg)

meta-sequoia builds and installs it into the Sequoia image. It defines a gRPC `HqPeer` interface for a fleet server, but Sequoia-HQ implements a different protocol, so no link is drawn.

## Getting started
See [Getting started](docs/getting-started.md).
Background and earlier notes: [overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
