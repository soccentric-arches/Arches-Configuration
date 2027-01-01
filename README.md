# Arches-Configuration

Web configuration service that runs on Arches devices.

The `webconfigd` daemon serves a web interface and a REST API for setting up an NVIDIA Jetson board: network, time, updates, users, firewall and more. It is for people who install and maintain a device. The daemon and its engine are C++17 (Drogon, SQLite, OpenSSL). The frontend is plain JavaScript with no build step.

## Features

- Network: wired and wireless interfaces, services and an MQTT broker connection
- Time: clock, NTP, PTP and GNSS
- Hardware pages: CAN, GPIO, serial, MCU, camera, display, LEDs, USB and PCI
- Updates, and backup and restore (encrypted with a passphrase, or with secrets removed)
- Access: users, TLS certificates, WireGuard, SSH, console, nftables firewall and secure boot status
- Diagnostics: vitals, alarms, faults, logs and syslog forwarding
- Identity, power, reboot and factory reset
- Provisional network changes: a new static address is rolled back unless you confirm it in time (90 seconds by default)
- Three roles, an audit log, and a lockout after repeated failed logins

## Status

- Tests run in a container against a fake system tree. They need no hardware.
- No test on a real board is recorded in this repository. ARM images and the web interface in a browser are also recorded as not verified ([PORTING.md](PORTING.md)).
- The `webconfigd` recipe in meta-arches still builds an older Rust version from an archive. The C++ code here is not yet what the image contains.
- The packaged service is sandboxed and may write only to its own directory, while many settings are written under `/etc`. Applying settings on a device is unverified.
- The Update page calls the `rauc` command. meta-arches supplies a wrapper with that name for SWUpdate. Without it, the page shows sample data.
- The Telemetry page stores its settings, but nothing here publishes telemetry from them.
- Rolling back SSH changes is incomplete.

## Supported hardware

The manifest `board-manifests/arches.json` describes the board. It controls which hardware pages and services appear. For Arches it lists GPIO, serial, I2C, SPI, CAN, two cameras, an STM32 microcontroller, and tiles for the GPU, `nvpmodel`, fan and temperature.

On a device, `/etc/webconfig/board.yaml` overrides the packaged manifest. [generic.yaml](board-manifests/generic.yaml) is a template.

## Quick start

You need Linux, Git, Make and Docker that your user can run without sudo. The compiler and libraries are inside the containers.

```sh
git clone https://github.com/soccentric-arches/Arches-Configuration.git
cd Arches-Configuration
make setup
make run-mock
```

Open https://localhost:8443 and accept the self-signed certificate. `make run-mock` uses a fake system inside the container, so your computer is not changed. Press Ctrl+C to stop. Use `make run` to keep state in `./data` between runs.

## Configuration

The daemon listens on HTTPS port 8443. Port 8080 redirects to it. The containers publish only 8443. On a device, the packaged settings keep the HTTPS port at 8443.

| Variable | Purpose (default) |
| --- | --- |
| `WEBCONFIG_PORT` | HTTPS port (8443) |
| `WEBCONFIG_PLAIN_PORT` | Plain HTTP port (8080); 0 turns it off |
| `WEBCONFIG_PLAIN_HTTP` | Set to 1 to serve the interface over plain HTTP instead of redirecting |
| `WEBCONFIG_DATA_DIR` | Parent of the `webconfig/` state directory (`/data`) |
| `WEBCONFIG_STATIC_DIR` | Frontend files (`/usr/share/webconfig/static`) |
| `WEBCONFIG_SYSROOT` | Use another directory as the system root, for testing |
| `WEBCONFIG_HOSTNAME` | Name in the generated certificate (`webconfig`) |
| `WEBCONFIG_LOG` | Log level (`info`) |

State is kept in the `webconfig/` directory: the SQLite database `config.db`, the certificate and its key.

### First login

There is no default account. The first visitor creates the administrator, with a password of at least 8 characters. Do this before you connect the device to an untrusted network.

- `admin` can change everything.
- `operator` can control services and GPIO, and change MQTT and application settings.
- `viewer` can only read.

Sessions end after 15 minutes without activity by default, and when the daemon restarts. A self-signed certificate is created at first start. Replace it on the TLS & VPN page.

### API

The REST API is under `/api/v1`. Live events come from `/api/v1/events`. The route table is in `daemon/src/app.cpp`. Requests that change something need the session cookie and the `x-csrf-token` header.

To add a settings form for your own application, add a schema file to `schemas/`.

## Commands

| Command | What it does |
| --- | --- |
| `make setup` | Check Docker and install buildx for your user |
| `make build` | Build the `arches-webconfigd` image |
| `make run` | Build, then run in the foreground with state in `./data` |
| `make run-mock` | Build, then run against a throw-away fake system |
| `make docker-run`, `make docker-stop` | Start or remove a background container |
| `make docker-logs`, `make docker-clean` | Follow its log, or remove the image |
| `make docker-build-arm64`, `make docker-build-armv7` | Cross-build the image for ARM |
| `make build-env` | Build the compiler image that the tests use |
| `make test`, `make test-sanitize` | Run the tests, normally or under ASan and UBSan |
| `make lint`, `make fmt` | Check with cppcheck and clang-format, or format in place |
| `make check` | Build, test and lint |
| `make ci` | Run the pipeline stages from `.basecamp.yml` |
| `make clean`, `make help` | Remove build directories, or list all targets |

## Testing

```sh
make test
make lint
```

`make test` compiles the code and runs the GoogleTest suites in `tests/engine` and `tests/daemon`. After that, this manual smoke test starts the real daemon in the same container:

```sh
docker/cpp-run.sh sh docker/smoke.sh
```

## Repository layout

| Path | Contents |
| --- | --- |
| `engine/` | Library that reads and applies settings |
| `daemon/` | `webconfigd`: HTTP server, API, login |
| `frontend/` | Web interface |
| `schemas/` | JSON schemas for application settings forms |
| `board-manifests/` | Board descriptions |
| `tests/` | GoogleTest suites |
| `docker/` | Dockerfile, container targets and smoke test |
| `docs/` | Overview, getting started and diagram |

## How it fits

![How Arches-Configuration fits in](docs/diagrams/system.drawio.svg)

meta-arches has a `webconfigd` recipe for the device image; see Status for the version it builds. No runtime connection to another Arches repository was found in the code.

## Documentation

- [Getting started](docs/getting-started.md)
- [Overview](docs/overview.md)
- [Porting notes](PORTING.md): the move from Rust to C++ and its open points
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
