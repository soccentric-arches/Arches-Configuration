# Getting started with Arches-Configuration

## Prerequisites

- Make and Docker, usable without sudo. `make setup` prepares the host.

## Build

```sh
make setup
make build     # production image arches-webconfigd
```

## Run

```sh
make run       # state in ./data, https://localhost:8443
make run-mock  # throw-away fake sysroot
make stop
```

## Test

```sh
make test
make test-sanitize
make lint
```

## Troubleshooting

- The Yocto recipes in meta-arches are under `recipes-core/webconfig` and still expect a Rust source tarball from `tools/release-artifacts.sh`, which is not in this repository.
