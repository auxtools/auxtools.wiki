## Dependencies
**Windows**
- [Rust](https://www.rust-lang.org/tools/install)
- [Visual Studio 2019](https://visualstudio.microsoft.com/downloads/) (Older versions may work.)
- 32-bit Rust toolchain (`rustup target add stable-i686-pc-windows-msvc`)

**Linux (Ubuntu)**
- [Rust](https://www.rust-lang.org/tools/install)
- A C++ Compiler
  - Debian-based: `sudo apt install build-essential g++-multilib` (and optionally, `sudo apt install llvm clang lld`)
  - Arch-based: `sudo pacman -Syu base-devel` (and optionally, `sudo pacman -Syu llvm clang lld`)
- 32-bit Rust toolchain (`rustup target add stable-i686-unknown-linux-gnu`)

## Building
Now just enter the project's directory and run:
```sh
# For Windows builds:
cargo build --release --target=stable-i686-pc-windows-msvc

# For Linux builds:
cargo build --release --target=stable-i686-unknown-linux-gnu
```