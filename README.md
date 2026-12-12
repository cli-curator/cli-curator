# 三个能直接用的东西 / Three things that just work

> **Open CLI Curator** — 精选上游 CLI 引擎，附 SHA256 核验与无黑盒离线封装。下面三个仓库都是自己装过、跑通自检才放出来的。
>
> **Open CLI Curator** — curating upstream CLI engines with SHA256 verification and zero-magic offline wrappers. All three repos below were installed and self-tested here before being published.

不写"理论上支持"。每个仓库第一屏先讲**哪部分不是我们写的**、**什么环境跑不了**，然后才是怎么装。

No "should work in theory". Every repo's first screen states **which parts are not ours** and **where it will not run** — only then how to install.

| 仓库 / Repo | 解决什么问题 / What it solves | 原创 / Original | 跑不了的环境 / Won't run on |
|---|---|---|---|
| **[pdfa‑offline‑kit](https://github.com/cli-curator/pdfa-offline-kit)** | 判断 PDF 是不是 PDF/A、不合规时指出违反 ISO 19005 哪几条；转 PDF/A-1b/2b/3b 并复验<br>Validate PDF/A conformance, name the violated ISO 19005 rules, convert to 1b/2b/3b and re-verify | 977&nbsp;行<br>977&nbsp;lines | 安卓 / Termux、musl（Alpine）、distroless、ARM、macOS、Windows |
| **[archive‑offline‑kit](https://github.com/cli-curator/archive-offline-kit)** | 机器上连 `unzip` 和 `python3` 都没有时，先给它这两样<br>For machines with neither `unzip` nor `python3` — this provides both | 299&nbsp;行<br>299&nbsp;lines | 同上 / same as above |
| **[wps‑kdocs‑mcp](https://github.com/cli-curator/wps-kdocs-mcp)** | 让 WorkBuddy 读写金山文档 / WPS 个人版云盘<br>Let WorkBuddy read and write the KDocs / WPS personal cloud | 726&nbsp;行<br>726&nbsp;lines | 非 WorkBuddy 客户端、手机端、WPS 365 企业版<br>non-WorkBuddy clients, mobile, WPS 365 |

（"原创"指我们自己写的安装脚本、自检和外壳代码；引擎全是上游原件，逐项列在各仓库的 `THIRD-PARTY-NOTICES.md`。）

("Original" counts only our install scripts, self-tests and wrapper code; the engines are upstream originals, itemised in each repo's `THIRD-PARTY-NOTICES.md`.)

---

## 怎么选 / Which one do you need

**要处理 PDF 归档合规** → `pdfa-offline-kit`。三个包加起来约 310MB，拆开是因为下坏了不用全重下。

**PDF/A archival compliance** → `pdfa-offline-kit`. The three bundles total about 310MB, split so a corrupted download doesn't force re-downloading everything.

**机器太干净，连解压都解不了** → `archive-offline-kit`。它不解决 PDF，只解决"从零到能跑脚本"这一步。

**Machine too bare to even unzip** → `archive-offline-kit`. It doesn't touch PDFs; it solves "from zero to a working script runtime".

**想让 AI 直接读你的金山文档** → `wps-kdocs-mcp`。这套一半靠人一半靠 AI，分工表在第一屏，别让 AI 硬试人的那几步。

**Want AI to read your KDocs directly** → `wps-kdocs-mcp`. Half of it is human, half is AI — the division of labour is on the first screen; don't let the AI brute-force the human steps.

---

## 三个仓库共同的规矩 / Three rules every repo here follows

**一、先说不自研。**

`pdfa` 和 `archive` 里的引擎一行都不是我们写的——veraPDF 是 veraPDF 联盟的，qpdf 是 Jay Berkenbilt 的，CPython 是 Python 软件基金会的，7-Zip 是 Igor Pavlov 的，26 个 wheel 各有作者。我们做的是**收集、核对来源、打包、写一层能用的外壳**。作者与许可见各仓库的 `THIRD-PARTY-NOTICES.md`。

**1. Say what isn't ours, up front.**

Not one line of the engines in `pdfa` and `archive` is ours — veraPDF belongs to the veraPDF alliance, qpdf to Jay Berkenbilt, CPython to the Python Software Foundation, 7-Zip to Igor Pavlov, and the 26 wheels each have their own authors. What we did: **collect, verify provenance, package, and write a thin usable shell**. Authors and licences are in each repo's `THIRD-PARTY-NOTICES.md`.

**二、给上游哈希，让你能自己核。**

从网盘下到的 `7z.tar.xz`，你没法判断有没有被塞东西。这里每个文件都附上游官方发布的 SHA256 对照值，`sha256sum` 一跑就知道对不对——这是"跳过收集步骤"和"闭眼下压缩包"的区别。

**2. Publish upstream hashes so you can verify yourself.**

A `7z.tar.xz` grabbed from a file-sharing site is unverifiable. Every file here ships with the SHA256 from the upstream official release — one `sha256sum` run settles it. That is the difference between "skipping the collecting" and "downloading blind".

**三、写清跑不了的场景。**

"没测过"和"设计上就不支持"是两回事。三个仓库都把不支持的平台逐条列出并说明原因（ABI 不兼容 / 没有持久磁盘 / 拿不到文件 / 没有 shell）——`pdfa` 和 `wps` 写在 `docs/PLATFORMS.md`，`archive` 写在 README 的「平台」一节——而不是留一句"兼容性良好"。

**3. State where it won't run.**

"Untested" and "unsupported by design" are different things. All three repos list unsupported platforms with reasons (ABI mismatch / no persistent disk / no file access / no shell) — `pdfa` and `wps` in `docs/PLATFORMS.md`, `archive` in the README's platforms section — instead of a vague "good compatibility".

---

## 不信就自己验 / Don't trust it — verify it

```bash
# 装完立刻自检，任何一项失败就停，不留半残环境
# Self-test runs right after install; any failure stops it — no half-broken environment left behind
curl -fsSLO https://raw.githubusercontent.com/cli-curator/pdfa-offline-kit/main/install-all.sh
sudo sh install-all.sh
pdfa check your-file.pdf
```

`pdfa` 的自检是双向的：内置一份不合规 PDF 判 `FAIL`，转成 PDF/A-2b 后判 `PASS`——只会说"通过"的检测脚本没有意义。

The `pdfa` self-test is two-sided: a bundled non-conformant PDF must yield `FAIL`, and the converted PDF/A-2b must yield `PASS`. A checker that only ever says "pass" is worthless.

---

## 其他仓库 / Other repos

成熟度和上面三个不在一个层级，按需看：

These are at a different maturity level from the three above; browse as needed:

- `PDF-Toolchain`、`DSH-ToolCatalog`、`HeadlessBrowser-Toolchain`、`Android-BuildToolchain` — DeepSeek Harness 的插件与工具链 / plugins and toolchains for DeepSeek Harness
- `Android-cloud` — 安卓本地文件库：局域网网页浏览 + 离线快照 / local file vault for Android: LAN web browsing + offline snapshots
- `suaf43-combined-package` — 文档交付件与可复现构建源码 / document deliverables with reproducible build sources
- `PDF-Toolchain-Offline` — **已归档 / archived**，内容并入 `pdfa-offline-kit` / merged into `pdfa-offline-kit`

没有赞助、没有付费版、没有"加微信领取"。

No sponsorship, no paid tier, no "add me on WeChat to get it".
