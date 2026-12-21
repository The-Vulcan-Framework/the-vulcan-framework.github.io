<h1 align="center">
  <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg"
    width="25"
    alt=""
  />
  Vulcan Template
</h1>

<p align="center">
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/License-Vulcan%201.0-FF5722?style=flat&amp;labelColor=30363d" alt="Vulcan Framework License 1.0"
    /></a>
</p>

**Vulcan Template** is the starting point for new repositories in
[The Vulcan Framework](https://github.com/The-Vulcan-Framework).
It provides shared Git settings, editor conventions, and GitHub review rules
for Rust crates, applications, tooling, and documentation projects.

---

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Getting Started

1. Select **Use this template** → **Create a new repository** on GitHub.
2. Choose the owner, name, and visibility for the new repository.
3. Review [CODEOWNERS](./.github/CODEOWNERS) and confirm that each listed team has write access.
4. Check that the [license](./LICENSE) matches the project edition before adding code.
5. Write a project README with setup instructions and a working example. Check the template reuse terms below before adapting existing files.

### Rust projects

For a new library, run the following command from the root of the cloned repository.
Replace `vulcan-example` with the crate name.

```sh
cargo init --lib --edition 2024 --name vulcan-example .
```

For an executable, use `--bin` in place of `--lib`. Set `rust-version = "1.85.0"`
under `[package]` in `Cargo.toml` and use the stable Rust toolchain for development.

```sh
cargo fmt --all -- --check
cargo clippy --all-targets -- -D warnings
cargo test
cargo doc --no-deps
```

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" />Repository Structure

This repository provides a standardized foundation for projects
within The Vulcan Framework ecosystem.

It includes shared configuration files that establish consistent
coding conventions, formatting rules, version control settings,
and repository management practices.

The repository structure is organized around the following principles:

- **Consistency** – Maintain uniform conventions across all repositories.
- **Modularity** – Encourage independent, reusable, and well-defined components.
- **Separation of Concerns** – Keep implementation, configuration,
  documentation, and resources clearly separated.
- **Maintainability** – Promote a predictable structure that simplifies
  development, testing, and long-term maintenance.
- **Governance** – Define clear ownership, review responsibilities,
  and contribution guidelines.

The actual directory structure may vary depending on the purpose,
architectural layer, and requirements of each project.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Architecture

Vulcan organizes components into six layers, from **Standard** and **Foundation**
through **Runtime**, **Capability**, and **Adapter** to **Application**.

Keep dependencies within the same layer or point them toward lower layers.
Avoid cycles. For example, an HTTP adapter can call a reusable capability
without requiring that capability to know about HTTP.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> Documentation

Describe the project's public API and include examples close to the code.
For Rust crates, use Rustdoc and run `cargo test --doc` to check documentation examples.

See [Authors](./.github/AUTHORS.md) for team responsibilities and
[Contributors](./.github/CONTRIBUTORS.md) for contribution guidance.

## <img src="https://the-vulcan-framework.github.io/resources/graphics/icons/vulcan.svg" width="15" alt="" /> License

This repository is licensed under the **Vulcan Framework License 1.0**.

The license permits personal and commercial use, subject to its
terms and conditions.

Certain configuration files included in the official Vulcan Template
may be modified and redistributed in accordance with Section 5
of the license.

For more details, see the full [LICENSE](./LICENSE).