# Open CLI Curator

> 精选上游 CLI 引擎，附 SHA256 核验与无黑盒离线封装。每个仓库先讲清哪部分不是我们写的、什么环境跑不了，然后才是怎么装。
>
> Curating upstream CLI engines with SHA256 verification and zero-magic offline wrappers. Every repo first states which parts are not ours and where it will not run — only then how to install.

## 公开项目 / Public projects

- **[gitdroid-Homelab](https://github.com/cli-curator/gitdroid-Homelab)** — Android 本地文件库：局域网网页浏览、离线快照与加密存储。 / A local file library on Android: LAN web browsing, offline snapshots and encrypted storage.
- **[pdfa-offline-kit](https://github.com/cli-curator/pdfa-offline-kit)** — 判断 PDF 是否符合 PDF/A、不合规时指出违反条款并离线修复。 / Check PDF/A conformance, pinpoint violated clauses, and repair offline.
- **[apk-toolchain-x64](https://github.com/cli-curator/apk-toolchain-x64)** — Linux x86_64 上的 APK 反编译与构建工具链。 / APK decompilation and build toolchain for Linux x86_64.
- **[micbox-cloud](https://github.com/cli-curator/micbox-cloud)** — 浏览器本地的独立文档空间，支持压缩包与文档预览。 / A browser-local, self-contained document space with archive and document preview.
- **[archive-offline-kit](https://github.com/cli-curator/archive-offline-kit)** — 离线识别、解包、重打包与分卷压缩包。 / Identify, extract, repack and split archives, fully offline.
- **[wps-kdocs-mcp](https://github.com/cli-curator/wps-kdocs-mcp)** — WPS / KDocs 文档操作的 MCP 服务。 / An MCP server for WPS / KDocs document operations.

## 更多公开工具链 / More public toolchains

[PDF-Toolchain](https://github.com/cli-curator/PDF-Toolchain) · [HeadlessBrowser-Toolchain](https://github.com/cli-curator/HeadlessBrowser-Toolchain) · [Android-BuildToolchain](https://github.com/cli-curator/Android-BuildToolchain) · [DSH-ToolCatalog](https://github.com/cli-curator/DSH-ToolCatalog)

## 原则 / Principles

1. **上游原样 / Upstream as-is** — 不改上游引擎，封装层可审计。 / Upstream engines stay untouched; the wrapper layer is auditable.
2. **SHA256 核对 / SHA256-verified** — 每个二进制附哈希，装之前先核对。 / Every binary ships with a hash to verify before installing.
3. **离线优先 / Offline-first** — 装好之后断网也能跑。 / Once installed, it runs without a network.
4. **零魔法 / Zero magic** — 没有黑盒步骤，失败就明说。 / No black-box steps; failures are stated plainly.

## Gitea 镜像 / Gitea mirrors

- **[synss](https://gitea.com/cli-curator/synss)** — Gitea 镜像 / Gitea mirror
- **[whif](https://gitea.com/cli-curator/whif)** — Gitea 镜像 / Gitea mirror
