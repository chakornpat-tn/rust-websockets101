# Rust WebSockets Time

A simple Rust project demonstrating WebSocket communication for sending and receiving time data.

## Features

- WebSocket server implemented in Rust
- Sends current time to connected clients
- Example client for testing

## Getting Started

### Prerequisites

- Rust (latest stable version recommended)
- Cargo

### Build and Run

```sh
cargo build
cargo run
```

### Usage

- Start the server:  
  `cargo run`
- Connect with a WebSocket client (e.g., browser, `websocat`, etc.)
- Receive current time updates

## Project Structure

- `src/main.rs` — main application logic
- `Cargo.toml` — dependencies and metadata

## License

MIT
