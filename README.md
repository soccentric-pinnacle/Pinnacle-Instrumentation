# Pinnacle-Instrumentation

## Overview

Pinnacle Instrumentation is a C++17 on-device management and observability suite for embedded Linux. A hub daemon, `istate`, coordinates nine spoke daemons over gRPC on Unix sockets.

## How it fits

![How Pinnacle-Instrumentation fits in](docs/diagrams/system.drawio.svg)

Pinnacle-OS includes this repository's Yocto layer in its kas build. No other direct connection to a Pinnacle repository was confirmed.

## Getting started

See [Getting started](docs/getting-started.md).
Project background: [overview.md](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
