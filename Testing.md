# 🧪 Testing

Rexo uses automated tests to help keep releases stable.

## ▶️ Run Tests

From the project directory:

```bash
cargo test
```

To run tests with output:

```bash
cargo test -- --nocapture
```

## 🔍 Before a Pull Request

Run the test suite before submitting changes:

```bash
cargo test
```

Also verify that:

* Rexo builds successfully
* Your change works as expected
* Existing functionality still works
* No API keys or private data are included

## 🐛 Reporting Test Failures

If a test fails unexpectedly, include:

* Rexo version or commit
* Operating system
* Failed test
* Error output
* Steps to reproduce

Report reproducible problems through **[GitHub Issues](https://github.com/Daksh-Saboo/Rexo-Code/issues)** or discuss them in **[Discord](https://discord.gg/KvBVgQYZh)**.

> Keep tests passing before submitting a Pull Request.