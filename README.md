# Melon Work

**English** | [简体中文](./README.zh-CN.md)

Melon Work is an AI assistant for development and everyday work: a coding tool and a personal work assistant in one. A Vue 3 web front end talks to a Rust back end that is built as a plugin framework, where every capability it offers is a plugin. The AI capabilities come from Water, an agent suite that runs on the same framework. The two sides communicate over WebSocket with LSP-style framed JSON-RPC 2.0 messages.

## Downloads

See [Releases](https://github.com/melon-work/melon/releases).

## Source repositories

| Repository | Contents |
|-----------|----------|
| [melon-rpc](https://github.com/melon-work/melon-rpc) | The protocol SDK in Rust and TypeScript, with the shared test vectors |
| [melon-ui](https://github.com/melon-work/melon-ui) | The web IDE and the Electron desktop shell |
| [water](https://github.com/melon-work/water) | The AI agent suite: eleven plugins |
| [melon-plugins](https://github.com/melon-work/melon-plugins) | Official plugins: help content and the Claude Code integration |

The Rust back end and its built-in plugins (the Melon host) are not published as source. They are distributed as part of the desktop builds, and standalone builds of the host are released at [melon-core](https://github.com/melon-work/melon-core). Cloud Tunnel, the official plugin that lets the mobile app reach a local host, is not published as source either. Only its compiled packages are released, at [melon-remote](https://github.com/melon-work/melon-remote). It ships with the desktop builds and can be updated from Melon's plugin market.

These repositories are published as tagged snapshots of the main development repository, without commit history.

## License

The source in these repositories is licensed under [Apache-2.0](./LICENSE).
