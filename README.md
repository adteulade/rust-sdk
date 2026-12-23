# Star Citizen SDK

The Star Citizen SDK contains tools and schemas to build applications
that read live telemetry from your own Star Citizen game client.

Each SDK release matches one game version. See
[SDK_VERSION.md](SDK_VERSION.md) for the game version of this release.

## Contents

| Path | Contents |
|---|---|
| `tools/telemetry-viewer/` | Source code of the Telemetry Viewer (Tauri 2, Rust and TypeScript). |
| `crates/sc-telemetry-proto/proto/` | Protocol Buffers schemas of the game telemetry service. |
| `crates/` | Rust crates: generated types (`sc-telemetry-proto`), client (`sc-telemetry-client`), mock server (`sc-telemetry-mock`) and field display definitions (`sc-field-catalog`). |
| `docs/` | Documentation of the telemetry service and the Telemetry Viewer. |
| `assets/` | CIG art used by the tools. A separate license applies. |
| `scripts/` | Release scripts, for example the generator of the third-party license files. |

## Quick start

1. Turn on the telemetry service in the game. See
   [Turn on the telemetry service](docs/telemetry-service.md#turn-on-the-telemetry-service).
2. Start the game and load into the universe.
3. In the game, copy the telemetry passphrase: click **Game Telemetry
   Passphrase** in **Options > Comms, FOIP, VR & Head Tracking**.
4. Run the Telemetry Viewer. Download it from
   [Releases](https://github.com/cig-oss/starcitizen-sdk/releases): the
   release ZIP has it at `bin/telemetry-viewer.exe`. To build it
   yourself, see [Build the viewer](docs/telemetry-viewer.md#build-the-viewer).
5. Paste the passphrase and connect to the default address,
   `127.0.0.1:2942`.

## Documentation

- [Telemetry service](docs/telemetry-service.md): how the game sends
  telemetry, the gRPC API, and how to write your own client.
- [Rust crates](docs/rust-crates.md): how to use the SDK crates in your
  own Rust project, and how to test without the game.
- [Telemetry Viewer](docs/telemetry-viewer.md): how to use and build
  the viewer.
- [Telemetry schemas](SCHEMAS.md): schema versions and compatibility.
