# Melon Work

[English](./README.md) | **简体中文**

Melon Work 是面向开发与日常工作的 AI 助手，既是编程工具，也是个人工作助手。Vue 3 编写的 Web 前端与一个作为插件框架搭建的 Rust 后端通信，后端提供的能力都以插件实现；AI 能力来自运行在同一框架上的 Water 代理套件。两边通过 WebSocket 用 LSP 风格的分帧 JSON-RPC 2.0 消息交互。

## 下载

Windows 构建挂在 [Releases](https://github.com/melon-work/melon/releases)，每个版本一个压缩包：`MelonIDE-<版本号>-win-x64.zip`。这是绿色便携版：解压到任意位置，运行 `Melon.exe` 即可，不安装任何东西，目前也没有安装程序。

压缩包是自包含的：

```text
Melon.exe                    桌面程序
resources/melon-backend/     Melon 宿主（melon-app.exe）及其默认配置
resources/melon-plugins/     随程序自带的插件：Water 套件、Melon Help 和 Cloud Tunnel
```

程序产生的全部数据都留在解压出来的目录里，都在 `resources/melon-backend/` 下：宿主的账号、设置和运行数据在 `data/` 里；从插件市场安装的插件，以及桌面程序自己的配置和缓存在 `userData/` 里；日志在 `logs/` 里。移动或删除这个目录，就是移动或删除这些数据。

首次启动时宿主会创建一个内置管理员账号 `admin`，口令是 `admin`。要让别人经网络访问这个宿主（比如通过 Cloud Tunnel）之前，先改掉它的口令。

可执行文件没有代码签名，Windows 可能在第一次运行时给出 SmartScreen 提示。

随程序自带的插件，以及 [melon-plugins](https://github.com/melon-work/melon-plugins) 里的其他插件，都可以在 Melon 的插件市场里安装和更新。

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
