# Hurry

**Hurry has shut down, and this repository is archived.** The hosted build cache and the installers at `hurry.build` are gone. If a script or CI job of yours still runs `https://hurry.build/install.sh`, please remove that step.

Hurry made Rust builds faster by sharing compiled dependencies between machines.

## If you still want to use it

The code is under the [Apache 2.0 License](LICENSE), so you're welcome to fork it.

- **Download:** the last release is [v0.4.8](https://github.com/attunehq/hurry/releases/tag/v0.4.8).
- **Run your own cache:** follow the [self-hosting guide](docs/self-hosting.md).
- **Rust version:** Hurry works with Rust 1.92 and earlier. Rust 1.93 removed `--build-plan`, a Cargo feature it depends on.

We no longer fix bugs or review pull requests. Thank you to everyone who used Hurry and helped build it.
