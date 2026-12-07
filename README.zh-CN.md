# Melon Work

[English](./README.md) | **简体中文**

Melon Work 是面向开发与日常工作的 AI 助手，既是编程工具，也是个人工作助手。Vue 3 编写的 Web 前端与一个作为插件框架搭建的 Rust 后端通信，后端提供的能力都以插件实现；AI 能力来自运行在同一框架上的 Water 代理套件。两边通过 WebSocket 用 LSP 风格的分帧 JSON-RPC 2.0 消息交互。

## 下载

见 [Releases](https://github.com/melon-work/melon/releases)。

## 源码仓库

| 仓库 | 内容 |
|------|------|
| [melon-rpc](https://github.com/melon-work/melon-rpc) | 协议 SDK，包含 Rust 和 TypeScript 两个实现，以及共用的测试向量 |
| [melon-ui](https://github.com/melon-work/melon-ui) | Web IDE 与 Electron 桌面壳 |
| [water](https://github.com/melon-work/water) | AI 代理套件，共十一个插件 |
| [melon-plugins](https://github.com/melon-work/melon-plugins) | 官方插件：帮助内容、Claude Code 集成 |

Rust 后端及其内置插件（即 Melon 宿主）没有以源码形式公开，它们作为桌面构建的一部分分发，单独打好的宿主包在 [melon-core](https://github.com/melon-work/melon-core) 发布。让移动端访问本地宿主的官方插件 Cloud Tunnel 同样不开源，只在 [melon-remote](https://github.com/melon-work/melon-remote) 发布编译好的包；它随桌面构建一起分发，可以在 Melon 的插件市场更新。

这些仓库是主开发仓库按标签发布的快照，不带提交历史。

## 许可证

这些仓库中的源码采用 [Apache-2.0](./LICENSE) 许可证。
