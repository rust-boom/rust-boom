---
id: "diting"
title: "Diting"
category: "tools/frontend"
url: "https://github.com/yinnho/diting"
status: "active"
---

# Diting

![stars](https://img.shields.io/github/stars/yinnho/diting?style=flat) ![GitHub](https://img.shields.io/github/license/yinnho/diting)

> 面向 AI Agent 与自动化抓取场景的零 Chromium 单二进制 Rust + `rusty_v8` 网页与信息引擎（Apache-2.0，冷启动内存约 25 MB，空载 0% CPU）。

Diting 在单个原生可执行文件中集成了 BoringSSL TLS 指纹、HTTP/2、DOM/CSS、纯 CPU 布局渲染、HTML 转 Markdown 与内嵌 V8 引擎（含多 Isolate 可抢占 Web Workers），对外提供：

- 可自托管的 Firecrawl v1/v2 兼容接口（`/v1/scrape`、`/v1/search`、`/v1/map`）与引用模式 Markdown / RAG 语义分块 / 结构化表格提取；
- 内置零 Node.js 的 15 工具 MCP stdio 服务端（`diting mcp`）、Playwright CDP 直连与原生 WebMCP（`<form toolname>`）；
- 21 引擎并发元搜索与 5 平台预编译二进制（macOS / Linux / Windows）。

- [代码仓库](https://github.com/yinnho/diting)
- [项目官网](https://diting.aginx.net)
- [WPT Tier-A 47 套件实测看板](https://diting.aginx.net/wpt.html)

## 维护情况与资料核验

- 核验日期：2026-12-17
- 核验依据：GitHub 仓库持续维护，最新稳定发布为 `v0.16.0`（2026-12-17，包含 5 平台预编译发布包与 Homebrew Tap）。
