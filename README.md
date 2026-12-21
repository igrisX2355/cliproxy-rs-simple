<h1 align="center">cliproxy-rs-simple</h1>

<p align="center">A simple, modified and lightweight build of cliproxy-rs with a few extra features for Codex CLI and OpenCode.</p>

<p align="center">
  <a href="https://github.com/igrisX2355/cliproxy-rs-simple/releases"><img src="https://img.shields.io/github/v/release/igrisX2355/cliproxy-rs-simple?label=release" alt="Releases"></a>
  <a href="https://github.com/igrisX2355/cliproxy-rs-simple/releases"><img src="https://img.shields.io/badge/builds-Termux%20%7C%20Windows-blue" alt="Termux and Windows builds"></a>
</p>

## What is this?

`cliproxy-rs-simple` gives Codex CLI, OpenCode, Claude Code and other clients one local endpoint for multiple AI providers. It translates API formats, handles provider fallbacks, and includes a built-in dashboard for setup and monitoring.

This is a simplified, modified build of `cliproxy-rs`, focused on easy setup and a clean experience. It includes small additions for Codex CLI and OpenCode, including quick client configuration and local dashboard access without a management password.

## Features

- One local endpoint for OpenAI-compatible, Anthropic and Gemini-style APIs.
- Provider and key fallbacks when a provider is unavailable or rate-limited.
- Built-in dashboard for providers, routes, settings, usage and logs.
- Quick setup snippets for Codex CLI and OpenCode.
- Passwordless dashboard access from the local machine; remote management remains protected.
- Native release builds for Termux and Windows x64.

## Quick Start

1. Download the latest build from [Releases](https://github.com/igrisX2355/cliproxy-rs-simple/releases).
2. Start `cliproxy` or `cliproxy.exe`.
3. Open the dashboard URL printed by the binary.
4. Add a provider under **Providers**, then choose a client setup under **Settings**.

Use the same model alias across providers when you want fallback routing. Keep the proxy bound to loopback unless remote management is intentionally configured.

## Builds

Release artifacts are provided for:

- **Termux / Android:** ARM64 binary.
- **Windows:** x64 `cliproxy.exe` ZIP.

## Credits

This project is based on [cliproxy-rs](https://github.com/vayungodara/cliproxy-rs), a Rust rewrite of [CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI). The original project and its authors deserve credit for the architecture, compatibility work and provider integrations.

## License

See [LICENSE](LICENSE).
