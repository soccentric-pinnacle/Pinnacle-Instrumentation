# Getting started

## Prerequisites

- `make` and Docker (the default).
- With `BUILD_IN_DOCKER=0`: a C++17 toolchain, CMake and protoc/grpc on the host.

## Build

```bash
make build
```

## Run

Not applicable: there is no run target; the daemons are started on the device by the installed systemd units.

## Test

```bash
make test
make check-format
make tidy
```

## Troubleshooting

No known issues recorded.
