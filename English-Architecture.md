# Architecture

This page provides a high-level overview of the current architecture of **The Last Signal**.

The detailed technical specifications are maintained in the [`[docs_ENG/](https://github.com/DDCoder23/The-last-signal-/tree/main/docs_ENG)`](https://github.com/DDCoder23/The-last-signal-/tree/main/docs_ENG) directory, particularly the Technical Design Documentation.

## Overview

The project currently consists primarily of two application components:

```text
                    The Last Signal
                           │
              ┌────────────┴────────────┐
              │                         │
       Python Client              Rust Server
              │                         │
          Packets                 Network Layer
          Crypto                  Gameplay
          Logging                 Database
                                 Player
```

The Python client communicates with the Rust server through the project's network protocol.

## 🐍 Python Client

The Python client is located in [`[client_python/](https://github.com/DDCoder23/The-last-signal-/tree/main/client_python)`](https://github.com/DDCoder23/The-last-signal-/tree/main/client_python).

Its current components include:

* Client connection and communication
* Network packet handling
* Packet-specific modules
* Logging
* Experimental cryptographic components

### Packet modules

Packet implementations are organized under `client_python/packets/`.

Current packet modules include:

* `ban`
* `chat`
* `log`
* `login`
* `move`
* `ping`
* `signup`

## 🦀 Rust Server

The Rust server is located in [`[server_rust/](https://github.com/DDCoder23/The-last-signal-/tree/main/server_rust)`](https://github.com/DDCoder23/The-last-signal-/tree/main/server_rust).

Its source code is organized into several modules:

```text
server_rust/src/
├── database/
├── gameplay/
├── network/
├── player/
├── utils/
├── auth/
├── combat/
├── config/
└── world/
```

### Network

The `network` module contains the current server-side networking implementation, including:

* client handling
* server handling
* packet definitions
* packet parsing
* network handlers

### Gameplay

The `gameplay` module currently contains gameplay-related components such as:

* dice
* objects
* treasures

### Player

The `player` module contains player-related structures and logic.

### Database

The `database` module manages database-related functionality and migrations.

Database schema changes are maintained in the `server_rust/migrations/` directory.

### Utilities

The `utils` module contains shared server-side utilities, including account, password, and vault-related components.

## 🗄️ Database

Database migrations are stored separately from the Rust source code:

```text
server_rust/migrations/
```

The project uses numbered SQL migrations to create and initialize database structures.

## 🧪 Tests

The project contains both client-side and server-side tests.

Python tests are located in:

```text
tests/
```

Rust integration tests are located in:

```text
server_rust/tests/
```

## 🚧 Areas Under Development

Some server modules currently exist as placeholders and are not yet fully implemented:

* `auth/`
* `combat/`
* `config/`
* `world/`

Their presence in the source tree does not mean that the corresponding systems are currently complete.

## 📚 Further Documentation

For detailed technical information, see:

* [[Technical Documentation](https://github.com/DDCoder23/The-last-signal-/tree/main/docs_ENG/tdd)](https://github.com/DDCoder23/The-last-signal-/tree/main/docs_ENG/tdd)
* [[Architecture Documentation](https://github.com/DDCoder23/The-last-signal-/blob/main/docs/ARCHITECTURE_ENG.md)](https://github.com/DDCoder23/The-last-signal-/blob/main/docs/ARCHITECTURE_ENG.md)
* [[Network Documentation](https://github.com/DDCoder23/The-last-signal-/blob/main/docs/NETWORK_ENG.md)](https://github.com/DDCoder23/The-last-signal-/blob/main/docs/NETWORK_ENG.md)
* [[Database Documentation](https://github.com/DDCoder23/The-last-signal-/blob/main/docs/DATABASE_ENG.md)](https://github.com/DDCoder23/The-last-signal-/blob/main/docs/DATABASE_ENG.md)

For contribution opportunities, see the project's [[GitHub Issues](https://github.com/DDCoder23/The-last-signal-/issues)](https://github.com/DDCoder23/The-last-signal-/issues).