# Arches-Configuration

## Overview

Arches-Configuration is the on-device web configuration service (`webconfigd`), written in C++17 with a vanilla JavaScript frontend. It runs on Arches embedded Linux devices and can be run in Docker on a host against a fake sysroot.

## How it fits

![How Arches-Configuration fits in](docs/diagrams/system.drawio.svg)

meta-arches packages Arches-Configuration into the OS image. No runtime connection to another Arches repository was found in its code.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
