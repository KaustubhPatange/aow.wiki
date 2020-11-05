This wiki page will guide you through getting `aow` working on your system.

# Table of Contents

- [Universal](#universal)
  - [Cargo](#cargo)
  - [Build from source](#build-from-source)
- OS
  - [Windows](#windows)

# Universal

If your architecture is supported by the pre-built binaries, you can download them from the [releases](https://github.com/KaustubhPatange/aow/releases) page.

## Cargo 

You need to install [Rust](https://www.rust-lang.org/tools/install) on your system.

```
cargo install aow
```

This method will build the binary from source.

To update, run

```
cargo install aow --force
```

## Build from source

```
git clone https://github.com/KaustubhPatange/aow.git
cd aow
cargo build --release
cargo run --release -- start
```

# OS

## Windows (chocolatey)

