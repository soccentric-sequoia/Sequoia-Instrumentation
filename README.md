# Sequoia-Instrumentation

On-device management and monitoring daemons for the Sequoia platform (Intel x86 boards such as the LattePanda).

Sequoia-Instrumentation is a C++17 suite of ten daemons. `istate` is the hub: it stores the configuration and device state, supervises the other daemons and offers the local APIs. Nine more daemons each own one area, such as networking, alarms or backup, and talk only to `istate`, using gRPC over Unix sockets. Every daemon has a command-line tool. Local applications use the same hub to raise alarms and report metrics.

## Daemons

| Daemon | Tool | Owns |
|---|---|---|
| `istate` | `istate_ctrl` | Hub: configuration, persistent state in `/pst`, supervision, local APIs |
| `networkd` | `network_ctrl` | Interfaces, Wi-Fi, firewall, SSH, WireGuard and time services |
| `monitord` | `monitor_ctrl` | CPU, memory, disk and thermal sampling, storage wear |
| `hardware` | `hardware_ctrl` | Board devices: GPIO, LED and CAN, as listed in the board descriptor |
| `faults` | `fault_ctrl` | Finds faults in the kernel log; read-only |
| `alarms` | `alarm_ctrl` | Alarm state; applications raise and clear alarms |
| `logmanager` | `log_ctrl` | Journal and application logs, rotation, support bundles |
| `telemetry` | `telemetry_ctrl` | Metrics and health score |
| `ota` | `ota_ctrl` | Update install, confirm and rollback through SWUpdate |
| `backup` | `backup_ctrl` | Encrypted backup and restore of `/pst`, without the device identity |

On a device the programs are installed as `instr-<daemon>`, with a systemd unit of the same name.

## Features

- Every setting records where it came from: default, application, local user or HQ
- Settings files, alarm catalog and fault rules are described by JSON Schema (`schemas/`)
- Hardware differences live in YAML board descriptors, not in the code
- A simulated platform runs the full set of daemons on a PC, without a board
- Each daemon runs as its own unprivileged user with a restricted systemd unit

## Status

The repository has unit, contract, integration and fault-injection tests that run on a PC. No result from a physical board is recorded here.

Known gaps:

- **`/pst` is missing from the image.** Several units, `istate` included, need this folder for their state, and meta-sequoia does not create or mount it.
- **No HQ link.** `istate` contains an HQ client, but reports are never handed to it, and Sequoia-HQ serves a different protocol.
- **Network changes are not applied.** `networkd` only records its commands unless `INSTR_APPLY_NETWORK=1` is set, and no unit sets it.
- **Updates are refused.** The `ota` daemon accepts only signed packages, and no code loads a release key or shared secret.
- Names, comments and help texts still say "Arches", the platform this code was copied from.
- **Formatting and static analysis need host tools.** The build image has no clang tools, so `make check-format`, `make format` and `make tidy` fail in Docker. Use `BUILD_IN_DOCKER=0` with clang-format and clang-tidy installed.
- The container in `test/sim-device/` cannot be built: its Dockerfile copies programs from a folder the build no longer uses.

## Supported boards

The Sequoia image uses the machine `genericx86-64`:

| Descriptor set | Hardware | Yocto machine |
|---|---|---|
| `x86-64` | x86-64 | `genericx86-64`, `qemux86-64` |

The recipe also accepts machines for these boards: NXP i.MX 8M Plus, NVIDIA Jetson AGX Orin, NVIDIA Jetson Orin Nano, Raspberry Pi 4B, Raspberry Pi 5, TI Sitara AM62, AMD Zynq-7000, AMD Zynq UltraScale+.

Each set has three files: `devices-`, `capabilities-` and `resource-profile-<set>.yaml`.

## Quick start

You need Linux, Git, GNU Make and Docker, usable without `sudo`. The first build creates a Docker image with the compiler and libraries.

```bash
git clone https://github.com/soccentric-sequoia/Sequoia-Instrumentation.git
cd Sequoia-Instrumentation
make setup    # check Docker and add the buildx plugin
make build    # build into build-host-debug/
make test
```

To build without Docker, install a C++17 compiler, CMake, protobuf, gRPC, yaml-cpp, OpenSSL and GoogleTest, then add `BUILD_IN_DOCKER=0`. `docker/Dockerfile` lists the Ubuntu packages.

There is no run target. The Sequoia image installs the daemons and systemd starts them.

## Usage

Run the tools on the device as root. Each has `--help`.

```bash
istate_ctrl status
istate_ctrl spokes
istate_ctrl config-get --daemon monitord
monitor_ctrl sample-once
alarm_ctrl list
log_ctrl tail
```

Changes made with these tools last until the restart. Only `istate` stores settings.

| Path on the device | Purpose |
|---|---|
| `/run/instrumentation/configuration.sock` | API for the local configuration service |
| `/run/instrumentation/application.sock` | API for local applications |
| `/run/instrumentation/<daemon>-ctrl.sock` | Used by the tools; root only |
| `/etc/instrumentation/` | Board descriptors |
| `/usr/share/instrumentation/defaults/` | Default settings, used on first start |
| `/pst` | Stored settings and state |
| `/var/log/instrumentation/app.log` | Log file for applications |

An application needs to be in the group `instr-apps`. It can then raise and clear alarms, report metrics and read settings with `ApplicationApi` from [`proto/istate.proto`](proto/istate.proto). See [`docs/example-client/`](docs/example-client/) for a small client.

| Variable | Purpose |
|---|---|
| `INSTR_PLATFORM` | `native` or `simulated`; same as `--platform` |
| `INSTR_APPLY_NETWORK` | `1` lets a daemon change the system; otherwise it does not |
| `INSTR_HQ_TARGET` | Address for the built-in HQ session |

## Commands

| Command | Purpose |
|---|---|
| `make setup` | Check Docker and add the buildx plugin |
| `make build` | Build into `build-<preset>/` |
| `make test` | Build and run the tests |
| `make check-format` | Check the formatting |
| `make format` | Apply the formatting |
| `make tidy` | Run clang-tidy |
| `make ci` | Run the pipeline stages; needs Python 3 |
| `make clean` | Remove the build folder |
| `make help` | List the main targets |

Add `PRESET=` for another preset from `CMakePresets.json`, for example `host-release`, `asan`, `tsan` or `coverage`. `make lint` only prints a notice.

## Testing

`make test` needs no hardware. It covers the libraries and each daemon, the protocol files, the hub with all nine daemons on the simulated platform, and failures such as a full disk or a damaged `/pst`.

To run only the full set of daemons after a build:

```bash
./build-host-debug/test/integration_harness
```

A program built in Docker may need libraries that your host does not have. `Jenkinsfile` adds a coverage gate, sanitizers and static analysis.

## Repository layout

| Path | Contents |
|---|---|
| `daemons/` | The ten daemons |
| `tools/` | Command-line tools and CI helpers |
| `lib/` | Shared code: common, platform, control sockets, transport |
| `proto/` | gRPC interfaces |
| `schemas/` | JSON Schemas for the YAML files |
| `catalog/` | Alarm catalog, fault rules and code generator |
| `descriptors/` | Board descriptors |
| `system/` | systemd units, users, udev rules and default settings |
| `yocto/` | Yocto layer with the recipe |
| `test/` | Unit, contract, integration and fault tests |
| `docs/` | Documentation and example client |

## How it fits

![How Sequoia-Instrumentation fits in](docs/diagrams/system.drawio.svg)

[meta-sequoia](https://github.com/soccentric-sequoia/meta-sequoia) has its own copy of the recipe, pinned to a commit, and installs the package in the production and validation images. No other Sequoia repository uses it yet.

## Documentation

- [Getting started](docs/getting-started.md)
- [Design and reference](docs/overview.md) (partly outdated: the build now uses Docker, and the gaps above are not mentioned)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
