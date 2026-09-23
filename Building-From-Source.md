# 🔨 Building From Source

Rexo Code is written in **Rust** and can be built locally with Cargo.

## 📋 Requirements

* [Rust](https://www.rust-lang.org/tools/install)
* Git
* A supported operating system

## 📥 Clone

```bash
git clone https://github.com/Daksh-Saboo/Rexo-Code.git
cd Rexo-Code
```

## 🏗️ Build

Build a development version:

```bash
cargo build
```

For an optimized release build:

```bash
cargo build --release
```

The compiled binary will be available in:

```text
target/release/
```

## ▶️ Run

You can run the development build with:

```bash
cargo run
```

Or run the release binary directly:

```bash
./target/release/rexo
```

On Windows:

```powershell
.\target\release\rexo.exe
```

## 🧪 Test

Before submitting changes:

```bash
cargo test
```

See **[Testing](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Testing)** for more information.

## 🤝 [Contributing](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Contributing)

If you're building from source to contribute, see **[Contributing](https://github.com/Daksh-Saboo/Rexo-Code/wiki/Contributing)**.